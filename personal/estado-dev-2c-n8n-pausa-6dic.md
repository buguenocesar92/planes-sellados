# Pausa de los constructores n8n (dev-2c, 6-dic)

**Por qué:** decisión de Brain por capacidad, aplicando la regla de César (vía dev-8e). Se reanuda cuando dev-8e avise,
después de que entren portal #61, Calify #10 con su despliegue y las islas.

## Estado al pausar

- **Cola r4:** detenida por PID antes de lanzar ningún constructor; no hay ninguno n8n corriendo.
- **Planes r4:** 29 sellados, en disco y sin versionar (`.superpowers/minimax/n8n-<corto>-r4/plan.md`). La regla final de
  deduplicación ya está aprobada por dev-8e:
  - ítem nuevo → Remove Duplicates por id creciente;
  - estado → resumen periódico, sin deduplicar;
  - correo sin títulos ni texto libre;
  - salud con `continueErrorOutput` y la salida de error conectada.
- **Kits:**
  - chatwoot, snipeit, easyappointments, paperless, metabase, nodered, langfuse y signoz;
  - linkding, listmonk, dolibarr, limesurvey, shlink, pretix, docuseal, formbricks, fider y homebox;
  - mautic, umami, uptimekuma, memos, ghost, kopia, vikunja, libretranslate, gokapi, changedetection y bookstack.
- **Publicados:**
  - ntfy #4 fusionado;
  - baserow #6 con develop traído por merge (cabeza `28180fc`, CI en curso);
  - chatwoot #4 abierto y **retenido** hasta reconstruirlo con r4.
- **Fuera de esta tanda:** los 6 kits que solo funcionan con cookie
  (ver `deuda-kits-token-servicio-6dic.md`).

## Para reanudar

```bash
cd ~/ai-worktrees/_carriles/n8n
nohup env MAX=3 SUF=-r4 bash construir.sh chatwoot snipeit easyappointments paperless metabase nodered langfuse signoz \
  linkding listmonk dolibarr limesurvey shlink pretix docuseal formbricks fider homebox mautic umami uptimekuma memos \
  ghost kopia vikunja libretranslate gokapi changedetection bookstack > construir-r4.out 2>&1 &
```

Después, por kit:

- `revisar-kit.sh <corto>` (Copilot cuenta 2);
- `publicar-kit.sh <corto>`: saca los planes del índice, hace push y abre el PR a develop;
- `ci-github.sh --intervalo 120`.

## Otros frentes (no son n8n)

- Bolsillo #7 fusionado. Bolsillo #8 (dependabot agrupado) con la CI en curso.
- kit-arriendos-odoo: la verificación r2 está en curso, sin rojos.
- kit-cotizaciones-odoo: el constructor no terminó.

## 9-dic: antes de pedirle la crítica a Codex (10-dic)

No mandar los r4 tal cual. Las 11 críticas de Copilot 2 repiten fallas **de la plantilla** (`plantilla/workflows.test.mjs` y `generar.py`), así que hay que corregirlas en un r5 común:
1. Deduplicación: el test la permite en cualquier aviso. Separar «ítem nuevo» de «estado» en `kit.json` (por ejemplo un campo `clase`) y permitir `Remove Duplicates` solo en «nuevo».
2. Grafo: hoy pasan nodos sueltos. Exigir que todo nodo se alcance desde el disparador y que cada aviso alcance un `emailSend`. En la salud, la salida de error tiene que llegar a `Wait` o al aviso.
3. Minimización: cambiar la lista negra por una lista blanca de campos en el correo (id, estado, fechas, conteos y enlaces de `Config`).
4. CI: comprobarla con el test, verificando el orden checkout, `setup-node@v4` con Node 22 y el `node --test` sin comentar. Mover esa comprobación a la Tarea 2.
5. Credenciales: el HTTP usa siempre la credencial `<corto>-api`, y la URL no puede llevar auth en la query. Si un workflow se descarta, se puede quitar de `kit.json` la credencial que quede sin uso.
6. Descripciones con «estado estático» (limesurvey, metabase): no se usa `staticData`. Van como resumen periódico o con deduplicación incremental.
7. Retención: el README debe exigir `EXECUTIONS_DATA_PRUNE` y `EXECUTIONS_DATA_MAX_AGE` con valores concretos, y el test debe comprobarlo.
8. Comandos: escribir `$S` como ruta completa en cada bloque.
9. listmonk: doble opt-in y un 422 si no hay consentimiento.

Odoo:
- arriendos-r3: agregar `test -s verificacion.txt &&` antes del `! grep`. La objeción por `.git` es un falso positivo: el crítico trabaja sin `.git`, pero el constructor sí lo tiene.
- cotizaciones-r3: `job.services.db.network` no existe en GitHub Actions; usar el servicio por `localhost` y su puerto, o un compose. Además, ACL por grupo y `verify.sh` en la CI.
- Ninguno de los dos es de cobros.

Opus vía agy2 también devuelve 429 hasta cerca del 12-dic. No se intentó.

**Orden de dev-8e (9-dic), para el 10-dic tras su luz verde (después de producción):**
1. r5 de la PLANTILLA n8n con las 4 fallas que se repiten: dedupe en avisos de estado, nodos sueltos, minimización por lista blanca y setup-node en el CI.
2. Una sola crítica de Codex sobre la plantilla.
3. Regenerar los kits desde esa plantilla y criticar cada uno a la medida.
