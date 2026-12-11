# Fuentes del módulo «Cumplimiento»: auditoría de solo lectura (2026-11-29)

Evaluado sobre `origin/main` en worktrees de lectura (`~/ai-worktrees/_lectura-*`), sin tocar los checkouts.
**Tests no corridos:** `carga-segura` tuvo la cola llena (6–7 trabajos, cupo 3; RAM disponible 14–18 GB) y cancelé la espera. Lo de calidad es estático o viene de GitHub.

## 1. hefesto-laravel-arcop-panel (`a4885fc`, 4-nov)

**Advertencia de base.** `main` ya no es lo que se va a usar: el PR #7 (`feature/reescritura-limpia`, 1.0.0) reemplaza 83 archivos (+2672/−3665), sube a PHP ^8.4 y `hefesto/laravel-shared ^1.0`, y tiene los 3 checks en rojo (causa no investigada). Además el panel es una capa fina: plazos, consentimientos, bitácora y supresión viven en `hefesto/laravel-shared`, que no estaba en el alcance y solo miré por encima.

**Stack.** Paquete Laravel (library), PHP ^8.3, `illuminate/* ^12|^13`, `hefesto/laravel-shared ^0.1` (privado, vcs), Pest ^3|^4, PHPStan ^2 nivel 8, Testbench. Sin `package.json`: Blade puro, sin JS.

**Licencia.** `proprietary` (`composer.json:5`). Dependencias de producción: MIT, BSD-3 y Apache-2.0; dos con licencia dual BSD/GPL (se toma BSD); ninguna AGPL ni GPL pura. Única no permisiva: `hefesto/laravel-shared` (proprietary). Listado tomado del `vendor` del checkout, que tiene shared 0.2.0 y no 0.1.

**Capacidades.**
- Solicitudes ARCOP: rutas `routes/arcop.php:25-80`; recepción en dos pasos `RecepcionController.php:68-196`; tomar, resolver, rectificar y suprimir `AccionesController.php:64-137`; bandeja ordenada por vencimiento `SolicitudesController.php:21-68`.
- Plazos: no están en el panel. En shared v0.1.0, `Solicitudes.php:101` suma `plazo_respuesta_dias` (30, `config/privacidad.php:14`) en días corridos; no encontré prórroga.
- Consentimientos: nada en el panel (shared `Consentimientos.php`, sin auditar).
- Bitácora: solo lectura `Bitacora/LineaDeTiempo.php:26-58`; asienta búsquedas, consultas y descargas (`RecepcionController.php:86,111`, `ExpedienteController.php:49`). Inmutable por trigger BEFORE UPDATE en shared (`InmutabilidadEnBaseDeDatos.php`), que no cubre DELETE. **Sin hash encadenado ni sello.**
- Anonimizador: no hay.
- Aislamiento: por columna `sistema` desde config global, no por tenant de la petición (`ArcopPanelServiceProvider.php:110-112`, `SolicitudesController.php:24`, `LineaDeTiempo.php:43`). No es multi-tenant.
- Policies: no hay. Tres Gates que deniegan por defecto (`Permisos.php:20-24`, `ArcopPanelServiceProvider.php:79-88`) y `can:` por ruta.
- Actions, Data classes, Filament, Inertia: no existen.

**Calidad.** 14 archivos de test. CI de `main` en verde sobre `a4885fc` (Pint, PHPStan 8, Pest, `composer audit`), según `gh run list`. Un `markTestSkipped` (`tests/IndiceLineaDeTiempoTest.php:103`). Deuda: vocabulario municipal («vecino», «mesón», Decreto N°1/2015) en 14 archivos de `main`, casi eliminado en el PR #7.

**Seguridad.**
- IDOR entre sistemas: cubierto en el binding. Dentro del sistema no hay autorización por objeto; la separación de funciones es solo una advertencia (`AccionesController.php:55`).
- PII: la sesión guarda las claves de titulares (pueden ser RUT) y el término buscado (`TitularesBuscados.php:63-64`) hasta recibir la solicitud.
- Rectificación: pasa nombres de campo arbitrarios al shared y depende de su lista blanca (`AccionesController.php:186-197`).
- `POST solicitudes` sin throttle (`routes/arcop.php:51-53`).
- gitleaks: 30 commits en todas las refs, sin hallazgos.

**Datos reales.** No encontré. Fixtures ficticios (`@ejemplo.cl`, RUT de relleno). Sin menciones a Saint Patrick ni a Graneros en `main`.

**¿Publicable?**
1. Historial sin secretos ni datos de clientes. Aun así conviene publicar la reescritura sin historia: `main` arrastra vocabulario municipal y CI interno.
2. Licencias compatibles con permisiva y con AGPL. Bloqueo real: depende de `hefesto/laravel-shared`, privado y proprietary; sin publicarlo también, el panel no instala, y ahí está lo sustantivo.
3. Sin IPs ni hostnames. Sí hay URL del repo privado (`composer.json:45`), nombre del secreto `HEFESTO_READ_TOKEN` (`ci.yml:32`) y marca Hefesto en namespace y textos.
4. Los tests no corren sin el paquete Composer privado. No usan Supabase ni APIs; base SQLite en memoria.

## 2. hefesto-probanza (`f23a341`, 18-oct, un commit importado de un zip)

**Stack.** Node ≥20, ESM, cero dependencias (`node:test`, `node:http`, `node:crypto`). No es Laravel: no hay `composer.json`.

**Licencia.** `UNLICENSED`, `private: true`. Incluye copia sellada de `hefesto-anonimizador` en `vendor/`, sin licencia declarada, cuyos comentarios declaran equivalencia con un paquete de `muni-graneros` (`estructurados.mjs:10`, `anonimizador.mjs:8`, `valores.mjs:4`). **Aclarar la procedencia antes de reutilizarlo: roza la regla de no mezclar entidades.**

**Capacidades.**
- Solicitudes ARCOP y plazos: no.
- Consentimientos: no los almacena; deriva estado y cobertura (`nucleo/verificador.mjs:44-88`, `96-148`).
- Bitácora: cadena con hash encadenado (`nucleo/cadena.mjs:54-87`), verificación con punto de rotura (`:97-123`), anclaje externo (`:132-148`, `nucleo/ancla.mjs:28`) y recibos Ed25519 (`nucleo/recibo.mjs:95,108`). Solo en memoria. No es firma electrónica de la Ley 19.800 (lo dice el README).
- Anonimizador: `vendor/hefesto-anonimizador/core/anonimizador.mjs:29`, bóveda cifrada `boveda.mjs:67-76`, veto por categoría sensible `sensible.mjs:21`, costura `nucleo/salida-auditada.mjs:86-154`.
- Tenant: solo como entrada del HMAC del sujeto (`salida-auditada.mjs:207`); por defecto `'municipalidad'` y sal fija de demostración (`demo/escenario.mjs:25-26`). Sin aislamiento.
- Policies, Actions, Data classes, Filament, Inertia: no aplican. Panel estático y API sin autenticación (`server/index.mjs:251-301`).

**Calidad.** El README declara 101 pruebas; no las corrí. Por lectura, un clon limpio no puede pasar: tests y configuración por defecto leen archivos ignorados por git (`.gitignore:2-8`, `config/cargar.mjs:79-80`, `tests/mesa.test.mjs:29-30`, `tests/puerta.test.mjs:27`, `tests/config.test.mjs:31,45`), y `npm start` tampoco levantaría. Sin CI, sin linter ni tipos.

Defectos:
- `verificador.mjs:56`: el comparador resta `a` contra `a`, no ordena; la «última acción» depende del orden de entrada, así que una revocación puede no aplicarse.
- `verificador.mjs:127`: si falta `sujeto_ref` en cualquiera de los dos lados, el consentimiento de una persona cubre el envío de otra.
- `verificador.mjs:159`: valida contra la primera ancla, no la última.
- `salida-auditada.mjs:86-92`: exige consentimiento declarado, no vigente; la verificación es posterior al envío.

**Seguridad.** API sin auth que devuelve el texto original (`server/index.mjs:215`); hoy son datos inventados y escucha en 127.0.0.1. gitleaks: 3 commits, sin hallazgos.

**Datos reales de clientes.** Los informes reales no están en git (ni en el historial de las tres refs) ni en el checkout local. Sí quedan el dominio del colegio y hallazgos concretos de su auditoría (controles incumplidos y áreas afectadas) en `README.md:397-410`, `docs/LIMITES.md:308-353`, `tests/mesa.test.mjs:40-50` y `tests/config.test.mjs:200`. Es información de la postura de seguridad de un cliente con nombre.

**¿Publicable?**
1. Sin secretos, pero con datos de cliente en el único commit: **solo publicable reescrito sin historia, en sala limpia.**
2. Sin dependencias de terceros: nada restringe permisiva ni AGPL. Pendiente: licencia y procedencia del anonimizador vendorizado. Strix (Apache-2.0) y spaudit son externos y no van incluidos.
3. Dominio del cliente (arriba), `api.minimax.io` en el README, tenant `'municipalidad'`, variables `HEFESTO_*`.
4. No necesita servicios privados, pero sí fixtures privados que no están en el repo.

## 3. Qué hacer con cada pieza

**Reutilizar tal cual**
- Panel: Gates que deniegan por defecto, binding con filtro por sistema, referencias opacas de sesión, POST/redirect en búsqueda, descarga por stream con registro. Tomarlos del PR #7, no de `main`.
- Probanza: forma canónica y cadena (`canonica.mjs`, `cadena.mjs`), recibo y anclaje.

**Reescribir**
- Aislamiento por tenant real (ninguno lo tiene).
- Verificador de consentimientos (los cuatro defectos) y verificación previa al envío.
- Persistencia de la cadena y unión con la bitácora del shared: hoy una es inmutable sin hash y la otra tiene hash sin base de datos.
- Policies, Actions, Data classes y las capas Filament/Inertia: no existen en ninguna fuente.
- Suite de probanza con fixtures inventados.

**Descartar**
- `mesa/`, `puerta/`, `demo/`, `server/`, `panel/` de probanza y toda mención al colegio.
- `main` del panel como base.

**Decisión previa.** El módulo no puede salir de estos dos repos solos: hay que auditar `hefesto-laravel-shared` (rama 1.0) y decidir si entra en el núcleo abierto.
