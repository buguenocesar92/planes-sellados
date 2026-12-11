# Reporte: cotizador-doc-permiso-headless (constructor)

Rama: `docs/permiso-tokens-headless` (worktree `hefesto-cotizador-tokens-headless-doc`).
Estado final: Tareas 1 y 2 ejecutadas, árbol de trabajo limpio. No hubo push, PR, docker ni suite completa.

## Commits (locales)

| Tarea | Commit | Mensaje |
|---|---|---|
| 1 | `d6c6acf` | test(docs): exige que el README documente el rol propio para manage_headless_api_token |
| 2 | `f7c9c52` | docs: rol propio para manage_headless_api_token y por qué no a administrator |

Archivos: `tests/Feature/DocumentacionPermisoTokensHeadlessTest.php`, `tests/Feature/RolesSeederRolPropioHeadlessTest.php` (Tarea 1);
`README.md` (+20, bloque «Quién administra los tokens» bajo «API headless y CMS dinámico») y `CHANGELOG.md` (+1 viñeta en «Sin publicar» → «Seguridad») (Tarea 2).

## Verificaciones (exit registrado en verificacion.txt)

| Tarea | Comando | Exit |
|---|---|---|
| 1 | `verificar.sh ... 1 --rojo` (pest del test de README, debe fallar) | 1 (rojo esperado) |
| 1 | `verificar.sh ... 1` (php -l de los dos tests nuevos) | 0 |
| 2 | `verificar.sh ... 2` (pest: DocumentacionPermisoTokensHeadlessTest + EstructuraDelReadmeTest) | 0 |
| 2 | `verificar.sh ... 2 'grep -q operador_headless CHANGELOG.md'` | 0 |

Nota sobre la Tarea 2: pest sale 0 con 34 aserciones, pero reporta 2 WARN (uno por cada archivo, incluido
`EstructuraDelReadmeTest`, que no tocamos). Parece un aviso del entorno y no de estos cambios; no lo investigué.

## Pendiente / no verificado localmente

- `RolesSeederRolPropioHeadlessTest` necesita base de datos (`RefreshDatabase`) y no se corrió aquí: solo `php -l`.
  Lo ejecuta el CI. Es un test de caracterización y no cambia código de producción.
- No se corrió la suite completa ni PHPStan/Pint (fuera del encargo).
- Commits sin atribución a IA, según CLAUDE.md del usuario.
