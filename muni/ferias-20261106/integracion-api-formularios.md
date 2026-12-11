# Integración api-formularios-admin → develop (ferias-api-graneros) — 2026-11-07

- Rama: `feature/claude-api-formularios-admin-20261107` (aprobada), nacida de `885b6fa`; integrada con `origin/develop` `079c7eb` (release 2).
- Merge: `f343c51` (chore(merge)) + `fix(integracion)` para el test de permisos y la documentación.
- PR: https://github.com/muni-graneros/ferias-api-graneros/pull/36

## Conflictos y resolución
- `UsuarioOperativo`: versión de develop (lista `permisos` cruda, `tenantDelDespliegue`, `perfil()`, `puedeAccion()`); se descartó `leePermisos` (trim); `tienePermiso()` vía `PermisosFerias`.
- `ApiAuthenticationController`: versión de develop; `AbilitiesFerias::para` ya emitía `ferias:formularios` (acción `editar_feria`, tope `roles_configurar`). Se quitó el agregado duplicado de la rama.
- `PermisoFormularios::permite` → `AbilitiesFerias::permite($u, FORMULARIOS)`: mismo mecanismo del contrato (devs global; admin con `gestion_ferias`/alias `configurar_ferias`).
- `routes/ferias.php`, `RutasEstrictasTest`, `ApiExigeSegundoFactorTest`: conviven configuración de feria y formularios (25 rutas).
- Cambio de comportamiento: `" gestion_ferias "` con espacios ya no habilita (paridad con el front). Test adaptado y endurecido (alias, tope de roles, espacios).

## Verificación local
- Pest aislado: 2543 pasan / 55 omitidos / 0 fallos. PHPStan completo: OK. Pint: OK.

## CI y merge
- CI del PR #36: Pint + Pest, Playwright E2E, Trivy y gitleaks en verde a la primera.
- Mergeado a develop: `df9c0558d0c28566323baacf97a909eb6dfe7021`. Sin release a main (sale junto con el front).
