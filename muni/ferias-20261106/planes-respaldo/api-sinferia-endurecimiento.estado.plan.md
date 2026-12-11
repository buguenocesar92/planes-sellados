# Plan: endurecimiento del formulario sin feria (auditoría 6-nov) antes de producción

Worktree: `/home/cesar/Dev/muni/.worktrees/api-sinferia-20261106` (rama `feature/claude-api-formulario-sin-feria-20261106`).
Especificación de hallazgos: `/home/cesar/Dev/reports/muni/ferias-20261106/auditoria-sin-feria.md` (léelo completo; trae
vector, archivo:línea y el test de cada hallazgo).

Instrucciones al constructor:
- PHP 8.5 (contenedor `ferias-api-graneros-app:latest`; para commits PHP 8.5 en PATH `/tmp/php85-path`, sin `--no-verify`).
- Tests: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sinferia <rutas>`; Pint `… --pint`;
  PHPStan nivel 8 completo en el contenedor.
- Registra cada verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-sinferia-endurecimiento <N|final> [--rojo] '<cmd>'`.
- Commits `git commit --only -- <rutas>` (con `git add` previo de archivos nuevos), español, convencionales, sin atribución a IA.
- IDs de prueba legibles (no cadenas de alta entropía: el escáner de secretos del pre-push las rechaza).

## Diagnóstico

- A-1 (alta): el cupo `maxInscripciones` se cobra al crear (`InscripcionController.php:304-321`, `FirestoreRest.php:1607`);
  altas nunca confirmadas lo agotan y la purga no lo devuelve.
- M-1: `FormularioConfigurar.php` no siembra el contador al poner cupo con inscritos previos.
- M-2: lista negra incompleta (`ConfiguracionFormulario.php:40, 383, 394`): RSH/socioeconómico, pueblo originario,
  político, sindical, orientación, previsión, «R.U.T.»; falso positivo «ruta».
- M-3: `FormularioVincular.php:82-94` deja copias de datos personales en el origen sin plazo.
- B-2: `inscribir` en feria normal no verifica tenant (`InscripcionController.php:233`).
- B-3: `comunasExcluidas: []` deja entrar a Graneros (`ConfiguracionFormulario.php:93`).
- B-4: `inscripciones_publicas` es de lectura pública: `maxInscripciones`, `vinculadoA` visibles; el doc dice lo contrario.
- B-5: fechas imposibles aceptadas (`ConfiguracionFormulario.php:517-538`).
- B-6: `edad`/`genero` activados por omisión (`ConfiguracionFormulario.php:322`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, son correcciones puntuales de validación y de dónde se descuenta el cupo.

## Decisión de producto (arquitecto jefe, 6-nov) — no revisable

Por decisión de la Municipalidad (Daniel Torrealba, 6-nov) y de César: **toda inscripción pública es solo para personas
que no viven en Graneros**, en formularios sin feria **y en ferias normales**, con o sin configuración. La API fija
`tipoProcedencia = "Otra Comuna"`, exige comuna oficial y rechaza Graneros con 422 `comuna_no_permitida`. Esto viene del
slug `api-forasteros` (commit `a579081`, merge `b73ecd8`) y su test protegido `InscripcionForasterosApiTest.php`.
Cualquier ítem de revisión que pida restaurar el flujo legacy (`tipoProcedencia` elegido por el cliente, `direccion`,
residentes de Graneros) **queda descartado**: no es un defecto, es el requisito.

## Tarea 0 — Dejar verde lo heredado

La última verificación del slug `api-formulario-sin-feria` quedó en rojo
(`tests/Unit/Ferias/FirestoreRestFormularioTest.php tests/Feature/Ferias/ComandosFormularioTest.php`). Antes de la
Tarea 1, corre esos archivos y la suite completa; corrige lo que falle sin debilitar aserciones (los commits 7f48dad..8984dfa
corrigieron carreras de vinculación y el contador: revísalos, la Tarea 1 reemplaza el punto de cobro del cupo). Las cinco
clases de comandos deben ser `final`. Registra con `verificar.sh api-sinferia-endurecimiento 0`.

## Tarea 1 — El cupo se cobra al confirmar (A-1) y se siembra al configurar (M-1)

- El alta ya NO toca el contador. `inscribir` rechaza con 409 `cupo_inscripciones_agotado` solo si el contador de
  **confirmadas** ya alcanzó `maxInscripciones` (lectura simple, aviso temprano).
- `confirmarInscripcion` (y su ruta/controlador de confirmación) descuenta el cupo con el mismo compare-and-set atómico
  (precondición `updateTime` / `exists:false`) en el MISMO commit que pasa la inscripción a confirmada. Si no hay cupo:
  la inscripción queda `lista_espera` (estado nuevo, documentado) y la página de confirmación lo dice en texto claro
  («El cupo se completó. Quedaste en lista de espera; la municipalidad te contactará si se libera un lugar.»).
- `formulario-configurar`, al agregar o cambiar `maxInscripciones`, crea/actualiza el contador con el número de
  inscripciones confirmadas actuales (lectura de `estadosDeInscripciones`) con precondición; si el nuevo máximo es menor
  que las confirmadas, rechaza con mensaje.
- Nuevo comando `ferias:formulario-recontar {formId}`: recalcula el contador desde las confirmadas (sin PII en salida).
- Tests: los dos tests del informe (A-1 adaptado a «cobro al confirmar»: 2 altas sin confirmar + purga → la tercera alta
  es 201; y 2 confirmadas con máximo 2 → la tercera confirmación queda `lista_espera`), M-1 (configurar cupo con 2
  confirmadas previas y máximo 2 → la siguiente confirmación queda en lista de espera), recontar.
- Actualiza los tests de cupo existentes (`CupoInscripcionesApiTest.php`) al nuevo punto de cobro; ninguna aserción de
  atomicidad se debilita (dos confirmaciones concurrentes con 1 cupo → exactamente una confirmada).

## Tarea 2 — Lista negra de datos sensibles (M-2) y minimización (B-6)

- Ampliar la lista con las raíces del informe §M-2 (rsh, registro social, socioeconom, ingreso, pueblo, originari,
  indigena, politic, partido, sindic, gremi, orientacion, identidad de genero, biometr, huella, prevision, fonasa,
  isapre, embaraz, medicament, diagnost, penal, migrat, cedula, carnet, pasaporte, telefono, celular, correo) además de
  las existentes; normalizar antes de comparar: minúsculas, sin tildes, **quitar puntuación interna** (`r.u.t` → `rut`),
  y comparar por palabra y por frase; «ruta» NO debe rechazarse (comparar `rut` como palabra completa).
- Test del informe con el dataset de etiquetas + un caso «Ruta de llegada» que debe ACEPTARSE.
- B-6: si la configuración no dice nada, `edad` y `genero` quedan **desactivados** (no se piden ni se guardan). Ojo
  compatibilidad: los espejos de ferias normales SIN ninguna clave de configuración deben seguir comportándose como hoy
  (pedir lo que piden hoy). Regla exacta: solo cuando el espejo trae ALGUNA clave de configuración y omite
  `camposOpcionales`, los opcionales quedan desactivados; sin configuración alguna = comportamiento histórico. Tests de
  ambos casos.

## Tarea 3 — Comunas, fechas y tenant (B-3, B-5, B-2)

- B-3: la validación de configuración exige que Graneros (`06106`) esté en `comunasExcluidas` siempre que la
  procedencia sea fija «Otra Comuna»; `comunasPermitidas` no puede incluir `06106`. Mensaje claro. Test.
- B-5: fechas con `CarbonImmutable::createFromFormat` estricto o comparación ida y vuelta; `2026-02-31T10:00-03:00` se
  rechaza. Test.
- B-2: `inscribir` en la rama de feria normal verifica el tenant de feria/espejo igual que la rama sin feria
  (`FormularioSinFeria::delTenant(...)` o equivalente); feria con `tenantId: 'otro'` → 403. Test. Comprueba que ningún
  test existente de ferias normales pierda su tenant (ajusta fixtures si les falta, sin debilitar).

## Tarea 4 — Limpieza tras vincular (M-3) y documentación honesta (B-4)

- Nuevo comando `ferias:formulario-limpiar-vinculado {formId} {--dry-run}`: borra del origen cada inscripción (y su
  contacto) solo si su copia existe en la feria destino (`vinculadoA`) con el mismo `tokenHash`, en commits por
  inscripción con precondición; nunca borra lo no copiado; salida solo con conteos e IDs. Test del informe adaptado.
- `docs/FORMULARIO-SIN-FERIA.md`: §6 dice explícitamente qué campos del espejo son públicos (incluidos
  `maxInscripciones` y `vinculadoA`); §7 describe la limpieza con el comando nuevo y el plazo recomendado (al cerrar la
  vinculación). Mencionar `lista_espera` y `recontar`.

## Tarea 5 — Verificación final

- `verificar.sh api-sinferia-endurecimiento final '<suite completa>'`, PHPStan completo, Pint, `red-team-fuzzer .`,
  `universal-pattern-detector --with-semgrep .`, todos exit 0.

## Fuera de alcance

- B-1 (carrera confirmar/vincular): se documenta como riesgo conocido en el doc §7; corrección en etapa 2.
- Panel de formularios (etapa 2).

PLAN_LISTO
