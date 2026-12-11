# Bloqueo: la compuerta ACOTADA de PHPStan de la Tarea 1 no puede pasar con `phpstan.neon` original

## Qué se pidió y qué se hizo

`revision-1.md`, hallazgo 1: eliminar las líneas 121-125 de `phpstan.neon` (el `reportUnmatched:
false` que se había agregado) y restaurar el archivo. **Hecho**: `phpstan.neon` está en su estado
original (`git diff -- phpstan.neon` sale vacío; el cambio del commit `b143414` ya no está).

El hallazgo 2 (acortar los comentarios de `Persona` y `User` a uno o dos renglones) también está
resuelto: ambos comentarios quedaron en dos renglones.

## El problema que queda

Con la configuración original, el comando de la Tarea 1 del plan **no puede salir en verde**:

```bash
./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Privacidad/Registro app/Console/Commands/RegistroTratamiento.php
```

Sale **1** con este error (literal, registrado en `verificacion.txt`, `tarea=1`):

```
Ignored error pattern #(Inertia\\(Inertia|Response|Middleware)|Tighten\\Ziggy\\Ziggy)#
(class.notFound) in path /.../presets/inertia-react/archivos/app/* was not matched in reported errors.
[ERROR] Found 1 error
```

**El hallazgo no es del código de esta tarea.** Es una regla de silencio de `phpstan.neon`
(líneas 117-120) que pertenece al preset `inertia-react` del scaffold y no tiene relación con el
registro de actividades de tratamiento. El código nuevo está limpio: el análisis COMPLETO del
repositorio sale `[OK] No errors` con la configuración original (registrado en `verificacion.txt`,
`tarea=final`).

## Por qué el comando de la Tarea 1 lo dispara y el de la Tarea 2 no

PHPStan decide distinto según lo que se le pase por línea de comandos:

- `vendor/phpstan/phpstan/phpstan.phar:src/File/FileFinder.php:52-71` — `onlyFiles` queda en
  `true` mientras **todos** los argumentos sean archivos; en cuanto UN argumento es un
  directorio, se recorre y `onlyFiles` queda en `false` (línea 65).
- `.../src/Analyser/Ignore/IgnoredErrorHelper.php:139-144` — un silencio con `path` sólo recibe
  `realPath` si ese `path` es un archivo real. `presets/inertia-react/archivos/app/*` es un
  patrón con comodín, no un archivo: queda **sin** `realPath`.
- `.../src/Analyser/Ignore/IgnoredErrorHelperResult.php:334-344` — un silencio sin `realPath` se
  reporta como «no casado» sólo cuando `!$onlyFiles`.

De ahí la diferencia:

| Comando | Argumentos | `onlyFiles` | Resultado |
|---|---|---|---|
| Tarea 1 | `app/Privacidad/Registro` (directorio) + un archivo | `false` | exit 1: el silencio no casado del preset se reporta |
| Tarea 2 | dos archivos | `true` | exit 0: `[OK] No errors` |
| Final | sin rutas (las del `phpstan.neon`) | `false` | exit 0: el preset se analiza entero y el patrón sí casa |

O sea: la carpeta `app/Privacidad/Registro` es lo que dispara el error. El código que hay dentro
está limpio.

## Opciones para replanificar (una línea cada una)

**(a) Cambiar el comando de la Tarea 1 para que liste los archivos en vez de la carpeta.** Ya
probado y registrado en `verificacion.txt` (`tarea=1`, exit 0, `[OK] No errors`):

```bash
./vendor/bin/phpstan analyse --memory-limit=2G --no-progress \
  app/Privacidad/Registro/Tratamiento.php app/Privacidad/Registro/BaseDeLicitud.php \
  app/Privacidad/Registro/FormatoDeDato.php app/Privacidad/Registro/GeneradorDeRegistro.php \
  app/Privacidad/Registro/RegistroEnMarkdown.php app/Console/Commands/RegistroTratamiento.php
```

**(b) Autorizar explícitamente `reportUnmatched: false` en esa entrada de `phpstan.neon`** (lo que
`revision-1.md` descarta por estar fuera del alcance del plan). Es un cambio de una sola línea,
pero cambia el comportamiento general de `ignoreErrors` y por eso no lo hago sin que el plan lo
pida.

Cualquiera de las dos deja la tarea en verde. Mientras no se elija una, la compuerta acotada de la
Tarea 1 queda en rojo por una razón que no es del código.

### Consecuencia para la compuerta de entrega

`comprobar-entrega.sh` (regla 3) marca en rojo el último bloque de cada par (tarea, comando). El
par «tarea 1 + comando con directorio» tiene su último bloque en `exit=1`, así que la compuerta
lo seguirá señalando aunque el plan cambie. **No hay forma de retirar una marca vieja**: la salida
no se borra (queda en `verificacion.txt` como evidencia). Por eso conviene **(b)**: si el plan
autoriza el `reportUnmatched: false`, el comando ORIGINAL vuelve a salir en verde y su par queda
en 0. Con la opción **(a)** el par viejo quedaría en rojo para siempre y habría que replanificar
con la Tarea 1 sin ese comando.

Estado actual de la compuerta (`bash comprobar-entrega.sh` sobre este plan): **un único motivo**,
el de arriba. Todo lo demás —tareas 1 y 2 en verde, escáneres en 0, nada sin commitear— pasa.

## Nota de entorno (no es del plan)

El `.env` de este worktree está **vacío** (0 bytes), como estaba antes de esta ronda: la clave de
aplicación no existe ahí y la suite que cifra (`tests/Feature/EncryptedSeguroTest.php`) falla con
`MissingAppKeyException` si no se exporta. Por eso los comandos de `pest` de esta ronda se
corrrieron con `APP_KEY` exportada en el entorno (clave efímera, fuera del repo). El comando
**literal** del plan queda en `verificacion.txt`; la clave no aparece en ningún archivo del
proyecto. El `.env` quedó como estaba: vacío.
