# Plan asistente-proveedor-conexion — el proveedor reconoce la falta de conexión por tipo, no por nombre

Repo hefesto-scaffold (Hefesto) · worktree `~/ai-worktrees/hefesto-r8-asistente-ia` · rama
`feature/r8-asistente-ia-spec` (sobre c3f69ae; carril `r8-asistente-ia-superficies` aprobado). Hallazgo del
arquitecto y del revisor (observación 2 de `r8-asistente-ia-superficies/revision-1.md`).

Reglas: TDD; los tests ya están escritos y commiteados por el arquitecto y **no se modifican**. Commit con
`git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, en español, sin atribución a IA.
Nunca push/PR. No leer `.env`. Ninguna llamada real a la red. No tocar `~/.claude/skills/`.

```bash
V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
P='php -d memory_limit=1G ./vendor/bin/pest'
```

## Diagnóstico

- Error del arquitecto en el plan anterior: el test de frontera
  (`tests/Feature/Asistente/ActorDeCualquierGuardTest.php`, «el dominio del asistente no conoce ninguna superficie…»)
  prohibía `Illuminate\Http\` entero, y eso incluye el **cliente** HTTP (`Illuminate\Http\Client`), que no es una
  superficie. Ya está corregido en el test: ahora prohíbe `Illuminate\Http\Request`.
- Para pasar ese test, `app/Asistente/Proveedores/ProveedorAnthropic.php:74-84` dejó de importar
  `Illuminate\Http\Client\ConnectionException` y pasó a `catch (\Throwable $e)` reconociendo la excepción con
  `str_ends_with($e::class, 'ConnectionException')`: cualquier excepción ajena con ese sufijo (de Redis, de la base,
  de un paquete) se convierte en «el proveedor no respondió» y tapa un error real.
- La rama «sin conexión» no tenía test (`tests/Feature/Asistente/ProveedorAnthropicTest.php:33-123`).
- Rojo esperado: `$P tests/Feature/Asistente/ProveedorSinConexionTest.php` → 2 fallan («una excepción ajena…» y
  «no reconoce excepciones por el nombre…»), 1 pasa («sin conexión…», que fija el comportamiento que se conserva).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es volver a un `catch` por tipo; un arreglo de causa no es un patrón.

## Tarea 1 — `catch` por tipo

Archivo `app/Asistente/Proveedores/ProveedorAnthropic.php`: volver a importar
`Illuminate\Http\Client\ConnectionException` y dejar `catch (ConnectionException)` que lanza
`ProveedorNoDisponible('El proveedor de lenguaje no respondió.')` (sin el mensaje original: puede traer host o IP).
Quitar el `catch (\Throwable)` y el `str_ends_with`. Nada más cambia.

Verificación:
```bash
bash $V asistente-proveedor-conexion 1 --rojo "$P tests/Feature/Asistente/ProveedorSinConexionTest.php"
bash $V asistente-proveedor-conexion 1 "$P tests/Feature/Asistente/ProveedorSinConexionTest.php tests/Feature/Asistente/ProveedorAnthropicTest.php tests/Feature/Asistente/ActorDeCualquierGuardTest.php"
```
Esperado: rojo (2 fallan); después 0 failed.

## Verificación final

```bash
bash $V asistente-proveedor-conexion final "$P tests/Feature/Asistente"
bash $V asistente-proveedor-conexion final "~/bin/carga-segura asis-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"
bash $V asistente-proveedor-conexion final "./vendor/bin/pint --test app tests/Feature/Asistente tests/Fixtures/Asistente"
bash $V asistente-proveedor-conexion final "red-team-fuzzer ."
bash $V asistente-proveedor-conexion final "universal-pattern-detector --with-semgrep ."
```
Todos exit 0.

## Fuera de alcance

- Cualquier otro cambio del asistente, rutas, pantallas, dependencias. Push/PR/merge.

PLAN_LISTO
