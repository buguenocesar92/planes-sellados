# Traspaso dev-26 → dev-b4 (24-nov-2026)

Sin secretos. Scripts propios en `F=/tmp/claude-1000/-home-cesar-Dev/d1d26613-7da9-4df7-a533-558843b5298f/scratchpad/f`
(scratchpad de sesión: puede borrarse; copiar lo útil). Cuenta gh siempre `muni-graneros`.
Skill: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Cada carril: `carril.sh <worktree> <slug> <log>`
(construye MiniMax o `CARRIL_SALTAR_MINIMAX=1 CARRIL_MODELO=opus|sonnet|haiku`; Fable se mapea a opus; revisión
`gemini,copilot,codex,claude,claude-api`; tope 2 constructores por candado). `merge-verde.sh <repo> <pr>` espera CI verde y
mergea a develop (sale «rojo» sin mergear).

## 1. Caché GHA (`cache-to ...,ignore-error=true`) — rama `bugfix/claude-cache-gha-20261123` en cada repo

Worktrees `/tmp/ai-worktrees/<repo>-cache-gha`. Todos aprobados por el flujo (plan por plantilla `F/cache-gha.sh`).

| Repo | PR | Estado | CI |
|---|---|---|---|
| licencias-graneros | #165 (rama `bugfix/claude-cd-cache-gha-20261123`) | MERGED → en main vía release #166 (bdce491) | verde |
| atencionvecino | #180 | MERGED | verde |
| plataforma-graneros | #127 | MERGED | verde |
| rrhh-graneros | #121 | MERGED | verde |
| paginaweb-graneros (= web-graneros, mismo remoto) | #180 | MERGED | verde |
| ferias-api-graneros | #129 | MERGED | verde |
| seguridad-graneros | #297 | MERGED (integrado por dev-10 en #307) | — |
| scaffold-laravel-filament-pwa | #185 (6cc4bea) | OPEN | en curso; waiter vivo |
| feria-graneros | #146 (feadcc8) | OPEN | en curso; waiter vivo |
| control-acceso-graneros | #171 (9538c82) | OPEN | **ROJO**: «Pint + Pest» (run 45277568745). Waiter terminó sin mergear |
| discapacidad-graneros | #133 (90b3ec6) | OPEN | **ROJO**: «Run Tests & Linters» (run 45277706210). Waiter vivo, saldrá «rojo» |
| dispositivos-graneros | #137 (4d420e2) | OPEN | **ROJO**: «Pint + Pest» (run 45277570607). Waiter vivo, saldrá «rojo» |

Los tres rojos: el cambio es una sola línea de YAML; casi seguro fallas previas de develop o del CI (no del cambio).
Revisar el log; si es preexistente, rerun o merge de develop en la rama y volver a esperar.

## 2. scaffold #183 — token de Composer fuera de disco

Rama `bugfix/claude-token-composer-sin-disco-20261123`, worktree `/tmp/ai-worktrees/scaffold-token-composer`, head c73c932e.
Reemplaza a #173 (cerrado). Aprobado por Claude; tras el rojo en CI (ImagenBaseTest y NingunCandadoUsaToContainConMensajeTest)
hubo ronda de corrección y push. CI actual: verde con checks pendientes; waiter vivo (merge a develop en verde).
Después del merge: César decide si rota `COMPOSER_GH_TOKEN` y purga la caché de Actions (setup-php escribía el
`github.token` con `packages: write` en `auth.json`).

## 3. Prueba de carga de tiempo real — seguridad #305

Rama `feature/claude-carga-tiempo-real-20261123`, worktree `/tmp/ai-worktrees/seguridad-carga-tiempo-real`, head e3cc5678
(develop mergeado). Fuera de borrador; waiter vivo (merge a develop en verde; la release a main la hace dev-b4).
Aprobado por Gemini + Claude (2 revisiones). Incluye: k6 (imagen fijada, tope 1 GB), comando oculto `carga:tiempo-real`
(solo en producción con `CARGA_TIEMPO_REAL_AUTORIZADA=1`), móviles `DEMO-CARGA-*` NO despachables
(`Vehiculo::PREFIJO_DE_SIMULACION` Vehiculo.php:70; `Turno::despachables()` Turno.php:~914; Despachador y ColaDeDespacho),
kill del tablero por grupo de procesos.

Cómo correrla (solo con #305 desplegado, aviso de dev-b4 y OK de César **en el chat de quien la corra**; VPN arriba):
```
GH_TOKEN="$(gh auth token --user muni-graneros)" bash tools/carga/tiempo-real/correr.sh --seco
GH_TOKEN="$(gh auth token --user muni-graneros)" bash tools/carga/tiempo-real/correr.sh --confirmo-produccion [--con-tablero <sesion.json>]
```
Sesión del tablero: `node tools/carga/tiempo-real/tablero.mjs --guardar-sesion <ruta>` (login manual con MFA).
Prechequeo: sin turnos reales, sin deploy en curso, sha de main = imagen viva. Aborto: p95 > 1,5 s, > 1 % 5xx,
MemAvailable VPS < 1 GB, otra isla sin /up, reinicio/OOM de un contenedor, turno real abierto, deploy iniciado, Xeon < 4 GB.
Informe: `~/Dev/reports/muni/seguridad-graneros-carga-tiempo-real.md`. Después: mejoras de rendimiento por carril
(ordenadas por impacto con evidencia; re-correr; iterar mientras mejore > 10 %).

## 4. Mapa de la sala: dotación de 2 + íconos — DETENIDO por César (sin push)

Rama `feature/claude-mapa-dotacion-iconos-20261124`, worktree `/tmp/ai-worktrees/seguridad-mapa-dotacion`, head c76c2a28,
11 commits sobre develop ef1f1e7f. **El carril alcanzó a terminar: APROBADO-PROVISIONAL de Gemini (revision-3) y
confirmado APROBADO por Claude (revision-4)** antes de que César detuviera el agente; falta solo push + PR.
- (d) en producción, solo lectura: todavía no salió ningún turno de dos, el caso no se puede observar (plan.md:24-40).
- Fusión con histéresis entre teléfonos tras interruptor; se suspende con pánico abierto; broadcast trae cuántos van y el
  rumbo, nunca quiénes; marcador con contador, ficha con Enter/foco atrapado/Esc; «a pie» + aviso a central; tipo de
  vehículo → dibujo; rumbo GPS; estado por forma y texto; un solo bucle rAF.
- Medición (`medicion/resumen.md`): INP N=100 168→184 ms (≤ 200, cumple), FPS ≥ 0,98× en N=25/100/250.
- Capturas: `.superpowers/minimax/mapa-dotacion/capturas/` (claro/oscuro 1440 y 390, contraste.json, teclado.json).
- Coordinación: dev-e6 (aviso por proximidad) engancha en `Vehiculo::registrarRastro` junto a DifusionDePosicion y en
  `useSalaEnVivo.ts`; acordado que la fusión va ANTES de su punto y que no toca `.vehiculo.posicion`. Al publicar,
  avisar a dev-e6 y hacer merge de develop.
- Base de test propia `sistema_test_mapa_dotacion` (borrarla).
- **Pendiente:** César respondió vía dev-b4 «retoma en su chat» (ambiguo); se esperaba su respuesta directa.
  Para publicar: push de la rama y PR a develop.

## 5. F4 — mapa de calor y rondas preventivas (en cola, sin empezar)

Spec → plan sellado → constructor opus. Capa de calor por zona, hora y día con filtros; agregaciones precalculadas (job
nocturno o Redis); 3–5 puntos calientes del próximo bloque asignables como ronda; celdas con k-anonimato; tests de
agregación, alcance y rendimiento con 50 mil incidentes. No editar CHANGELOG.md.

## 6. Test intermitente RastroPorLotesConcurrenteTest (MariaDB 1020) — APROBADO, PR #325 abierto

Rama `bugfix/claude-rastro-concurrente-1020-20261124`, worktree `/tmp/ai-worktrees/seguridad-rastro-concurrente`.
PR https://github.com/muni-graneros/seguridad-graneros/pull/325 a develop, sin merge (sin waiter: lo integra dev-b4).
Causa en PRODUCCIÓN: MariaDB 11.8.9 con `innodb_snapshot_isolation=ON`; `Vehiculo::registrarRastro()` leía `conductorId()`
(Vehiculo.php:394) antes del candado del móvil (:430) → foto vieja → 1020 y, con 16 procesos, 500 tras 5 reintentos;
`guardarEvidenciaDeReserva()` (PatrulleroController.php:843) sin candado. Arreglo: el `FOR UPDATE` es la primera sentencia
en `registrarRastro()` y en el nuevo `Vehiculo::registrarEvidenciaDeReserva()`; test determinista
`CandadoDelMovilAntesDeLeerTest`; test concurrente 20/20; 83 tests del rastro, PHPStan 8 y escáneres OK.
Construyó opus; aprobó Claude opus. Ojo para dev-e6 (engancha en `registrarRastro`): hacer merge de develop tras #325.

## 7. Licencias CD

main = bdce4919 (release #166 con `ignore-error=true`). CD en cola desde 12:20 (24-nov). Producción sigue en 0090dc9c.
Al correr: verificar imagen, /up y logs en la isla.

## 8. Otros hechos hoy (para contexto)

- VPS parchado y reiniciado 22-nov 22:37 (kernel 741.24.1). rrhh: isla app-rrhh desplegada (127.0.0.1:8100, 5f1c67f),
  admin `desarrollo@municipalidadgraneros.cl` creado, credencial en `~/.local/share/muni-credenciales/rrhh-admin.txt`
  (0600, Xeon) → mover a Vaultwarden; rrhh cerrado a usuarios (`MAIL_MAILER=log`: códigos MFA al log).
- seguridad: #293 y #306 verificados; #300 (B-1) y #298 (tests de B-2/NV-2, falsos positivos) en develop.
- venta-puestos #151, discapacidad #124 en develop/producción. ci-xeon PR #32 (cuelgues de VMs, repo personal) sin mergear.

## 9. Procesos vivos de dev-26 (todos esperas livianas `merge-verde.sh`)

| PID | Espera |
|---|---|
| 4144033 | scaffold #183 |
| 4144516 | scaffold #185 |
| 4145458 | discapacidad #133 (saldrá rojo) |
| 4145987 | dispositivos #137 (saldrá rojo) |
| 4146353 | feria #146 |
| 4164900 | seguridad #305 |

Más el subagente del carril 1020 (en curso). PIDs 1600289, 1843396 y 2020445 (`dba8da93`) NO son de dev-26.
Para cortarlos: `kill <pid>` (no usar `pkill -f`, se mata a sí mismo).

## 10. Decisiones y preguntas de César (textuales, recibidas vía dev-b4 salvo indicación)

- «Si release a Main aplica actualizaciones y reinicia y si hay saldo en minimax» (en este chat, 22-nov).
- «menos lo del cpanel es muy peligroso por el momento» (en este chat).
- Sobre la prueba de carga: «si hazla con lo que queda» (en el chat de dev-b4).
- Sobre el mapa: «retoma en su chat» (en el chat de dev-b4).
- Merges a main con `AUTORIZAR_MAIN=1` solo si César lo da en el chat que mergea.
- Pendientes para César en `cierre-20261123.md`: ítems 10b (correo de rrhh), 12 (rotar COMPOSER_GH_TOKEN),
  15 (dashboard del alcalde deja de leer `puestos`/`puestos_extra` legado), 16 (clave admin de Kuma a Vaultwarden),
  17 (`ci-xeon-resucitador.service` en bucle por worktree borrado), 18 (ci-xeon #32 y checkout del despachador).

## 11. Pasos de despliegue (recordatorio)

Gitflow rama → develop → release (PR develop→main con `release-main.sh`) → main (gate `AUTORIZAR_MAIN=1` del owner) →
CI → «Imagen y despliegue» en la isla → back-merge main→develop. Verificar en la isla con `sudo -iu app-<isla> docker ...`
(imagen = sha de main, /up, migrate:status, logs). `APLICAR_MIGRACIONES` en true solo para el deploy que migra y volver a false.

## 12. Cola en orden

1. Carril 1020 (terminar, PR a develop).
2. Mapa dotación/íconos: si César lo confirma, push + PR (ya aprobado).
3. #305 a develop → release → deploy → prueba de carga de noche (aviso dev-b4 + OK de César) → mejoras de rendimiento.
4. F4 mapa de calor.
5. Caché gha: resolver los 3 rojos (control-acceso #171, discapacidad #133, dispositivos #137); merges en verde de #185, #146, #183.
6. Licencias: verificar el CD en vivo cuando corra.
