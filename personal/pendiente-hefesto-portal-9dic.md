# Pendiente hefesto-portal — SALTADO 2026-12-09

Repo: `~/Dev/personal/hefesto-portal` · rama `plan/hefesto-portal-aislamiento`
Estado: **no se tocó nada** (solo lectura).

## Por qué se saltó

Hay un **marcador de sesión ajeno** en el checkout principal:

```
quien=cesar@xeon-x99
rama=feature/borradores-31-dias-responsable
desde=2026-12-07T09:40:42-03:00
pid=3560864
tarea=docs-legal-31-dias-r5: borradores legales a 31 días y aprobación del responsable
```

La sesión de César (pid 3560864) sigue activa sobre este repo desde el 2026-12-07. Con la
regla del propio ecosistema (`~/Dev/CLAUDE.md`: "si hay marcador ajeno, no bloquea, nunca…
antes de tocar, `sesion estado .`"), **no se escribe en un repo con sesión ajena**: hacerlo
puede pisar el trabajo en curso. Se anota y se sigue con los demás.

## Qué traía el checkout (23 ficheros sin commitear), solo leitura

El diff es un bloque de **aislamiento por tenant**:

- `app/Models/Concerns/AcotadoAlTenant.php` (nuevo) y su uso en los modelos
  (`AssistantQuery`, `BrandDraft`, `BrandPreference`, `LogoGeneration`, `OutboundCommand`,
  `TenantMembership`).
- `app/Registry/PgRegistryReader.php` y `database/registry/politicas-rls.sql` (nuevo):
  políticas RLS del registro y lectura con el tenant acotado.
- `app/Support/Seguridad/ArranqueDeProduccion.php`: arranque endurecido.
- `config/database.php` y `composer.lock`: conexión y dependencias.
- `docs/AISLAMIENTO.md` (nuevo): el contrato de aislamiento.
- `tests/Feature/AislamientoPorTenantTest.php`, `tests/Feature/Arranque/RegistroEndurecidoTest.php`,
  `tests/Feature/Registry/PoliticasDelRegistroTest.php` (nuevos) y ajustes de tres tests
  existentes (maquetas, n8n, herencia del scaffold).
- `bin/configurar-integraciones.sh` y `tools/dev/configurar-integraciones-contabo.sh`
  (nuevos) y `pint.json` (nuevo): scripts de configuración de integraciones y estilo.

El plan que lo respalda está en `.superpowers/minimax/portal-sub-plan-b-isla-contabo/`.

## Qué falta para cerrarlo (cuando la sesión de César termine)

- Reclamar el checkout (`sesion soltar` de la sesión de César) y retomar los 23 ficheros
  por bloques: aislamiento por tenant (modelos + RLS del registro), arranque de producción,
  scripts de integraciones y documentación.
- Verificar la suite del repo en verde y añadir el test que fije el aislamiento por tenant
  (el repo es Laravel + Filament: `composer test` / Pest).
- Repartir en commits locales por bloque, en la rama `plan/hefesto-portal-aislamiento`.

Nada de esto se hizo aquí: ni commit, ni verificación destructiva, ni cambio de rama.
