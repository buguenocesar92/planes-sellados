# Plan: cerrar dos fallos de tenant de la sincronización (revisión de seguridad, 7-nov)

Worktree `/home/cesar/Dev/muni/.worktrees/api-sincronizacion-20261107` (rama `feature/claude-api-sincronizacion-20261107`).
PHP 8.5 (`PATH=/tmp/php85-path:$PATH` para commits; tests `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sinc <rutas>`).
Registra con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-sincronizacion-tenant <N|final> [--rojo] '<cmd>'`.
Commits `git commit --only -- <rutas>`, español, sin atribución a IA. No hagas push.

## Diagnóstico

Revisión de seguridad automática del push:
1. `app/Http/Controllers/Ferias/InscripcionController.php` (notificar-asignación): si `$this->repo->feria($feriaId)` es
   null o lanza `IdentificadorInvalido`, se usa `$feria = []` y `puedeAccion('vender', [], $feriaId)` la trata como
   feria legada sin tenant (fail-open): un operador puede actuar sobre inscripciones de un formulario sin feria o de un
   id inexistente.
2. `app/Http/Controllers/Ferias/ConfiguracionFeriaController.php`: solo `puedeAccion('editar_feria', …)`; devs (global)
   puede configurar una feria que DECLARA otro tenant.
Regla vigente de tenant (decisión de producto): sin tenant se acepta; tenant declarado distinto se rechaza
(`FormularioSinFeria::feriaDelTenant`, formularios sin feria con `formularioDelTenant`/`delTenant`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, son dos comprobaciones faltantes.

## Tarea 1 — notificar-asignación no falla abierto

- Si la feria no existe o el id es inválido: leer el espejo `inscripciones_publicas/{feriaId}`; si es un formulario sin
  feria (`FormularioSinFeria::esSinFeria`) y `FormularioSinFeria::delTenant($espejo)` → usar el espejo como contexto de
  feria para `puedeAccion` (y la autorización de rol/permiso igual). Si no hay feria ni espejo válido del tenant → 404
  con el código existente de feria inexistente. Nunca `[]` como contexto.
- Tests (Feature): id inexistente sin espejo → 404 y no se envía correo; formulario sin feria de otro tenant → 404;
  formulario sin feria del tenant con admin con permiso → se permite (y con vendedor no asignado → 403/404 según la
  regla existente). Rojo antes, verde después.
- Commit: `fix(ferias): notificar una asignación no trata una feria inexistente como legada`.

## Tarea 2 — configurar feria respeta el tenant declarado

- En `ConfiguracionFeriaController`, después de cargar la feria: si `! FormularioSinFeria::feriaDelTenant($feria)` → 404
  `feria_inexistente`, además de `puedeAccion`. Test: devs sobre feria con `tenantId: 'otro-municipio'` → 404; devs
  sobre feria sin tenant → 200; sobre feria del tenant → 200.
- Commit: `fix(ferias): configurar una feria respeta el tenant que declara`.

## Tarea 3 — Verificación final

`final`: suite completa, PHPStan completo, Pint, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

Modo estricto de tenant (deuda registrada en el runbook).

PLAN_LISTO
