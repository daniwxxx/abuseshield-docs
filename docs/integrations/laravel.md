# Laravel

El paquete registra la configuración publicada y el alias de middleware `abuseshield`. No añade protección global, migraciones ni comandos Artisan.

## Instalar desde una revisión fija

El paquete es interno y no está publicado en Packagist.

```bash
composer config repositories.abuseshield vcs git@github.com:daniwxxx/Abuseshield.git
COMMIT_SHA="<commit revisado de 40 caracteres>"
composer require "genesisif/abuseshield:dev-main#${COMMIT_SHA}" --with-all-dependencies
```

También puedes usar un checkout local:

```bash
composer config repositories.abuseshield path ../abuseshield
composer require genesisif/abuseshield:@dev --with-all-dependencies
```

Conserva `composer.lock` y registra el commit del checkout. Un repositorio `path` no es una fuente inmutable.

## Publicar configuración

```bash
php artisan vendor:publish --tag=abuseshield-config
```

El runtime Go guarda el estado de decisión. El paquete Laravel no publica migraciones. Configurá `ABUSE_SHIELD_SDK_ENDPOINT` y `ABUSE_SHIELD_SDK_INTERNAL_TOKEN` con el mismo token interno del SDK, distinto del token de administración.

## Aplicar middleware

Protege un grupo explícito:

```php
Route::middleware(['abuseshield'])->group(function (): void {
    Route::post('/login', LoginController::class);
    Route::post('/checkout', CheckoutController::class);
});
```

Si la aplicación debe estar protegida casi por completo, crea un grupo global de aplicación y enumera fuera de él únicamente health checks y callbacks que tengan su propia autenticación. Añade un test que liste las rutas sensibles y falle cuando alguna pierda el alias.

## Tenant

`abuseshield.tenant_id` es la autoridad para una instalación de tenant fijo. El manager usa ese valor, o el tenant que un proxy de confianza haya saneado. No toma el tenant de una query pública y no cae en `global` cuando la configuración ya declara otro tenant.

Nunca tomes el tenant de una query pública. Debe venir de host validado, credencial autenticada o contexto que el edge establezca y sanee.

## Desactivar

`ABUSE_SHIELD_ENABLED=false` debe hacer bypass antes de análisis, estado o proveedores. No lo uses como mecanismo de emergencia sin probar que el origen conserva sus propios límites y autenticación.

El guard de readiness no puede desactivarse en `production` o `prod`.

## Comprobar la integración

```bash
php artisan route:list
vendor/bin/phpunit
```

La prueba de la aplicación debe incluir una ruta protegida y otra exclusión intencional. Confirma status, `X-AbuseShield-Action`, correlation ID y que el controlador solo se ejecuta cuando la acción permite continuar.
