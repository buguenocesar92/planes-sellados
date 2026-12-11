# venta-puestos — vp-bitacora (bitácora consultable)

Rama `feature/claude-vp-bitacora-20261106` · worktree `~/Dev/muni/.worktrees/vp-bitacora-20261106`
· base `12d0984` · plan `.superpowers/minimax/vp-bitacora/plan.md` (sellado por Codex, v3).

**Revisión del arquitecto: APROBADO** (Codex, ronda 5, salida 0). Sin pendientes en la cola
de provisionales.

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | Catálogo puro de tipos de evento, compartido con las funciones | `510d9be` |
| 2 | Núcleo puro de la bitácora (permisos por municipio, filtros, proyecciones) y 7 índices compuestos | `fca03d9` |
| 3 | Handlers `bitacoraConsultar` y `bitacoraExportar`, marca `origen: "funcion"` | `0adb1d1` |
| 4 | Pipeline (índices opcionales, bandera `PUBLIC_FUNCIONES_ACTIVAS`), `docs/bitacora.md`, test de reglas | `2e2fe78` |
| 5 | Pantalla: cliente único de funciones callable, filtros, cursor, exportación y verificación en navegador | `d79bb5e` |
| ajustes | Contrato `docs`, exportador legado apagado con la bandera, clave inválida literal, una llamada a la vez, ids de ruta válidos, cursor sin páginas inventadas | `7c86de7`, `c2e8581`, `327b426`, `27c54bc`, `f0a83ed`, `09916cf`, `4b411e3`, `f013431` |

## Verificación (en `verificacion.txt`)

- Unitarios de la app: **1.921 en verde** (222 archivos).
- Unitarios de funciones: **73**; integración contra el emulador: **39**.
- Reglas: la suite completa da **IDENTICAS** contra la base `12d0984` (83 fallos heredados en
  ambos, ninguno nuevo); las reglas de este slug: **16/16**.
- Build: 8 páginas; `red-team-fuzzer`: 0 ALTO / 0 MEDIO; `universal-pattern-detector
  --with-semgrep`: 0 ALTO / 0 MEDIO.
- `git diff --check` sin salida; diff del árbol de trabajo: 0 bytes.
- Navegador: axe sin violaciones, foco visible, 0 errores de consola (capturas en
  `/tmp/claude-1000/vp-bitacora/capturas/`).

## Lo que quedó fuera de alcance

- Publicar índices o funciones, y activar Blaze y las banderas en producción (sigue apagado:
  la lista de los últimos 500 funciona igual).
- Asignar el permiso `historial` a los administradores que ya existían: es una operación de
  datos y queda avisada en `docs/bitacora.md`.
- Migrar las escrituras del navegador a funciones, cerrar el `create` de `historial`, retirar
  `useHistorial`/`obtenerHistorialCompleto` y emitir los cuatro tipos reservados al servidor.
- Hash encadenado: evaluado y descartado (el motivo, en `docs/bitacora.md`).
