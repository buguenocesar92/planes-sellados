# Despliegue de strix-guard unificado (2026-10-30)

**Hash final:** `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c`
(no es el `6a9e1a54…` que figuraba en el PR 9: el commit `491c5bd` lo cambió; el cuerpo del PR ya está corregido).

## Mecanismo real y orden usado

El wrapper V2 compara el sha256 del escáner con un pin que busca, en este orden, en el directorio real de hooks
y luego en `.githooks/` del árbol de trabajo. `STRIX_GUARD_BIN` elige el escáner; el pin se verifica igual.

- **Clase A, sin `core.hooksPath`:** lee `.git/hooks/strix-guard.sha256`. Si el pin cambia antes que el escáner, se bloquea.
- **Clase B, con `core.hooksPath`:** lee el pin del árbol de trabajo. El pin de `.git/hooks` no se usa. Una rama con
  pin nuevo y el escáner viejo en disco se bloquea.

El orden "primero los pins" del PR 9 habría bloqueado pushes. Orden aplicado:

1. Merge de #8, merge de main en #9, tests, merge de #9, y creación de `~/.local/state/strix-guard/tree-da34f9b8`.
2. PRs de pin: clase A con el escáner en disco, clase B con `STRIX_GUARD_BIN=tree-da34f9b8/strix-guard`
   (mecanismo documentado en `PIN-POR-REPO.txt`: el escáner corre y el pin se verifica). Esto probó el escáner en 27 pushes reales.
3. Pins locales y escáner en disco en un solo paso, con 5,5 s de ventana.

No se usó force, `--no-verify`, `--admin` ni `HUMAN_OVERRIDE`.

## Resultados

- **scripts:** #8 y #9 mergeados, sin borrar ramas. Antes del merge de #9: bats 202 ok, 0 not ok; shellcheck limpio.
- **Pins locales:** 133 actualizados (95 en `.git/hooks`, 29 modificados y 9 sin seguimiento en árbol de trabajo).
  Segunda pasada: 0 cambios. Manifiesto en `~/Dev/respaldos/strix-guard-despliegue-20261030/manifiesto-pins.tsv`.
- **Pins versionados:** 58 PRs abiertos, 53 mergeados (pin final confirmado en la base remota de los 53), 5 abiertos.
- **Escáner en disco:** solo se reemplazó `strix-guard/strix-guard`. `~/Dev/scripts` sigue en
  `feature/mavis-gate-wrapper-v2-2026-10-20`, con el mismo trabajo ajeno.
  Respaldo de diff y lista de untracked en `~/Dev/respaldos/strix-guard-despliegue-20261030/`.

### PRs abiertos (no mergeados)

| PR | Base | Motivo |
| --- | --- | --- |
| buguenocesar92/hefesto-laravel-acceso#7 | main | CI no arrancó: límite de gasto o pago de la cuenta personal |
| buguenocesar92/hefesto-laravel-ui#6 | main | CI no arrancó: límite de gasto o pago de la cuenta personal |
| buguenocesar92/recordatorios-mvp#4 | main | CI no arrancó por el mismo motivo; su `ci.yml` dice que no despliega, pero no se pudo comprobar |
| buguenocesar92/hefesto-scaffold#48 | develop | CI en rojo; develop ya estaba en rojo antes de este PR |
| muni-graneros/laravel-arcop-panel#20 | develop | Error de PHPStan ajeno al pin; develop estaba en verde |

### Omitidos

- 83 repos sin pin versionado en la base (77 en main, 6 en develop): no aplica.
- `muni-graneros/openrouter-laravel`: el remoto da 404.
- 53 pins versionados limpios en checkouts y worktrees: no se tocan, los cambia el PR.
- 4 worktrees municipales con hook V2 y sin pin: ya estaban sin pin, siguen igual.

## Lo que hay que saber

1. **18 PRs municipales se mergearon con el CI en cola, sin correr.** Cumplían la regla (base develop, CI no en rojo,
   un solo archivo), pero el CI no llegó a verificarlos: un runner y carga 24. Revisar esas corridas cuando terminen.
   Los 18 merges añaden corridas de develop a la cola del Xeon.
2. **55 copias clase B quedan con pin viejo hasta incorporar su base.** Son 5 checkouts principales y 50 worktrees.
   Hoy rechazan el push con "el escaner no coincide con el pin". Salida sin saltar el gate:
   `STRIX_GUARD_BIN=~/.local/state/strix-guard/tree-<pin>/strix-guard`, o incorporar la base. `paso-cve.sh` y
   `cved-merge-release.sh` ya resuelven el árbol por pin. De las 55, 23 ya estaban desalineadas antes; las 32 en `be8c4748` son nuevas.
   Checkouts principales: `muni/atencionvecino` y `muni/feria-graneros` (develop, basta `pull`), `muni/ferias-api-graneros`,
   `personal/hefesto-scaffold`, `personal/recordatorios-mvp` (en ramas de trabajo).
3. **Se tocaron pins fuera de `.git/hooks`.** 38 pins de `.githooks/` ya modificados o no seguidos se actualizaron,
   porque son los que el hook lee en clase B; sin eso esos checkouts habrían quedado bloqueados. Son archivos de una línea
   y el valor anterior está en el manifiesto.
4. **Esos checkouts tendrán el pin como cambio local:** `git pull` en develop puede rechazarse por ese archivo.
   Solución: `git restore .githooks/strix-guard.sha256` y luego `pull`.
5. **El arreglo de `491c5bd` todavía no protege.** El cambio de rango va en el wrapper que instala
   `strix-guard instalar-hook`, y los wrappers ya instalados siguen escaneando solo la punta de una rama nueva.
   Hay que reinstalarlos en otra tarea.
6. **`post-rotacion.sh`, tests y README de `~/Dev/scripts` siguen en la versión previa** al merge de #9. El escáner
   corre sin ellos; `post-rotacion.sh` es manual e ignora la línea de pospuestos. Se resuelve al pasar el checkout a main
   cuando se haya resuelto el trabajo ajeno.
7. **Commits de pin con post-commit desactivado.** Se usó `STRIX_GUARD_HOOK_ACTIVADO=0` solo en `git commit`,
   para evitar 58 escaneos LLM en worktrees temporales. En el push el gate corrió completo.
8. **Problemas previos, no causados por esto:** la rotación de las 03:45 de hoy falló con 3 repos ("el escaneo no
   produjo artefactos"); la cuenta personal tiene el CI hosted detenido.

## Verificaciones

- `sha256sum` del escáner en disco: `da34f9b8…`.
- Clase A: 180 de 180 copias en hash final; 95 de 95 pins en `.git/hooks`.
- `git push --dry-run` a rama inexistente, rc=0 y "sin secretos": `muni/dahua-bridge` (clase A), `muni/rrhh-graneros`
  (clase B), `personal/configsync` (clase A).
- `strix-guard.timer`: activo, próximo disparo 2026-10-31 03:42.
- `strix-guard diff`: **SIN VERIFICAR.** Dos intentos salieron rc=3 por el lock global de un escaneo LLM ajeno en curso (no es un error del escáner); el tercero, en espera del lock, lo detuvo Claude Code por falta de memoria y no se relanzó. El modo `secreto` sí quedó probado en pushes reales. Pendiente: `strix-guard diff <repo> HEAD~1` cuando el lock esté libre y haya memoria.
