# Reporte del constructor — eliminar-feria

Rama `bugfix/claude-eliminar-feria-20261127`. Las cuatro tareas del plan están construidas con el código de
referencia del plan, sin desviaciones, y con commit local por tarea. Sin push ni merge.

| Tarea | Commit | Rojo | Verde |
|---|---|---|---|
| 1 — callable `adminEliminarFeria` | d0fc6d93 | unitarios de funciones 3 fallos (`adminEliminarFeria` indefinida) + archivo que no carga; `indexFunciones` 2 fallos | funciones 457/457, `indexFunciones` 6/6, integración 21/21 |
| 2 — reglas niegan el borrado | bc96c4f3 | `eliminarFeria.rules` 3 de 4 («Expected request to fail, but it succeeded») | 6 archivos de reglas, 155/155 |
| 3 — panel | bf29caa1 | `gestionFeriasEliminar` 8/8 en rojo y `gestionFeriasNormas` (4 `confirm(`) | 9 archivos, 74/74 |
| 4 — documentación | 82ba6f05 | (sin test rojo: solo documentos) | 4 archivos, 69/69, y los tres `grep` |

## Verificación final

- `npm run test:unit`: **rojo, exit 1** — 1 archivo fallido de 550 (2 tests de 6138):
  `app/tests/unit/gestionFormulariosFaltantes.test.jsx`. Es el ÚNICO archivo en rojo y es el que el anexo del
  coordinador anuncia (fecha fija vencida en develop; lo arregla el carril test-fecha). Este plan no lo toca.
- Unitarios de funciones 457/457; `copiarCompartido --verificar` sin diferencias; `npm run build` completo;
  reglas 155/155; integración 21/21.
- `red-team-fuzzer`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep`: exit 0, 31 hallazgos, todos BAJO
  (0 ALTO, 0 MEDIO). Dos caen en archivos de este plan: `app/functions/src/ferias/eliminarFeria.js:21` y
  `app/src/components/GestionFerias.jsx:1`; no se corrigieron (nivel BAJO, código de referencia del plan).
- `git status --short`: limpio. El diff contra 83a742a5 toca solo los archivos de la lista del plan.

## Notas

- Sin libfaketime en el host: las suites con emulador corrieron con el reloj real (18:46–19:05 UTC, fuera de
  la ventana 03:00–04:00 UTC).
- El revisor automático de seguridad (hook) marcó en el panel que el código de autorización del admin no se
  verifica en el servidor. No se cambió: el plan lo deja en «Fuera de alcance»; la autorización real es
  permiso + MFA + App Check en la función.
- En `docs/deploy-produccion.md` §16 añadí una frase que el plan no dicta literalmente: que las reglas no dejan
  reutilizar el id de una feria mientras quede su rastro de tarifas (lo que fija `rf04Tarifas.rules.test.js`).
- La verificación visual en navegador (claro/oscuro, móvil) no se hizo: el plan la deja para el cierre de rama.
