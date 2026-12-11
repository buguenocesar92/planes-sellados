# Diagnóstico: planificador del sitio web (paginaweb-graneros) — 2026-11-08
Solo lectura. Imagen en prod: 0af93f7e (isla app-web, uid 1003). Revisado origin/main y el VPS (`ssh graneros`).

## Hallazgo: el agente tiene razón
- `routes/console.php` define: backup:clean 01:00, backup:run --only-db 01:30, backup:monitor 08:30, sitio:revisar-enlaces lun 03:00,
  sitio:importar-galeria 02:30, queue:prune-failed 24h (diario), ferias:vigilar-catalogo cada 5 min. No hay Kernel.php.
  No hay purga de datos personales programada (Ley 21.719): solo prune-failed.
- `docker-compose.prod.yml:88` (servicio `worker`) fija `command: php artisan queue:work ...` "directo, sin supervisord".
  Eso pisa el `supervisord -n` del compose base (docker-compose.yml:80), que sí lanzaba `schedule:work` (docker/supervisord.conf).
- En prod: contenedores frankenphp, worker, redis, mariadb; el worker corre solo `queue:work` (PID 1). Sin contenedor scheduler,
  `crontab -l` de app-web vacío, sin timers del host para el sitio. `schedule:list` lista las tareas pero nada las dispara.
- Otras islas (atencion, seguridad, ferias, inclusion): su worker sí corre `schedule:work` junto a queue:work/horizon (supervisord).

## Qué deja de correr (desde el deploy que fijó queue:work directo; fecha exacta no determinada, probablemente ago-oct)
Backup de spatie y su monitor (backup:monitor, el alerta de respaldo ausente, también muerto), importación de galería, revisión de enlaces,
prune-failed (códigos MFA quedan en failed_jobs) y ferias:vigilar-catalogo (portada cacheada con ferias viejas hasta purga manual/deploy).

## Respaldo real (mitiga el riesgo de datos)
Los respaldos de BD los hace el timer del host `respaldo-graneros.timer` (script /usr/local/sbin/respaldo-graneros.sh, cifrado con age):
`/srv/app-web/respaldos/web-graneros-AAAA-MM-DD_HHMM.sql.gz.age`, diario ~03:15-03:25; último 2026-11-08 03:21, ~1,1 MB, 8 diarios consecutivos al menos.
Assets: `/srv/respaldos-assets/app-web/2026-11-08` (timer respaldo-assets). Verificación: verificar-respaldos.timer e informe-respaldos.timer activos.
Conclusión: la BD NO está sin respaldo; lo que falta es el spatie backup (redundante) y las demás tareas.

## Corrección mínima propuesta (en el repo, vía PR + deploy normal)
1. `docker-compose.prod.yml` servicio `worker`: añadir el planificador. Opción simple, patrón de los otros repos: quitar el `command` queue:work
   y usar `command: ["supervisord","-n","-c","/etc/supervisord.conf"]` (levanta laravel-worker x2 y laravel-schedule). Ojo: el healthcheck del
   base busca el proceso `queue:work` (sigue existiendo bajo supervisord) y el comentario de la línea 86-88 debe actualizarse.
   Alternativa: servicio nuevo `scheduler` con la misma imagen/entrypoint y `command: ["php","artisan","schedule:work"]`.
2. Supervisord corre como el usuario del contenedor: confirmar que /app/storage/logs es escribible (worker corre `user: root` + entrypoint prod).
3. `tests/Unit/ComposeProduccionTest.php`: añadir aserción de que el worker ejecuta schedule:work (hoy no lo cubre).
4. Tras el deploy: `docker exec web-graneros-app-worker ps` debe mostrar `schedule:work`; `ferias:vigilar-catalogo` en logs a los 5 min.
Decisión pendiente: si el spatie backup debe seguir (duplica al timer del host) o retirarse de console.php; y si hace falta una purga Ley 21.719.
