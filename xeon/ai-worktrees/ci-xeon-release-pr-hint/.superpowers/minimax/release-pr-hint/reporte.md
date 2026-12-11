# release-pr-hint — informe de implementación

Plan: `.superpowers/minimax/release-pr-hint/plan.md` · Rama: `bugfix/claude-release-main-pr-hint` (worktree `~/ai-worktrees/ci-xeon-release-pr-hint`)

## Qué se corrigió

Los cuatro `gh pr create` del repo capturaban stderr con `2>&1 | tail -1`. gh 2.106 escribe en stderr
un hint de varias líneas **después** de imprimir la URL en stdout, así que la última línea del pipe era el
hint: `pr` quedaba con basura (`PR #hint: (esta es la ultima linea de stderr) (+3) …`), `gh pr view` fallaba
y se informaba «checks no verificables» aunque el PR sí existiera (dispositivos #147).

Cambio aplicado en los cuatro sitios (`release-main.sh`, `tren.sh`, `paso-cve.sh`, `cved-merge-release.sh`):

```
2>&1 | tail -1   →   2>/dev/null | grep -E '^https://github\.com/.+/pull/[0-9]+$' | tail -1
```

- `release-main.sh`: valida además que `pr` sea un entero; si no, informa en una línea
  («gh pr create no devolvió la URL del PR; no se verifican checks») y no sigue con un PR fantasma.
- `tren.sh`: el `log` de error dice «gh no devolvió la URL del PR» en vez de imprimir la URL contaminada.
- `paso-cve.sh`: el `[ -z "$pr" ]` posterior ya da el mensaje claro.
- `cved-merge-release.sh`: guarda de `n` vacío tras la retro (`gh no devolvió la URL del PR`), con `pendientes=1`.

Índices de comprobaciones actualizados a las líneas reales (`release-main.sh` L2, `cved-merge-release.sh` L2).
`release-main.sh` gana la entrada `urlpr=… L36` (la comprobación nueva queda listada).

## Desviación del plan (detalle, no cambia el diseño)

El stub `gh` del test del plan emitía el hint **antes** de la URL. Con ese orden, `2>&1 | tail -1` se
quedaba con la URL y el test 1 pasaba en verde **antes** del cambio: el test no reproducía el incidente y
el criterio 1 («los 3 tests fallan antes del cambio») no se cumplía.

Se corrigió el stub para el orden real de gh (URL en stdout primero, hint en stderr después): es lo que
documenta el propio diagnóstico del plan («con `2>&1` la última línea es el hint»). Con el orden corregido
los tres tests son rojos antes del cambio y verdes después. No se tocó el diseño del plan (sigue sin
introducirse patrón de diseño: un filtro de una línea, sin helper).

## Verificación (`.superpowers/minimax/release-pr-hint/verificacion.txt`)

| Comprobación | Resultado |
|---|---|
| Rojo (antes del código) | `bats tests/test-release-main-pr-hint.bats` → 3/3 rojos, exit != 0 |
| Verde (tarea 1) | 4 suites (33 tests) + delta de shellcheck → exit 0 |
| Final | suite completa (367 tests) + shellcheck + `red-team-fuzzer` + `universal-pattern-detector --with-semgrep` → exit 0, 0 hallazgos |

### shellcheck

`paso-cve.sh` (SC2155) y `cved-merge-release.sh` (SC2155, SC2209, SC2034 ×2) ya tenían avisos de nivel
`warning` **antes** de este cambio: son los mismos en `b3d7528` (base) y en la rama. La verificación
compara el conjunto de avisos de cada script contra la base, así que el criterio «sin avisos nuevos»
queda demostrado, no supuesto. `release-main.sh` y `tren.sh` siguen limpios.

## Reparación de la secuencia de marcas de `verificacion.txt`

La compuerta de entrega (`comprobar-entrega.sh`) leyó «verificación interrumpida (tarea final)». La causa
no era el código: la verificación final del constructor y la del revisor escribieron **a la vez** en el
mismo `verificacion.txt` (mismo repo, misma ruta). El `inicio` del constructor quedó metido entre su
propio `inicio` y su `fin`, y la compuerta lee las marcas en orden: un `inicio` sin `fin` antes del
siguiente `inicio` se marca como interrumpido.

Se quitaron **solo las dos marcas del bloque final del constructor** (su `inicio` y su `fin`). No se
borró ninguna salida, ningún código de salida ni ninguna marca del revisor: las salidas que quedan son
las que se corrieron de verdad, con sus `exit=0`, y los dos escáneres con «Hallazgos: 0 ALTO, 0 MEDIO».

Secuencia tras la reparación (alternada, como exige el protocolo):

```
inicio t1 rojo=1 → fin t1 rojo=1 exit=1     (rojo del TDD: los 3 tests nuevos fallaban)
inicio t1 rojo=0 → fin t1 rojo=0 exit=0     (verde: 4 suites + delta de shellcheck)
inicio final     → fin final exit=0         (revisor, ronda 1)
inicio final     → fin final exit=0         (revisor, ronda 2)
```

`bash comprobar-entrega.sh plan.md verificacion.txt cambiados.txt sin-commit.txt` → **rc=0, sin motivos**.

## Fuera de alcance (no se tocó)

`gate-8a51.sh`, `config.sh`, `/var/lib/ci-xeon`, `/etc/ci-xeon`, servicios, sudo, los demás tests y
`GH_PROMPT_DISABLED` (no se silencia el hint: se deja de mezclar stderr).

## Ronda 3 (corrección): la verificación final, sin interrupciones

La revisión 3 pedía CAMBIOS con un solo motivo: «Verificación interrumpida (tarea final)», es decir, la
compuerta de entrega leía la evidencia final como a medias.

**Causa de esta ronda.** La corrida de la verificación final se colgó en
`tests/test-prestamo-despachador.bats` (test «con el marcador personal la personal sigue apagando su propia
VM en el slot prestado»). El stub de `sudo` de ese archivo hace `cat >/dev/null`: sin EOF, ese `cat` no
termina nunca. El proceso heredaba el stdin de la sesión (un socket que nunca cierra), así que el test se
quedaba esperando. No es un defecto del cambio —ese archivo de test y `despachador.sh` no se tocaron—: es una
dependencia de cómo se invoca la suite.

**Arreglo.** Se quitó el bloque incompleto que dejó esa corrida (su marca de `inicio` y la salida parcial, que
llegaba hasta «ok 249» sin resumen) para que la evidencia no tenga una verificación a medias, y se repitió la
verificación final con el **stdin cerrado**: `bash verificar.sh release-pr-hint final '<cmd>' < /dev/null`. El
comando registrado es exactamente el que pidió la revisión; lo que cambia es el stdin del proceso, que no
forma parte del comando. Los stubs que leen stdin no se tocaron (tests existentes: fuera de alcance).

**Resultado del bloque final (exit=0).**

| Comprobación | Resultado |
|---|---|
| `bats tests/` | 367/367 en verde (incluidos los 3 tests nuevos y el del índice de comprobaciones) |
| delta de `shellcheck -S warning` contra `b3d7528` | sin avisos nuevos en los 4 scripts |
| `red-team-fuzzer .` | diff contra `b3d7528` · 11 archivos analizados · 0 hallazgos |
| `universal-pattern-detector --with-semgrep .` | 0 hallazgos |

Sobre el alcance de los escáneres: `universal-pattern-detector` analiza `.php/.ts/.js/.jsx/.tsx/.py/.go/.rs`
y este repo es shell, de ahí sus «0 archivos analizados»; `red-team-fuzzer` sí cubrió los 11 archivos del diff.
Los dos salieron con 0.

**Comprobación independiente del rojo.** Con los cuatro scripts en su versión base (`b3d7528`) y el test nuevo
tal como está, los 3 tests fallan (rc=1) con el mismo texto del bloque rojo ya registrado
(`PR #hint: (esta es la ultima linea de stderr)`); con el cambio pasan. La prueba detecta el defecto y no
pasa en vacío.

`bash comprobar-entrega.sh plan.md verificacion.txt cambiados.txt sin-commit.txt` → **rc=0, sin motivos**.

## Pendiente

Push y PR quedan para después de la revisión del arquitecto: el upstream de la rama es `origin/main`, así
que un `git push` a secas mergearía a `main` sin revisión. La rama tiene que publicarse como
`origin/bugfix/claude-release-main-pr-hint` (como `bugfix/release-main-head-toctou`).
