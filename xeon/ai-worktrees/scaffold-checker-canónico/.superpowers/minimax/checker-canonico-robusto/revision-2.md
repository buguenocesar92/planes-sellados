Revisé el diff (`8b0321ca..HEAD`), los 7 commits, el plan sellado y `verificacion.txt` completo.

**Lo que cumple el plan**

- **Tarea 1:**
  - El job `politica` de `ci.yml` hace checkout de dos refs y corre el checker de la base contra el candidato. Está en el `needs` de «CI listo» y su `concurrency` usa `workflow_ref`.
  - En `supply-chain.yml` el job `policy` pasó a llamarse `toolchain`, y `preview.yml` ya toma el checker de la base.
  - `CiListoTest` pasa de 5 a 6 jobs y `CiReutilizableTest` cuenta 7 jobs y 7 checkouts.
- **Tarea 2:**
  - El YAML se lee con PyYAML y falla cerrado en estos casos: `uses:` (SHA, `docker://` con digest, subruta, expresión), `permissions` que no es un mapa, `pull_request_target` en cualquier forma e instaladores remotos.
  - Existen `workflows-declarados.txt` y la regla de nombres únicos, y se renombró el job de `gateway-imagen.yml`.
  - Están todos los casos de prueba que pide el plan.
- **Seguridad:** no hay expresiones `${{ }}` dentro de los `run:`, cada `ref:` va en `with:` y no hay secretos.
- **Comandos de verificación:** los dos del plan salen con 0 y con la salida esperada. Los escáneres corrieron. Que `universal-pattern-detector` diga «0 archivos» es lo esperable aquí, porque no lee `.sh` ni `.yml`.

**Cambios pedidos**

1. **`tools/security/check-workflow-policy.test.sh:15`: la suite no audita el candidato.**
   - El script lee el candidato de `$2`: `repo="${2:-$base}"`.
   - Pero `.github/workflows/ci.yml:~636` lo llama con un solo argumento: `bash "base/tools/security/$suite" candidato`.
   - Resultado: en CI, la comprobación final (`esperar_en "$repo" "$declaracion_base" 0 …`) audita la base y no el PR.
   - Eso contradice el commit c47d1e14 y `docs/CI-CD-SUPPLY-CHAIN.md` («también contra el candidato»). La suite canónica sí usa `$1`.
   - **Corrección:**
     - Cambiar a `repo="${1:-$base}"`.
     - Agregar un caso que pruebe que el argumento se respeta: pasar a la suite una raíz temporal con un workflow inválido y exigir que salga distinto de 0.

2. **Falta la prueba en rojo que exige el criterio de la Tarea 2.**
   - El plan dice: «cada caso nuevo falla antes del arreglo y pasa después (verificado en rojo durante la construcción)».
   - En `verificacion.txt` todas las marcas tienen `rojo=0`; no hay ninguna `rojo=1`.
   - **Corrección:**
     - Registrar con `verificar.sh checker-canonico-robusto 2 --rojo 'bash tools/security/check-workflow-policy.test.sh'` la suite nueva corriendo contra el checker de la base 8b0321ca. Para eso, restaurar solo `tools/security/check-workflow-policy.sh` con `git checkout 8b0321ca -- …` y luego devolverlo con `git checkout HEAD -- …`.
     - La marca tiene que mostrar `exit≠0` y que la falla venga de los casos nuevos.

3. **Hay trabajo fuera del plan sellado sin un re-plan que lo autorice.**
   - El plan tiene 2 tareas, pero `verificacion.txt` registra `tarea=3` y `tarea=4`. Corresponden a los commits f0606eae, eb41e861 y c47d1e14:
     - el pin `check-workflow-policy.sha256`;
     - la suite `check-workflow-policy.canonico.test.sh`;
     - la sección `[jobs]` y la regla de que el agregador espere a todos los jobs y ninguno lleve `if:` ni `continue-on-error`.
   - El plan además pide `if: github.repository == 'Hefesto-spa/hefesto-scaffold'` en el job `politica`, y se reemplazó por una comprobación dentro del paso (`ci.yml:583-597`).
   - Ese reemplazo tiene un efecto real: el job ahora corre en el CI de cada app que llama a `ci.yml`. Si esa app tiene una copia del checker, la ejecuta y su resultado bloquea «CI listo» de la app. El plan pedía que en una app el job se saltara.
   - El pin también trae un efecto: mientras esté fusionado el PR que solo cambia el pin y todavía no el que cambia el checker, todo PR a `develop` falla.
   - No encuentro en el directorio de estado ningún re-plan ni revisión que pida esto (`revision-1.md` solo marca los escáneres).
   - **Corrección:** una de dos.
     - Que el arquitecto agregue al `plan.md` una sección «Re-plan v2» que acepte las tareas 3 y 4 y el reemplazo del `if:`, con su criterio y la salida esperada.
     - O retirar esos cambios y volver al `if:` del plan.
   - Sin ese registro no puedo aceptarlos como parte del alcance.

VEREDICTO: CAMBIOS
