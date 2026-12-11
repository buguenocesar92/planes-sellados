# Anexo: este carril (r2) no se puede cerrar y por qué

Lane: `legal-vigencia-2027-r2` · repo: `hefesto-studio-docker` · fecha: 11-dic-2026

La revisión real de este carril (ronda 3, compuertas mecánicas) volvió **CAMBIOS** con el motivo:

> No hay cambios desde la base a4ef8b0b19fbdd1c62f028e7c6ecfee3b4cd4436: nada que revisar.

Y aunque la base se corrigiera, r2 seguiría sin poder cerrarse, por tres motivos que no dependen de la base:

1. **Un bloque rojo que no se puede anular.** `verificacion.txt` es de solo anexar y la compuerta de entrega exige que
   el último bloque rojo=0 de cada comando haya salido con 0. Este carril registró
   `git diff --name-only f0e9596 a4ef8b0 | xargs semgrep scan … --config p/javascript --config p/html` con salida 123:
   `p/html` es una configuración que no existe en el registro de semgrep (HTTP 404 al descargarla). El comando no
   puede volver a salir con 0, así que el par (final, ese comando) queda en rojo para siempre.
2. **La base sellada era el propio merge revisado.** `base.txt` quedó en `a4ef8b0`, que es el commit del PR #12, así
   que el diff que la revisión debía ver estaba vacío. La base correcta es `f0e9596` (`a4ef8b0^1`).
3. **El escáner de olores no puede analizar este diff.** `universal-pattern-detector` solo acepta
   `.php .ts .js .jsx .tsx .py .go .rs`; los 7 archivos del PR #12 son `.html`, `.json` y `.mjs`, así que con
   `--base f0e9596` su alcance es de 0 archivos. Codex lo objetó en las rondas 1 y 2 de este carril.

Por eso la skill manda rehacer el carril con otro slug y evidencia desde cero, y ese slug es **`legal-vigencia-2027-r3`**:
plan corregido (base `f0e9596`, alcance real del escáner de olores, marcador de datos de cliente), evidencia rehecha con
`verificar.sh` desde el primer bloque, y revisión el 11-dic-2026 con **VEREDICTO: APROBADO** de Codex (ronda 1,
revisor `codex`).

El `verificacion.txt` de este carril no se toca, no se archiva y no se copia. Queda como está, con su ronda 3 en
CAMBIOS, como registro de por qué este carril no se pudo cerrar.
