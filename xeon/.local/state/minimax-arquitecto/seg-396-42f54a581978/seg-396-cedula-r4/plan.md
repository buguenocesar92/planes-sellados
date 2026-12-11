# Plan: seguridad-graneros #396, ronda 4. La medición ve todo RUN y la minimización no inventa una verificación

## Datos de cliente: no

## Objetivo
La ronda 3 (rama `bugfix/claude-396-al-dia-20261204`, hasta c6e183d0) quedó en CAMBIOS en la revisión de Opus. Esta ronda corrige sus dos puntos y aplica una decisión de César (vía Brain, 4-dic): la minimización no puede escribir `coincide_con_documento_registrado => true` en un método que no sea `cedula_presencial`. Escribirlo afirmaría una verificación que nadie hizo y falsearía la evidencia legal. Zona sensible: construye Codex y revisa Opus.

## Diagnóstico (archivo:línea, en c6e183d0)
1. `app/Privacidad/ComprobacionDeEvidenciaDeCedula.php:78-82`. La condición `|| ! array_key_exists('run_hash', $verificacion['evidencia'])` deja fuera de `conRunHash`/`runHashOtrosMetodos` toda evidencia con `rut`, `run`, `documento`, `numero_documento` o un RUN anidado. La condición `! ContieneDatoDeCedula::en(...)` es lógica muerta mientras esté la otra. Consecuencias:
   - la comprobación posterior (`MinimizadorDeEvidenciaDeCedula::exigirResultado`, `:85`) no ve un RUN que haya sobrevivido;
   - tampoco lo ve la fase `posterior` del comando (`app/Console/Commands/ComprobarEvidenciaDeCedula.php:97`).
2. `app/Privacidad/MinimizadorDeEvidenciaDeCedula.php:40-43`. La evidencia nueva es siempre `['coincide_con_documento_registrado' => true, 'funcionario_id' => …]`, sea cual sea el método. Los tests `m1c` (`tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php:91-98`, `clave_unica`) y `m1d` (`:100-113`, `presencial`) fijan ese `true`.
3. `tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php:194`. El nombre del test c5 («se informa aparte y no bloquea») ya no describe lo que comprueba.

## Patrones de diseño (Refactoring Guru)
No amerita un patrón GoF: son una condición de guarda y una regla por método en código existente. Se reutiliza `ContieneDatoDeCedula` (Extract Class de la ronda 2), sin clases nuevas.

## Tarea 1 — La medición cuenta todo dato de cédula
1. En `ComprobacionDeEvidenciaDeCedula.php`, quitar la condición `|| ! array_key_exists('run_hash', …)`. Toda fila del sistema actual cuya `evidencia` cumpla `ContieneDatoDeCedula::en` cuenta como `conRunHash` si el método es `cedula_presencial`, y como `runHashOtrosMetodos` si no. Los nombres de los campos no cambian.
2. Test nuevo en `ComprobacionDeEvidenciaDeCedulaTest.php`, «c7: cuenta los RUN que no vienen como run_hash y la migración los deja en 0»:
   - parte de dos solicitudes del sistema actual sin `run_hash`, una con evidencia `['rut' => '12.345.678-5', 'funcionario_id' => 1]` y otra con `['registro' => ['obs' => '12345678-5'], 'funcionario_id' => 2]`, con los helpers del archivo;
   - comprueba que `medir()` da `conRunHash + runHashOtrosMetodos === 2`;
   - después de la migración de minimización (el mismo helper que usan los tests vecinos), `medir()` da 0 en los dos.
   El test tiene que fallar contra c6e183d0.
3. Renombrar c5 a `'c5: run_hash en otros métodos también se limpia'`. Solo cambia el nombre.
4. Si otro test existente cambia de resultado por este conteo, se ajusta la expectativa solo si el plan lo justifica (el conteo ahora incluye más formas). Cada ajuste se lista en el informe con archivo:línea.

## Tarea 2 — La minimización conserva la verificación original fuera de cédula presencial
1. En `MinimizadorDeEvidenciaDeCedula::minimizar()`, la evidencia nueva es:
   - si `metodo === 'cedula_presencial'`: `['coincide_con_documento_registrado' => true, 'funcionario_id' => …]`, como hoy;
   - en cualquier otro método: `'coincide_con_documento_registrado'` toma el valor original, `$verificacion['evidencia']['coincide_con_documento_registrado']` si existe y es bool. Si no existe o no es bool, va `null`, nunca `true`. `funcionario_id` se conserva como hoy.
   Comentario breve con el porqué: escribir true afirmaría una verificación que nadie hizo (evidencia legal).
2. Tests en `MinimizarEvidenciaDeCedulaTest.php`:
   - `m1c` (clave_unica, sin la clave original): la expectativa pasa a `['coincide_con_documento_registrado' => null, 'funcionario_id' => 9]`;
   - `m1d` (presencial, sin la clave original): pasa a `null`, con `funcionario_id` 10;
   - test nuevo «m1f: conserva coincide_con_documento_registrado original fuera de cédula presencial». Usa `clave_unica` con `['run_hash' => hash('sha256','x'), 'coincide_con_documento_registrado' => false, 'funcionario_id' => 13]`, que queda `['coincide_con_documento_registrado' => false, 'funcionario_id' => 13]`, y un `presencial` con `true` original, que queda `true`;
   - los tests con `cedula_presencial` siguen esperando `true` sin cambios.
   Estas son las únicas aserciones que este plan autoriza cambiar.

## Cómo verificar
El constructor no tiene `vendor/` ni Docker. Sus comandos locales, todos por `verificar.sh seg-396-cedula-r4 <N> '<cmd>'`:
- `php -l` sobre cada archivo tocado (tareas 1 y 2).
Pest corre en GitHub, en el CI del PR #396, cuando el arquitecto publique la rama. El constructor deja los tests y la implementación de cada tarea separados en el árbol y los reporta; el arquitecto commitea (el sandbox de Codex deja `.git` en solo lectura: no commitees ni uses índices temporales).

Verificación final (el arquitecto, literal):
- `bash -c 'H=$(git rev-parse HEAD); test "$(GH_TOKEN=$(gh auth token --user muni-graneros) gh pr view 396 -R Graneros-Municipalidad/seguridad-graneros --json headRefOid -q .headRefOid)" = "$H" && GH_TOKEN=$(gh auth token --user muni-graneros) bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/seguridad-graneros --sha "$H"'`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

## Fuera de alcance
- Todo lo ya aprobado en la ronda 3 (e2e/android, aislamiento por sistema, `ContieneDatoDeCedula`, acreditación con enum).
- Las entradas históricas de la bitácora.

## Reglas para el constructor
- Sin Docker, sin red y sin `CARGA_MAX_TRABAJOS`. No editar `verificacion.txt` a mano, ni el plan, ni la skill. No leer `.env`.
- No relajar ni borrar aserciones salvo las que nombra la Tarea 2.

## Sellado sin nueva crítica
El plan responde punto por punto a la revisión de Opus de la ronda 3 y a una decisión ya tomada por César. Se sella con `ARQ_CRITICA_PLAN=0`. La revisión la hace Opus, otra casa que el constructor (Codex).

PLAN_LISTO
