# Cambios y recuperación

Antes de actualizar, registrá qué versión funciona y cómo volver a ella. Las
imágenes, las claves y los datos deben corresponder entre sí.

```mermaid
flowchart LR
    current[Versión que funciona] --> backup[Copia verificada]
    backup --> isolated[Prueba separada]
    isolated --> decision{¿Pasa salud y tráfico?}
    decision -->|Sí| rollout[Cambio controlado]
    decision -->|No| fix[Corregir sin tocar producción]
    rollout --> verify[Comprobar primeras solicitudes]
    verify -->|Falla| restore[Restaurar código y estado compatibles]
```

Volver solo el código no basta cuando la versión nueva cambió datos, claves o
formatos persistentes.

## Preparar la copia

Desde la raíz del repositorio:

```bash
git status --short
git rev-parse HEAD
./abuseshield config operations
```

Si hay cambios locales, guardá también esos archivos: el identificador del
commit no los contiene. Conservá de forma privada el `.env`, los certificados,
la configuración montada desde el host y las credenciales de proveedores.

El script de backup rechaza la copia si detecta contenedores del proyecto en
marcha. Archiva volúmenes de Docker, no hace una copia coordinada de bases de
datos mientras escriben. Prepará una ventana de mantenimiento y detené
los servicios antes de archivarlos. Desde la carpeta de la edición:

```bash
docker compose stop
```

Después, desde la raíz, indicá el archivo privado que contiene la frase de paso:

```bash
ABUSE_SHIELD_BACKUP_PASSPHRASE_FILE=/run/abuseshield-secrets/BACKUP_PASSPHRASE \
  bash scripts/edition-backup.sh operations
```

La carpeta de destino debe ser nueva; una copia anterior no se sobrescribe.
Mantené los servicios detenidos mientras se archivan y comprobá que ningún
otro proceso esté escribiendo en esos volúmenes.

Revisá el manifiesto: un volumen marcado `not_created` no está dentro de la copia.
Con la frase de paso configurada, el script cifra y autentica los archivos de los volúmenes.
Sin ella, `encryption.mode` queda en `none`: los archivos contienen secretos sin cifrar.
Guardá la copia y los archivos montados desde el host en almacenamiento privado fuera de
la máquina. Conservá la frase de paso por separado y registrá el SHA-256 del manifiesto
en un registro independiente del backup.

## Probar la versión nueva

Probá primero en una instalación aparte, con otro nombre y otros puertos.
Elegí la versión que vas a desplegar y, desde la raíz del repositorio:

```bash
./abuseshield up operations
./abuseshield status operations
```

Comprobá una solicitud que llegue a tu aplicación, el acceso al panel y que el
estado se conserve. No cambies al mismo tiempo la versión y la sensibilidad de
las decisiones: después sería más difícil localizar la causa de una diferencia.

## Volver atrás

Recuperá el código y las imágenes compatibles con la copia. Primero restaurá
los volúmenes en un proyecto nuevo, sin detener el original. Usá el SHA-256
registrado al aprobar el backup, no uno calculado a partir del archivo recibido.
Sustituí la ruta y el valor de `APPROVED_MANIFEST_SHA256` por los del corte aprobado:

```bash
ABUSE_SHIELD_BACKUP_PASSPHRASE_FILE=/run/abuseshield-secrets/BACKUP_PASSPHRASE \
ABUSE_SHIELD_BACKUP_MANIFEST_SHA256="$APPROVED_MANIFEST_SHA256" \
  bash scripts/edition-restore.sh operations /ruta/privada/al/backup --fresh-project operations-recovery
```

Separá los puertos y los archivos montados antes de arrancar ese proyecto.
Comprobá los registros restaurados y mantené el original intacto. El modo
`--confirm` reemplaza los volúmenes de un destino existente; usalo únicamente
durante una recuperación autorizada y después de comprobar la copia.

La restauración no es una transacción: un error de disco o extracción puede
dejar una recuperación parcial. No deseches la copia original al primer arranque.

## Cambiar de edición o de servidor

Cambiar de `core` a `operations` crea por defecto otro conjunto de volúmenes.
Las claves y el historial no se trasladan por usar un nombre de edición distinto.
El restore comprueba la edición y no es una herramienta de conversión entre ellas.

Probá el destino por separado y definí qué estado conservar antes de mover
tráfico. La [política técnica de actualización](cambios.md)
recoge los controles adicionales; no hay una migración universal de un comando
entre todas las combinaciones de edición, versión e infraestructura.
