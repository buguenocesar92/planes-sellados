## Revisión ronda 2: `cms-webhook-dedup-contenido-r2`

**Lo que está bien**
- Los cherry-picks de las Tareas 1, 3, 4 y 5 cumplen el plan. El código del dedup coincide con lo pedido:
  - `CloudflareGitRebuilder.php:53` tiene la firma `enqueueWebhook(string $eventId, array $payload, string $bodySha256)`.
  - `CloudflareGitRebuilder.php:58` descarta el NULL antes de `hash_equals`.
  - El aviso de conflicto lleva solo huellas HMAC y no el cuerpo.
  - `CmsRebuildWebhookController.php:53-61` calcula `hash('sha256', $request->getContent())` y responde 409 con `event_id_conflict`.
  - La migración declara `char('body_sha256', 64)->nullable()`.
- No encontré inyección, IDOR, SSRF ni secretos nuevos. Los MEDIO de `red-team-fuzzer` son los vectores sintéticos de `firma_cms_webhook.json`.
- No hay archivos fuera de alcance: la lista de 21 archivos casa con el `printf`.
- Los dos ítems de la revisión 1 (los «motivo» literales de las Tareas 1 y 5) los resolvió el arquitecto en `instruccion-arquitecto-20261210.md`. Las variantes `-motivo-2` están registradas en verde, así que ya no son ítems.
- La Tarea final local está en verde: PHPStan completo, `pint --test`, `git diff --check`, la lista de archivos y los dos escáneres, sin ningún ALTO.

**CAMBIOS**

1. `.superpowers/minimax/cms-webhook-dedup-contenido-r2/verificacion.txt:1279-1281`: **faltan todos los verdes de la Tarea 2.** Después del «motivo» de la Tarea 2 (línea 1279, exit 0), el registro salta directo al `--rojo` de la Tarea 3 (línea 1281). El cherry-pick de `b9feb604`/`d62c4221` se hizo (commits `799a4a2a` y `14e71c1b`), pero ningún comando confirma el resultado. En concreto:
   - El `--rojo` de `FirmaVectoresTest` de la Tarea 2 (cadena `cfd2-firma`, línea 1175) no tiene su verde con la misma cadena. Ese es el test que comprueba `signV2`/`verify_v2`, la ventana v1 y `config/headless.php`.
   - El rojo conocido de la Tarea 1 (cadena `cfd2-firma-develop`, `verificacion.txt:19`) tampoco tiene verde. El plan lo asigna a la Tarea 2 (`plan.md:164`, `plan.md:170`).
   - Nadie confirmó que la ventana v1 queda abierta por omisión, ni que ningún otro test depende de `sha256=` o de `X-Hefesto-Signature`. Si alguno lista archivos, corresponde `bloqueo.md`.
   - Tampoco se verificó el gateway Go (gofmt, vet, `-race`, los 7 `--- PASS`) ni el Pint de los PHP de la firma.

   **Corrección:** con el árbol en `HEAD` y sin tocar código, correr en serie y exactamente como en `plan.md:161-168` estos 8 comandos de la Tarea 2:
   - `cfd2-firma`
   - el grep de `ACCEPT_V1`/`sha256=`
   - el grep de `X-Hefesto-Signature`
   - `cfd2-firma-develop`
   - `cfd2-nucleo`
   - gofmt/vet/test de `gateway-go`
   - la cuenta de 7 `--- PASS`
   - `cfd2-pint2`

   Cada uno con `verificar.sh … 2 '<cmd>'` y exit 0. Si alguno falla: `bloqueo.md` y PARAR, sin corregir fuera de plan.

2. `plan.md:327-342`, Tarea final en GitHub: no está registrado `ci-github.sh` ni la comprobación `CASOS-OK` del log de «Pint + Pest». Esos pasos le tocan al arquitecto después del push, no a MiniMax. Lo anoto porque **los tests Feature del dedup** (409, 200 idempotente, la carrera, la fila heredada con NULL, 429) **todavía no han corrido en ninguna parte**. Hasta que el arquitecto registre esas dos líneas, el cambio no tiene prueba de comportamiento. No pido nada al constructor por este ítem: queda pendiente para el arquitecto.

VEREDICTO: CAMBIOS
