# Mejoras transversales: (b) smoke, (c) accesibilidad, (d) restauración y RAT (2026-11-28)

Este spec lo diseñó Opus en un subagente de solo lectura. Se construye una vez y después se propaga.

Reparto entre repos:
- `laravel-muni-shared`: la lógica PHP (comandos, middleware, generador). Llega a cada sistema con un release y Dependabot.
- `scaffold-laravel-filament-pwa`: lo que es propio de cada sistema (workflows, config, specs, systemd, tests candado).
- Candado en `laravel-muni-candados`: hace fallar el CI de un sistema si le falta la pieza.

## (b) Smoke de producción post-despliegue, alerta por transición y métricas

**Diagnóstico**
- Hoy `desplegar.yml:283-291` y `:429-432` solo hacen curl a `URL_SALUD`.
- La vuelta atrás ya existe en `desplegar.yml:293-323`, pero ningún fallo avisa por Telegram.
- El scaffold usa `health: '/up'` (`bootstrap/app.php:28`). Esa ruta queda fuera de `web`, sin CSP y con una vista que carga CDN. La referencia `seguridad-graneros/bootstrap/app.php:45-54` usa en cambio `/up` dentro de `web`, que responde 204, y `/salud` con `ExigirTokenDeSalud` (hash_equals, 404 y `throttle:30,1`).
- El worker solo se comprueba con `pgrep`, que no prueba que consuma jobs.
- Bug: `SaludDelSistema.php:199` cuenta la tabla `jobs` aunque la cola está en Redis.

**Diseño**
1. `health:smoke {--json} {--contexto=vigilancia|despliegue} {--espera-cola=30}`, en muni-shared.
   - Checks críticos (cualquiera que falle da exit 1):
     - `rutas`: las de `config('salud.smoke.rutas')`, por defecto `/up`→204, `/`→200, `/admin/login`→200 y `/robots.txt`→200, con 5 s de timeout y sin seguir redirecciones.
     - `base_datos`: `select 1` y `migrate:status` sin pendientes.
     - `redis`: PING más SET/GET/DEL con TTL.
     - `cola`: despacha el job `SondaDeCola` a la cola `salud` y espera la marca en caché.
   - Advertencias: crecimiento de failed_jobs, profundidad de la cola y p95.
   - La salida es JSON con códigos cerrados (timeout, http_500, noauth, sin_consumo, pendientes) y nunca incluye el texto de la excepción.
2. `desplegar.yml`: después de `octane:reload`, corre `esperar_salud` y luego `health:smoke --contexto=despliegue --espera-cola=60`. Si falla, sale con `exit 1` y eso dispara la vuelta atrás que ya existe.
   - Si hubo migraciones, la alerta lo dice: «esquema migrado: restauración manual».
   - El paso `Avisar` usa `if: always()` y toma los secretos del environment `produccion`.
3. Vigilancia en el host, con `vigia-salud@.timer` cada 5 min y `tools/vigia-salud.sh`.
   - El estado queda en `.estado-salud`, escrito de forma atómica.
   - Pasa a rojo tras 2 fallos seguidos y vuelve a verde con 1 éxito.
   - Solo avisa en la transición (🔴 y 🟢) y repite el recordatorio cada 6 h.
   - La credencial está en `/etc/muni/telegram.env` (0600).
   - Un filtro rechaza los mensajes que contengan un RUT, `@` o `://`.
4. Métricas sin PII.
   - El middleware `MedirLatencia` guarda un histograma por grupo (panel/sitio/api) en Redis con TTL de 2 h. Si Redis falla, no rompe la petición.
   - `GET /salud/metricas` sale en formato Prometheus, protegido con token: p95, jobs fallidos y profundidad de la cola.

**Tareas y aceptación**
- `UpNoCargaTercerosTest`: `/up` responde 204, sin cuerpo y con CSP.
- Pest de `health:smoke`:
  - todo sano da 0;
  - Redis caído da `noauth` sin el texto de la excepción;
  - sin worker da `sin_consumo`;
  - una ruta con 500 da `http_500`.
- Métricas:
  - el p95 queda dentro de ±1 bucket;
  - sin token o con token malo responde 404;
  - la salida no lleva PII;
  - con Redis caído, la petición sigue respondiendo 200.
- `DespliegueVuelveAtrasTest`: si el smoke falla, hace reset al commit anterior, `up -d`, corre un segundo smoke y sale con un código distinto de 0.
- bats de `vigia-salud.sh`:
  - cada transición genera un solo aviso;
  - `contenedor_caido` cuenta como fallo;
  - si falta la credencial, sale con 1 y no imprime nada;
  - un mensaje con RUT se rechaza.
- `SaludDelSistema` cuenta los jobs con `Queue::size()`.

**Riesgos**
- El worker tiene que escuchar `--queue=default,salud`.
- Los reinicios planificados se pausan con `.estado-salud.pausa`.
- Hay que confirmar si cada servidor tiene salida a api.telegram.org. Si no la tiene, se usa Log::critical o Sentry.

## (c) Accesibilidad WCAG 2.2 AA en los PR que tocan páginas públicas (Decreto 1/2015)

**Diagnóstico**
- Ya existen `@axe-core/playwright` y `e2e/tests/accesibilidad.spec.ts`, con el umbral `serious|critical` en 0.
- **Agujero:** la portada está en `sitio.spec.ts`, y ese archivo cae en el paso con `continue-on-error`. Hoy una violación en la portada no bloquea.
- Corre en todos los PR y depende de internet (`playwright install --with-deps`, `ci.yml:322`).

**Diseño**
1. El job `cambios` (diff bash, sin acciones de terceros) compara contra `config/accesibilidad-publica.txt`, que lista las vistas sitio/layouts/components/auth/errors, `routes/web|sitio.php`, `sitio.css` y `pwa.js`.
   - El job `accesibilidad-publica` corre solo si hubo cambios ahí.
   - `puerta-accesibilidad` lleva `if: always()` y es el único check requerido: pasa con success o skipped.
2. El comando `rutas:publicas --json` (muni-shared) genera `e2e/rutas-publicas.json`. Un test sincroniza ese archivo con las rutas reales.
3. El spec `e2e/tests/publico/accesibilidad-publica.spec.ts`:
   - Bloquea la red externa: si la página pide un host de fuera, el test falla.
   - Recorre cada ruta en claro y oscuro, a 1440 y 390 de ancho.
   - Falla con cualquier violación serious o critical y deja las moderate en el informe.
   - Comprueba aparte el criterio 2.4.11 (foco no tapado).
   - Las excepciones van en `e2e/a11y-excepciones.json`, cada una con fecha de vencimiento.
4. Lighthouse queda opcional, en una segunda fase, con `warn` y sin subir nada a terceros.
5. Sin red en el runner: `playwright install chromium` sin `--with-deps`. Las dependencias del sistema vienen en la imagen dorada del ci-xeon y los navegadores en su caché. ubuntu-latest conserva `--with-deps`.
6. Artefacto `informe-a11y/` con `if: always()` y 14 días de retención, más una tabla en `GITHUB_STEP_SUMMARY`.
7. El paso que bloquea pasa a ser `playwright test accesibilidad sitio`, verificado por `PuertaDeAccesibilidadCiTest`.

**Aceptación**
- `rutas:publicas` no incluye ninguna ruta con auth.
- `tools/toca-publico.sh` (bats): una vista de sitio da true y `app/Models` da false.
- Ramas de prueba: una `<img>` sin alt falla con `image-alt`, y una fuente de Google falla porque pide un host externo. Un PR que no toca lo público deja el job en skipped y la puerta en verde.
- En el Xeon, sin `apt-get` y con la salida a internet bloqueada, el job termina igual.

**Riesgo:** sin `--with-deps`, Chromium no arranca si la imagen dorada no trae las librerías. Hay que validar la imagen antes.

## (d) Simulacro de restauración mensual y registro de tratamiento (Ley 21.719)

**Diagnóstico**
- spatie/backup corre `--only-db` cifrado AES-256 (`config/backup.php:187-197`) a la 01:30 y antes de cada despliegue.
- **Nunca se prueba restaurar** (`desplegar.yml:302`).
- muni-shared ya tiene `privacidad:rat --json`, los enums `CategoriaDato` y `BaseLicitud`, y stubs de EIPD, política y brechas.
- No existe `docs/registro-tratamiento.md`.

**Diseño**
1. Comandos en muni-shared:
   - `respaldo:extraer`: extrae el `.sql` con la clave tomada de config, nunca de argv.
   - `respaldo:verificar --json`: conteos de las tablas clave, `migrate:status` sin pendientes y prueba de descifrado de una fila por cada modelo con `EncryptedSeguro`/`CifradoCast`. Devuelve un booleano y nunca el valor.
   - `respaldo:conteos`: los conteos de producción para comparar.
2. `tools/simulacro-restauracion.sh`, que corre en el host. Al contenedor de la app nunca se le monta `docker.sock`.
   1. Toma el último zip.
   2. Crea una red `--internal`.
   3. Levanta una MariaDB efímera en tmpfs, con la misma versión que producción.
   4. Extrae y carga el respaldo.
   5. Corre la imagen de producción con `migrate --force` y `respaldo:verificar`.
   6. Compara con producción: falla si una tabla queda vacía o si el ratio es menor a 0,9.
   7. Limpia con `trap EXIT` y hace `shred` del `.sql`.
   8. Deja el informe en `simulacros/AAAA-MM.{json,md}` y conserva 24.
3. Workflow `simulacro-restauracion.yml`:
   - Corre el primer lunes de cada mes: cron 1-7 más una guarda de día lunes, y también por `workflow_dispatch`.
   - Va en `[self-hosted, despliegue]`, con la misma concurrencia que el despliegue y `contents: read`.
   - Deja un artefacto de 90 días con conteos y avisa por Telegram siempre.
4. `privacidad:registro {--escribir} {--check}` genera `docs/registro-tratamiento.md`.
   - **Se deduce del código:** modelos y tablas, columnas cifradas, categorías sugeridas por el nombre de columna (marcadas CONFIRMAR), finalidades y bases desde `privacidad:rat`, los prune programados y las medidas técnicas con evidencia.
   - **Nunca se deduce, y queda como POR COMPLETAR POR EL RESPONSABLE:** responsable, delegado, finalidad, base de licitud con su norma habilitante, titulares, destinatarios, transferencias, plazos legales y justificación de cada dato sensible.
   - No cita artículos de la ley: cada uno queda con la nota «verificar contra el texto vigente».
   - Encabezado fijo: «borrador técnico, no constituye el RAT hasta su validación jurídica».
   - Solo reescribe lo que está entre los marcadores `auto:`. `--check` va al CI, para que un modelo nuevo cifrado sin registro haga fallar el PR.

**Aceptación**
- `respaldo:extraer`: con la clave correcta extrae; con una mala sale con 1 y no muestra la clave.
- `respaldo:verificar`:
  - Los conteos coinciden con los datos sembrados.
  - Una fila cifrada con otra `APP_KEY` da `descifrable=false`.
  - El valor `secreto-123` nunca aparece en la salida.
- bats de `simulacro-restauracion.sh`:
  - Los pasos corren en orden.
  - Si falla un paso, igual limpia.
  - Nunca monta `docker.sock` y la red es `--internal`.
- `privacidad:registro`:
  - Un campo `rut` con `EncryptedSeguro` queda como Identificación sugerida y cifrada.
  - Las secciones 5, 6 y 7 quedan como POR COMPLETAR.
  - El texto humano se conserva.
  - `--check` da 0 recién generado y 1 al agregar un cast.

**Riesgos**
- El simulacro gasta disco y CPU en producción; `SIMULACRO_TMPFS` es configurable.
- Si el respaldo solo vive en el disco `local`, el informe lo marca.
- El RAT generado puede dar una falsa sensación de que ya está completo: lo frenan el encabezado fijo y las marcas POR COMPLETAR.

## Orden y dependencias
1. **(c)** y **el generador del RAT** van primero y en paralelo. (c) tapa el agujero de la portada, pero antes hay que validar la imagen dorada del Xeon.
2. **(b)** crea el aviso Telegram, la credencial por servidor y el patrón de transición que reutiliza (d).
3. **El simulacro de (d)** va al final, porque necesita el aviso de (b) y el runner de despliegue.
4. Propagación: release de muni-shared → PR al scaffold → un PR por sistema, empezando por seguridad-graneros (la referencia, que coordina dev-6f).
