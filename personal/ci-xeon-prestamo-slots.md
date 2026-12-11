# ci-xeon — préstamo de slots municipales ociosos a la instancia personal (23-nov-2026)

**Estado:** aprobado y mergeado a main (PR #31, 97c4446). Desplegado en el checkout personal y el despachador personal reiniciado, sin cortar VMs. **El préstamo está APAGADO** hasta que César instale la puerta root.

## Activarlo (César, una vez, con su clave de sudo)
```
sudo CI_SLOTS_PERSONAL="4 5 6" CI_SLOTS_PRESTAMO="1 2 3" ~/Dev/scripts/ci-xeon-personal/instalar-puerta.sh
```
- Imprime la huella sha256 de `host/lanzar-vm` y `host/qemu-vm` antes de instalarlos.
- Para apagarlo: el mismo comando con `CI_SLOTS_PRESTAMO=""`.

## Cómo funciona
- La personal toma un slot municipal (1-3) solo si se cumplen todas estas condiciones:
  - el despachador municipal está vivo;
  - la municipal no tiene reserva en ese slot;
  - el slot lleva al menos 15 minutos libre (`CI_PRESTAMO_OCIOSO`=900).
- Puede tener como máximo 2 préstamos a la vez (`CI_PRESTAMO_MAX`). Si falta cualquiera de esas señales, no presta.
- Nunca se apaga una VM para devolver un slot: el préstamo termina cuando la VM prestada se apaga sola.
- `lanzar-vm` toma un candado `flock` por slot, compartido entre las dos instancias, y escribe el marcador de entidad `/run/ci-xeon/entidad-slot-N`.
- `qemu-vm` decide por ese marcador si monta la caché municipal: un slot prestado **nunca** la monta (falla cerrada).
- La personal suelta sin apagar cualquier VM de un slot prestable cuyo marcador no diga `personal`. Esto lo pidió la revisión 2 de Claude Opus: sin la guarda, la personal podía apagar una VM municipal.
- El checkout municipal (`~/Dev/scripts/ci-xeon`, una rama vieja con cambios ajenos) no se tocó. La municipal no necesita cambios: ya trata una VM ajena como «slot ocupado».

## Verificación
- 287 tests bats en verde, shellcheck limpio; `red-team-fuzzer` y `universal-pattern-detector` sin hallazgos altos ni medios.
- Revisión 1: compuerta mecánica.
- Revisión 2 (Opus): CAMBIOS, apagado de una VM municipal y comentario invertido.
- Revisión 3 (Sonnet): APROBADO.

## Riesgos residuales
- El archivo `slot-N` municipal se escribe recién después de arrancar la VM. Si en esa ventana chocan, la municipal recibe «ocupado» y reintenta. Es improbable, porque exige 15 minutos de ocio.
- Si se reinstala un `lanzar-vm` viejo, sin marcador, la personal suelta las VMs de los slots prestables sin apagarlas. Falla hacia no matar VMs.
- Antigravity (Gemini) no tenía cuota: revisó Claude.
