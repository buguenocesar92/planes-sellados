# Bloqueo parcial: verificación 2 de la Tarea 1

La convivencia está resuelta: `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador` corre
entero en un proceso, **sin `FatalException`** (commit e68a2d5). Pero sale con código 1 por **un** test
preexistente, ajeno a este plan:

```
⨯ it rechaza cada IR inválido con el código esperado with ('relations_objeto.json', 'esquema')
  Expecting [] not to be [].
  at tests/Generador/Importador/ValidadorIrTest.php:24
```

- **Es preexistente.** Lo reproduje en un worktree temporal limpio en `HEAD` 949302e (antes de cualquier
  cambio de este plan), corriendo solo `tests/Generador/Importador/ValidadorIrTest.php`: falla igual, mismo caso.
  También falla corriendo ese archivo solo en la rama actual, así que no depende del orden ni de la convivencia.
- **Causa:** `ValidadorIr` devuelve cero errores para `tests/Generador/fixtures/ir/invalidos/relations_objeto.json`,
  que el corpus marca como inválido con código `esquema`.
- **Por qué no lo arreglé:** exige tocar el validador (`generador/`), y el plan pone fuera de alcance «cualquier
  cambio en emisores, validadores o comandos» y prohíbe tocar `generador/`.

Hace falta un plan aparte para el validador (o para el fixture, si el corpus está mal). El resto de las
verificaciones de la Tarea 1 (3, 4 y 5) y las de la Tarea 2 salieron con código 0.

Los 230 warnings de la corrida son `file_get_contents(.env)`: el worktree no tiene `.env`. No son fallos.
