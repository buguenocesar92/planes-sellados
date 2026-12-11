# hefesto-scaffold — nucleo-caja (r1–r4)

Rama `feature/nucleo-caja`, en zona sensible (dinero, causante, idempotencia, tenant). Queda PROVISIONAL hasta `revisar` (cuando vuelva Actions) y la confirmación de otra casa.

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
