# PRs feria-graneros (2026-11-06) - estado provisional

| PR | Estado | Nota |
|---|---|---|
| #125, #126, #116, #119, #127 | MERGED | ya integradas |
| #118, #117 | CLOSED | reemplazadas por #127 y #129 |
| #122 (menores dependabot) | CLOSED | reemplazada por #129 |
| #129 menores (muni-ui 0.22, filament-mcp 0.1) | ABIERTA, sin merge | CI en cola en los runners del Xeon (run 42315514070 en espera >15 min); shield queda en ~4.2.0; head 19c06c1 |
| #128 Webpay sandbox | ABIERTA, sin merge | CI en cola desde 23:39Z (run 42313356159); head 1c247a9, mergeable con develop; inactiva sin credenciales |

Decision shield: 4.3.x exige spatie/laravel-permission 8 y shield:generate falla
("separator _ cannot be used with snake case"). Sin advisories (API vacia, composer audit limpio);
releases 4.3.0/4.3.1 funcionales. Se mantiene 4.2.0; adaptar config + migrar permisos = PR aparte.
Nota: CI de develop (push de #116) fallo sin logs (probable perdida de runner).

Bloqueo comun: ningun check de tests/E2E arranco (cola de runners). No se mergeo nada sin verde. Reanudar: gh pr checks 129/128; mergear con gh pr merge --merge.

## Seguimiento CI

Hora de cierre: 2026-11-06 ~22:10 (-03). Bucle de vigilancia detenido (ver abajo).

| PR | Estado final | Detalle |
|---|---|---|
| #128 Webpay sandbox | MERGEADA a develop (21:47 -03) | Run 42313356159: Playwright E2E y Trivy fallaron por "self-hosted runner lost communication" (infra). Relanzado con `gh run rerun --failed` (1 intento); todos los checks en SUCCESS y mergeStateStatus CLEAN. |
| #129 menores | ABIERTA, sin merge | Run 42315514070: el job "Imagen de producción (docker build)" falló por el mismo error de runner perdido en los tres intentos (run_attempt 1, 2 y 3). Se usaron los dos reruns permitidos (máx. 2 por PR). Resto de checks en SUCCESS (Run Tests & Linters, Playwright E2E, Trivy, gitleaks). No es fallo de código: el log del job no llega a ejecutar el build. Requiere revisar el runner xeon-ci-4 o relanzar a mano fuera de este bucle. |

Notas:
- Se relanzó con cuidado solo cuando el run estaba completado (la API rechaza el rerun con jobs en curso).
- Logs de los jobs caídos no disponibles por la API (BlobNotFound); el diagnóstico se basó en los pasos sin conclusión y las anotaciones del check.
- Bucle de vigilancia (cada 5 min) detenido tras agotar reruns; log en /tmp/claude-1000/-home-cesar-Dev/bd58fdb8-ea63-44b7-96c5-5141008d42a9/scratchpad/ci-watch-feria.log.
