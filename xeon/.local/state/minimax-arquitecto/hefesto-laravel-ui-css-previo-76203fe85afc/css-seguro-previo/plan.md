# Plan: revisión de los commits previos de CssSeguro (solo verificación)

Repo `hefesto-laravel-ui` (Hefesto). Worktree `~/ai-worktrees/hefesto-laravel-ui-css-previo`, HEAD separado.
Base: `3100f62` (merge-base con `origin/develop`). Objeto de revisión: `ac1c21e`.

## Diagnóstico

El PR #24 (css-seguro-guarda-r2, aprobado) contiene 9 commits. Su revisión cubrió solo los 3 de `ac1c21e..c5fb553`.
Los 6 de `3100f62..ac1c21e` no tienen un APROBADO en ningún slug:
- `b87ac23` y `7329ccc`: los del PR #17, en borrador. El esqueleto valida `width`, `height` y `rounded` por lista blanca.
- `350ce2d`, `0fd78f4`, `6f30b27` y `ac1c21e`: los del barrido. Agregan la lista blanca `CssSeguro`, once componentes
  normalizan su medida con ella, pasan por lista blanca la alineación, el color del segmento y el ancla del combobox, y
  una guarda impide la recaída.

Es una inyección de CSS por estilos interpolados. Este carril no cambia código: verifica y somete a revisión esos 6
commits. El arquitecto ajusta HEAD a `ac1c21e` justo después de sellar y antes de registrar la evidencia.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: no se escribe código.

## Tarea 1 — Verificación de los commits previos

Sin cambios de código. Con `verificar.sh css-seguro-previo 1 '<comando>'`, uno a la vez, en primer plano:
```
~/bin/carga-segura css-previo-t1 -- vendor/bin/pest tests/CssSeguroTest.php tests/EsqueletoCssSeguroTest.php tests/EstilosEnLineaGuardaTest.php tests/EstilosEnLineaSegurosTest.php
```
Salida 0.

## Verificación final

Con `verificar.sh css-seguro-previo final '<comando>'`, uno a la vez, en primer plano:
```
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 3100f62 .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
test "$(git rev-parse HEAD)" = "ac1c21e28b5af51da9538bdeeec76953848cd0ed"
```
Las tres con salida 0. La suite completa, PHPStan y Pint los corre el CI del PR #24, que ya salió en verde sobre
`c5fb553`, que contiene estos commits.

## Prohibiciones (reglas del 1-dic y del 2-dic)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Ningún cambio de código, commit, push ni merge. Ningún `docker`, ni lectura de `.env` o de credenciales ajenas.
- Nada pesado fuera de `~/bin/carga-segura`; sin `nice`, `ionice` ni `CARGA_*`. `verificacion.txt` solo lo escribe
  `verificar.sh`.

## Crítica del plan

No aplica crítica de plan: no hay tareas de construcción. La revisión la hace Gemini y la confirma Opus (zona de
seguridad: inyección de CSS).

## Fuera de alcance

- Corregir cualquier hallazgo: si la revisión pide cambios, van en un carril nuevo.

PLAN_LISTO
