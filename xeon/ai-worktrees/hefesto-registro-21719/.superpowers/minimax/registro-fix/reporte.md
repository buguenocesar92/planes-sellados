# Reporte — registro-fix · destino de `--salida` ocupado

Rama `feature/registro-21719` (worktree `~/ai-worktrees/hefesto-registro-21719`), sobre `9412b6e`. Entidad:
Hefesto. Nada municipal.

Carril de corrección sobre el comando ya aprobado: el contrato con el carril `graduar` (claves del JSON, nombres
de archivo, códigos de salida existentes) **no cambia**.

## Qué se cambió

Un archivo de código y uno de test:

| Archivo | Qué es |
|---|---|
| `app/Console/Commands/RegistroTratamiento.php` | La comprobación previa del destino, antes de crear carpetas o escribir |
| `tests/Feature/RegistroTratamientoSalidaOcupadaTest.php` | Adjunto de copia literal del plan (9 casos) |

El arreglo es de **causa**, no un patrón: `escribe()` pregunta **antes** de tocar el disco si alguno de los
destinos de la corrida no sirve. Si no sirve:

- un mensaje por `$this->error()` en español, con la ruta **relativa a `base_path()`** (como la escribió quien
  invocó), y
- `return false` → `Command::INVALID` (2), el mismo código de toda salida inutilizable (ruta absoluta, `..`,
  enlace simbólico, `--formato=md` con `.json`).

El disco queda como estaba: ni carpetas nuevas, ni un formato escrito y el otro no. Con `--formato=ambos` y el
`.md` ocupado, el JSON no queda a medias.

Tres métodos nuevos, todos privados y estáticos salvo `escribe()`:

- `rutasDeDestino()` — calcula una vez los archivos que se van a escribir, por formato; los dos bloques de
  escritura los usan en vez de recalcular la ruta.
- `destinoOcupado()` — dos comprobaciones: que ningún tramo del camino de la carpeta exista y no sea carpeta
  (`file_exists()`/`is_link()`), y que ningún destino exista como directorio (`is_dir()`).
- `relativa()` — la ruta como se escribe desde la raíz del proyecto, para los mensajes.

**Sin patrón de diseño**, como decidió el arquitecto: es una comprobación previa, no hay variantes ni
acoplamiento que justifiquen un Strategy/Command.

## Verificaciones (todas con `verificar.sh`, código de salida real en `verificacion.txt`)

| Tarea | Comando | Exit |
|---|---|---|
| 1 | `pest tests/Feature/RegistroTratamientoSalidaOcupadaTest.php` (`--rojo`) | 2 — 8 failed, 1 passed |
| 1 | `pest tests/Feature/RegistroTratamientoSalidaOcupadaTest.php` | 0 (9 passed) |
| 1 | `pest ...Test ...DeFabricaTest ...SalidaTest ...SalidaSeguraTest` | 0 (31 passed) |
| 1 | `phpstan analyse --memory-limit=2G --no-progress` (completo) | 0 (`[OK] No errors`) |
| 1 | `pint --test app/Console/Commands/RegistroTratamiento.php tests/Feature/RegistroTratamientoSalidaOcupadaTest.php` | 0 (passed) |
| 1 | `cmp` del test contra el adjunto | 0 (idéntico byte a byte) |
| final | `pest` de los cinco archivos `RegistroTratamiento*` | 0 (40 passed) |
| final | `phpstan analyse --memory-limit=2G --no-progress` (completo) | 0 (`[OK] No errors`) |
| final | `pint --test app tests/Feature/RegistroTratamientoSalidaOcupadaTest.php` | 0 (passed) |
| final | `cmp` del test contra el adjunto | 0 |
| final | `test ! -e graduacion && test ! -e docs/legal` | 0 (los tests no dejan esas carpetas) |
| final | `red-team-fuzzer .` | 0 (0 ALTO, 0 MEDIO) |
| final | `universal-pattern-detector --with-semgrep .` | 0 (0 ALTO, 0 MEDIO, 2 BAJO) |

`comprobar-entrega.sh` sobre este plan: **salida 0, sin motivos**.

## Los dos BAJO que quedan, y por qué no se tocan

Los dos los reporta `universal-pattern-detector` y **ninguno lo introduce este cambio**:

1. `app/Console/Commands/RegistroTratamiento.php:39` — «Método Extenso»: `handle` tiene 51 líneas (umbral 50).
   **Preexistente**: el método no se tocó en este plan; ya medía 51 líneas antes (`git show HEAD~1`).
2. `app/Privacidad/Registro/Tratamiento.php:33` — «Lista Larga de Parámetros»: el constructor de `#[Tratamiento]`
   recibe 8 parámetros (umbral 5). Ese archivo está **explícitamente fuera de alcance** de este plan, y el
   contrato de sus ocho parámetros con nombre lo fijan los fixtures que son adjuntos de copia literal.

El plan ya decidió que la solución **no amerita patrón**; un Builder o un Command para un arreglo de causa
sería patternitis. Quedan anotados y no se siguen.

## Aclaración de historia (bcbac3d)

El commit `bcbac3d` dice «sacar del índice la evidencia de proceso (reporte y verificación)», pero su diff hace
lo contrario: **añade 231 líneas** a `.superpowers/minimax/registro-21719/verificacion.txt` (la evidencia de la
Tarea 3) y no saca nada del índice ni toca `reporte.md`. El retiro real del índice ocurrió después, en `85f3666`
(`verificacion.txt`, 573 líneas) y `f63a9f4` (`reporte.md`, 125 líneas). **No se reescribe la historia**: la
aclaración queda en esta nota y en el mensaje del commit de este plan. Estado final correcto: ninguno de los dos
archivos está en el índice.

## Commit

`77f99a4` — `registro-21719: el destino ocupado de --salida sale INVALID con mensaje`. Local, sin atribución a
IA, con `--only` sobre los dos archivos: `verificacion.txt` y `reporte.md` quedan fuera del índice (además,
`.superpowers/` está en `.gitignore`).

## Fuera de alcance, respetado

`CHANGELOG.md`, README, spec, `phpstan.neon`, `app/Privacidad/Registro/`, los tests y adjuntos ya sellados de
`registro-21719`, el carril `graduar`, `generador/`, `.github/`. Reescribir historia (bcbac3d se aclara, no se
edita). Errores de permisos, disco lleno y carreras entre la comprobación y la escritura. Cambiar mensajes o
códigos de salida existentes. Push, PR y merge: **no ejecutados** (el plan los deja fuera).

## Nota de entorno

El `.env` de este worktree está **vacío** (0 bytes) y así queda: no se tocó. Los cinco archivos de test de esta
tarea no necesitan `APP_KEY` ni base de datos —la base sólo la exige `EncryptedSeguroTest`, que no es parte de
este carril—, así que corrieron tal cual, sin claves efímeras exportadas y sin nada escrito en el repositorio.
