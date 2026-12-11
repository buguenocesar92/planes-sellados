# Plan: subir Filament a 5.12.2 por avisos de seguridad

Rama: `feature/filament-5-12-2-seguridad`, creada desde `develop` (`6ea8958`).

## Diagnóstico

- `composer.json:19` pide `"filament/filament": "^5.10.1"` y `composer.lock` resuelve `filament/* v5.11.0`.
- `docker compose exec -T app composer audit` informa **18 avisos de seguridad en 7 paquetes**, todos de Filament y
  corregidos en `5.12.1`: salto de autorización en acciones montadas (GHSA-qvqf-qc49-v7f8), enumeración de correos en
  el ingreso, verificación de correo ajeno, exposición de atributos de pivote, inyección de fórmulas en exportaciones,
  entre otros. Este proyecto usa el panel de Filament como única interfaz privada.
- `docker compose exec -T app composer update "filament/*" -W --dry-run` resuelve `filament/* v5.12.2` sin conflicto
  con `bezhansalleh/filament-shield ~4.2.0` (`composer.json:18`), que **no se toca** (CLAUDE.md, «Qué NO se puede subir
  sin migrar datos»). Con `-W` arrastra además `laravel/framework v13.42.0 → v13.44.1`, `livewire/livewire
  v4.4.8 → v4.4.10` y parches menores.
- `CLAUDE.md:423` documenta la versión de Filament en una tabla «verificado en composer.lock».

## Patrones de diseño (Refactoring Guru)

No. Es una actualización de dependencias; no se introduce diseño.

## Tarea 1 — Actualizar Filament y dejar el proyecto en verde

1. Con la rama recién cambiada, sincronizar primero: `~/bin/carga-segura pb-composer -- docker compose exec -T app composer install --no-interaction`.
2. En `composer.json:19`, cambiar la restricción a `"filament/filament": "^5.12.2"` (y `filament/upgrade` a `^5.12`
   solo si Composer lo exige para resolver).
3. Actualizar el lock con el alcance **mínimo** que resuelva. Probar en este orden y quedarse con el primero que
   funcione: `composer update "filament/*"`, y si no resuelve, `composer update "filament/*" -W`. Siempre dentro del
   contenedor y por `~/bin/carga-segura pb-composer -- docker compose exec -T app composer ...`. No correr
   `composer update` sin argumentos. `bezhansalleh/filament-shield` debe quedar en `4.2.x`.
4. Los scripts `post-update-cmd` (`filament:upgrade`, publicación de assets) pueden regenerar archivos rastreados:
   se commitean si cambian. Si hace falta reconstruir assets del panel, `docker compose exec -T app npm run build` no
   se corre aquí salvo que una prueba lo exija; se anota.
5. Actualizar la fila de `CLAUDE.md:423` (y la de Livewire o Laravel si su versión cambió) con las versiones reales
   del lock nuevo. Si existe una copia de esa tabla en `AGENTS.md` u otro archivo vigilado por una prueba, igual.
6. Si una prueba existente falla por la actualización: se corrige el **código** del proyecto para la API nueva; no se
   borran pruebas ni se cambian aserciones. Si un fallo viene de un cambio de comportamiento de Filament que la prueba
   fijaba al detalle (texto, marcado HTML), se documenta en el reporte con la salida literal y se ajusta solo ese
   literal, explicando el porqué.

Rojo (antes del paso 2):
`docker compose exec -T app sh -c 'composer audit --locked --no-interaction'` → sale distinto de 0 (18 avisos).

Verde:
- `docker compose exec -T app sh -c 'composer audit --locked --no-interaction'` → 0, «No security vulnerability advisories found».
- `docker compose exec -T app sh -c 'composer show filament/filament | grep -E "^versions" | grep -F "v5.12.2"'` → 0.
- `docker compose exec -T app sh -c 'composer show bezhansalleh/filament-shield | grep -E "^versions" | grep -F "4.2."'` → 0.
- `docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature --filter="Filament|Panel|Shield|Policies|Roles|Login|Mfa"` → en verde.

Si `composer audit` sigue informando avisos de **otros** paquetes tras la actualización, se listan en el reporte con
su identificador y no se actualiza nada más sin que el plan lo diga: el verde del audit queda entonces en rojo y el
arquitecto decide.

Commit único: `composer.json`, `composer.lock`, `CLAUDE.md` y lo que los scripts de Composer hayan regenerado.

## Tarea final — Verificación completa

La registra el arquitecto con `verificar.sh filament-5-12-2 final '<comando>'`:

1. `~/bin/carga-segura pb-suite -- docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest`
   → suite completa en verde.
2. `~/bin/carga-segura pb-stan -- docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G` → 0 errores.
3. `docker compose exec -T app ./vendor/bin/pint --test` → sin diferencias.
4. `docker compose exec -T app sh -c 'composer audit --locked --no-interaction'` → 0.
5. `red-team-fuzzer --base develop .` y `universal-pattern-detector --base develop --with-semgrep .` → sin hallazgos altos.
6. `git status --porcelain` vacío.

## Reglas para el constructor

- Commits en español, sin atribución a IA: `PHPSTAN_HOOK_OMITIR=1 git commit --only -- <rutas>`. Sin push ni PR. No
  tocar `develop` ni las otras ramas.
- No leer ni modificar `.env` ni `auth.json` (Composer los usa solo; no se abren ni se imprimen). No añadir paquetes
  nuevos a `require`.
- No correr la suite completa, PHPStan sobre todo el árbol ni los escáneres. Las verificaciones de la Tarea 1 van en
  primer plano con `verificar.sh filament-5-12-2 1 [--rojo] '<comando literal>'`.
- No levantar, recrear ni borrar contenedores o volúmenes. No usar variables `CARGA_*`. Un solo trabajo pesado a la vez.
- No tocar la skill, este plan ni `verificacion.txt`.
- Lo que no se pueda cumplir va a `.superpowers/minimax/filament-5-12-2/reporte.md` con evidencia.

## Fuera de alcance

- Subir `bezhansalleh/filament-shield` a 4.3 o cualquier otro paquete que no arrastre la resolución de Filament.
- Push, PR y fusión (el remoto está bloqueado por decisiones pendientes de César).

PLAN_LISTO
