# Reporte — ronda 2 (cierres-endurecimiento)

## Qué pedía la revisión 1

`revision-1.md` fue una revisión de compuertas mecánicas, con dos motivos:
faltaban los dos escáneres con salida 0 y había trabajo sin commitear (la
tarea 5 estaba implementada y en verde, pero sin commit).

## Qué se hizo en esta ronda

1. **Tarea 5 commiteada** (`36d7655`): profundidad máxima alineada en 127
   contenedores anidados en los tres runtimes. Rust no cambió (su tope ya
   era el de `serde_json`); JS baja `MAX_DEPTH` a 127 y PHP baja
   `Machine::MAX_DEPTH` a 127 con `json_decode`/`json_encode` en 128, porque
   ese parámetro cuenta la raíz un nivel más. Se actualizan la Enmienda 1 del
   spec, la descripción del JSON Schema y los tests que la citan.
2. **Verificación final corrida** con los dos escáneres dentro de la misma
   cadena: `red-team-fuzzer .` (0 ALTO, 0 MEDIO) y
   `universal-pattern-detector --with-semgrep .` (0 ALTO, 0 MEDIO, 7 BAJO),
   ambos con salida 0.
3. **Árbol de trabajo limpio**: todo commiteado, nada a medias.

Las tareas 1 a 4 ya estaban commiteadas en la ronda anterior
(`077a25c`, `95b22fa`, `6cccdc7`, `9f5d98a`) y no se tocaron.

## Desviación del comando final (importante para el revisor)

El plan escribe el comando final con `node --test test/`. **Ese comando no
corre en Node**: un directorio explícito no se recorre, el runner lo importa
como módulo y falla con `Cannot find module .../test`. Se reprodujo en un
directorio vacío con un solo archivo de test, en las cuatro versiones de Node
instaladas (v22.23.1, v22.23.2, v22.23.4 y v24.22.0): es comportamiento de
Node, no del repo.

La corrida con el comando literal falló y quedó registrada en
`verificacion.txt` (salida íntegra, markers retirados con `VERIFICAR-RETIRADO`
y la razón escrita al lado). La corrida que quedó en verde usa el conjunto
de archivos equivalente —todos los `.mjs` de `test/`, que es lo que un
recorrido correcto habría ejecutado— con `node --test test/*.mjs`: 72 tests,
0 fallos. La tarea 4 del plan ya usaba esa misma forma.

## Compuertas

`comprobar-entrega.sh` sale 0, sin motivos: las cinco tareas con verificación
en verde, los dos escáneres con salida 0 y nada sin commitear.

## Lo que no cambió (fuera de alcance)

`data-py/`, `packages/hefesto-php/src/Declarativo/`,
`packages/hefesto-astro-ui/`, `.github/workflows/`, `hefesto-cotizador` y el
`composer.json` raíz: intactos.

## Nota sobre la cobertura de los escáneres

`universal-pattern-detector` solo lee `.php/.ts/.js/.jsx/.tsx/.py/.go/.rs`
(`EXTENSIONES_SOPORTADAS`): los `.mjs` del MCP quedan fuera, y el detector lo
dice cuando se le pasa uno (`0 archivos analizados`). `red-team-fuzzer` sí los
cubre: en la corrida final analyzed los 25 archivos cambiados de la rama. Los
7 BAJO que reporta el detector (métodos extensos, listas largas de parámetros)
son de umbral, no bloquean, y no se corrigieron porque el plan decidió
explícitamente que estas correcciones no ameritan un patrón de diseño.
