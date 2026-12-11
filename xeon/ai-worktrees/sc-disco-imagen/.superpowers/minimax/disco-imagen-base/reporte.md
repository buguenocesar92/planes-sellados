# Reporte — la imagen base cabe en el runner hospedado de GitHub

Rama: `bugfix/claude-disco-imagen-base-20261204` (worktree `sc-disco-imagen`).

## Qué se hizo

El job «Construir, probar y escanear» de `.github/workflows/imagen-base.yml` se queda sin disco en
el runner hospedado de GitHub (~14 GB libres) desde que el CI dejó el Xeon: la imagen base
(construir + probar + escanear con Trivy) no cabe y el runner muere con
`System.IO.IOException: No space left on device` al escribir su propio log.

**Tarea 1 — liberar disco antes de construir, solo en el runner hospedado.**

- Nuevo paso `Liberar disco del runner hospedado` en los dos jobs que construyen la imagen
  (`construir` y `publicar`), **antes** de `docker/setup-buildx-action`: borra los SDK que
  esos jobs no usan (`/usr/share/dotnet`, `/usr/local/lib/android`, `/opt/ghc`,
  `/usr/local/.ghcup`, `/opt/hostedtoolcache/CodeQL`), poda las imágenes Docker sin usar y
  muestra el espacio antes y después (`df -h /`).
- El paso está condicionado a `if: runner.environment == 'github-hosted'`: en el Xeon no corre.
- Nuevo paso `Disco al terminar` en `construir` (`if: always() && runner.environment ==
  'github-hosted'`): deja el `df -h /` y el `docker system df` aunque el job falle, que es
  justo lo que hace falta para diagnosticar el disco si vuelve a pasar.
- Candado: `tests/Feature/ImagenBaseLiberaDiscoTest.php` comprueba, para los dos jobs, que el
  paso existe, que va antes de buildx, que sólo corre en GitHub, que no es una acción de
  terceros (`run` propio), que borra dotnet y android, y que muestra el disco dos veces.

No se tocó `tools/dev/imagen-base.sh`, el Dockerfile ni ningún otro workflow (fuera de alcance).

## Verificación

| Qué | Resultado |
|---|---|
| Rojo (test escrito, workflow sin tocar) | 2 failed — el esperado |
| Verde del test nuevo | 2 casos, 18 aserciones |
| Los 21 archivos que leen workflows (Feature + Generador + Unit) | 0 fallos, 1508 aserciones |
| `pint --test` del test nuevo | passed |
| `actionlint` contra `origin/develop` | sin hallazgos nuevos |
| `red-team-fuzzer --base origin/develop .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep --base origin/develop .` | 0 ALTO, 0 MEDIO, 2 BAJO |

Los 2 BAJO del escáner de patrones (`app/Http/Controllers/OnboardingController.php:22` y
`public/js/onboarding.js:152`, «Método Extenso») son del PR #213, que ya está en
`origin/develop` y que este cambio no toca.

Evidencia completa en `verificacion.txt`.

### Nota de entorno (no del código)

`tests/Generador/Nucleo/ComandoNewTest.php` falla en este entorno por dos motivos que no son
del repo: `npm` 10.9.9 del host («Cannot read properties of null (reading 'edgesOut')») y el
`composer` que encuentra el test corre bajo un PHP distinto al de sus extensiones
(`Module compiled with module API=20250925, PHP compiled with module API=20240924`). Se
resolvió por entorno, sin tocar el repo: `npm` 11.19.1
(`~/.nvm/versions/node/v24.22.0/bin`) y un envoltorio de `composer` 2.11.3 que corre bajo el
PHP 8.5 del envoltorio. Con eso el test pasa.

Las advertencias «warnings» que aparecen en la salida de Pest son el `.env` ausente en el
worktree (`file_get_contents(.env): Failed to open stream`): es ruido del entorno, igual en
los tests que ya existían, y no un fallo.

## Commits

```
5530b48 fix(ci): la imagen base libera disco en el runner hospedado antes de construir
```

```
$ git log --oneline origin/develop..HEAD
5530b48 fix(ci): la imagen base libera disco en el runner hospedado antes de construir
```

## Lo que falta (para el arquitecto)

El plan no pide push ni PR al constructor: el constructor no publica. Para cerrar el criterio
del arquitecto hace falta que el job «Construir, probar y escanear» salga en verde en el runner
hospedado, mostrando los dos `df -h /` y el «Disco al terminar». Si aun así falla por disco,
`bloqueo.md` con esas salidas y nada más: no se toca `imagen-base.sh` ni el driver de buildx
sin replanificar.

`origin/develop` ya avanzó a `b04fc9d4a0a1` (PR #213) mientras esta rama sigue sobre `d6e1507`,
pero `.github/workflows/imagen-base.yml` **no** cambió entre esos dos commits: el cambio de
esta rama aplica limpio sobre el `develop` actual.
