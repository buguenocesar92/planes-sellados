# Plan: PHPStan nivel 8 en ServiciosQueRecibenDatos (subencargados-phpstan)

## Datos de cliente: no

Sin datos de clientes ni de personas.

Repo `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-subencargados` · rama `feature/subencargados` (PR abierto). Integración: va en la segunda
integración del 4-dic a `develop`. Este `plan.md` no se versiona.

Comando de test del carril (literal salvo `<ARCHIVO>`; se le llama `<PEST ARCHIVO>`):

```
~/bin/carga-segura portal-subencargados-phpstan-pest -- ~/.local/state/portal-pest/pest.sh /home/cesar/ai-worktrees/hefesto-portal-subencargados sistema_def_subencargados_phpstan_test <ARCHIVO>
```

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Reglas de trabajo para quien construye

- Un commit local por tarea, en español, con el porqué y **sin ninguna atribución a IA**, con
  `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`. Nada de push, PR ni merge. Nunca
  `core.hooksPath`, `--no-verify`, `SKIP_PREPUSH_TESTS`, `SKIP=` ni variables `*_OMITIR`.
- No leer `.env`. No tocar nada fuera de este worktree. No cambiar dependencias. No cambiar `CARGA_MAX_*`.
- No cambiar tests existentes ni debilitarlos: el test que hoy falla es el de aceptación.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, o algo del plan es imposible, escribe
  `bloqueo.md` en la carpeta del plan con el motivo y el error literal, y PARA.

## Docker permitido

Solo `docker exec` de `~/.local/state/portal-pest/pest.sh` a `hefesto-portal-app-mariadb`, para crear la base de test
del carril y leer su usuario de test. Nada más; nunca `docker` invocado directamente. La credencial nunca se imprime.

## Prohibiciones de entorno

- Prohibido `podman`, `nsenter`, mirar procesos ajenos, archivos de `~/.config`, claves de sops y variables
  `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET`. Prohibido editar a mano `verificacion.txt`.

## Régimen del 2-dic

En local solo tests de un archivo por `carga-segura` y Pint correctivo sobre lo tocado. Suite completa, PHPStan del
proyecto, Playwright y E2E: los cubre el CI del PR, que registra el arquitecto.

## Diagnóstico

Al integrar develop, PHPStan nivel 8 (sin baseline) falla en el CI de #49 con un solo error:
`app/Support/Legal/ServiciosQueRecibenDatos.php:117` — `Possibly invalid array key type int<0, max>|null`
(`offsetAccess.invalidOffset`), en `$estado = $columnas[array_key_last($columnas)] ?? '';`: `array_key_last()` puede
devolver `null` con un arreglo vacío.

## Rojo y verde de PHPStan: los registra el arquitecto con la CI

El error no se reproduce con PHPStan local sobre un archivo (4-dic: `[OK] No errors` con el vendor del lock), así que
el rojo es el CI del PR #49 en su cabeza actual (2d51fa3) y el verde, el CI después del commit de esta tarea. Los
registra el arquitecto con `bash $S/verificar.sh subencargados-phpstan 1 [--rojo] 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-portal'`.
Quien construye no corre PHPStan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo puntual de una línea.

## Tarea 1: el estado de la fila se lee sin una clave posiblemente nula

Archivo: `app/Support/Legal/ServiciosQueRecibenDatos.php`. La línea 117,
`                $estado = $columnas[array_key_last($columnas)] ?? '';`
se reemplaza **exactamente** por:
`                $estado = $columnas === [] ? '' : $columnas[count($columnas) - 1];`
(`$columnas` ya es una lista por `array_values`). Ninguna otra línea cambia. Prohibido silenciar el error de otra forma:
nada de `@phpstan-ignore`, `@var`, casts como `(int)`, ni cambios en `phpstan.neon`.

Test de aceptación: `tests/Feature/Legal/ListaDeSubencargadosTest.php`, existente y sin cambios (mismo comportamiento),
más el CI del PR (PHPStan nivel 8 completo).

Verificación (quien construye):
- `bash $S/verificar.sh subencargados-phpstan 1 '<PEST tests/Feature/Legal/ListaDeSubencargadosTest.php>'` → 0.
- `bash $S/verificar.sh subencargados-phpstan 1 './vendor/bin/pint --format agent app/Support/Legal/ServiciosQueRecibenDatos.php'` → 0, **antes** del commit.
- Commit con `--only -- app/Support/Legal/ServiciosQueRecibenDatos.php`; después, `git status --porcelain` sin cambios versionados.

## Verificación final

- El arquitecto empuja y registra el verde con `ci-github.sh` (ver arriba).

## Fuera de alcance

Cualquier otro cambio en la lista de subencargados.

## Crítica del plan (4-dic)

Crítica de Opus como último recurso (Codex sin cuota hasta las 15:49, Copilot con 402, Gemini fuera): «CRITICA:
OBJECIONES», 3 objeciones, todas incorporadas: Pint antes del commit; el rojo y el verde con la CI porque en local
no se reproduce (comprobado); el arreglo literal y los silenciadores prohibidos. Se re-sella con `ARQ_CRITICA_PLAN=0`.

PLAN_LISTO
