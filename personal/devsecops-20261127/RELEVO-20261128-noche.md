# Relevo devsecops-20261127 (6b), 28-nov noche

**Por qué:** los subagentes Claude (sonnet) llegaron al límite semanal (429, se reinicia el 4-dic a las 14:00). Con los roles nuevos, Claude
solo despliega. Estos carriles quedan para quien orqueste con Codex como arquitecto, MiniMax como constructor y Copilot como revisor.

Reglas comunes:
- Leer ~/Dev/reports/personal/devsecops-20261127/reglas-comunes.md.
- Todo lo pesado va por `~/bin/carga-segura`.
- Los worktrees van en `~/ai-worktrees/<carril>/<nombre-del-repo>`. El basename es el nombre del repo por la allowlist de strix-guard.
- Remoto: `git@github-graneros:muni-graneros/<repo>.git`.
- Se fusiona a develop solo con verde estricto (`fusionar-estricto`: checks en 0, todos en pass o skipping, headRefOid igual a HEAD). Nunca con
  `--delete-branch` y nada a main.

Revisión: `export CODEX_ARQUITECTO_MODEL=gpt-5.6-sol ARQUITECTO_CADENA=copilot,gemini,codex,claude COPILOT_ARQUITECTO_MODEL=auto`, luego
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh revisar <slug>` en el worktree.

## Carriles abiertos (ninguno tiene un proceso corriendo ahora)

| Carril | Worktree | Estado | Siguiente paso |
|---|---|---|---|
| Ejemplos con forma de secreto | `ejemplos-secretos/scaffold-laravel-filament-pwa` | 2 commits; slug `ejemplos-secretos`; la verificación de la tarea 3 quedó a medias | Terminar `verificar.sh ejemplos-secretos 3/final`, incluido `gitleaks dir . --redact` sin allowlist con salida 0. Después revisar, push, PR y merge. Luego propagar a los 12 repos (ver abajo) |
| (c) Accesibilidad pública en PR | `a11y-publica/scaffold-laravel-filament-pwa` | 9 commits; slug `a11y-publica`; faltan la tarea 5 (portada en el paso que bloquea), la 6 (artefacto) y la final | `minimax-construye.sh a11y-publica`, verificar, revisar, push, PR y merge |
| (d) Generador del registro de tratamiento | `privacidad-registro/laravel-muni-shared` | 5 commits; slug `privacidad-registro`; construido, sin revisar | Verificar con Pest del paquete y revisar en zona sensible (confirma otra casa). Push y PR. No crear tag si el CLAUDE.md del repo lo reserva |
| (a) `scaffold propagar` | `scaffold-propagar/scaffold-laravel-filament-pwa` | Plan sellado; 0 commits; faltaba `vendor/` | `carga-segura composer install` y después `minimax-construye.sh scaffold-propagar` |
| Base PHP 8.6 | `php86-base/scaffold-laravel-filament-pwa` | Plan sellado (`81b1df6`); `prep.sh` (imagen de pruebas y composer) a medias | Relanzar `prep.sh` y luego `minimax-construye.sh php86-base`. No subir Pest/PHPUnit en esta rama. Traer por merge el bump de dev-48 (`bugfix/claude-laravel-13441-20261128`) cuando esté en develop. Imagen construida, **sin desplegar** hasta que la suite corra en 8.6 |
| Pest 5 / PHPUnit 13 | `pest5/laravel-muni-candados` | Un cambio sin commit (`pestphp/pest ^4.0 \|\| ^5.0` en composer.json); sin plan | `composer update` y la suite en 8.5 y 8.6. Después el plan, construir, revisar, PR y release. Le siguen el scaffold (pest ^5, phpunit ^13, pest-plugin-livewire ^5.0, paratest ^7.27 y job de tests en 8.6) y la propagación |

**Propagación de los ejemplos con forma de secreto** (cuando el scaffold esté en develop). Repos con esos archivos: control-acceso, credenciales,
discapacidad, dispositivos, feria, ferias-api, inventario, licencias, paginaweb, rrhh, seguridad (coordinar con dev-6f), web y cas
(`~/Dev/personal/cas-graneros`, pero es municipal: revisar con César dónde debe vivir).

## Hecho y en develop (verde estricto)
- Healthchecks en 8 de 9 repos: seguridad #375, network #47, dahua #26, ferias #131, dispositivos #142, scaffold-pwa #195, plataforma #128 y
  cas #7.
- `composer audit`: ferias #132, plataforma #129 y cas #8.
- Redis NOAUTH: cas #11 y dispositivos #143. ferias no necesitó cambios.
- Vigilante de vencimientos: activo en `~/Dev/muni/vigilancia-vencimientos`, con timers en el usuario.

## Esperan a César
- inventario #1: Actions no registra los workflows del repo nuevo.
- plataforma, Redis NOAUTH: la rama `bugfix/healthcheck-redis-noauth-20261128` está empujada; el PR lo abre César.
- `QUEUE_PREFORK` en producción: va con R8 de seguridad, que lleva dev-6f.
- ai-core #3 y vigilancia-ia #1 esperan el CI personal.
- Las 3 observaciones de SignuDoc.

## Specs
- `~/Dev/reports/muni/mejoras-transversales-spec.md`: (b) smoke, (c) accesibilidad y (d) simulacro con RAT.
- `~/Dev/reports/muni/php86-evaluacion.md`, con la corrección sobre atencionvecino: el repo está en 13.42 y hay que volver a medirlo.
