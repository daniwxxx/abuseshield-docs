# Configuración pública

El archivo [`.env.example`](../config/abuseshield.env.example) muestra la superficie del runtime Go. La distribución añade variables según la edición, pero todas deben pasar la validación de arranque. Para una guía orientada a tareas, consulta [Configurar sin perder el camino](guias/configuracion.md) y [Claves y acceso](guias/claves.md).

## Variables principales

| Variable | Qué controla | Valor seguro de referencia |
| --- | --- | --- |
| `ABUSE_SHIELD_PRIVACY_KEY` | Derivación de identificadores por tenant | Secreto único generado fuera del repositorio |
| `ABUSE_SHIELD_ADMIN_ENABLED` | Consola de operación | `false` en `core`; `true` solo con frontera loopback y token |
| `ABUSE_SHIELD_ADMIN_TOKEN` | Acceso a la API administrativa | Secreto separado, largo y rotable |
| `ABUSE_SHIELD_SDK_INTERNAL_TOKEN` | Token del Thin Laravel SDK y de las evaluaciones internas | Distinto del token de administración |
| `ABUSE_SHIELD_CLIENT_PROFILE_TOKEN` | Declaración autenticada de perfil de cliente | Distinto de los otros tokens; una declaración sin este secreto se ignora |
| `ABUSE_SHIELD_METRICS` | Métricas del runtime | `false` salvo que la consola o el recolector las necesiten detrás de la frontera de operador |
| `ABUSE_SHIELD_TRUST_CLIENT_HEADERS` | Confianza en cabeceras de forwarding | `false` salvo detrás de proxy declarado |
| `ABUSE_SHIELD_TRUSTED_PROXY_CIDRS` / `ABUSE_SHIELD_PROXY_CIDRS` | Redes de proxies confiables | Lista CIDR explícita o vacía |
| `ABUSE_SHIELD_CHALLENGE_SECURE_COOKIE` | Atributo `Secure` de cookie de clearance | `true` en HTTPS |

## Variables de operación avanzada

Estas opciones deben habilitarse solo con una razón verificada y una ruta de vuelta atrás:

- `ABUSE_SHIELD_ADMIN_DEBUG_RAW`: material crudo de administración, nunca público (`false`)
- `ABUSE_SHIELD_BACKUP_PASSPHRASE_FILE`: ruta al archivo de passphrase para backups sellados
- `ABUSE_SHIELD_MOBILE_INTEGRITY`: validación de protocolo móvil v2 (`false` hasta configurar registro firmado y keyring)
- `ABUSE_SHIELD_MOBILE_REGISTRY_MODE`: `transport_only` por defecto (comprueba nonce y vínculo con la solicitud); `enforce` solo tras validar builds y proveedores reales. Cualquier otro valor, incluido `shadow`, detiene el arranque
- `ABUSE_SHIELD_SDK_FAIL_POLICY`: `closed` en producción. `open` solo si la aplicación acepta continuar cuando el runtime no responde

## Secretos y archivos

Genera cada secreto fuera del repositorio o mediante `./abuseshield up <edición>` / `./abuseshield setup <edición>`. No uses `change-me`, `test`, el nombre del proyecto, una contraseña personal ni un valor copiado de un ejemplo.

Antes de arrancar verifica:

```bash
./abuseshield config core
./abuseshield up core
./abuseshield status core
```

Si la validación rechaza la combinación (`BOOT_DENIED`), conserva el mensaje completo sin secretos. El sistema informa qué regla falló (`Reason`), qué riesgo evita (`Risk`) y cómo corregirla (`Fix`).

## Decisión

La acción pública es `allow`, `observe`, `challenge` o `block`. El runtime Go aplica esa decisión.

No cambies sensibilidad y versión al mismo tiempo. Contrasta cualquier ajuste con una ventana de tráfico y una revisión de falsos positivos.
