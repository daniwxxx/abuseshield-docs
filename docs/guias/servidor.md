# Instalar en un servidor

Podés usar una máquina Linux propia o un servidor virtual alquilado, también
llamado VPS. Lo importante es que permita ejecutar Docker, conservar volúmenes
y configurar la red. Un alojamiento que solo acepte subir archivos PHP no basta.

## Antes de elegir el host

| Qué revisar | Por qué importa |
|---|---|
| Docker Engine y Compose 5.x (5.5.1 o posterior) | Las ediciones usan `volumes: !override` con `include` + `extends`, que Compose 2.x no resuelve |
| Espacio persistente | Las claves, el estado y el historial deben sobrevivir a recrear contenedores |
| Acceso para administrar puertos y firewall | La aplicación pública y los paneles privados necesitan accesos distintos |
| Arquitectura de CPU e imágenes disponibles | Haber probado x86-64 no demuestra que todas las imágenes funcionen en ARM |
| Capacidades de red de los servicios de análisis | Algunos alojamientos restringen permisos que los servicios de `intelligence` o `lab` pueden necesitar |
| Memoria y disco durante carga | Un arranque correcto no mide cuánto tráfico soportará |
| Salida a Internet durante la construcción | Docker descarga imágenes y dependencias |

Compose no despliega automáticamente en Kubernetes ni en servicios gestionados
que usan su propio formato. Esos entornos necesitan adaptar redes, secretos,
almacenamiento y comprobaciones de salud. Revisá [las ediciones](ediciones.md)
antes de elegir recursos; no todas tienen el mismo coste operativo.

## Arrancar sin publicarlo todavía

Entrá por SSH al servidor. Desde la copia completa del repositorio, ejecutá:

```bash
./abuseshield up operations
./abuseshield status operations
curl -i http://127.0.0.1:8080/
```

Esos puertos escuchan solo en el servidor. `127.0.0.1` en tu equipo
apunta a tu equipo, no al VPS.

Para abrir los paneles sin publicarlos, ejecutá **en tu equipo** lo siguiente,
sustituyendo `usuario` y `servidor` por tu acceso SSH:

```bash
ssh -N -L 18080:127.0.0.1:8080 -L 13001:127.0.0.1:3001 usuario@servidor
```

Mientras esa conexión esté abierta, usá
<http://127.0.0.1:18080/abuseshield/admin> y <http://127.0.0.1:13001>.
La autenticación del panel sigue siendo necesaria.

## Conectar tu aplicación y publicar HTTPS

```mermaid
flowchart LR
    visitas[Visitantes] --> https[Dirección pública con HTTPS]
    https --> proteccion[AbuseShield]
    proteccion --> app[Tu aplicación sin entrada pública alternativa]
    operador[Tu equipo] --> ssh[Acceso privado por SSH]
    ssh --> panel[panel operativo y Grafana]
```

Los servicios incluidos ejecutan AbuseShield. No detectan dónde vive tu
aplicación ni modifican sus rutas. Completá la
[integración web](../integrations/web.md) o [Laravel](../integrations/laravel.md)
y comprobá que una solicitud llegue a tu aplicación pasando por la protección.

Para publicar, necesitás una dirección y un certificado válido. El certificado
autofirmado inicial solo sirve para pruebas locales. La configuración del
servidor frontal debe permitir las rutas de usuario, mantener privados los
accesos administrativos y evitar que se pueda llegar directamente a la
aplicación saltando AbuseShield.

Si hay otro servidor intermediario delante, configurá cuáles de sus direcciones
son de confianza. No aceptes una dirección de visitante solo porque aparece en
una cabecera HTTP: un cliente también puede enviar esos datos. Consultá
[la configuración técnica](../configuration.md) y [HTTPS](servidor.md)
para adaptar esa frontera a tu infraestructura.

## Dos instalaciones en la misma máquina

Desde la raíz del repositorio, usá otro nombre y puertos libres. Conservá estas
variables en esa terminal para todas las operaciones de la segunda instalación:

```bash
export ABUSE_SHIELD_COMPOSE_PROJECT=abuseshield-pruebas
export ABUSE_SHIELD_HTTP_PORT=8180
export ABUSE_SHIELD_HTTPS_PORT=8543
export ABUSE_SHIELD_GRAFANA_PORT=3101
./abuseshield up operations
./abuseshield status operations
```

Cambiar solo los puertos no separa el estado: el nombre del proyecto es el que
selecciona sus redes y volúmenes. No compartas los volúmenes entre instalaciones
que deban ser independientes.
