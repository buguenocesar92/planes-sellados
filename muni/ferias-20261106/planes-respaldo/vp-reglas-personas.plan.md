# Plan: la actualización de `personas` vuelve a exigir `fichaFeriaValida`

Worktree `/home/cesar/Dev/muni/.worktrees/vp-reglas-20261106` (rama `feature/claude-reglas-certificacion-20261106`).
Registra con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reglas-personas <N|final> [--rojo] '<cmd>'`.
Emulador: config temporal fuera del repo, puertos 8731/4731, candado `/tmp/claude-1000/emulador-vp-reglas.lock`, `JAVA_TOOL_OPTIONS=-Xmx1g`.
Commits `git commit --only -- <rutas>`, español, sin atribución a IA.

## Diagnóstico

Revisión independiente (7-nov): `app/firestore.rules` ~:1150-1155, `allow update` de `match /personas/{rutId}` (dentro de
ferias) acepta `ventaRespaldaFicha(...)` sin `fichaFeriaValida(rutId)`; `origin/main` sí la exigía. Sin ella no se
valida `origenBienFormado` ni el formato de teléfono/correo: un operador puede guardar claves arbitrarias y voluminosas
en `origen`. Error del plan anterior (Re-plan v1, Tarea 2), no del constructor.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, es una condición faltante en una regla.

## Tarea 1 — Test rojo y corrección

- Agregar a `app/tests/reglas/personasPorFeria.rules.test.js`, en el describe «regresión f13ba2a», usando los helpers y
  fixtures del archivo (ficha respaldada por una venta, como el test «una ficha con origen se actualiza cuando una venta
  la respalda»):
```js
  it("la actualización exige ficha bien formada: origen con claves extra o voluminoso se rechaza", async () => {
    // misma ficha y venta que el caso de actualización válida; como vendedor de la feria:
    // updateDoc con origen: { coleccion: "puestos", puestoId: <id de la venta>, basura: "x".repeat(100000) },
    //   actualizado: serverTimestamp(), actualizadoPor: <uid> → assertFails
    // y el mismo update con un teléfono mal formado → assertFails
    // y el update válido del caso existente sigue → assertSucceeds
  });
```
  (el constructor completa el cuerpo con los helpers reales; las tres aserciones son obligatorias).
- Rojo (`--rojo`) con el archivo de test; luego en `allow update` agregar `&& fichaFeriaValida(rutId)` (misma posición
  que en `create`), sin tocar nada más.
- Verde: archivo de test; suite completa de reglas 0 fallos; `mutacionesPresupuesto` con la holgura dentro de los pisos
  vigentes (registra la tabla).
- Commit: `fix(reglas): la actualización de la ficha vuelve a exigir forma válida`.

## Tarea 2 — Verificación final

`final`: suite de reglas completa (0 fallos), `cd app && npm run test:unit`, `red-team-fuzzer .`,
`universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

Cualquier otro cambio de reglas.

PLAN_LISTO
