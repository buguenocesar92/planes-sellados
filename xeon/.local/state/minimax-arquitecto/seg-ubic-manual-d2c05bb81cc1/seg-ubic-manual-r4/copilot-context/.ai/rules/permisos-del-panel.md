---
paths:
  - 'app/Filament/**'
  - 'app/Policies/**'
  - 'config/filament-shield.php'
  - 'database/seeders/**'
---

# Permisos del panel: Shield genera el checkbox, NO lo aplica

Sin el trait, el permiso se togglea y no hace nada. La auditoría del ecosistema (2026-07) lo
encontró propagado en 5 sistemas.

| Al crear… | Obligatorio | Si falta |
|---|---|---|
| **Page** | `use HasPageShield;` | Sale en el menú aunque no tengas el permiso. Un `canAccess()` propio da 403 pero **no oculta el ítem**: eso lo hace `shouldRegisterNavigation()` |
| **Widget** | `use HasWidgetShield;` | **Se muestra siempre** |
| **Resource** | Policy en `app/Policies/` | Filament **permite TODO** cuando no encuentra policy |

Un widget decorativo se **excluye** en `config/filament-shield.php` en vez de gatearse.
`super_admin.name` debe ser un rol que **exista en el seeder**, o el administrador pierde el
`Gate::before` y deja de ver recursos y widgets. Y hay **un solo** `Gate::before`, el de
Shield: no agregues otro. Candados: `GateBeforeUnicoTest`, `ConvencionPermisosPanelTest`,
`NomenclaturaPermisosShieldTest`, `PermisosPorWidgetTest`.

## Al desplegar una página con `HasPageShield`, da 403 a TODO EL MUNDO

Hasta que corren `shield:generate --option=permissions` y el `RolesSeeder`. Acá los dos van
en `docker-entrypoint.prod.sh` y en el workflow, así que en producción se resuelve solo; **en
local hay que correrlos a mano** o la pantalla nueva parece rota sin serlo. Y ojo al revés:
un `shield:generate` **sin** `--option=permissions` reescribe policies y deshace ediciones
propias.

## La regla de negocio va en el modelo, no en la policy

`Gate::before` responde `true` para el administrador **antes** de consultar la policy. La
barrera va en el modelo con eventos (`deleting` devolviendo `false`). Al probarlo, comprueba
el **efecto** (el registro sigue ahí), no el permiso.

## `Action::authorize()` espera el NOMBRE de una habilidad, no un cierre

Con un cierre **no comprueba nada** y la acción queda ofrecida a cualquiera. Para lógica
propia va `visible()`. Y para probar que una acción está oculta no sirven
`assertActionHidden()` ni `assertActionDoesNotExist()` (el primero exige que sea visible):
consulta `$componente->instance()->getAction('x')?->isVisible()`.

`Select` vive en `Filament\Forms\Components`, no en `Filament\Schemas\Components`.
