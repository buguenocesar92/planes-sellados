# hefesto-scaffold · traductor-ingesta (E1, carril 6a) — aprobado 1-dic-2026

Rama `feature/traductor-e1` (local, sin push). Commits de código `bdb2f4e8`, `65edb1c6`, `3edfc533`, `4924a88f`,
`2f7a389e`, `310be1a1`, `22926ee4`, `3cfaa9a2`.
Constructor: Opus headless. Revisó Codex (5 revisiones; la quinta aprueba). Una sola casa revisó; plan y
ampliaciones sellados sin crítica externa (DeepSeek sin saldo).

## Qué quedó
- `generador/Traductor/Ingesta/`: `DetectorDeLicencia` (archivo de licencia, `package.json`, `composer.json`,
  `pyproject.toml`), `CommitDelOrigen` (lee `HEAD` por archivos, sin ejecutar git), `CompuertaDeIngesta` (12 reglas),
  `RutaLocal`, `ErrorDeIngesta`.
- `scaffold traducir ingerir <origen> --slug=<s> [--autorizacion=<archivo>] [--json]`: escribe siempre
  `traducciones/<slug>/ingesta/salida/informe-ingesta.json` (sin el declarante ni el texto aceptado) y sale con 0
  solo si el estado es `listo`.
- `docs/traductor/ingesta.md`.

## Qué bloquea
- Sin autorización `autorizacion-origen-v1` válida para esa ruta y ese commit: `bloqueado`.
- GPL, AGPL, LGPL o licencia desconocida sin decisión registrada: `bloqueado_licencia`.
- Sin licencia y sin declaración de titularidad: `bloqueado`.
- Licencia permisiva que no coincide con la declarada: `bloqueado`.

## Lo que encontró el revisor (todo corregido)
1. Enlaces simbólicos en componentes intermedios de `.git` permitían leer un commit de fuera del origen.
2. `--autorizacion` aceptaba un enlace simbólico (el plan pedía archivo regular; el constructor lo había relajado).
3. `is_dir()`/`is_file()` sobre rutas con esquema (`http://`, `ftp://`, `phar://`, `php://`, `data:`): podían
   pasar por envoltorios de flujo. Ahora `RutaLocal` las rechaza antes de tocar el sistema de archivos, también en
   `SCAFFOLD_TRADUCCIONES_DIR`; lo prueba un envoltorio de prueba que exige cero invocaciones.
4. `license = { file = … }` de `pyproject.toml` se ignoraba aunque estuviera incompleta o con más campos.
5. Tests que faltaban (informe con commit ilegible, serialización exacta, raíz por omisión, prohibición de red).

## Errores míos
- El test de arquitectura traía cadenas como `'shell_exec($x);'` y `red-team-fuzzer` las marcó como 5 ALTO: una
  ronda perdida. Lección que ya tenía anotada y no apliqué.
- Dos datasets de Pest con clausuras, corregidos antes de sellar.

## Evidencia (cifras del constructor)
Ingesta: 150+ tests en verde. Suite `Generador`, PHPStan, Pint, los dos escáneres (0 ALTO, 0 MEDIO) y los chequeos
de texto y git con salida 0 en la última ronda. Registro sin `CARGA_MAX` ni marcas retiradas; un rojo inválido en
la tarea 3 de la ronda 1 (error de sintaxis), seguido del válido.

## Límites declarados y pendiente
- Solo orígenes en directorio local. Repositorios remotos y dominios: fuera.
- No detecta cambios sin commitear en el origen. No mira subdirectorios ni dependencias.
- Un archivo de licencia GPL solo da la familia (`GPL`, `AGPL`, `LGPL`), sin versión.
- `hefesto-data traducir-leer` todavía lee sin pasar por la compuerta: lo impondrá el orquestador (carril 6b).
- No existe el flujo para crear la autorización; el texto de la declaración de titularidad espera a César.
- El constructor copió `.env.example` a `.env` en la ronda 1 (borrado en la 2, sin leerlo).
- El revisor no ejecutó el código.
