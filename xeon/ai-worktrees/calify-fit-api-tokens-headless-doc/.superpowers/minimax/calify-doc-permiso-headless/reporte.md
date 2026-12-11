# Reporte: calify-doc-permiso-headless (Tareas 1 y 2)

Rama: `docs/permiso-tokens-headless`. Sin push, PR, docker ni suite completa.

## Commits

| Tarea | Commit | Mensaje | Archivos |
|---|---|---|---|
| 1 | `427905f` | `test(docs): exige que el README documente el rol propio para manage_headless_api_token` | `tests/Feature/DocumentacionPermisoTokensHeadlessTest.php`, `tests/Feature/RolesSeederRolPropioHeadlessTest.php` |
| 2 | `71837b6` | `docs: rol propio para manage_headless_api_token y por qué no a administrator` | `README.md` (+20), `CHANGELOG.md` (+1) |

## Verificaciones (registradas en verificacion.txt)

| Tarea | Comando | Exit registrado |
|---|---|---|
| 1 | `verificar.sh ... 1 --rojo` Pest `DocumentacionPermisoTokensHeadlessTest` | `rojo=1 exit=1` (rojo esperado: el README aún no lo decía; el 0 del script es la aceptación del rojo declarado) |
| 1 | `verificar.sh ... 1` `php -l` de los dos tests nuevos | `exit=0` |
| 2 | `verificar.sh ... 2` Pest `DocumentacionPermisoTokensHeadlessTest` + `EstructuraDelReadmeTest` | `exit=0` (34 aserciones, 2 warnings) |
| 2 | `verificar.sh ... 2` `grep -q operador_headless CHANGELOG.md` | `exit=0` |

## Pendiente / observaciones

- Los dos `WARN` de la verificación de Tarea 2 (uno en `DocumentacionPermisoTokensHeadlessTest`, otro en `EstructuraDelReadmeTest`) salen con exit 0. El registro no muestra su causa. `EstructuraDelReadmeTest` no lo tocamos, así que probablemente es del entorno. No lo confirmé: el plan prohíbe relanzar.
- `RolesSeederRolPropioHeadlessTest` (test con base de datos) no se corrió: el plan lo deja al CI y prohíbe la suite completa.
- Verificación final del carril (push, PR, `evidencia-pr.sh`, red-team-fuzzer, universal-pattern-detector): fuera del alcance de este constructor.
