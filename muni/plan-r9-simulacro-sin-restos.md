# Plan

Que el simulacro de restauración del respaldo nunca deje una copia de la base de producción en un contenedor huérfano,
aunque el proceso muera por SIGKILL, falta de memoria o reinicio (hallazgo B-1 de la auditoría R9, Ley 21.719:
minimización).

## Diagnóstico

- `tools/respaldos/simulacro-restauracion.sh:25-26` define `BD` (nombre único por corrida) y
  `ETIQUETA="cl.graneros.seguridad.simulacro-respaldo"`; `:85-88` crea la base efímera con `--label "${ETIQUETA}=1"`,
  sin red y con root sin contraseña.
- La única limpieza es `limpiar()` en la trampa `EXIT` (`:43-53`), que solo borra el contenedor de ESTA corrida
  (`docker rm -f -v "$BD"`). Si el proceso muere sin correr la trampa, el contenedor queda con los datos en claro y
  la siguiente corrida no lo ve.
- `deploy/simulacro-respaldo/simulacro-respaldo.service` no tiene `ExecStopPost`.
- `docs/RESPALDOS.md:~112` solo describe revisar a mano con `docker ps -a --filter label=...`.
- Tests: `tests/js/simulacro-restauracion.test.js` con un `docker` falso en el PATH que anota cada llamada en
  `$LLAMADAS` (patrón a seguir). El test `sin .env (fuera del checkout de producción) no llama a docker` (`:126`)
  obliga a que la barrida vaya DESPUÉS de las guardas de `.env`/root.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una línea de limpieza en un guion de shell y una directiva systemd.

## Tarea 1

Barrer restos de corridas anteriores y limpiar también desde systemd.

- En `simulacro-restauracion.sh`, después de las guardas (`.env`, root) y antes de crear nada (antes de
  `ETAPA=memoria`), con `ETAPA=restos`: listar `docker ps -aq --filter "label=${ETIQUETA}"` y, si hay alguno, borrarlos
  con `docker rm -f -v` y escribir en stderr cuántos se borraron (solo el número, sin nombres de tablas ni datos).
  Si el borrado falla, el simulacro aborta (exit 1, etapa `restos`) antes de crear la base nueva.
- En `deploy/simulacro-respaldo/simulacro-respaldo.service`: `ExecStopPost=` que hace la misma barrida por etiqueta
  (con `/bin/sh -c '... | xargs -r docker rm -f -v'`), sin depender de que el guion haya corrido su trampa.
- `docs/RESPALDOS.md`: una o dos líneas que digan que cada corrida y el `ExecStopPost` barren los restos por etiqueta.
- Tests nuevos en `tests/js/simulacro-restauracion.test.js` (mismo `docker` falso; amplía el `case` para contestar
  `ps -aq --filter label=cl.graneros.seguridad.simulacro-respaldo` con un id de resto cuando una variable del test lo pida):
  1. `borra los restos de una corrida anterior antes de crear la base nueva`: con un resto presente, en `$LLAMADAS`
     aparece `rm -f -v <id-del-resto>` ANTES de la línea `run -d`.
  2. `sin restos no borra nada extra`: sin restos, el único `rm` es el de la base de esta corrida.
  3. `si no puede borrar un resto, aborta sin crear la base`: el `rm` del resto falla → exit 1, no hay `run -d`, y el
     informe registrado lleva `"etapa_fallida":"restos"`.
  4. `la unidad systemd barre por etiqueta al detenerse`: lee el `.service` y exige un `ExecStopPost=` que contenga
     `label=cl.graneros.seguridad.simulacro-respaldo` y `rm -f -v`.
  - El test existente `sin .env ... no llama a docker` debe seguir verde.

Verificación:

```bash
bash "$S/verificar.sh" simulacro-sin-restos 1 --rojo 'node --test tests/js/simulacro-restauracion.test.js'
bash "$S/verificar.sh" simulacro-sin-restos 1 'node --test tests/js/simulacro-restauracion.test.js'
bash "$S/verificar.sh" simulacro-sin-restos 1 'bash -n tools/respaldos/simulacro-restauracion.sh'
```

Commit: `fix(respaldos): el simulacro barre los restos de corridas anteriores y systemd limpia al detenerse`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" simulacro-sin-restos final '<comando>'`:

```bash
node --test tests/js/*.test.js
shellcheck tools/respaldos/simulacro-restauracion.sh
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Si `shellcheck` no está instalado, dilo en `reporte.md` y omítelo. Una línea al CHANGELOG.

## Fuera de alcance

- Cambiar cómo se restaura, cuenta o registra el simulacro.
- Sacar del índice los `verificacion.txt` de `.superpowers/` (B-2: práctica previa del repo, decisión aparte).
- Instalar la unidad en el servidor.

PLAN_LISTO
