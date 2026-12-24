# Canon de decisiones AbuseShield

> **Nota de arquitectura (Go/Rust nativo):** El vocabulario y las invariantes de este canon siguen vigentes. Las decisiones en producción las toma el runtime Go (`native/go/wafruntime`, `native/go/edgecontext`, `native/go/customrules`, `native/go/adminruntime`) con cálculo puro en Rust (`native/rust/entropy-kernel`, `native/rust/fp-guard`); el Thin Laravel SDK (`src/Support/NativeSdkClient.php`, `src/Middleware/AbuseShield.php`) solo aplica la decisión recibida. Las rutas `src/Services/*.php` y las líneas de `src/Middleware/AbuseShield.php` citadas en las secciones 1 y 2 son referencias históricas del diseño anterior al retiro del motor PHP; esos archivos ya no existen.

Fuente canónica única para las cuatro decisiones de seguridad y para
`retry` como resultado operacional. Versión descrita: `0.2.0-internal`.

Si `docs/architecture.md` o `docs/guias/como-funciona.md` discrepan con
este archivo, manda este archivo y debe corregirse el otro. Este canon no
cambia código ni contratos: solo fija el vocabulario que el código ya
implementa.

## 1. Las cuatro decisiones de seguridad

Son exactamente cuatro: `allow`, `observe`, `challenge`, `block`.

| Decisión | Efecto observable | Reversibilidad | Evidencia que la autoriza (código) |
|---|---|---|---|
| `allow` | La solicitud continúa sin intervención | No aplica (no hay fricción) | Sin presión suficiente para intervenir. `FalsePositiveGuard::assess` devuelve `allow` con `not_critical` cuando el nivel no es `critical` (`src/Services/FalsePositiveGuard.php:63-65`). |
| `observe` | Continúa sin prueba adicional; se conserva evidencia para comparar | Reversible (no añade fricción) | Señales que conviene conservar. El guard devuelve `challenge_or_observe` en todos los caminos de baja confianza (`src/Services/FalsePositiveGuard.php:92-167`); el middleware conserva razones, módulos y modo (`docs/architecture.md:89`). |
| `challenge` | Debe completar una comprobación compatible con el cliente o reintentar con espera | Reversible y acotada a actor, tenant y tiempo (`docs/architecture.md:104-106`; `src/Services/ChallengeNegotiator.php:12-19` describe `temporal_retry` como fricción, no como veredicto) | La evidencia justifica fricción reversible. `challenge` se negocia según capacidad observada; superarla reduce fricción un tiempo limitado sin declarar confianza permanente (`docs/architecture.md:104-106`). |
| `block` | La solicitud no continúa, dentro de un alcance concreto (actor, ruta, operación, período, tenant) | Irreversible en el acto (última puerta antes del bloqueo duro: `src/Services/FalsePositiveGuard.php:7-16`) | Exige evidencia fuerte, independiente y con alcance (`docs/architecture.md:invariante 5`). Solo `known_attack_tool`, `absolute_score` corroborado, `hard_evidence` con confianza, o grafo defensivo correlacionado (`src/Services/FalsePositiveGuard.php:68-137`). Una señal repetida no se vuelve independiente por repetición (`docs/architecture.md:89`). |

Validaciones canónicas en el código actual:

- `native/go/customrules/rules.go:109`: una regla personalizada solo acepta
  `allow`, `observe`, `challenge` o `block`; cualquier otra acción devuelve
  `ErrInvalidRule`.
- `src/Support/NativeSdkClient.php:293`: el SDK rechaza una decisión cuya
  acción no sea una de las cuatro y aplica la decisión de `fail_policy` con la
  razón `sdk_invalid_action`.
- `native/go/telemetry/pipeline.go:57` (`SanitizeAction`) y
  `native/go/adminruntime/loki.go:105`: telemetría y logs aceptan las cuatro
  decisiones más `retry`; cualquier otro valor se registra como `unknown`.
- `native/go/adminruntime/metrics.go:43` y `native/go/adminruntime/server.go:438`:
  las series del War Room se etiquetan solo con las cuatro decisiones.

Definiciones previas unificadas aquí (sin cambiar su texto salvo el puntero):

- `docs/architecture.md:76-89` ("Decisión y procedencia")
- `docs/guias/como-funciona.md:32-43` ("Las cuatro respuestas")

## 2. `retry` es resultado operacional, NO quinta decisión

`retry` significa: "repite el mismo request tras la espera indicada; no hay
veredicto de seguridad en este acto". Es reversible por definición y nunca
condena al visitante ni declara riesgo cero.

Hechos de código (todos operacionales, ninguno de política):

- `src/Services/EdgeChallengeService.php:412-426` (`unavailableResponse`):
  `403` con `Retry-After: 5`, `X-AbuseShield-Action: retry`,
  `X-AbuseShield-Status: degraded-local-cache`,
  `X-AbuseShield-Reason: challenge_state_unavailable`. El comentario dice
  literalmente: "shared-state loss is a retryable degradation, not a resolved
  enforcement" y "never publish product action=block/challenge".
- `src/Middleware/AbuseShield.php:1667-1668` y `:1711-1713`: cuando el
  challenge no está disponible, la traza del guard pasa a
  `action=retry` + `reason=challenge_state_unavailable`; `hard_block=false`.
- `src/Services/EdgePreflightGuard.php:346,568,587,592`: los fallbacks de
  preflight registran `retry` y responden `X-AbuseShield-Action: retry`
  con `503`/`403` y `challenge_state_unavailable` o
  `edge_preflight_exception_retry`.
- `src/Services/RuntimeForensicsPipeline.php:484`: `retry` aparece como fase
  forense de `replay_topology_drift`, no como acción de enforcement.
- `docs/api/abuseshield.openapi.yaml:123,132,154`: `503` "Shared challenge
  state unavailable; client should retry" con `enum: [retry]`; el preflight
  devuelve `204 allow`, `401 challenge-or-block`, `403 block`, `503 retry`.

Regla: ningún panel, métrica o runbook debe contar `retry` como
`block`/`challenge`, ni como prueba de ataque, ni como absolución.
`retry` se cuenta aparte, con su `Retry-After` y su causa
(`challenge_state_unavailable`).

`degraded` y `quarantine` tampoco son decisiones sobre el visitante:
describen estado del servicio o de un módulo (`docs/guias/como-funciona.md:41-43`;
`docs/architecture.md:87`). Una dependencia caída es capacidad reducida,
no persona culpable ni riesgo cero.

## 3. Estado móvil canónico (43)

Frase canónica:

> Android con SDK Kotlin; iOS con SDK Swift y verificación App Attest nativa o delegada. La aceptación en dispositivo físico sigue pendiente en ambas plataformas.

Derivada de:

- `docs/guias/android.md`: servidor y cliente Kotlin implementados;
  validación final de Google pendiente.
- `docs/guias/ios.md`: el paquete cliente Swift (`clients/ios/sdk`) construye
  el sobre de App Attest; `enforce` exige un veredicto autenticado del backend
  nativo Go o de un verificador delegado.
- `docs/integrations/ios.md`: el SDK Swift produce sobres App Attest y el modo
  `enforce` admite un verificador nativo con estado en Redis o uno delegado.
- `docs/guias/README.md`: Android "Cliente Kotlin y servidor disponibles;
  validación final de Google pendiente"; iOS "Cliente Swift y verificación
  nativa o delegada disponibles; aceptación en dispositivo físico pendiente".

## 4. Decisión 46-47: no generar single-source (documentada)

Verificación del estado actual (comandos reproducibles desde la raíz,
solo lectura):

- Go: `rg -c '"allow"|"observe"|"challenge"|"block"' native/go -g '*.go' -g '!*_test.go'`
  → **80 literales en 17 archivos**. Validan el conjunto cerrado
  `customrules/rules.go:109`, `telemetry/pipeline.go:57,115` y
  `adminruntime/loki.go:105`; el resto son ramas de evaluación y etiquetas
  de métricas.
- Rust: **147 literales en 2 archivos** (`entropy-kernel` 138,
  `fp-guard` 9), todos dentro de contratos tipados
  (`abuseshield.native.v1`).
- Thin SDK PHP: `rg -c "'allow'|'observe'|'challenge'|'block'" src -g '*.php'`
  → **15 literales en 2 archivos** (`NativeSdkClient.php` 10,
  `Middleware/AbuseShield.php` 5); una sola validación (`NativeSdkClient.php:293`).
- OpenAPI (`docs/api/abuseshield.openapi.yaml`): solo dos enums de acción,
  `enum: [retry]` (`:132`) y `enum: [allow]` (`:148`); no hay enum
  cuádruple duplicado que mantener.

Decisión: la duplicación es **manejable**. El conjunto está cerrado en tres
validadores Go y uno en el SDK, y cada uno falla cerrado (`ErrInvalidRule`,
`unknown` o `sdk_invalid_action`). **No se implementa generación
single-source**. Reevaluar solo si aparece una quinta acción en algún
validador, un enum cuádruple en OpenAPI o divergencia entre los validadores Go
y el SDK.

## 5. Cómo comprobar este canon

- `(cd native/go && go test ./customrules/... ./telemetry/... ./adminruntime/...)`
  (reglas, saneamiento de acciones y etiquetas del War Room; deben pasar).
- `vendor/bin/phpunit --no-coverage tests/ThinLaravelSdkTest.php tests/NativeSdkClientEndpointTest.php`
  (contrato del SDK con la decisión nativa).
- `rg -n 'case "allow", "observe", "challenge", "block"' native/go -g '!*_test.go'`
  (los validadores Go siguen aceptando solo las cuatro, más `retry` en telemetría).
- No requiere AWS, Compose, Docker ni producción.
