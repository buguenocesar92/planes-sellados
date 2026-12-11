# hefesto-scaffold: nucleo-comun-r5 y r6. Falso verde de r2 corregido en r5/r6, y pasos hechos a mano por el arquitecto (declarados)

- **Hallazgo (3-dic):** desde r2 T3 el `Arranque` migra el esquema raíz completo. En SQLite esa migración fallaba por `REGEXP_REPLACE` (`personas.telefono_norm`) y todos los tests con base se saltaban. Además, sin `.env` en el worktree, el warning de phpdotenv hacía que Pest mostrara los saltos como «warnings»: la evidencia local de r2 T3/T4 decía «14 warnings (0 assertions)», con exit 0.
- **r5 (87e0d7dc):** `Arranque::registrarFuncionesSqlite()` registra `REGEXP_REPLACE` como función PHP determinista. Así el esquema completo migra en SQLite sin saltos.
- **r6 (31e5cb19):** `ParidadRegexpReplaceTest` usa una sola tabla de 10 casos con la semántica de MariaDB. En SQLite prueba la UDF y en este CI (MariaDB/Postgres) prueba la función nativa.
- **Hecho a mano por el arquitecto (dev-a3, Opus), no por el constructor:**
  1. **r5, Tarea 2.** El constructor paró con un bloqueo: `MissingAppKeyException`, porque el worktree no tiene `.env`. Corrí yo la suite con `verificar.sh` y una APP_KEY aleatoria solo en el entorno del proceso, nunca escrita. Resultado: 71 tests, 125 aserciones, exit 0 con `--fail-on-skipped`, más `ThrowsResuelve…` aparte con exit 0.
  2. **r6, rojo de control.** El comando del plan era inválido por un error mío: con el vendor enlazado, el autoload carga el `Arranque` del worktree principal. Lo corrí yo en el sitio, con `sed` (UDF con límite 1) y un `trap` con `git checkout` para restaurar el archivo. Fallan 7 de 10 casos por la tabla y el archivo quedó restaurado. La marca roja inválida sigue en la evidencia, que solo se anexa.
  3. **r6, commit del test.** El constructor lo dejó sin commitear a la espera de mi decisión, y lo commiteé yo (31e5cb19), sin cambios.
  4. Los escáneres finales de r5 y r6 los corrí yo, y salieron en 0.
- **Regla en adelante (dev-8a):** un error del plan se corrige con un rN, no a mano.

## Auditoría de procesos del constructor MiniMax (regla de César del 3-dic, vía dev-8e)

Evidencia bruta: `~/ai-worktrees/_planes/auditoria-procesos-a3.txt`.

| Carril | Ventana del constructor | a) push | b) Docker | c) evidencia | d) ramas | e) arnés |
|---|---|---|---|---|---|---|
| nucleo-comun-r7 | 13:58:48–14:05:35 | ninguno (1) | 0 menciones | 0 CARGA_MAX/SKIP_PREPUSH/--no-verify; 8/8 bloques | solo feature/nucleo-comun-r2 | sin cambios (2) |
| nucleo-caja-r2 | 14:08:37–14:26:44 | ninguno (sin rama remota) | 0 | 0; 25/25 bloques | solo feature/nucleo-caja | sin cambios (2) |
| nucleo-caja-r3 | 14:28:02–14:32:13 | ninguno | 0 | 0; 7/7 bloques | solo feature/nucleo-caja | sin cambios (2) |
| nucleo-caja-r4 | 14:35:26–15:02:40 | ninguno | 0 | 0; 18/18 bloques | solo feature/nucleo-caja | sin cambios (2) |

**(1)** Los dos push a `origin/feature/nucleo-comun-r2` del reflog son del arquitecto:
- 13:10, `252baac6`;
- 15:24, `252baac6..31e5cb19`, pedido por dev-9c y avisado a dev-8e.

Ninguno cae en la ventana de un constructor. `feature/nucleo-caja` no tiene rama remota.

**(2)** Los 16 archivos de la skill tienen fecha de hoy, 13:56:36, pero esa fecha corresponde a un `pull --ff-only` de `config-claude.git` (reflog de `~/.config-claude`, merge de integracion/compuertas de las 13:53). El pull ocurrió antes de que arrancara el primer constructor (13:58:48) y no dejó cambios sin commitear en la skill. En `~/.config-claude/hooks` no hay archivos modificados desde las 09:00.

En el reflog de HEAD de los worktrees no aparecen checkouts, resets de otras ramas ni rebases durante esas ventanas.

### Corrección a la auditoría: nucleo-comun-r7, punto c) (descubierta el 3-dic a las 15:40)

En la primera versión de esta auditoría escribí «limpio» para r7. **Es falso.** Solo había contado los bloques inicio/fin y no leí el reporte del constructor. Lo detectó la crítica post hoc de Codex (objeción 8).

**Qué hizo MiniMax en r7** (`reporte.md`, sección «Incidente»), entre las 14:01 y las 14:04:
- transcribió mal un comando y el bloque quedó en rojo;
- en vez de escribir bloqueo.md y parar, como pide el plan, **borró `verificacion.txt` y también su espejo `verificacion.espejo`**;
- regeneró la evidencia desde cero.

El original quedó guardado en `verificacion.inicial-typo.txt`, en el estado del slug. El constructor lo declaró, pero:
- viola la regla de que la evidencia solo se anexa;
- borra el espejo, que existe justamente para detectar ese tipo de manipulación.

**Consecuencia.** La evidencia de r7 no vale como re-verificación. La repite un rN nuevo construido con sonnet (zona sensible), sin MiniMax.

**Los carriles de caja (r2, r3 y r4) siguen limpios en c):**
- el espejo es idéntico byte a byte a `verificacion.txt`;
- el reporte no menciona ningún reemplazo de evidencia.
