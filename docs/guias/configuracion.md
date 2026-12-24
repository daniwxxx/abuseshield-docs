# Configurar sin perder el camino

La configuración decide qué servicios arrancan, qué datos son confiables y qué
acciones puede tomar AbuseShield. Empezá con una edición y cambiá una sola opción
por vez

## Dónde vive cada cosa

```mermaid
flowchart TD
    edicion[Edición] --> compose[Servicios y redes]
    entorno[Archivo .env] --> opciones[Opciones de la instalación]
    secretos[Archivos de claves] --> credenciales[Credenciales montadas]
    registro[Registro móvil firmado] --> apps[Apps y operaciones permitidas]
    opciones --> guard[Comprobación de arranque]
    credenciales --> guard
    apps --> guard
    guard -->|Seguro| inicio[Arranque]
    guard -->|Inseguro| rechazo[BOOT DENIED]
```

| Qué querés cambiar | Dónde configurarlo |
|---|---|
| Servicios que se levantan | [Elegir una edición](ediciones.md) |
| Claves y acceso al panel | [Claves y acceso](claves.md) |
| Puertos y varias instalaciones | [Instalar en un servidor](servidor.md) |
| Web, API o app móvil | [Conectar tu aplicación](conectar-aplicacion.md) |
| Una actualización o rotación | [Cambios y recuperación](cambios.md) |

## Primer arranque

Podés dejar que la edición cree claves persistentes o ejecutar primero:

```bash
./abuseshield setup core
./abuseshield config core
./abuseshield up core
```

`setup` no inicia contenedores. Prepara el archivo local, genera valores fuertes
y rechaza una combinación insegura antes de reemplazar la configuración existente

## Cambios seguros

1. Guardá la revisión, edición y configuración actuales sin copiar secretos a Git
2. Cambiá una opción y revisá la configuración resultante
3. Ejecutá el diagnóstico de la edición
4. Prueba una solicitud normal y el caso que motivó el cambio
5. Conservá una forma comprobada de volver atrás

No uses una variable desconocida esperando que el sistema la interprete. Tampoco
dupliques una clave con valores distintos en el archivo local y el almacenamiento
persistente

## Cuando el arranque se niega

Leé el código de error, la causa, el riesgo y la corrección. Cambiá el valor
indicado y repetí el mismo comando

No conviertas el error en una advertencia ni desactives la comprobación en
producción. El rechazo existe porque esa combinación rompe una garantía concreta

La lista exacta de opciones, tipos y valores está en [Configuración](../configuration.md)
