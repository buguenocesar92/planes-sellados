**Revisión `n8n-mautic-r6`, ronda 2.** Lo que construyó MiniMax cumple el plan, y lo comprobé en el diff, no solo en `verificacion.txt`. No quedan cambios pendientes.

**Tarea 1 (kit.json y test)**
- En `n8n/kit.json` solo cambia `descripcion`, con el texto literal del plan; `clase` sigue en `estado`.
- El bloque nuevo de `n8n/test/workflows.test.mjs:285-387` es idéntico al literal del plan (líneas 172-274).
- El sha256 y el rojo por `ENOENT` quedaron registrados con exit 0 y 1, respectivamente.

**Tarea 2 (workflow, README y CI)**
- `n8n/workflows/baja-de-contacto.json` coincide con lo especificado:
  - La cadena y los nombres son exactos, con las `typeVersion` fijadas.
  - `settings` lleva `timezone: "UTC"` y `saveData*: none`, con `active: false`.
  - La query es `where[0..2]`, `order[0]` y `limit`. La paginación usa `start = $pageCount * limite`, la parada tiene la guarda `!Array.isArray(...)` y el tope es `maxRequests: 50`.
  - Los dos IF usan `strict`; en `Hay bajas`, `rightValue` es el número 0.
  - El correo de error es texto fijo y el aviso solo lee `ids` y `tipo`, sin `appendAttribution`.
  - Las credenciales van solo por nombre (`mautic-api`, `mautic-smtp`).
  - Faltan, como corresponde, `pinData`, `staticData` y `meta.instanceId`.
- `.github/workflows/n8n.yml` es idéntico al literal del plan.
- La primera pasada del grep del README falló con exit=1 (`README sin: n8n no puede verificarlo sin un nodo Code`). Se corrigió en `56da0ff` y la segunda pasada dio exit=0. Ese commit extra no rompe nada.
- Las 9 mutaciones salieron en rojo, cada una con el mensaje esperado. El comando de estructura (uuids, posiciones, conexiones y `version: 2` en los IF) dio exit 0.

**Tarea 3 (README de operación)**
- El rojo se registró antes de escribir la prosa (exit=1).
- Las 16 frases literales están presentes. Las confirmé en el diff de `n8n/README.md:99-143`: `MAILER_DSN`, `errorWorkflow`, `como máximo una vez`, `50 × limite`, `minuto 5`, `Workflow settings`, `rotar` y las demás.

**Tarea 4 (cierre local)**
- Pasan los 16 tests.
- Los commits no llevan atribución a IA y el working tree de `n8n/` y `.github/` está limpio.
- `red-team-fuzzer` y `universal-pattern-detector` no dieron hallazgos.

**Seguridad y alcance**
- No hay secretos, hosts ni correos reales: todo va como `REEMPLAZAR`.
- La consulta es solo GET y la URL base sale de `Config`, no de los ítems, así que no hay vector de SSRF.
- Los correos no leen datos personales ni `comments`.
- No hay cambios fuera de `n8n/` y `.github/`.
- El riesgo de exponer Basic Auth en `/api/*` queda documentado y el plan lo deja fuera de esta rama.

VEREDICTO: APROBADO
