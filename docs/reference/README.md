# Referencia técnica

Consultá aquí los contratos de autoridad, configuración, formato y comportamiento
ante fallos. Para completar una tarea, seguí las [guías de uso](../guias/README.md).

## Elegir el nivel de detalle

| Tema | Explicación | Contrato técnico |
|---|---|---|
| Flujo y fronteras de confianza | [Cómo están conectadas las piezas](../guias/arquitectura.md) | [Arquitectura e invariantes](../architecture.md) |
| Señales y decisiones | [Señales y límites](../guias/senales.md) | [Motores](../engines.md) |
| Datos e identidad | [Privacidad y datos](../guias/privacidad.md) | [Modelo de amenazas](../guias/privacidad.md) |
| Opciones y secretos | [Configurar sin perder el camino](../guias/configuracion.md) | [Configuración](../configuration.md) |
| Web y Laravel | [Conectar una web](../guias/web.md) | [Web](../integrations/web.md) y [Laravel](../integrations/laravel.md) |
| API, webhook y WebView | [Conectar un cliente limitado](../guias/api-webview.md) | [Capacidades limitadas](../integrations/webview-api.md) |
| Android | [Conectar Android](../guias/android.md) | [Play Integrity](../integrations/android.md) |
| iOS | [Conectar iOS](../guias/ios.md) | [App Attest](../integrations/ios.md) |
| Pruebas y límites de evidencia | [Probar una integración](../guias/probar.md) | [Matriz de compatibilidad](../compatibility.md) |

## Sistema

| Pregunta | Documento |
|---|---|
| ¿Qué componente decide y qué dato puede creer? | [Arquitectura e invariantes](../architecture.md) |
| ¿Cuáles son las cuatro decisiones y qué es `retry`? | [Canon de decisiones](decision-canon.md) |
| ¿Qué observa cada motor y cuáles son sus límites? | [Motores](../engines.md) |
| ¿Qué opción cambia una decisión o un despliegue? | [Configuración](../configuration.md) |
| ¿Qué recibe una integración Laravel? | [Eventos](decision-canon.md) |
| ¿Qué expone la API administrativa? | [OpenAPI](../../api/abuseshield.openapi.yaml) |
| ¿Cómo funcionan las trazas OTLP y Tempo (`TEMPO_URL`)? | [Observabilidad y trazas](../operation.md) |
| ¿Qué operaciones corren en los puentes nativos Go/Rust? | [Migración nativa](../architecture.md) |

## Integraciones

[Abrir el índice técnico de integraciones](../integrations/README.md)

| Cliente | Contrato |
|---|---|
| Edge no Laravel | [Web y Go wafruntime](../integrations/web.md) |
| Aplicación Laravel | [Middleware Laravel](../integrations/laravel.md) |
| Navegador | [Integración web](../integrations/web.md) |
| Android | [Play Integrity](../integrations/android.md) |
| iOS | [App Attest](../integrations/ios.md) |
| API, webhook o WebView | [Capacidades limitadas](../integrations/webview-api.md) |
| Sobre móvil | [Protocolo v2](../integrations/mobile-protocol.md) |

## Operación y seguridad

| Necesidad | Referencia |
|---|---|
| Interpretar una decisión o dependencia | [Guía del operador](../operation.md) |
| Desplegar y separar proyectos | [Despliegue](../deployments.md) |
| Corregir un rechazo de arranque | [BOOT DENIED](../troubleshooting.md) |
| Actualizar o volver atrás | [Upgrade y rollback](../guias/cambios.md) |
| Revisar amenazas y límites | [Modelo de amenazas](../guias/privacidad.md) |
| Entender términos estadísticos | [Glosario](../reference/README.md) |

## Evidencia generada

`docs/ecosystem/` contiene inventarios y mapas producidos por scripts. Sus hashes
y recuentos pertenecen al árbol que los generó. Un mapa actualizado demuestra
coherencia estática; no demuestra arranque, carga, tráfico humano o hardware.

Los resultados de ejecuciones concretas viven en `artifacts/` y documentos de
ingeniería. Conservá el commit, la configuración, la edición, el período y la fuente antes de
comparar dos resultados.

## Fuente de verdad

Cuando documentación y código discrepan, frená la publicación de esa afirmación.
Verificá el contrato en código y pruebas, corregí el documento y regenerá los
mapas. No uses una captura, un panel vacío o un artefacto antiguo para completar
una capacidad que la copia actual del repositorio no demuestra.
