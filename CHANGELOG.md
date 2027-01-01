# Changelog

## 0.2.0-internal - 2027-01-01

- Las guías de arquitectura y ediciones describen la decisión en el runtime Go. Ya no dicen que el recorrido termina en PHP ni que Operations compara resultados con PHP
- La guía Laravel deja de publicar migraciones y comandos Artisan que el paquete no registra, y nombra `ABUSE_SHIELD_SDK_INTERNAL_TOKEN`
- El canon y el OpenAPI público documentan el fallo cerrado del runtime Go con `block`. `retry` queda como resultado operacional de telemetría
- `config/abuseshield.env.example` y `docs/configuration.md` usan `ABUSE_SHIELD_METRICS` y los tokens del SDK. Quitan variables y umbrales que el runtime Go no lee

## 0.2.0-internal - 2026-12-23

- Sincronizadas las guías en español (`docs/guias/`), los contratos de integración (`docs/integrations/`) y la referencia (`docs/reference/`) con el runtime `0.2.0-internal`: decisión en Go/Rust, Thin Laravel SDK, SDK Swift de iOS con verificación App Attest nativa o delegada, y modos móviles `transport_only` y `enforce`
- Actualizado el canon de decisiones a `0.2.0-internal` y corregido el estado móvil: el cliente Swift ya existe y la aceptación en dispositivo físico sigue pendiente
- `docs/architecture.md` suma la entrada pública de `abuseshield.net` por Cloudflare Pages y el relay en AWS Lambda, y la ruta de dominios de clientes por el portal, Pages y Cloudflare for SaaS
- `api/abuseshield.openapi.yaml` pasa a `0.2.0-internal`: `/abuseshield/sensor-token` se documenta como GET, `/abuseshield/clearance` acepta `solution` o `nonce` y los estados que devuelve el runtime, y se agregan `/abuseshield/challenge` y `/abuseshield/beacon`. Las rutas administrativas siguen fuera del contrato público
- `config/abuseshield.env.example` y `docs/configuration.md` quitan `ABUSE_SHIELD_NATIVE_SHADOW` y `ABUSE_SHIELD_NATIVE_ENFORCE`, usan `ABUSE_SHIELD_MOBILE_REGISTRY_MODE=transport_only` y agregan `ABUSE_SHIELD_APPLE_ATTEST_BACKEND`
- Los enlaces que apuntaban a documentos internos del repositorio privado ahora apuntan a páginas publicadas aquí

## 0.1.7 - 2026-11-07

- Sincronizadas las 20 guías operativas en español (`docs/guias/`), incluyendo `como-funciona.md`, `primera-hora.md`, `conectar-aplicacion.md`, `web.md`, `api-webview.md`, `android.md`, `ios.md`, `arquitectura.md`, `senales.md`, `privacidad.md`, `seguridad.md`, `configuracion.md` y `probar.md`
- Incorporados los contratos técnicos de integración (`docs/integrations/`): web (`WafKernel` / `EdgePreflightGuard`), Laravel, API/WebView, Android (`play_integrity`), iOS (`apple_app_attest`), protocolo móvil v2 (`abuseshield.mobile-integrity.v2`) y ejemplo de registro móvil (`abuseshield.mobile-registry.v1`)
- Añadida la referencia técnica (`docs/reference/README.md`) y el canon de decisiones (`docs/reference/decision-canon.md`): cuatro decisiones públicas (`allow`, `observe`, `challenge`, `block`), `retry` como resultado operacional (`challenge_state_unavailable`) y separación explícita frente a estados operativos (`degraded`, `quarantine`)
- Actualizados `docs/getting-started.md`, `docs/architecture.md`, `docs/operation.md`, `docs/configuration.md`, `docs/compatibility.md`, `config/abuseshield.env.example` y `api/abuseshield.openapi.yaml` (`0.1.7`, endpoints `/abuseshield/clearance`, `/abuseshield/sensor-token` y `/abuseshield/mobile/nonce`), corrigiendo todos los enlaces internos y encabezados de tablas

## 0.1.2 - 2026-09-18

- Sincronizadas las primeras guías por tarea en `docs/guias/` y actualizado el uso de `./abuseshield up <edición>`

## 0.1.1 - 2026-08-14

- Reorganizada la entrada principal por tareas y no por mensajes comerciales
- Añadidos diagramas públicos de arquitectura, recorrido de decisión y familias de motores
- Ampliadas las guías de despliegue, configuración, operación y vuelta atrás
- Añadida una guía de troubleshooting con síntomas, comprobaciones y resultado esperado
- Aclarados los límites de compatibilidad para API, WebView, apps, redes compartidas e integridad móvil
- Documentada la diferencia entre contratos preparados y evidencia real de Apple o Google
- Alineados los nombres de variables públicas con el prefijo `ABUSE_SHIELD_`
- Publicado el contrato HTTP reducido y sin superficies administrativas
