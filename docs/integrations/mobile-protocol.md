# Protocolo móvil v2

Android e iOS vinculan la prueba del proveedor a una solicitud concreta. El
runtime Go comprueba el vínculo local y el uso único del nonce. En modo
`enforce` verifica el proveedor antes de enviar la solicitud a la API.
`transport_only` comprueba el protocolo. [Configuración del origen móvil](mobile-protocol.md).

## Secuencia

1. El cliente decide método, path, query y body finales
2. Solicita un nonce para esa aplicación, operación, método y path
3. Calcula `request_digest` sobre la solicitud exacta
4. Calcula `provider_binding` con nonce y contexto de la operación
5. Pide a Play Integrity o App Attest una prueba ligada a `provider_binding`
6. Envía la solicitud original y el sobre v2 en `X-AbuseShield-Mobile-Integrity`
7. El servidor compara el vínculo y consume el nonce del despliegue. Sin un
   veredicto del proveedor registra `mobile_provider_unverified`

No cambies body, query, método o nonce entre los pasos 3 y 6.

## Pedir el nonce

```http
POST /abuseshield/mobile/nonce HTTP/1.1
Content-Type: application/json

{"operation":"login","app_id":"com.example.android","method":"POST","path":"/v1/login"}
```

El handler limita la lectura del body a 4 KiB. El despliegue elige el tenant;
enviar otro en el JSON no cambia dónde se guarda el nonce.

Respuesta:

```json
{
  "id": "0123456789abcdef0123456789abcdef",
  "nonce": "A_sample_nonce_value",
  "expires_in": 120,
  "operation": "login",
  "app_id": "com.example.android",
  "method": "POST",
  "path": "/v1/login"
}
```

El tenant no es un parámetro público. Lo selecciona el despliegue.

## Fórmula canónica

Todas las líneas usan UTF-8, un único byte LF (`0A`) como separador y ningún salto final.

```text
request_digest = hex_lower(sha256(
  UPPER_METHOD + "\n" +
  EXACT_REQUEST_TARGET + "\n" +
  EXACT_BODY_BYTES
))

provider_binding = hex_lower(sha256(
  "abuseshield.mobile-integrity.v2" + "\n" +
  normalized_operation + "\n" +
  app_id + "\n" +
  lowercase_nonce_id + "\n" +
  nonce + "\n" +
  request_digest
))
```

`EXACT_REQUEST_TARGET` empieza con `/` e incluye el query exactamente como será enviado. Por ejemplo `/v1/login?flow=mobile`. No incluye esquema, host ni fragmento. Un query reordenado produce otro binding.

El body son los bytes que viajan por HTTP, no un objeto JSON vuelto a serializar después. Para un request sin body se usa la secuencia vacía.

## Vector de prueba

Entrada:

```text
operation: login
app_id: com.example.android
nonce_id: 0123456789abcdef0123456789abcdef
nonce: A_sample_nonce_value
method: POST
target: /v1/login?flow=mobile
body: {"email":"a@example.test"}
```

Salida:

```text
request_digest: 52c67eed15b22893d843eed9ec97ae044d1c35d987359e5fc8fadea2ee4e2aff
provider_binding: d3b85d17d53c7a5a9ff887997e7c00e9e7c50819cc891729fe4c90ac0bdf4647
```

## Sobre HTTP

Codifica el siguiente JSON como base64url sin padding antes de enviarlo.
El runtime Go no acepta JSON literal en esta cabecera.

```json
{
  "schema": "abuseshield.mobile-integrity.v2",
  "nonce_id": "0123456789abcdef0123456789abcdef",
  "nonce": "A_sample_nonce_value",
  "platform": "android",
  "app_id": "com.example.android",
  "operation": "login",
  "method": "POST",
  "path": "/v1/login",
  "request_hash": "d3b85d17d53c7a5a9ff887997e7c00e9e7c50819cc891729fe4c90ac0bdf4647",
  "attestation_provider": "play_integrity",
  "proof_type": "standard_integrity_token",
  "proof_encoding": "compact_token",
  "proof": "opaque-provider-token"
}
```

Aunque el campo se llama `request_hash` por compatibilidad del contrato, su valor en v2 es `provider_binding`, no `request_digest`.

Valores permitidos:

| Plataforma | Proveedor | Tipo | Codificación | Key ID |
|---|---|---|---|---|
| `android` | `play_integrity` | `standard_integrity_token` | `compact_token` | no se envía |
| `ios` | `apple_app_attest` | `attestation` o `assertion` | `base64url` | obligatorio |

En iOS, `proof` contiene el objeto App Attest codificado en base64url y `key_id` identifica la clave creada por App Attest. Los 32 bytes obtenidos al decodificar el hexadecimal de `provider_binding` son el `clientDataHash` entregado a `attestKey` o `generateAssertion`; no uses los 64 caracteres ASCII ni vuelvas a aplicar SHA-256. DeviceCheck y `none` no son proveedores válidos en v2.

## Consumo y reintentos

El nonce vence en 120 segundos. Si el vínculo no coincide, la comprobación
termina antes de consumirlo. Tras esa comprobación, Redis lee y elimina el
registro en una operación; no hay reserva ni liberación posterior. Un nonce
consumido o vencido ya no sirve. Si el almacén falla, el runtime informa
`mobile_nonce_store_unavailable`: no clasifica el fallo como reutilización.

En la respuesta de `/v1/sdk/evaluate`, cuando falta el veredicto del proveedor,
`closed` devuelve 503 salvo que ya
exista un bloqueo por otro motivo. Con `open` se mantiene la decisión basada
en las demás señales. Ninguna de las dos políticas concede confianza móvil.

## Verificación del contrato

```bash
(cd native/go && go test -count=1 ./mobileintegrity/... ./wafruntime)
(cd clients/android && ./gradlew :sdk:test)
(cd clients/ios/sdk && swift test)
```

Estas pruebas validan el protocolo del servidor Go y los SDKs móviles. No validan proveedores sobre hardware físico.
