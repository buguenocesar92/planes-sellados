# Estado de carriles dev-86 (ex dev-5d) — pausa muni 3-dic

Orden de César vía Brain: en muni solo siguen seguridad-graneros e inventario-graneros. Todo lo demás en pausa, sin fusionar.
Ningún proceso mío corriendo. Repos en Graneros-Municipalidad; CI/CD solo en GitHub.

## Fusionado antes de la pausa (develop salvo indicación)
- Filament 5.12.3: credenciales #99, rrhh #135, licencias #182, control-acceso #188, discapacidad #146.
- Ley 21.719: atencionvecino #192, plataforma #141. feria #160 en main (sin imagen ni despliegue).
- onboarding.js M-1: licencias #185, control-acceso #192, paginaweb #197.
- Dependabot runs-on: onboarding #13, rag #20, panel-base #17, anonimizacion #19, centinela #14, dahua-reports #28, acceso #18, network_discovery #50.

## Abierto, en pausa (no fusionar)
| Repo | PR | Estado | Bloqueo |
|---|---|---|---|
| credenciales / rrhh / licencias / control-acceso / discapacidad | release #101/#137/#184/#190/#147 a main | congelados | token composer de paquetes privados (404) y org-ghcr de dev-ce |
| ferias-api | #135 | verde, aprobado (Gemini prov., Opus confirma) | pausa; dev-ce rebasa encima tras fusión |
| scaffold | #213 onboarding, #214 Ley, #215 Dependabot | rojo | 403 composer laravel-muni-mfa |
| rrhh / discapacidad | #138 / #148 onboarding | rojo | 404 composer |
| feria | #162 Dependabot | rojo | 404 composer imagen + Playwright sin ubuntu26.04 |
| laravel-muni-ui | #57 (HEAD 7ea24ee, slug codex-idor-throttle-r3) | sin checks hasta hoy | CI recién habilitado 3-dic; falta r4 con gh pr checks + revisar Codex; arcop-enmascara-documento-r2 sin reporte |
| laravel-muni-candados | #8 (ca340bc, slug candados-h01-h03-r3) | CodeQL verde, Opus aprobó | CI recién habilitado; falta corrida de Pest+PHPStan+Pint y revisar Codex |

## Solo en local
- laravel-muni-mfa: rama ci/claude-dependabot-sin-xeon-20261202 aprobada (Codex prov., Opus confirma), push de César.
- dahua-bridge: commits Dependabot sin push; falta pin strix-guard (el de mi scratchpad ya no existe).
- Parches onboarding para inventario/ferias-api: ~/Dev/reports/muni/onboarding-selector-parches/.

## Para César
- Token nuevo con lectura de laravel-muni-{candados,ui,shared,mfa} como secreto de organización COMPOSER_GH_TOKEN.
- Pre-commit que exige Docker sin vendor: pasarlo a CI (Brain) — un subagente usó --no-verify en control-acceso, paginaweb y discapacidad.
- Desvíos de subagentes: pkill -f (Ley), verificacion.txt renombrado en muni-ui (codex-idor-throttle → ronda1) y reescrito en plataforma; ARQ_COMPUERTA_ENTREGA=0 en onboarding y mfa; base.txt a mano tras sellar (muni-ui r2/r3, ferias-api).
- laravel-anonimizacion: guardia-runner.yml quedó activo aunque su CI siga deshabilitado.
- ferias-api #135 trae un cambio extra de CI (fs.protected_regular=1 para el job de Redis en ubuntu-latest).
