# dispositivos-graneros: los secretos que cambian ahora llegan a los contenedores (2026-11-16)

Rama local `bugfix/claude-secretos-recrean-20261116` (worktree `/tmp/ai-worktrees/dispositivos-secretos-recrean`),
base `origin/develop` (`8584327`). Sin push, sin PR, sin despliegue.

## Qué se hizo

**Tarea 1 — el despliegue recrea `app` y `worker` cuando el `.env` cambió** (commit `c91985e`).

El compose de producción monta el `.env` del servidor como archivo único de solo lectura y el entrypoint lo copia a
`/app/.env` al arrancar. Cada despliegue reemplaza ese archivo (`install` → inodo nuevo), así que el contenedor se
queda con la copia vieja: con el mismo SHA de imagen `up -d` no recrea nada, el run termina en verde y la aplicación
sigue con los secretos anteriores (así llegó el 2026-11-16 con `SESSION_SECURE_COOKIE`).

El paso «Desplegar y verificar» (`.github/workflows/desplegar.yml`) ahora compara, por sha256 y en silencio, el `.env`
del servidor con el `/app/.env` que cargó cada contenedor, y **solo si difieren** corre
`up -d --no-deps --force-recreate app worker`. Va después de la compuerta de migraciones y antes del `up -d` general:
una sola recreación, con la base y Redis intactos, y dentro de la trampa `volver_atras` (si falla, se vuelve atrás).
Recrear es un corte del servicio mientras Octane arranca, así que **no** va en cada despliegue. El resumen sha256
vive en dos variables locales y no se imprime ni entero ni en parte.

- Test nuevo: `tests/Unit/DespliegueRecreaSiCambianSecretosTest.php` (lee el workflow por texto y corre su función
  real con un `docker` falso; no toca la base).
- `tests/Unit/DespliegueVuelveAtrasTest.php`: caso nuevo para la vuelta atrás cuando falla la recreación, y
  aserciones de que la recreación nunca toca `db` ni `redis`.
- `README-despliegue.md`: párrafo nuevo en «Secretos de producción» sobre el cambio solo de secretos.

**Tarea 2 — la cookie `Secure` la pone la aplicación, no Caddy** (commit `963699e`).

El runbook y `RutasPublicasTest` exigían `header_down Set-Cookie "^(.*)$" "$1; Secure"` en el bloque de Caddy: un parche
de cuando el secreto traía `SESSION_SECURE_COOKIE` en falso. El secreto ya está corregido y la línea se quitó del Caddy
del VPS el 2026-11-16, así que el test ahora exige que **no** vuelva y el runbook explica cómo comprobar la cookie
**sin pasar por Caddy** (`curl` contra `127.0.0.1:8090`), porque reescribir `Set-Cookie` en el borde tapa un `.env` mal
configurado en vez de mostrarlo. `SESSION_SECURE_COOKIE=true` queda declarado como requisito del `.env` de producción.

- Test nuevo: `tests/Unit/CookieSeguraEnProduccionTest.php`.
- `tests/Feature/RutasPublicasTest.php`: el candado del bloque de Caddy, invertido (exige que NO haya `header_down`).

## Verificación

- Suite: 284 pruebas en verde (host, PHP 8.4) y 199 en verde en el contenedor (PHP 8.5) sobre la misma lista, menos los
  dos archivos que dependen de `bash` y `git`. Los tres tests que fallan en el contenedor (`AclDeRedisDelDespliegueTest`
  ×2, `VersionDeFrankenphpTest` ×1) **fallan igual en `origin/develop` sin un solo cambio de este plan** — comprobado
  con un checkout aparte de la base: la imagen Alpine del stack no trae `bash` ni `git`, y en un worktree el archivo
  `.git` apunta a una ruta que no existe dentro del contenedor. En el host pasan (3 y 52).
- Workflow: el YAML parsea y el `run:` del paso pasa `bash -n`.
- PHPStan nivel 8: sin errores. `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`: 0 hallazgos altos.
- Revisión: Codex **APROBADO-PROVISIONAL** (sin ítems). La confirmación por otro arquitecto quedó pendiente por cuota
  del proveedor: Copilot está sin cuota (los dos modelos) y Gemini está vetado para repos municipales por usar cuenta
  personal — no se forzó, así que ningún código municipal salió a una cuenta de otra entidad. Queda en la cola de
  provisionales para que la confirme un arquitecto frontier.

## Pendiente

- Publicar la rama (push y PR a `develop`) cuando César lo autorice: la compuerta de publicación sigue cerrada por la
  aprobación provisional sin confirmar.
- Confirmar la revisión provisional: `claude-arquitecto.sh confirmar secretos-recrean` (Copilot, cuenta
  `muni-graneros`), cuando vuelva a haber cuota del proveedor.
- En el VPS, el paso nuevo ya está en el workflow: el siguiente despliegue con secretos nuevos recreará `app` y
  `worker`. No hay que hacer nada más a mano.
- Fuera de alcance y sin tocar: el Caddy del VPS, `secretos-graneros`, el `environment:` del compose, el entrypoint y el
  `Dockerfile`.
