# Reporte del constructor: import-e2e-modulo

Commits (rama feature/import-e2e-modulo, sin push):
- 44fd879 Tarea 1: harness import/module, importador fuera de los proyectos, enlace a secreto.
- 5c5bb25 Tarea 2: módulo veterinaria versionado + corrección de excludePaths de phpstan.neon.
- 524ed1d Tarea 3: e2e de las 4 fixtures + tres defectos corregidos (con test propio cada uno).
- 30cea96 Tarea 4: ModulosPortablesTest (PostgreSQL 17 + MariaDB 11, RLS).

## Desvíos del plan (con motivo)

1. **phpstan.neon** (Tarea 2): `presets/modulos/*/tests (?)` y `*/data-py (?)` no excluían ningún archivo
   (con comodín PHPStan compara la ruta completa del archivo con fnmatch). Se añadió `/*`. Test propio:
   `tests/Generador/PhpstanExcluyeLoEmitidoDeModulosTest.php` (rojo registrado antes). El emisor no tenía defecto:
   el código señalado era Pest válido (`->not`, `$this->actingAs`).
2. **ImportadorUniversalTest** (Tarea 3): el dataset `'slug inválido' => [[base_path('tests'), …]]` no puede
   pasar: `base_path()` se evalúa al cargar el archivo, sin app, y Pest lo reporta como `DatasetMissing`.
   Cambiado a `dirname(__DIR__)` (el mismo directorio `tests/`). Único cambio respecto del plan.
3. Defectos que destapó el e2e (Tarea 3), corregidos con test propio:
   - python-django: FK declarada por relación quedaba `text` → el sintetizador hereda el tipo de la PK referida
     (`test_fk_de_tipo_desconocido_hereda_el_tipo_de_la_primaria_referida`).
   - supabase-sql: `default now()` en timestamptz → el sintetizador omite con aviso los defaults de
     uuid/date/datetime/json/lat_lng, igual que `TIPOS_SIN_DEFAULT` del emisor
     (`test_default_en_un_tipo_que_no_lo_admite_se_omite_con_aviso`).
   - laravel-legacy: `"enums": {}` pasaba por PHP como `[]` y el esquema del resumen lo rechazaba → nuevo
     `PuenteDataPy::escanearJson()` que re-serializa desde objetos; `ComandoImport` lo usa
     (test en `OrigenYPuenteTest`).
4. **Tarea 4** no tuvo rojo posible: verifica el módulo ya commiteado en la Tarea 2 y pasó a la primera.
5. **Tarea 5, comando 6**: el worktree no tiene `.env`; sin `APP_KEY` falla toda la suite Feature
   (`MissingAppKeyException`). Se repitió con `APP_KEY="base64:$(openssl rand -base64 32)"` desechable.
6. El primer `--rojo` de la Tarea 2 (`exit=2`) fue «Test file not found» (un hook bloqueó la escritura);
   el rojo válido es el siguiente bloque de la Tarea 2.

## Fallos que quedan, ajenos a este carril (no se tocaron)

- `scaffold test --json` → `ok: false` por **un** test: `tests/Feature/MigracionesPortablesTest` (MariaDB):
  `migrate:reset dejó tablas del proyecto: users, … headless_rebuild_outbox`; además deja tablas `privacidad_*`.
  Se reproduce aislado y con la base recién creada; este carril no toca migraciones de la app.
- `scaffold security` → `ok: false`, preexistente:
  - semgrep `php.lang.security.injection.tainted-filename.tainted-filename` en
    `app/Support/Despliegue/SecretosDeArchivo.php:41` (x2) y `:45`.
  - composer audit: 7 advisories en league/csv, symfony/html-sanitizer, symfony/http-kernel, symfony/mailer,
    symfony/routing (el plan prohíbe cambiar dependencias). gitleaks y npm audit limpios.
  - SBOM movido a `.superpowers/minimax/import-e2e-modulo/sbom.cdx.json` (sin commitear).

## Deuda detectada (fuera de alcance, para decidir)

- **Tests del importador que sí viajan**: `data-py/tests/test_importer_*.py`, `test_cli_import_ir.py` y
  `test_readme_importer.py` están fuera de `tests/importer/` y el preset polars los sigue copiando. El
  `conftest.py` solo los ignora si faltan los extras; con el workflow nuevo (`uv sync --all-extras`) en un
  proyecto generado se recogerían e importarían `hefesto_data.importer`, que ya no se copia → error de
  colección en el CI del proyecto. Falta excluirlos también (o moverlos a `tests/importer/`).
- **Step-up MFA vía Gate** en el Resource emitido (`PacienteResource.php`, emisor de recursos Filament):
  `Gate::allows('step-up-mfa')` pasa por `Gate::before`, así que un super_admin se salta el step-up al ver PII.
  Lo marcó el hook de seguridad; no se tocó (emisor de otro carril).
- `PuenteDataPy::escanear()` queda usado solo por tests; producción usa `escanearJson()`.

## Bloques retirados

- **Los 3 bloques `./scaffold test --json` de la tarea 5** (los que usaban `DB_USERNAME=sistema`, en las líneas
  3198, 3224 y 6700 de `verificacion.txt`) quedaron como `VERIFICAR-RETIRADO`, sin tocar su salida.
  Causa: la base de la suite Feature (`sistema_test`) compartía el usuario `sistema` con la de portabilidad
  (`sistema_portabilidad_test`). `tablasDe()` de `tests/Feature/MigracionesPortablesTest.php` llama
  `getTableListing()` sin esquema y en MariaDB lista las tablas de todas las bases que el usuario ve, así que
  encontraba las tablas que `RefreshDatabase` creó en `sistema_test`. La suite Feature ahora usa un usuario
  propio (`suite`) que solo ve `sistema_test`; `sistema` ya no la ve.
- **Los 2 bloques `./scaffold security --sbom --sast --sca --json` de la tarea 5** (líneas 3286 y 6762) quedaron
  como `VERIFICAR-RETIRADO`. Motivo: los hallazgos son anteriores a la rama (semgrep `tainted-filename` en
  `SecretosDeArchivo.php:41,41,45` y 7 avisos de `composer audit`); los lista `pendientes-security.md`.
  **Ojo:** el reemplazo `comprobar-security.py` sale con 1 porque compara contra el `main` local, que está
  desactualizado (2026-10-05, 564 commits detrás de HEAD). Contra `origin/main` ninguno de esos archivos está en
  el diff. Detalle y opciones en `bloqueo.md`.

## Ronda de corrección de revision-2

- Tarea 4: commit `2226a45`. El caso MariaDB ya no se omite: `rc=0 aserciones=14`, sin `skipped`. El rojo
  (`aserciones=8`) quedó registrado antes.
- Tarea 5: pest completo con usuario `suite`: `Tests: 1724 warnings, 2 risky, 53 passed`, sin fallos.
  `./scaffold test --json` da `"ok": true` y salida 0. Lint en verde. Contenedores bajados.
- Tarea 6: `red-team-fuzzer` da 0 ALTO; `universal-pattern-detector` sale con 0.
- Repetí sobre `2226a45` todas las verificaciones de las Tareas 1 a 3, con la misma cadena: todas en verde.
