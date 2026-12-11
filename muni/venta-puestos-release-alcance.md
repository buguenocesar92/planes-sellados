# venta-puestos — alcance del release develop → main (2026-12-06)

Último despliegue exitoso a producción: `d7d629d8` (CI/CD, 27-nov 09:38 UTC). El intento sobre `main` 580e9879 del 4-dic terminó en **failure** y el del 2-dic fue cancelado. Producción sigue en `d7d629d8`, así que el release lleva todo lo de abajo.

**Ningún PR del alcance toca `firestore.rules`, `storage.rules` ni índices.** El pipeline igual publica las reglas (`deploy --only hosting,firestore:rules`), y por eso choca con el 403 (tarea E de César). Las reglas que se publicarían son las mismas que ya están en producción.

| PR | Título | Zonas | Riesgo |
|---|---|---|---|
| #168 | test: reloj fijo en gestionFormulariosFaltantes | solo test | nulo |
| #170 | los tramos abiertos cuentan como precio configurado | functions + front | medio: cambia el cálculo de precio configurado |
| #171 | los modales del panel son diálogos accesibles | front | bajo: foco y teclado en modales |
| #172 | no se puede borrar una feria con historia | functions + front | bajo-medio: bloquea un borrado que antes se permitía |
| #173 | las sesiones de venta se acotan a la feria | front | medio: cambia el filtrado de sesiones de venta |
| #174 | la bitácora del municipio se lee por callable | front | medio: la lectura de la bitácora depende de una callable desplegada |
| #176 | tests de grilla sin carrera con topes_sector | functions (tests) | nulo |
| #169 | resumen público recalculado una vez por venta; el programado no relee ferias sin cambios | functions | medio: rendimiento y frescura del resumen público |
| #88 | bump actions/setup-java | CI | nulo en producción |
| #90 | firebase 13.3 en /seed | seed | nulo en producción |
| #138 | dependencias menores de app | deps app | bajo |
| #175 | todas las callables exigen la revocación de sesión | functions | **alto si falla**: una sesión revocada o un reloj raro podría rechazar callables legítimas; base del cierre remoto |
| #178 | reglas de CI en 6 fragmentos | CI | nulo en producción |
| #180 | firebase 13.4, rules-unit-testing 6 y menores | functions + deps | medio: salto de versión del SDK |
| #184 | documentación al día | docs | nulo |
| #186 | despliegue y workflows manuales en ubuntu-latest (fuera del Xeon) | CI | **medio: es el primer despliegue con el runner nuevo** |
| #188 | textos de Ley 19.628 y 21.719 con su fecha | front | bajo: solo textos |
| #165 | puestos extra siempre con precio, autor y motivo, creados solo por la función | functions + front | **medio-alto**: cambia quién crea los puestos extra (39 archivos) |
| #185 | chart.js 4.6.2 | deps app | bajo |
| #190 | jsdom 31.0.1 (tests) | deps de test | nulo |
| nuevo | vp-sesion-fiscalizador: sesión del inspector hasta las 23:59 y cierre remoto | functions + front | sensible; pendiente de construcción y revisión de agy |
| nuevo | vp-fiscalizacion-muniui: piel muni-ui en la PWA de fiscalización | front | bajo; plan en redacción |

## Para decidir (César)

- **Va todo junto o se separa:** la sesión del fiscalizador necesita functions (`adminGuardarUsuario`) y se apoya en #175. Separarla del resto exige un release a medida desde `d7d629d8`, más costoso y riesgoso que llevar todo.
- **Bloqueo:** sin la tarea E (Firebase Rules Admin a la cuenta de servicio) el pipeline no publica nada.
- **Falla del 4-dic, confirmada:** todos los tests pasaron y solo cayó el paso «Desplegar en Firebase (hosting + reglas)», con `firebaserules.googleapis.com … :test` → HTTP 403. Es el mismo bloqueo de la tarea E, así que el runner nuevo (#186) ya llegó hasta el despliegue.
