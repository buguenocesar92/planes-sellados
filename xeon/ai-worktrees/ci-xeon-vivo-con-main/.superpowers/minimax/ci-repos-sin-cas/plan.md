# Plan: ci-repos-sin-cas — sacar cas-graneros del CI y corregir el comentario de rotación

Decisión de César del 1-dic: «openrouter laravel y cas graneros hay que eliminarlos». El repo `muni-graneros/cas-graneros`
ya no existe: devuelve 404. Aun así sigue en la lista de repos del CI, y el despachador registra un AVISO en cada vuelta
desde el 29-nov («no se pudo verificar la visibilidad … 404 … no se sirve»). `openrouter-laravel` no está en la lista,
así que no se toca.

## Diagnóstico

- `config.sh:110`: el valor por omisión de `CI_REPOS` incluye `cas-graneros`. La unidad del despachador no fija
  `CI_REPOS`, así que la lista viva es este valor por omisión.
- `despachador.sh:1259-1260`: el comentario dice que «la ventana de la vuelta avanza por los slots servidos». Desde el
  merge de main, la rotación avanza por el último repo lanzado (`ult`), así que el comentario contradice al código. Lo
  señaló la revisión de vivo-con-main.

## Patrones de diseño (Refactoring Guru)

No aplica. Es un cambio de un dato de configuración y de un comentario.

## Tarea 1 — cas-graneros fuera de CI_REPOS

Test de aceptación, en el archivo nuevo `tests/test-ci-repos-sin-cas.bats`:

```bash
#!/usr/bin/env bats
# cas-graneros fue eliminado (404 en GitHub, decisión de César 1-dic): no debe volver a CI_REPOS.
@test "el CI_REPOS por omisión no incluye cas-graneros" {
  run env -u CI_REPOS bash -c 'source ./config.sh >/dev/null 2>&1; printf "%s\n" "$CI_REPOS"'
  [ "$status" -eq 0 ]
  [ -n "$output" ]
  [[ " $output " != *" cas-graneros "* ]]
}
@test "el CI_REPOS por omisión sigue teniendo seguridad-graneros e inventario-graneros" {
  run env -u CI_REPOS bash -c 'source ./config.sh >/dev/null 2>&1; printf "%s\n" "$CI_REPOS"'
  [[ " $output " == *" seguridad-graneros "* ]]
  [[ " $output " == *" inventario-graneros "* ]]
}
```

Pasos:
1. Rojo: `bash $S/verificar.sh ci-repos-sin-cas 1 --rojo 'bats tests/test-ci-repos-sin-cas.bats < /dev/null'`.
2. Quitar exactamente la palabra ` cas-graneros` de `config.sh:110`, sin tocar nada más.
3. Verde: `bash $S/verificar.sh ci-repos-sin-cas 1 'bats tests/test-ci-repos-sin-cas.bats < /dev/null'`.
4. Commit: `git commit --only -- config.sh tests/test-ci-repos-sin-cas.bats`.

## Tarea 2 — comentario de rotación

En `despachador.sh`, cambiar el paréntesis «(la ventana de la vuelta avanza por los slots servidos: ningun repo se
queda eternamente sin turno)» por «(la vuelta siguiente empieza por el repo siguiente al ultimo lanzado: ningun repo
se queda eternamente sin turno)». No tocar el código.

Verificación:
- `bash $S/verificar.sh ci-repos-sin-cas 2 'bash -n despachador.sh'`
- Commit: `git commit --only -- despachador.sh`.

## Verificación final

- `bash $S/verificar.sh ci-repos-sin-cas final '~/bin/carga-segura crsc-bats -- bats tests/ < /dev/null'`
  - Se admiten SOLO los mismos 5 rojos de línea base del plan vivo-con-main:
    - «config.sh sirve credenciales-graneros»
    - «--seco: el servicio lleva TimeoutStartSec=240 y no llama a systemctl»
    - «desde una ruta efimera se niega a instalar y no toca systemd»
    - «desde una ruta estable instala las dos unidades»
    - «si la unidad municipal no declara CI_SLOTS usa el de config.sh (7) y se niega»
- `bash $S/verificar.sh ci-repos-sin-cas final 'shellcheck -x despachador.sh config.sh'`
- `bash $S/verificar.sh ci-repos-sin-cas final 'red-team-fuzzer .'`
- `bash $S/verificar.sh ci-repos-sin-cas final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- No cambiar `CI_SLOTS`, `CI_RAM_GB` ni `CI_MEM_RESERVA_GB`.
- No agregar `openrouter-laravel` a ninguna lista.
- No tocar `prioridad.conf`, `lanzar-vm`, `instalar-host.sh`, unidades ni `.githooks`.
- No corregir la rotación con archivo de prioridad: va en un plan aparte.
- Prohibido usar o exportar `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`.
- Sin Docker.
- No editar `verificacion.txt` a mano.
- No push, no PR, no desplegar.

PLAN_LISTO
