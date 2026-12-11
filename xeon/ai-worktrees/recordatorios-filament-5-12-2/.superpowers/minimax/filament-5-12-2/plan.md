# Plan filament-5-12-2: Filament ≥5.12.2 en recordatorios (avisos de seguridad)

Worktree: `/home/cesar/ai-worktrees/recordatorios-filament-5-12-2`. Rama: `feature/filament-5-12-2-seguridad`, sacada de
`origin/develop` en 5173f99.

## Diagnóstico

- `composer.lock` fija `filament/filament` en v5.10.1. `composer audit`, corrido el 29-nov sobre develop, reportó
  26 avisos, entre ellos los de Filament que se cierran con ≥5.12.2. Es el mismo arreglo que cotizador #17 y que el
  scaffold (dev-8a).
- En el worktree ya está cambiada la restricción de `composer.json`: `"filament/filament": "^5.12.2"` (línea 17),
  todavía sin commit. Falta regenerar `composer.lock` de forma acotada.
- Los tests (Pest) usan MariaDB (`phpunit.xml:26`, `DB_DATABASE=sistema_test`) dentro de docker. Aquí no se levanta
  docker: la suite completa la corre el CI del Xeon sobre el PR y se fusiona solo con verde estricto.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una actualización acotada de dependencias.

## Reglas para el constructor

- Trabaja solo en este worktree, con slug `filament-5-12-2` y `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Todo lo pesado (composer y phpstan) va por `~/bin/carga-segura <nombre> -- <comando>`. Prohibido subir `CARGA_MAX*`.
- Commit con `git commit --only -- composer.json composer.lock`, mensaje en español, sin atribución a IA.
- Prohibido:
  - docker;
  - push y PR;
  - tocar código de `app/`, `tests/` o `config/`;
  - `composer update` sin acotar;
  - `--ignore-platform-reqs`;
  - leer `.env`.
- Si `composer update` exige subir otra dependencia MAYOR (cambio de primer número), detente y escribe `bloqueo.md` con
  el paquete y la versión. No la subas.

## Tarea 1: lock con Filament ≥5.12.2

**Archivos:** `composer.json` (ya cambiado) y `composer.lock`.

**Pasos:**
1. `~/bin/carga-segura recordatorios-composer -- composer update 'filament/*' --with-all-dependencies --no-interaction --no-scripts`
2. `~/bin/carga-segura recordatorios-composer -- composer install --no-interaction --no-scripts`, para dejar `vendor/`
   y poder correr phpstan.

**Verificación:**
- Rojo (antes del paso 1): `bash $S/verificar.sh filament-5-12-2 1 --rojo 'php -r '\''$l=json_decode(file_get_contents("composer.lock"),true); foreach($l["packages"] as $p){ if($p["name"]==="filament/filament"){ exit(version_compare(ltrim($p["version"],"v"),"5.12.2",">=")?0:1);} } exit(1);'\'''` sale ≠ 0.
- Verde:
  - `bash $S/verificar.sh filament-5-12-2 1 'php -r '\''$l=json_decode(file_get_contents("composer.lock"),true); foreach($l["packages"] as $p){ if($p["name"]==="filament/filament"){ exit(version_compare(ltrim($p["version"],"v"),"5.12.2",">=")?0:1);} } exit(1);'\'' && composer validate --no-check-publish && ! composer audit --locked --format=plain 2>/dev/null | grep -i "filament/"'` sale 0;
  - `bash $S/verificar.sh filament-5-12-2 final '~/bin/carga-segura recordatorios-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` sale 0.

**Criterios de aceptación:**
- Las tres verificaciones de arriba se cumplen.
- El diff se limita a `composer.json` y `composer.lock`.
- En el lock, ningún paquete cambia de versión MAYOR.

## Fuera de alcance

- Los otros avisos de `composer audit` que no son de Filament: van en otro carril.
- Correr Pest localmente: lo hace el CI del PR en el Xeon.
- Cambios de código por la actualización de Filament. Si phpstan falla por un cambio de API, se escribe `bloqueo.md`
  con el error literal y no se corrige.

PLAN_LISTO
