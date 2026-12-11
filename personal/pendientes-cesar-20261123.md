# Pendientes para César — 23-nov-2026 (sesión arquitecto, carriles Hefesto)

## Decisiones que solo tú puedes tomar
1. **SSH público en Contabo (puerto 22 abierto a todo internet).** La configuración ya pide cerrarlo (`fw_ssh_publico=false`), pero el rol no borró la regla que venía de antes. Cerrarlo deja el acceso solo por VPN; si la VPN falla, queda solo la consola web de Contabo. Recomendación: cerrarlo cuando entre el arreglo del rol, que comprueba la VPN antes de borrar la regla.
2. **Portal Astro (PR #31):** falta tu visto bueno visual. Las capturas están en `~/Dev/reports/personal/portal-astro-capturas/` (hoja resumen `00-hoja-resumen.png`). Antes de publicar hay que corregir o volver a cargar `site_contents` y `faqs` en producción; la política de privacidad debe identificar al responsable de datos (Ley 21.719).
3. **Cotizador #9:** falta tu visto bueno de la interfaz y los valores reales: margen, IVA, vigencia, catálogo y precios de servicios, retención de 180 días, margen de logística y textos legales.
4. **`CALIFY_REGISTRO_MAX_CUENTAS`:** el tope de cuentas registradas queda en 50 por omisión hasta que confirmes otro valor.

## Estado de las publicaciones (las ejecuta dev-d0 y las reviso yo)
- **infra-contabo #54:** fusionado a main (3a16f42). Firewall y borde aplicados.
  - Origen directo: 000 por IPv4 y por IPv6; web por Cloudflare: 200; n8n por VPN: 200.
  - La reversión automática (10 min) casi se disparó porque el apply tardó unos 12 min; dev-d0 confirmó a mano.
  - Está en curso el carril `bugfix/firewall-ssh-v6-reversion`, que corrige el verificador IPv6, la regla 22 y la ventana de reversión. **No volver a aplicar el rol firewall hasta que entre.**
- **calify-fit-api:** #38 (tope de registro) entró en develop; la release #37 está corriendo su CI y dev-d0 la fusiona a main cuando quede verde.
- **Isla calify (2.1 check islas):** la está haciendo dev-d0; el diff pasa por mí antes de aplicar.

## CI/CD todo en el Xeon (23-nov)
Jobs que todavía tenían fijo un runner de GitHub y que estoy pasando al Xeon, cada uno en su carril:
- **hefesto-scaffold:** base-images, core-rs, core-wasm, gateway-imagen, integracion-nucleo y supply-chain.
- **hefesto-cotizador:** astro-cloudflare-pages (PR #10) y supply-chain.
- **calify-fit-api:** supply-chain en develop; main se corrige con la release #37.
- **hefesto-laravel-candados y hefesto-app-veterinaria:** el CI completo, más su alta en el CI_REPOS de la instancia personal.

Los jobs de firma que solo corren en push a main se van a probar en el primer push a main después de la fusión.

## Agregado 01:40
- **hefesto-scaffold:** #130 (lo abrió otra sesión) ya pasa los 8 jobs al Xeon. #131 (`bugfix/ci-hosted-al-xeon`) arregla una regresión de `check-toolchain-pins.test.sh` y lo aprobó Claude. Los dos esperan CI.
- **Cola del CI personal:** 3 slots (4, 5 y 6), todos ocupados. A la 01:18 había unos 67 jobs en cola entre hefesto-scaffold, cotizador y home-sentinel, así que el CI va a tardar horas. Subir slots exige sudo y más RAM: cada VM usa 12 GB.
- **Decisión tuya:** la attestation (provenance) de hefesto-scaffold no corre nunca porque el repo es privado y el workflow lo exige público. Opciones: publicar el repo, quitar la condición o aceptar que no haya provenance.
- **DeepSeek sin saldo:** los planes se están sellando sin su crítica. Hay que recargar.
- **Firma en el Xeon (alerta automática de seguridad, revisada):** sin cambios. La alerta supone runners persistentes, pero el Xeon usa una VM nueva por job con token de un solo uso y descarta el disco al terminar, y la firma solo corre con push a main. El riesgo que queda es un compromiso del host o de la imagen base. Opción si quieres más aislamiento: un slot dedicado solo a pushes a main para firmar.
- **hefesto-laravel-candados #9 → main:** el cambio de runners está aprobado y espera el CI del Xeon, que está en cola. Cuando esté en verde se fusiona y se cierra #7, que queda reemplazado.
- **hefesto-app-veterinaria es público:** el despachador nunca sirve repos públicos, y en un repo público los runners de GitHub son gratis, así que el CI hosted funciona. No se agregó a CI_REPOS y se borró RUNNER_CI. Además, el workflow CI está **deshabilitado a mano en GitHub desde el 23-nov 01:01** y no se sabe quién lo hizo. Decisión: reactivarlo y cerrar #4 (no tiene efecto), o hacer el repo privado y pasarlo al Xeon.
- **Slots del CI personal (corrección):** los subagentes dijeron «un solo slot», pero el journal muestra los slots 4, 5 y 6 arrancando VMs personales. La espera viene del tamaño de la cola (unos 76 jobs), no de la configuración.
- **hefesto-cotizador #11 y calify-fit-api #40 (supply-chain al Xeon):** aprobados y en borrador, esperando el CI. Fusionar en este orden: cotizador #10, luego #11, y calify #40 por separado.
- **Cotizador, check «Política de workflows» rojo:** `check-toolchain-pins.sh` busca componentes del núcleo (core-rs, gateway-go, data-py, integracion-nucleo.yml) que el cotizador no tiene, y eso deja rojos todos sus PR. Lo arregla el carril `bugfix/toolchain-pins-sin-nucleo`.
- **Attestation:** provenance exige repo público, y hefesto-scaffold, hefesto-cotizador y calify-fit-api son privados. Hoy no corre en ninguno; la decisión es la misma que en scaffold.
- **Cotizador #12 (`bugfix/toolchain-pins-sin-nucleo`):** aprobado y en verde en local; espera el CI. Va primero; después se ponen al día #9, #10 y #11.
- **Seguimiento en hefesto-scaffold:** `generador/Operaciones/Exclusiones.php:107-150` excluye el núcleo pero deja `check-toolchain-pins.sh` y su paso en `supply-chain.yml`, así que todo proyecto sin núcleo nace con ese check en rojo.
- **Cola del Xeon a las 02:48:** unos 80 jobs reales (scaffold 36, cotizador 30, calify 10…) para 3 slots. No hay runs de commits ya reemplazados que cancelar.
- **infra-contabo #63 FUSIONADO a main (5090b6a), con CI verde.** Corrige el verificador IPv6, el 22 público (lo borra solo si la VPN está activa y el SSH responde por ella; si no, falla cerrado) y la ventana de reversión (45 min al inicio, se rearma en 10 al final). **El próximo apply del rol firewall cierra el SSH público:** lo dejé frenado hasta que lo autorices. Flujo: `make apply TAGS=firewall VIA=vpn` → `make confirmar VIA=vpn` → `make verificar ROL=firewall VIA=vpn`.
- **06:20 (aprox.) scaffold #127 y calify-fit-api #34:** los rojos son de infraestructura, no del código. En #127 los jobs se cancelaron tras 24 h en cola; en #34 terminaron en 3 s sin runner ni pasos. Los relancé y espero el CI antes de fusionar a develop.
- **SSH público:** según dev-d0, César respondió «Cerrar: SSH solo por VPN». dev-d0 aplica el firewall desde main 5090b6a (con #63): apply → confirmar → verificar → caddy validate. Pedí la evidencia (rc, `ufw status` v4 y v6 sin la 22) y la registro aquí cuando llegue. Esta decisión me llegó por dev-d0, no directamente de César.
- **07:08 SSH público CERRADO** (lo reporta dev-d0, desde main 5090b6a):
  - apply rc 0 (ok=53, changed=2, failed=0);
  - CONFIRMADO a las 07:08:29, después de probar SSH por la VPN y la web 200;
  - verificar ROL=firewall rc 0; `caddy validate` válido;
  - sesión SSH nueva por la VPN: ok;
  - `ufw status`: la 22 queda solo en wg0 (v4 y v6) y en br-coolify desde 172.31.250.10;
  - SSH desde fuera de la VPN: timeout.
  Ya no hay SSH público. Si la VPN cae, el acceso que queda es la consola web de Contabo.
- **Isla calify (2.1):** check desde main 5090b6a con rc 0 (ok=126, changed=32, failed=0). Revisé el diff; todos los cambios son esperados:
  - calify nueva: admin-calify solo por VPN y 404 fuera de ella; sin api pública ni runner;
  - portal y control: X-Forwarded-For/X-Real-IP = {client_ip}; control pasa de 403 a 404 fuera de la VPN.
  Di visto bueno al apply y pedí evidencia: web y control 200, 404 fuera de la VPN, permisos de secretos y que no haya runner.
- **Cotizador, CI rojo en todos los PR. Hay dos causas:**
  1. **Paquetes privados (hefesto/laravel-candados, -shared, -ui):** los PR instalan sin token. Lo arregla #8 (`feature/claude-ci-composer-token`, aprobado por el arquitecto). El secreto COMPOSER_GH_TOKEN ya existe desde el 22-nov. Va antes que #10 y #11.
  2. **Bug real en develop:** el refactor 9461e06 renombró `esEntornoDeDemostracion()` a `isDemoEnvironment()`, pero `DatabaseSeeder.php:23` sigue llamando al nombre viejo. `db:seed` revienta, y como corre en cada arranque del contenedor (`docker-entrypoint.sh:99`), el contenedor no arrancaría. Lo corrige el carril `bugfix/seeder-metodo-renombrado`.
  Orden de fusión: #12, después #8, después el bugfix del seeder; luego se ponen al día #10 y #11.
- **Isla calify aplicada** (lo reporta dev-d0, desde main 5090b6a): apply rc 0 (ok=169, changed=37, failed=0).
  - admin-calify: fuera de la VPN, 000; por VPN, 502 porque la app no está desplegada (correcto).
  - Secretos: carpetas root:isla-calify 0750 y archivos 0400/0440.
  - No hay actions-runner; islas-vigia sin alertas.
  - Web pública: el apex y www dan 200. portal.hefesto-studio.cl da 404 por diseño (está en la lista de reservados).
  - **Abierto:** maquetas.hefesto-studio.cl/v/ da 502; dev-d0 revisa si ya pasaba antes del apply.
  - Sigue con 2.5 (directorios de datos) y después con la release del API.
- **Cotizador #13** (`bugfix/seeder-metodo-renombrado`): arregla la llamada del seeder (1 línea) y agrega un test del seed completo. Espera CI.
- **Despliegue de calify-fit-api (c2517e4, con #36, #37 y #38):** los directorios de datos (2.5) están listos.
  - Plan aprobado con ajustes: esperar el CI verde de main en c2517e4 (el main anterior quedó en failure) y construir la imagen en el Xeon con save/load, sin tokens en el servidor.
  - `migrate --pretend` → el SQL te llega por dev-b4; sin tu ok no se corre `--force`.
  - **Decisión tuya:** confirmar `CALIFY_REGISTRATION_ENABLED=true`. El registro público recoge datos personales y la política de privacidad debe nombrar al responsable (Ley 21.719). Sin tu confirmación se despliega en false.
- **maquetas /v/ 502:** es esperable. La isla portal no tiene la app levantada en 18001 (connection refused), porque el portal Astro (#31) espera tu visto bueno.
- **Cotizador #13:** el código está aprobado; espera el CI.
  - En local: Pest 912 ok y 0 fallos, PHPStan nivel 8 sin errores, y `migrate:fresh` + `db:seed` salen 0.
  - Va antes que #8, porque el Playwright de #8 falla por este mismo bug.
  - Hay unos 25 jobs del cotizador en cola en el Xeon.
  - Ojo: el constructor no corrió con MiniMax. La CLI no reconoce `MiniMax-M3` y usó el modelo por defecto.
  - **Decisión tuya:** sumar `database/` a PHPStan (hoy analiza solo app/ y tools/). Antes hay que corregir los 5 errores que ya existen ahí.
- **Calify, registro:** César eligió «Cerrado al desplegar» (por dev-d0): `CALIFY_REGISTRATION_ENABLED=false` hasta revisar la política de privacidad. Se agregó una deploy key de solo lectura a calify-fit-api (id 170834225). El build espera el CI de push a main en c2517e4 (runs 45168178760/784/772).
- **calify-fit-api #40 cerrado** como reemplazado por #39, que ya está en develop y hace lo mismo. El test exige que todos los jobs obedezcan RUNNER_CI. La rama se conservó.
- **Ojo calify:** `desplegar.yml` y `migrar.yml` esperan el runner `[self-hosted, isla-calify]`, pero la isla se aplicó con `runner: false`, así que esos workflows no van a correr. Por ahora el despliegue es manual con isla-desplegar (dev-d0). Hay que decidir si se habilita el runner de la isla o si se quitan esos workflows.
- **hefesto-scaffold #130 FUSIONADO a develop (80b69ff)**, con CI verde. La revisión APROBADO cubre el HEAD 7f48550 del PR. Pasa todo el CI del scaffold al Xeon, incluidos firma, GHCR y Rust. Relancé los jobs cancelados de #131; #127, #129 y #133 siguen esperando su CI.
- **Cotizador #14** (`bugfix/phpstan-database`): APROBADO. Suma `database/` a PHPStan y corrige 5 errores de tipos sin baseline ni ignores. Junto con #13 da PHPStan OK y Pest 912 ok en local. Orden de fusión: #12, #13, #8, #14. El constructor otra vez no fue MiniMax: la CLI no reconoce `MiniMax-M3` y usa el modelo por defecto. **Hay que corregir el nombre del modelo en la configuración de MiniMax.**
- **Cotizador, nudo de CI:** cada PR cae por el arreglo que trae otro.
  - #12 y #13 fallan por el token de composer, que trae #8.
  - #8 fallaba por el seeder, que trae #13.
  - #13 falla por los pins, que trae #12.
  - **Novedad:** otra sesión actualizó #8 (e6c524a, 15:11 UTC), que ahora incluye también el arreglo de pins y el del seeder.
  Si #8 queda verde, se fusiona primero; #12 y #13 pasan a redundantes (#12 choca con #8 en check-toolchain-pins), así que habría que cerrarlos o rebasarlos. Descarté mi rama de integración: no la empujé y ya la borré.
- **hefesto-scaffold #129 FUSIONADO a develop**: concurrencia de la preview por PR; CI verde, APROBADO sobre el HEAD 81ad751.
- **23-nov tarde (César vía dev-b4):** desde ahora no hay merges a main sin tu autorización en mi chat. Las releases develop→main de Hefesto quedan en espera hasta que las autorices.
- **CI personal del Xeon DETENIDO hasta mañana** (decisión de César, vía dev-b4: los slots 4 a 6 se prestaron a la muni para seguridad). No lo reactivo; lo levanta dev-b4. Quedan en cola: scaffold #127, #131 y #133; cotizador #8, #12, #13 y #14; calify #34 y el trío de main en c2517e4. El deploy de calify espera ese CI.
- **Calify c2517e4 listo para desplegar:** verifiqué que el CI de push a main (CI, Imagen y Supply chain) está en verde. dev-d0 construyó la imagen en el Xeon y la cargó en la isla con el sha256 del tar verificado. db y redis están levantados vacíos y corrió `migrate --pretend`. **Falta tu ok sobre el SQL** (te lo pasó dev-b4) para `migrate --force` e isla-desplegar.
- **Cotizador #8 (43e1f96) verificado en local sobre develop** (17:10): Pest 920 passed, 24 skipped, 1 risky, salida 0; PHPStan `[OK] No errors`. Revisión APROBADO sobre esa misma cabeza. Solo falta el CI del Xeon (mañana) para fusionarlo a develop; después #12/#13 quedan redundantes y #14 se rebasa.
- **Calify #45 (cobros-consistencia, 5a88da7)**: reemplaza al #27 (cerrado, rama conservada). Cierra el hallazgo ALTO (la conciliación sin dueño hacía el commit PUT ante Transbank) y el MEDIO (red con candados). Antigravity APROBADO en la ronda 7 y confirmado por Claude. En local sobre develop: 2002 passed, PHPStan OK, Pint OK. Falta el CI del Xeon (mañana) para fusionar a develop. Webpay sigue apagado en producción (WEBPAY=false).
- **calify-fit (PWA) #17** → `feature/claude-integracion-20261121`: bóveda con lápidas firmadas y avisos, sobre la beta cerrada (485b768, APROBADO). En local: vitest 661 ok, check/build/lint 0, e2e 146 passed, escáneres 0. Es la pareja de calify-fit-api #32 (borrador): se integran juntas. Falta el CI del Xeon (mañana). #10 → main sigue en borrador: publica en Pages y necesita tu autorización.
- **calify-fit-api #32 (lápida del API)**: sin conflictos con develop ni con #45. Combinado develop+#45+#32: 2033 passed, PHPStan OK. Orden propuesto para mañana con CI: #45 → #32 (fuera de borrador) junto con PWA #17. Lleva una migración (columna `tombstone`): el deploy de esa versión pide `migrate --pretend` y tu ok, igual que hoy.
- **20:00 — pausa total** (César vía dev-b4): todo pausado salvo seguridad-graneros, a causa de la memoria del Xeon (~3 GB libres). Quedan sin vigilancia, para retomar después: scaffold #131 (fusionar a develop si queda verde), cotizador #8 → #11 → #14, calify #45 y PWA #17.
