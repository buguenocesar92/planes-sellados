# hefesto-scaffold · U5 búsqueda y teclado (29-nov-2026)

**Veredicto: APROBADO** en ronda 2 (ronda 1: faltaban los dos escáneres en la verificación; sin cambios de código).
Rama local `feature/u5-busqueda-teclado` (worktree `~/ai-worktrees/hefesto-u5-busqueda-teclado`, base `origin/develop`
a62d497). **Sin push ni PR.** La hoja de atajos es pantalla nueva: integración parada hasta que César la vea.

## Qué quedó
- **Ctrl/⌘+K busca de verdad**: usuarios (nombre, correo) y tours (nombre), 8 resultados por recurso, roles cargados
  de una vez. Solo aparece lo que la persona puede editar. Auditoría y tokens quedan fuera, declarado en cada clase.
- **Candado** `tests/Feature/BusquedaGlobalDeRecursosTest.php` (viaja al sistema generado): cada Resource decide por
  escrito; si entra, sin atributos reservados, con policy y con página a la que llegar.
- **Actions de dominio** (`app/Actions/Users`, sin Filament ni sesión): `AssignRoleToUsers` (solo roles que quien actúa
  tiene, `update` por registro, auditoría) y `ExportUsersToCsv` (`viewAny` + `view` por registro, tope 1.000, auditoría
  sin datos personales) sobre `App\Support\Csv\SafeCsv` (neutraliza `= + - @`, tabulador y retorno de carro).
- **Tabla de usuarios**: «Asignar rol» y «Exportar selección», que solo invocan las Actions.
- **Atajos** `?`, `/`, `C`, `G I` y hoja con el modal del kit; se pueden apagar (WCAG 2.1.4); no actúan en campos de
  texto, con diálogos abiertos ni con Ctrl/⌘/Alt.

## Evidencia (`.superpowers/minimax/u5-busqueda-teclado/verificacion.txt`)
Carril en PostgreSQL 17 y en MariaDB 11: 63 tests, 179 aserciones. Suite Feature+Unit en MariaDB: 930 pasan, 26
omitidos, 1 riesgoso. `node --test`: 13/13. PHPStan nivel 8 y Pint limpios. `red-team-fuzzer` y
`universal-pattern-detector`: salida 0.

## Quién hizo qué
Arquitecto: Claude Fable 5.2. Constructor: Claude Sonnet headless (MiniMax sin saldo). Revisó y aprobó: **Claude
Fable 5.2** (Anthropic), la misma casa del arquitecto: Codex y Copilot no respondieron, Gemini sin autenticar y
DeepSeek sin saldo (tampoco hubo crítica del plan). El revisor no ejecutó código. Toca roles y exportación de datos:
conviene una segunda revisión de otra casa antes de integrar.

## Pendiente
1. Ver la hoja en navegador (claro/oscuro, escritorio/móvil, foco, Esc, teleport del modal con `->spa()`): nada de UI
   se probó en vivo.
2. Segunda revisión de otra casa (Codex o Antigravity) cuando tengan cuota.
3. Detalles no bloqueantes del revisor: `reporte.md` cuenta mal los hallazgos BAJO; `public/js/atajos.js:9` cita un
   comando que falla en Node 22; `panel.css` sin bloque `prefers-reduced-motion` propio (no declara transiciones).
4. `public/js/package.json` (`{"type":"commonjs"}`) se sirve como estático: hace falta para el test de Node; decidir si
   se acepta.
5. El arquitecto solo repitió por su cuenta `node --test` (13/13); la repetición de Pest no consiguió cupo en
   `carga-segura` (Xeon con 7 GB libres) y se canceló. La evidencia de Pest es la que registró el constructor.
6. Los tests de aceptación no se commitearon antes de sellar (el hook del arquitecto impide escribir código): viven
   literales en el plan y se corrieron en rojo montados de solo lectura (55 fallan, 8 pasan, todos por falta de
   implementación).

## Preguntas para César
Están en la spec §6 (`docs/superpowers/specs/2026-11-29-u5-busqueda-teclado-design.md`): igualar el formulario de
usuario a «solo repartes roles que tienes»; permiso propio `export_user`; separador `;` del CSV; página de solo lectura
de usuarios; los cuatro atajos elegidos; auditoría fuera de ⌘K.
