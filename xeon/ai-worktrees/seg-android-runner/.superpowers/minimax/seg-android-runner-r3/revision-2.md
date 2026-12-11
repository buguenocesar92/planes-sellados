Revisé todo el diff desde `fc58aa34` contra el plan sellado. No encontré nada que corregir: se cumplen los cinco cambios exactos de la Tarea 1, y la revisión anterior no dejó ítems pendientes.

**Cambios**
- **Runner de la instantánea:** el `runs-on` del job `instantanea` en `.github/workflows/avd.yml:15` es idéntico, byte a byte, al de `e2e-android` en `.github/workflows/ci.yml:1153`, incluido `|| vars.RUNNER_ANDROID || 'ubuntu-latest'`. El comentario ya no dice «misma máquina»: habla de la misma clase de runner, de que las claves del caché son inmutables y de que `RUNNER_ANDROID` nunca debe ser self-hosted.
- **Clave del caché:** la clave nueva lleva `vars.RUNNER_ANDROID || 'estandar'` y es la misma en `avd.yml:78`, en `ci.yml:1511` y en la constante `CLAVE_DEL_AVD` de `tests/Feature/PuertaDelEmuladorAndroidCiTest.php`. El nombre del caso de prueba y su comentario cambiaron como pide el plan.
- **Candado de `RUNNER_ANDROID`:** el test nuevo de `tests/Feature/RunnersPropiosDelCiTest.php` hace lo que pide el plan:
  - recorre todos los workflows y job por job;
  - exige que la lista de jobs que usan `RUNNER_ANDROID` sea exactamente `['avd.yml:instantanea', 'ci.yml:e2e-android']`;
  - prohíbe la variable fuera de la clave `jobs`;
  - rechaza cualquier `runs-on` que contenga `ubuntu-<n>-cores`, pasando las listas a texto con `json_encode`.

  El caso «respaldo después del Xeon» quedó intacto.
- **Documentación:** `docs/CI-RUNNERS-XEON.md` tiene la viñeta en la sección pedida, con el riesgo de que la variable apunte a una máquina propia y la línea final del candado.

**Evidencia de `verificacion.txt`, contrastada con el diff y los tests**
- **Rojos:** las cuatro mutaciones R1–R4 fallan por la aserción esperada. Los fallos coinciden con el código del test: la línea 307 en R1, la lista con `ci.yml:e2e` sobrante en R2, la clave sin la clase en R3, y en R4 los dos fallos («perdió el respaldo» y la regex de la etiqueta literal). Las cuatro razones que registra `razon-del-rojo.sh` salen con código 0, con los conteos 1, 1, 1 y 2 que se ven en cada bloque.
- **Verdes:** la verificación de la tarea y la final de Pest pasan (`60 warnings`, sin `failed`; los avisos son del `.env` que falta en el worktree). También salen con código 0 Pint, actionlint, el control de alcance (árbol limpio y exactamente los cinco archivos), el valor `ubuntu-4-cores` de la variable, `red-team-fuzzer` y `universal-pattern-detector`.

**Alcance y seguridad:** el commit `18bb2de4` toca solo los cinco archivos permitidos; lo demás está en `.superpowers/`. No toca `apk.yml`, el sello del AVD horneado ni `CARGA_MAX_TRABAJOS`. No hay secretos en el diff, y el riesgo de que `RUNNER_ANDROID` apunte a un runner self-hosted queda documentado y con el valor comprobado.

VEREDICTO: APROBADO
