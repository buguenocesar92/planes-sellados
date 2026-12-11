# Reporte u5-busqueda-teclado

Tareas 1–4 construidas con TDD (rojo registrado con `--rojo`, verde después), un commit por tarea + uno de ajuste
(tipos PHPStan y formato Pint). Verificación final: PostgreSQL y MariaDB (63 tests del carril), suite Feature+Unit en
MariaDB (930 pasan, 26 omitidos, 1 riesgoso), `node --test` (13), PHPStan nivel 8 sin errores, Pint limpio.

Desviaciones del plan:
- `public/js/package.json` (`{"type":"commonjs"}`): el `package.json` raíz es `"type":"module"` y Node trataba
  `atajos.js` como ESM, sin `module.exports`. Sin ese archivo las 13 pruebas de JS no cargan.
- `node --test tests/js/` (directorio) falla en Node 22: se usa `node --test tests/js/atajos.test.cjs`.
- Pint reformateó `BusquedaGlobalDeRecursosTest.php` (solo formato; el comportamiento del test es el literal):
  `class-string<Resource>` quedó `class-string<resource>`. Lo demás de los seis tests de PHP y el de JS es
  literal del plan, byte a byte.
- `UserResource::onlyUsers()` (privado) convierte la colección de Filament a `list<User>` para PHPStan nivel 8.
- Lo de UI (capturas claro/oscuro, escritorio/móvil, teclado) no se verificó en navegador: la plan lo deja para la
  parada con César antes de integrar. Solo hay pruebas de servidor y de JS.

Segunda corrida (revisión del árbol tal como quedó, más el ajuste de CSS): el bloque `/* Hoja de atajos */` no traía
el `@media (prefers-reduced-motion: reduce)` que pide la Tarea 4 del plan; se agregó como garantía explícita (ninguna
de sus reglas tiene transición, así que hoy no apaga nada: deja constancia de que la hoja no gana movimiento y de que
el diálogo del kit, que sí anima, se apaga solo). Con eso: 63/63 del carril en PostgreSQL y en MariaDB, suite
Feature+Unit en MariaDB con 930 pasan / 26 omitidos / 1 riesgoso, `node --test` 13/13, PHPStan nivel 8 sin errores y
Pint limpio en 26 archivos.

Escáneres (revisión 1): `red-team-fuzzer .` salida 0 (0 ALTO, 0 MEDIO); `universal-pattern-detector --with-semgrep` por
archivo cambiado, salida 0. Único BAJO: `AdminPanelProvider::panel()` largo (229 líneas), preexistente y sin patrón que el plan
justifique; se anota y no se sigue.

