# Barrido 2 — motor declarativo PHP/Filament
Sin críticos/altos. Policies por registro y step-up se conservan (incluso /edit y deleteAny).
- M-1 MEDIA: `packages/hefesto-php/src/Declarativo/Filament/FilamentMapper.php:64-105` y `HasDeclarativeSchema.php:50-53`
  — el formulario Filament no ejecuta el `Validator` del contrato en servidor: rut_mod11, ean13_gs1, regex, future_date,
  after_field y required_if no se aplican. Fix: `->rule()` con `DeclarativeFieldRule` por campo o
  `declarativeValidateOrFail()` en mutateFormDataBeforeCreate/Save; test Pest por regla.
- B-1 BAJA: `Laravel/DeclarativeFieldRule.php:68`, `LaravelRules.php:19-29` — `unknown_field` solo se rechaza si se
  registra `after()`; con `$request->all()` + `$guarded=[]` entra mass assignment. Fix: que `for()` rechace claves extra.
- Sin inyección, eval, shell ni path traversal. No se ejecutaron tests (worktree sin vendor).
