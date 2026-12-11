# isla-propia-sin-muni-r2: reporte

Commit único `aa37b38` sobre ci/isla-propia-sin-muni (62 archivos, sin atribución a IA).

## Hecho en la r2
- `.claude/skills/blade-livewire-design/SKILL.md` revertido a origin/develop (enmienda r2 §2). Sus menciones son (D). El candado nuevo `SinInfraestructuraMunicipalTest` excluye esa única ruta (copia sincronizada con la del equipo); `SkillsDelProyectoTest` pasa.
- Se siguió desde el árbol de la r1 y se aceptaron sus desviaciones 1-5: sin servicio `scheduler` (el agendador corre en el worker), `/readyz` nuevo con `ReadyzTest`, entrypoint sin tocar (el bloque `.env.host` es condicional), worker con el entrypoint de producción, referencias (I) extra quitadas.
- Entrypoint: no hizo falta ajustarlo; con `env_file` las variables llegan por el entorno del proceso.

## Verificación local (todo en `verificacion.txt`)
- Tn + SkillsDelProyectoTest con `APP_KEY` aleatoria solo en el entorno: exit 0 (3 passed, 614 aserciones; los 147 «warnings» son el aviso de Pest por no haber `.env`).
- phpstan: la primera corrida salió exit 1 por arranque (el repo exige `WAITLIST_HASH_SALT`/Turnstile si `APP_ENV` es producción); con `APP_ENV=local` + `APP_KEY` en el entorno: exit 0, sin errores. Los dos exit=1 previos quedan en el log (es de solo anexar).
- actionlint: exit 0. pint --dirty: exit 0.
- No hay rojo de la r2: vale el de la r1 (`../isla-propia-sin-muni/verificacion.txt`, rojo=1).
- Suite completa: no corrida en local (enmienda r2 §1); la evidencia es la CI del PR (arquitecto).
- universal-pattern-detector: exit 0. Árbol limpio + git grep: exit 0.
- red-team-fuzzer: **exit 1**, ver `bloqueo.md`.

## Referencias clase (I) quitadas o neutralizadas
- `.github/workflows/desplegar.yml` (job `desplegar` con `[self-hosted, despliegue]` = runner `vps-municipal`): archivo borrado; queda `imagen.yml` sin `:latest`, sin self-hosted.
- `README-despliegue.md`: reescrito para la isla sin runner (sin `vps-municipal`, runners ni red municipal).
- `docker-compose.prod.yml`: cabecera «Sistemas Municipales Boilerplate» y `secretos-graneros` fuera; contrato `ISLA_*`.
- `.mcp.json`: servidor `github` (token `GH_PAT_MUNI`) eliminado.
- `tests/Feature/RedisDeProduccionTest.php:6-8`: `secretos-graneros/bin/nuevo-proyecto.sh` → «lo escribe el host desde sops».
- `.ai/rules/composer.md:16-17`: `muni-graneros/laravel-muni-ui` y `laravel-muni-candados` → caso genérico sin nombres.
- `Makefile:95-102`: target `new` (`shared=muni`) eliminado.
- `tools/usar-paquete-compartido.php` y `docs/PAQUETE-COMPARTIDO.md`: borrados (paquetes `muni-graneros/*`).
- `public/vendor/muni-ui/*` (3 archivos huérfanos del paquete municipal): borrados.
- 3 `*.bak-*` de `.claude/skills/blade-livewire-design/`: `git rm`.
- `scaffold.json`: `"entidad": "kraftdo"` → `"hefesto"`.
- Comentarios y tests con repos/fixtures municipales (`.ai/rules/{configuracion,middleware-del-panel,octane,policies,proxies-y-limites-por-ip,widgets-del-panel}.md`, `app/Console/Commands/CodigoDeRescate.php`, `app/Http/Middleware/NoncePorPeticion.php`, `config/sitio.php`, `routes/web.php`, `public/css/panel.css`, `docker-compose.yml`, `Dockerfile`, `.env.example`, `docs/FRONTEND-INERTIA-REACT.md`, `docs/PENDIENTES-PARA-CESAR.md`, `.claude/skills/inertia-react-design/SKILL.md`, y los tests listados en el commit): reescritos sin nombrar el repo o con datos neutros. Detalle por línea en `git show aa37b38`.

## Coincidencias conservadas
- (D) `.claude/skills/blade-livewire-design/SKILL.md` (tabla de versiones, `laravel-muni-ui`, «municipales»): conocimiento de la skill, igual que origin/develop.
- (D) skills `auditoria-seguridad`, `catalogo-funcional`, `mapa-funcional`, `inertia-react-design` (nombran «muni-kit», «Graneros» como ejemplos de la skill) y `tools/aplicar-frontend-inertia-react.php`, `tools/paletas-de-entidad.php`: código/skills del generador, entidad `muni`.
- (D) vocabulario del producto («patente municipal», «permiso de circulación», «la comuna»), `database/data/comunas.csv`.
- (D) `.scaffold-meta.json` (`kraftdo`): metadato histórico del generador (enmienda r2 §4). `CHANGELOG.md`: historia.
- (P) `README.md` (incl. línea 57 que enumera los paquetes prohibidos), `CLAUDE.md:16-35`, `tests/Guardrails/SinReferenciasMunicipalesInternasTest.php`.
