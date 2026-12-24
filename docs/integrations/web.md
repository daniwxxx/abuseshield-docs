# Aplicación web detrás de Nginx y Go `wafruntime`

El runtime nativo Go (`abuseshield-app` / `wafruntime` + `edgecontext`) evalúa
solicitudes HTTP para cualquier backend sin requerir PHP-FPM. Las aplicaciones
Laravel pueden conectarse además mediante el Thin Laravel SDK (`POST /v1/sdk/evaluate`).

## Frontera

```text
Proxy inverso nativo: Internet -> [WAF/CDN upstream opcional] -> Nginx -> Go wafruntime -> origen privado
Thin Laravel SDK:     Internet -> Nginx -> Laravel (AbuseShield middleware) -> POST /v1/sdk/evaluate (Go wafruntime)
```

Nginx consulta `/abuseshield/preflight` en el contenedor nativo `abuseshield-app`.
La instalación debe mantener `abuseshield-app`, Redis y el origen en redes
privadas. Si el origen conserva otro puerto público, esa ruta evita la revisión.

## Headers y coexistencia

Antes de reenviar, Nginx elimina cabeceras internas falsificadas. Cuando existe
un CDN/WAF delante (Cloudflare, Akamai, AWS WAF, Fastly, HUMAN, DataDome o
Imperva), `edgecontext` valida el peer contra `ABUSE_SHIELD_TRUSTED_PROXY_CIDRS`
o autentica `ABUSE_SHIELD_ORIGIN_AUTH_HEADER` en tiempo constante antes de
confiar en cabeceras de proveedor.

## Contrato de evaluación y fallo controlado

Go `wafruntime` emite decisiones autoritativas (`allow`, `observe`, `challenge`,
`block`) con correlación `X-Correlation-ID` (`dec_<hex>`) y exportación OTLP
asíncrona. En el Thin Laravel SDK, un fallo de transporte aplica
`fail_policy=closed` (HTTP `503`) por defecto salvo que la instalación configure
explícitamente `fail_policy=open`.

El cliente recibe la acción y un identificador de correlación. El modo degradado,
la causa y la referencia del error permanecen en telemetría y en las superficies
autenticadas del operador (`adminruntime`).

## Verificación

### Sensor opcional y consentimiento

`public/js/abuseshield_sensor.js` no sustituye la evaluación del servidor y no
debe activarse antes de obtener consentimiento. `AbuseShieldSensor.grantConsent()`
activa la instancia de la pestaña actual; `revokeConsent()` elimina la concesión
persistida, detiene eventos y descarta buffers sin enviar un beacon final.
Las otras pestañas del mismo origen también se detienen al retirar o borrar ese
almacenamiento. Una concesión desde otra pestaña no las activa automáticamente.

El sensor vuelve a comprobar el consentimiento antes de recopilar, solicitar un
token y enviar datos. La retirada aborta la petición de token pendiente y una
respuesta tardía no reactiva el sensor. No puede retirar un beacon ya entregado
al navegador antes de la revocación; el tratamiento posterior requiere su propia
política de conservación y eliminación.

### Recorrido del servidor

```bash
cd native/go && go test -race -count=1 ./wafruntime/... ./edgecontext/...
vendor/bin/phpunit -c build/phpunit.xml tests/ThinLaravelSdkTest.php
```

En el despliegue real, prueba además:

1. El origen no responde desde una red pública
2. Un header de borde o interno falsificado se descarta y suma riesgo (`spoofed_edge_headers`)
3. Una ruta normal atraviesa preflight y origen
4. Una ruta sensible codificada se cierra durante fallo controlado
5. Cada request deja un único correlation ID y una única terminación
