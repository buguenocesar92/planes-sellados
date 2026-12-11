# Anexo — rojo de la tarea 1 reproducido contra el árbol de la base

Carril: `fapi-ci-sin-xeon-r2` · Worktree: `/home/cesar/ai-worktrees/ferias-api-graneros-ci-sin-xeon`
Ronda: 2 (la revisión 1 pidió el rojo inicial de la tarea 1).

## Qué pedía la revisión 1

`revision-1.md` (estado sellado): faltaba la verificación inicial `--rojo` de la tarea 1; solo
constaba la normal posterior. La corrección exacta que pedía era registrar

```
verificar.sh fapi-ci-sin-xeon-r2 1 --rojo 'python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar'
```

## Por qué el rojo no se pudo correr «antes de tocar nada»

El cambio de la tarea 1 ya estaba commiteado en la rama **desde r1** (commit `41f8bdc`, «fix(ci):
el CI corre siempre en runners hospedados por GitHub») y llegó a `HEAD` por el merge
`610c2ae`. El propio plan de r2 lo dice: «la tarea 1 (commit `41f8bdc`, ya hecho por el
constructor en r1) **no se reconstruye**: r2 solo registra sus verificaciones». Al abrir este
carril el árbol ya estaba en verde, así que el paso 0 del plan no se podía ejecutar en su
momento.

## Qué se hizo (reproducción real, sin maquillar la evidencia)

1. Se restauró **el árbol de la base del carril** (`48c1059`, que sí menciona el Xeon) en
   `.github/workflows/`:
   `git checkout 48c1059 -- .github/workflows`.
2. Se corrió el comprobador del contrato sobre ese árbol: `menciones=20`, `SIN_XEON_FALLA`,
   **exit 1**. Falla de verdad y por la razón correcta: en la base hay 7 jobs que eligen el
   runner del Xeon con `vars.RUNNER_CI` o por el actor `dependabot[bot]`.
3. Ese mismo comando, con `--rojo`, quedó registrado por `verificar.sh` en
   `verificacion.txt` (y en su espejo): bloque `tarea=1 rojo=1` con `exit=1`.
4. Se restauró `HEAD`: `git checkout HEAD -- .github/workflows`. El árbol quedó **idéntico a
   como estaba**: `git status --porcelain` vacío, `git diff --name-only HEAD` vacío. No se
   commiteó nada de esto y no se tocó ningún archivo fuera de `.github/workflows/` mientras
   estaba en estado base.
5. Con el árbol ya en `HEAD` se registró el **verde con el mismo comando** (mismo par
   tarea/comando, `rojo=0`): `menciones=0`, `SIN_XEON_OK`, **exit 0**.

## Resultado en `verificacion.txt` (bloques finales)

```
### VERIFICAR inicio tarea=1 rojo=1 cmd=python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar
menciones=20 [...]
SIN_XEON_FALLA
### VERIFICAR fin tarea=1 rojo=1 exit=1
### VERIFICAR inicio tarea=1 rojo=0 cmd=python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar
menciones=0
SIN_XEON_OK
### VERIFICAR fin tarea=1 rojo=0 exit=0
```

## Lo que no se hizo (y por qué)

- No se repitió el paso 0: el plan dice que se ejecuta una sola vez, y no había ningún bloque
  `--rojo` de la tarea 1 en `verificacion.txt` antes de esta ronda.
- No se volvió a correr el comando largo del paso 2 del plan
  (`... git diff --name-only 1d94bd8 ...`): su última cláusula compara contra `1d94bd8`, que
  ya quedó atrás de `develop` (PR #148), así que hoy fallaría por cambios ajenos a este carril
  (`composer.lock`, `README.md`, `CHANGELOG.md`, `app/Privacidad/…`, `public/js/…`, otros
  tests). Su bloque verde original (`exit=0`) sigue vigente para lo que el plan pedía medir.
- No se editó `verificacion.txt` a mano: lo escribió `verificar.sh`. El espejo fuera del repo
  quedó byte a byte idéntico (`cmp` sin diferencias).
