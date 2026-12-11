revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-06T19:33:38-03:00 contexto: git archive HEAD f629a94 + .superpowers/minimax/respaldos-contabo/plan.md .superpowers/minimax/respaldos-contabo/critica-plan.md
---
Revisión de [plan.md](file:///home/cesar/.cache/agy1.JmENRv/.superpowers/minimax/respaldos-contabo/plan.md) frente al código del repositorio en solo lectura.

### Evaluación por criterio

1. **Corrección técnica:** Correcta.
   - Los cuatro planes (`basico` 7d, `intermedio` 7d/4s, `plataforma` 7d/4s/3m para `isla-control` e `isla-hefestocotizador`, `premium` 7d/4s/12m para clientes) quedan consistentes entre [respaldo](file:///home/cesar/.cache/agy1.JmENRv/roles/respaldos/files/respaldo#L257-L264), [vars/main.yml](file:///home/cesar/.cache/agy1.JmENRv/roles/respaldos/vars/main.yml#L87), [validar.yml](file:///home/cesar/.cache/agy1.JmENRv/roles/respaldos/tasks/validar.yml) y [group_vars/contabo/vars.yml](file:///home/cesar/.cache/agy1.JmENRv/group_vars/contabo/vars.yml).
   - Para `isla-calify` (`retencion_dias: 28`), la combinación de `--keep-within 28d --group-by '' --max-unused 0`, borrado por fecha absoluta `borrar_por_fecha` (ejecutado incluso si falla `keep-within`), forget 2 veces al día (`05:00`/`11:00` por drop-in con reset `OnCalendar=` y reinicio del timer cuyo drop-in cambió) y alerta `RESPALDO_ANTIGUO` (> 26 h o vacío) garantiza que ningún snapshot viva más de 30 días aunque fallen backups indefinidamente o hasta 3 forgets seguidos (margen de ~1,5 días con `RESPALDO_FALLO` inmediato, límite declarado explícitamente).
   - No rompe nada del rol `respaldos`: los defaults siguen en `false`, `retencion_dias` solo se inyecta si la isla la declara (no altera los repos existentes), y `validar.yml` bloquea valores no enteros, suma con `respaldos_bloqueo_dias > 28` y combinación con Hetzner.
2. **Archivo:línea del diagnóstico:** Verificados todos contra el árbol actual; coinciden (solo un desfase inocuo de 1 línea en `tests/respaldos-rol.bats:78` vs [tests/respaldos-rol.bats](file:///home/cesar/.cache/agy1.JmENRv/tests/respaldos-rol.bats#L79) para la comparación del dict entero). Confirmado en [secretos.sops.yaml](file:///home/cesar/.cache/agy1.JmENRv/group_vars/contabo/secretos.sops.yaml#L1-L16) que faltan los cuatro `respaldos_r2_*` y las claves `servidor` e `isla-hefestocotizador`.
3. **Tests:** Literales, completos y con TDD rojo→verde verificado. Comprueban la ignorancia de `RESPALDOS_RETENCION_DIAS` desde el entorno, el techo exacto de 10 opciones `--keep-*`, los 7 valores inválidos de retención, el borrado por fecha absoluta con reloj inyectable, `RESPALDO_ANTIGUO`, los `msg` exactos de `validar.yml`, el drop-in y el reinicio de timers.
4. **Verificación:** Los scripts de reemplazo coinciden 1:1 con el código actual, las listas de `git diff --name-only HEAD` están bien ordenadas en `LC_ALL=C` y el conteo del log de CI (`= 10` tests en `plan.md:1209`) suma exactamente los 10 tests nuevos/modificados.
5. **Fuera de alcance y riesgos:** Bien acotados, incluida la compuerta de merge obligatoria respecto del PR de secretos para evitar romper `make apply` en Contabo.

---

### Objeciones

No hay objeciones de **FONDO**. Se listan 5 observaciones de **FORMA** (no bloqueantes):

1. **[FORMA] Tabla de §6.1 desalineada con §6.2** — [docs/dominio-hefesto-studio.md](file:///home/cesar/.cache/agy1.JmENRv/docs/dominio-hefesto-studio.md#L311) sigue listando ``| `isla-control` | premium |``, mientras la Tarea 1 cambia §6.2 ([docs/dominio-hefesto-studio.md](file:///home/cesar/.cache/agy1.JmENRv/docs/dominio-hefesto-studio.md#L335-L341)) para declarar que `isla-control` pasa a `plataforma`.
   - *Corrección:* Añadir un reemplazo en Tarea 1 cambiando `premium` por `plataforma` en la fila de `isla-control` de `:311`.

2. **[FORMA] Comprobación de `/usr/local/bin/restic` «Antes del primer apply»** — [plan.md](file:///home/cesar/.cache/agy1.JmENRv/.superpowers/minimax/respaldos-contabo/plan.md#L1219-L1223) pide ejecutar `/usr/local/bin/restic forget --help | grep -cE -- '--max-unused|--group-by'` → `2` *antes* del primer apply en Contabo. Sin embargo, [roles/respaldos/tasks/main.yml](file:///home/cesar/.cache/agy1.JmENRv/roles/respaldos/tasks/main.yml#L5-L56) instala el binario solo cuando `respaldos_activo: true` (si nunca estuvo activo en Contabo, aún no existirá). Además, `grep -cE` devolvería `> 2` si alguna bandera aparece también en la descripción de la ayuda.
   - *Corrección:* Comprobarlo inmediatamente *después* del primer apply (antes del primer forget) usando `grep -q -- '--max-unused' && grep -q -- '--group-by'`.

3. **[FORMA] Defensiva en `respaldos_forget_reiniciar` con `respaldos_activo: false`** — En [plan.md](file:///home/cesar/.cache/agy1.JmENRv/.superpowers/minimax/respaldos-contabo/plan.md#L845-L852) y [plan.md](file:///home/cesar/.cache/agy1.JmENRv/.superpowers/minimax/respaldos-contabo/plan.md#L970-L978), `loop: "{{ respaldos_forget_reiniciar }}"` se evalúa antes que `when: respaldos_activo | bool`, cuando `respaldos_forget_diario_instalado` y `respaldos_forget_diario_retirado` están indefinidas; ningún test renderiza `respaldos_forget_reiniciar` sin esos registros.
   - *Corrección:* Usar el idioma defensivo del resto del repo (`(respaldos_forget_diario_instalado | default({})).results | default([])`, ídem para `retirado`, como en [roles/respaldos/tasks/validar.yml](file:///home/cesar/.cache/agy1.JmENRv/roles/respaldos/tasks/validar.yml#L119)) y añadir un `renderizar` de `z.j2` sin esos `-e` en Tarea 2.

4. **[FORMA] Caso borde `"time": ""` en `borrar_por_fecha()`** — En [plan.md](file:///home/cesar/.cache/agy1.JmENRv/.superpowers/minimax/respaldos-contabo/plan.md#L466-L473), `jq` evalúa `"" // "-"` como `""` (solo `null`/`false` disparan `//`), y GNU `date -d "" +%s` devuelve éxito (00:00:00 de hoy). Aunque restic no emite cadenas vacías en `time`, añadir `[[ -n $t ]]` antes de `date -d "$t" +%s` cierra el caso borde.

5. **[FORMA] Filtro rojo de Tarea 3 no selecciona el test de cotizador** — En [plan.md](file:///home/cesar/.cache/agy1.JmENRv/.superpowers/minimax/respaldos-contabo/plan.md#L1176), `-f "contabo: respaldos|respaldo"` no coincide con el título de [tests/isla-cotizador.bats](file:///home/cesar/.cache/agy1.JmENRv/tests/isla-cotizador.bats#L42) (`cotizador: la isla hefestocotizador está en islas_lista…`). El rojo igual falla en el test nuevo de `respaldos-rol.bats` y el verde corre `tests/isla-cotizador.bats` completo.
   - *Corrección:* Si se desea ver ambos en rojo, usar `-f "contabo: respaldos|cotizador: la isla"`.

VEREDICTO: SIN OBJECIONES DE FONDO
--- rc=0
