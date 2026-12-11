# inventario-graneros — responsable de la sala solo en memoria (dev-68)

- Rama: `bugfix/dev-68-responsable-en-memoria`, empujada a `muni-graneros/inventario-graneros` con HEAD `42ce20a`.
- Base del plan: `0023667`, sobre `develop` @ `1c9b446`.
- Constructor: MiniMax (MiniMax-M3), tareas 1 a 4. Murió por un 429 mientras esperaba cupo para la suite final;
  el cierre `final` lo corrió el relevo con verificar.sh.
- Revisión: Codex APROBADO provisional (revisión 2) y Claude Opus APROBADO al confirmar (revisión 3).
- Verificación final: vitest `resources/js/terreno` con 49 archivos y 659 pruebas en verde, `npx tsc --noEmit` con 0,
  red-team-fuzzer 0 ALTO / 0 MEDIO, universal-pattern-detector con 0.
- PR: sin abrir (lo abre César o quien coordine).

## PR propuesto

**Título:** El responsable de la sala deja de guardarse en el teléfono (Ley 21.719)

**Cuerpo:**

```markdown
## Qué cambia

El «Responsable de la sala» de la ronda de terreno es el nombre de un tercero que la persona escribe para ubicarse.
Hasta ahora quedaba escrito en el teléfono, en IndexedDB (`terreno-inventario-{id}`, almacén `estado`, clave `ronda`),
y sobrevivía a recargas y a cierres de sesión. Por minimización (Ley 21.719):

- **Se persiste solo `direccionId` y `recintoId`.** `rondaParaGuardar` arma el objeto a guardar por lista blanca
  (`ronda.ts`). La cola sin conexión sigue teniendo lo que necesita.
- **El responsable vive solo en la memoria de la página** (`responsableEnMemoria.ts`): una variable de módulo con un
  único registro atado a `userId` y `recintoId`. No usa localStorage, sessionStorage, IndexedDB, cookies, URL ni
  `history.state`. Sobrevive al paso Captura ↔ Escanear (Inertia no recarga) y se pierde al recargar.
- **Se olvida al cerrar sesión:** `salir()` lo vacía antes de borrar las bases, porque la visita Inertia de salida no
  garantiza una recarga completa en un aparato que se presta.
- **La ronda vieja se limpia sola:** `depurarRondaGuardada` quita todo campo que no sea dirección o recinto al leerla
  y la reescribe sin el responsable, aunque no haya bootstrap con que validarla. Si no se puede rescatar, se borra.
- La etiqueta pasa a «Responsable de la sala (no se guarda)» y se corrigen los comentarios que decían que el dato
  quedaba en el teléfono. Entrada en `CHANGELOG.md` bajo «Sin publicar».

No cambia: backend, API, Data classes, tipos generados ni la cola de mutaciones (que nunca llevó el responsable).

## Verificación

- `npx vitest run resources/js/terreno`: 49 archivos y 659 pruebas en verde. Hay tests nuevos de `ronda`,
  `responsableEnMemoria`, `useInventarioLocal` y `EncabezadoInventario` (persistencia, migración, memoria por
  usuario y sala, cierre de sesión).
- `npx tsc --noEmit`: 0. El `types:check` completo lo corre el CI, porque el worktree no tiene `vendor/`.
- red-team-fuzzer y universal-pattern-detector: sin hallazgos altos.

## Riesgo pendiente (decisión de César)

Quien no vuelva a abrir Inventario ni Captura conserva su ronda vieja, con el responsable, hasta cerrar sesión, cuando
se borran todas las bases del teléfono. Una migración al arrancar la app quedó fuera de alcance a propósito.
```
