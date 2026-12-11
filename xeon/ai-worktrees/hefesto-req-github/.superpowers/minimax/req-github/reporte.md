# Reporte — req-github (plan v2)

Las cinco tareas están implementadas y commiteadas en `feature/req-github`. Sin push, sin PR.

## Commits

| Tarea | Commit | Qué |
|---|---|---|
| 1 | `d165a2a` | Config `github`, `RepoGitHub`, `ReposPermitidos`, `GitHubNoDisponible`, `ClienteGitHub`, soporte de tests, exclusión en `phpstan.neon` |
| 2 | `c52b029` | `GitHubBridgeService`, `AbrirRamaAlAprobar`, `AbrirRamaRequerimiento`, listener en el provider |
| 3 | `73d8409` | `SincronizadorDeTrazas`, `SincronizarTraza`, comando `requerimientos:sincronizar-trazas` y su programación |
| 4 | `8bb96b9` | `WebhookGitHubController`, `routes/webhooks.php`, limitador y rutas en el provider |
| 5 | `8263490` | Workflow de ejemplo en `stubs/github/workflows/`, sección «Puente GitHub» del README |

## Verificación final (todo en `verificacion.txt`, con código de salida)

- Suite del módulo: `Tests: 97 passed (361 assertions)` — el total coincide con el plan.
- `LosTestsDelGeneradorNoViajanTest`: `6 passed`.
- PHPStan del módulo: `[OK] No errors`, sin `@phpstan-ignore` ni baseline nuevo.
- Pint `--test`: `passed`.
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep .`: salida 0, solo hallazgos BAJO
  (olores de método largo / lista de parámetros; cinco en archivos nuevos, cinco en código de R2).
- Contenedores `req-github-mariadb-test` y `req-github-pgsql-test` bajados. No quedó ningún `appkey` bajo `Soporte/`.

## Lo que no es exactamente como pide el plan

- **Tarea 1 sin rojo propio en esta ronda.** El código venía de la ronda 1; el rojo registrado es el de entonces
  (`exit=2`). El test v2 pasó a la primera con ese código. En `verificacion.txt` queda también el verde fallido de la
  ronda 1 (`exit=1`) antes de los dos `exit=0` de ahora.
- **Tarea 3 tiene un verde intermedio con `exit=1`** (9 de 10): el test pasa `--requerimiento` como entero y mi
  validación exigía cadena. Corregido; el último verde es `exit=0`.
- **Decisiones mías donde el plan no decía nada:**
  - `--requerimiento` no numérico → error y `FAILURE`.
  - «Sincronizadas» no cuenta las trazas `sin_repo`.
  - `SincronizadorDeTrazas::loteValido()` es público y estático para que el comando valide antes de recorrer.
  - `documento()` pone la especificación dentro de un bloque ```json.
  - El webhook, si hay varias trazas con el mismo repo y rama, toma la de menor `id`.
  - Añadí tres filas a la tabla «Layout» del README (config, `routes/`, `stubs/`).

## Dudas de diseño para el arquitecto (no las resolví: el contrato sellado las fija)

1. **El despliegue no comprueba la rama base del PR.** `sincronizar()` aplica `desplegar` con cualquier PR mergeado de
   la rama que cite el código, aunque se haya mergeado a una rama que no sea `rama_base`. Además el texto de búsqueda
   incluye `head.ref`, y la rama ya contiene el código: en la práctica todo PR de esa rama calza. El contrato de
   `prsDeRama()` no trae `base.ref`, así que cerrarlo exige replan.
2. **Colisión entre tenants.** Los códigos `REQ-AAAA-NNNN` se numeran por tenant; dos tenants con el mismo
   `sistema_destino` y el mismo repo producirían la misma rama y el mismo archivo. El plan lo resuelve con «un
   despliegue por entidad» (documentado en el README), pero el código no lo impide.
3. **El lote de auditoría no se puede guardar después del despliegue.** `trazasPendientes()` excluye los
   requerimientos en `desplegado_auditado`, así que `--lote` solo funciona si llega antes o junto con el merge. Si el
   lote de producción llega después, el comando no encuentra la traza y sale con 0 sin escribir.
4. **`especificacion_json` y `borrador_tsp` salen a GitHub sin filtro.** Solo `descripcion_original` está protegida;
   si alguno de esos dos campos trae datos personales, viajan.
5. **`TransicionRechazada` en `desplegar` no se captura** en el comando ni en el job (el plan solo pide capturar
   `GitHubNoDisponible`): una carrera de estados cortaría la corrida del comando.

---

# Ronda de corrección — revision-1.md (CAMBIOS)

Corregidos los dos ítems numerados, cada uno con su rojo y su verde en `verificacion.txt`. Sin push, sin PR.

| Ítem | Commit | Qué |
|---|---|---|
| 1 | `e79b493` | `RamaOcupada` (nueva); `GitHubBridgeService::abrir()` se niega antes de cualquier llamada HTTP y de crear la traza si otra traza de otro requerimiento ya tiene ese repo y esa rama; `SincronizadorDeTrazas::sincronizar()` devuelve `sin_pr` sin desplegar en ese caso; README corregido |
| 2 | `2f8aa5c` | `SincronizarTrazas` captura también `TransicionRechazada`: `warn("{codigo}: transición rechazada")`, `$conError++` y sigue |

## Tests nuevos (3)

- `GitHubBridgeTest`: «se niega a abrir una rama que ya tomó el requerimiento de otro tenant» (`muni-a` y `muni-b`,
  mismo código y sistema; lanza `RamaOcupada`, cero llamadas HTTP nuevas, cero PUT, sin segunda traza, documento de A intacto).
- `SincronizarTrazasTest`: «si la traza de otro requerimiento apunta a la misma rama, no vincula el PR ni despliega a
  ninguno». La revisión solo pedía el test del puente; este cubre el cambio de comportamiento del sincronizador.
- `SincronizarTrazasTest`: «si una transición se rechaza por una carrera, avisa y sigue con las demás trazas». Simula
  la carrera real: el requerimiento pasa a `desplegado_auditado` mientras el comando consulta sus PR; la siguiente
  traza igual se despliega y el comando sale con 1.

## Verificación final de la ronda

- Suite del módulo: `Tests: 100 passed (383 assertions)` (97 + 3 nuevos). Por archivo: Bridge 10, SincronizarTrazas 12.
- `LosTestsDelGeneradorNoViajanTest`: `6 passed`. PHPStan del módulo: `[OK] No errors`. Pint `--test`: `passed`.
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep .`: 0 ALTO, 0 MEDIO, 10 BAJO (los mismos de antes).
- Contenedores de prueba bajados.

## Deuda y decisiones de esta ronda

1. **La comprobación de `RamaOcupada` no es atómica (TOCTOU).** Dos `abrir()` simultáneos de dos tenants pueden pasar
   ambos el `exists()`. Cerrarlo exige un índice único `(github_repo, github_branch)` en `req_trazas` (migración: fuera
   de alcance) o un bloqueo que la revisión no pidió. Mitigación ya presente: con dos trazas en la misma rama el
   sincronizador no vincula ni despliega. Lo marcó también el hook de seguridad.
2. **El webhook no se tocó**: la revisión lo cita en el título del ítem 1 pero no le pide corrección. Sigue tomando la
   traza de menor id; con el guardia del sincronizador, esa traza devuelve `sin_pr`.
3. **Rama compartida = retorno temprano**: `sincronizar()` devuelve `sin_pr` antes de llamar a GitHub y sin guardar el
   lote; el comando la cuenta como «sincronizada» (igual que cualquier `sin_pr`).
4. **`AbrirRamaRequerimiento` no captura `RamaOcupada`**: el job reintenta tres veces y queda en fallidos. La revisión
   no pidió otra cosa; es visible para operación, pero los reintentos son inútiles.
5. **`SincronizarTraza` (job) no captura `TransicionRechazada`**: la revisión solo pidió el comando.
