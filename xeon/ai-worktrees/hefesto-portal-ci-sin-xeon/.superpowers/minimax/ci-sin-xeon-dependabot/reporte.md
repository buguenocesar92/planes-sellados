
## Ronda de corrección (revisión 1)

- **Dos commits en vez de uno:** no se reescribe historia (rama publicada, force push prohibido). La integración a `develop` se hace con squash merge, así que entra como un único commit; los commits nuevos de esta ronda se suman encima.
- `tests/Feature/RunnerDeCiSegunCuotaTest.php`: aserción específica para `ci.yml/tests` (expresión completa de RUNNER_CI con respaldo exacto `'ubuntu-24.04'`) y mensaje de fallo corregido (solo `RUNNER_CI=xeon` habilita el Xeon; Dependabot va a GitHub como las demás).
