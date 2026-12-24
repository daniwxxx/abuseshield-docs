# Resolver problemas

Los comandos Compose de esta página se ejecutan desde la carpeta de tu edición.
Guardá el mensaje de error y su hora. Antes de compartirlo, revisá que no incluya
credenciales.

```mermaid
flowchart TD
    inicio[Algo no funciona] --> connection{¿Hay respuesta HTTP?}
    connection -->|No| transport[Revisar Docker, puerto y red]
    connection -->|Sí| status{¿Qué código responde?}
    status -->|403| decision[Revisar acción e identificador]
    status -->|404| edition[Confirmar ruta y edición]
    status -->|502| origin[Revisar Nginx y aplicación]
    status -->|200 pero panel vacío| data[Revisar período y fuentes de datos]
```

No cambies sensibilidad hasta separar una decisión de protección de un fallo de
transporte o de una dependencia.

## Docker no responde

```bash
docker info
```

`Cannot connect to the Docker daemon` indica que Docker está detenido o que
estás usando otro contexto. Comprobá `docker context show`. En un servidor
Linux con Docker administrado por systemd, revisá `systemctl status docker`.
En Docker Desktop, abrí la aplicación. En una instalación rootless el servicio
pertenece a tu usuario, no necesariamente al sistema.

Si aparece `permission denied`, revisá el acceso de tu cuenta a Docker. No cambies
el socket a permisos abiertos para resolverlo. Si el servicio figura como
`masked`, averigua por qué se deshabilitó antes de volver a activarlo.

## Docker no encuentra el binario de la aplicación

Si el arranque muestra `/usr/local/bin/abuseshield-app: no such file or directory`
con `--no-build`, comprobá la imagen local. Una etiqueta conservada de la
edición PHP no contiene el ejecutable Go que espera la edición actual.
Desde la carpeta de la edición:

```bash
docker compose build app nginx
docker compose up -d --wait
docker compose ps --all
```

Espera a que la construcción termine correctamente antes de arrancar. Este
fallo no requiere borrar volúmenes, rotar secretos ni reinstalar Docker.

## El arranque muestra BOOT DENIED

```bash
docker compose logs --tail 100 edition-bootstrap app
```

El error incluye un código, la causa (`Reason`), el riesgo (`Risk`) y la
corrección (`Fix`). Usá el nombre de variable que aparece en ese mensaje.

| Mensaje o situación | Qué hacer |
|---|---|
| Clave insegura o `placeholder` en una instalación nueva | Retira ese valor para usar generación automática o reemplázalo por uno generado de forma criptográfica |
| `persisted_secret_conflict` | Hay una clave guardada distinta de la variable aportada; retirá la variable contradictoria si querés conservar la instalación |
| Debug sin protección, métricas públicas o frontera de proxy inválida | Corregí la opción indicada antes de arrancar, sin desactivar el validador |
| No se puede escribir el volumen | Comprobá espacio, permisos y si el sistema de archivos está en solo lectura |

Si la clave inválida ya está guardada en un volumen, no basta con editar `.env`.
Consultá [claves](claves.md) y conservá el estado antes de plantear una rotación.

## El puerto ya está ocupado

```bash
docker compose ps --all
ss -ltn
```

No detengas otro servicio sin identificarlo. Elegí puertos distintos para la
nueva instalación como muestra [la guía de servidor](servidor.md). Comprobá la
dirección nueva al abrir el navegador.

## La página devuelve 403, 404 o 502

| Respuesta | Cómo distinguir el caso |
|---|---|
| `403` en una ruta de usuario | Revisá la acción, la hora e identificador: puede ser una decisión de protección |
| `404` en `/abuseshield/admin` usando `core` | Es lo esperado; para disponer del panel necesitás una edición que lo incluya |
| `401` o `403` al consultar datos del panel | Comprueba la clave y la cuenta seleccionada, no cambies las reglas de tráfico |
| `502`, timeout o conexión rechazada | Revisá los contenedores y los logs de Nginx y la aplicación |

```bash
docker compose logs --tail 80 nginx app
```

Una página de estado que responde no garantiza que tu aplicación esté conectada.
Prueba también una ruta que deba llegar a ella.

## El panel está vacío o Grafana no abre

Comprobá el período elegido, la dirección publicada y las credenciales. Si el
servicio está en un VPS, abrí la conexión SSH de [acceso remoto](servidor.md):
los puertos iniciales no son públicos. Luego ejecutá `./abuseshield status` con
tu edición desde la raíz del repositorio y revisá
[las fuentes de datos](../operation.md).

## Una comprobación no termina

Anota dispositivo, navegador, ruta, hora y si cambiaba entre Wi-Fi y datos móviles.
No atribuyas el problema a un bot solo por usar VPN, bloqueadores o una dirección
compartida. Una API o una app puede no ejecutar JavaScript ni conservar cookies
como un navegador. Consultá [WebView y API](../integrations/webview-api.md) o
la integración móvil correspondiente.

## Después de actualizar parece que no hay historial

Comprobá primero el nombre del proyecto:

```bash
docker compose ls --all
```

Versiones anteriores de Compose directo podían crear un proyecto llamado
`core` u `operations`, en lugar de `abuseshield-core` o `abuseshield-operations`.
Los volúmenes de ese proyecto no se trasladan al nombre nuevo. Si ese era tu
despliegue, conservá su nombre explícitamente, por ejemplo
`docker compose -p operations ps --all`, y usá el mismo `-p` al arrancar o detener.
No borres volúmenes ni generes otras claves para intentar recuperar el historial.
