**Crítica del plan `lead-finder-telefono-sin-fuga`**

Confirmé contra el código lo siguiente, y no tengo objeciones a estos puntos:
- La fuga existe tal como se describe. El resolvedor normaliza el teléfono en `backend/app/services/website_resolver.py:291`, lo pasa en `:448`, y `backend/app/providers/web_search.py:134-137` lo mete en la plantilla `official_site_with_phone` de `backend/app/rules/search_queries.json`.
- `find_official_site_candidates` (`web_search.py:131`) es la única función de `providers/` con un parámetro `phone`.
- No hay ciclo de imports. `personal_data.py:9` importa `website_resolver`, y `website_resolver.py:48-56` no importa `providers`.
- Las APIs que usa el test existen:
  - `Settings(search_provider=..., search_api_key=..., search_engine_id=...)` en `core/config.py:23-25`, con `env_file=None`.
  - El backend `google_custom_search` usa `q` como parámetro y lleva la clave en una cabecera.
  - `OfficialWebsiteResolver(search, ...)` y `resolve(candidate, verify=False)` están en `website_resolver.py:268-287`. Con `verify=False` no hay más salida HTTP que el buscador.
  - `BusinessCandidate` acepta `name`, `provider`, `city` y `phone` (`domain.py:4-29`).
- El fixture tiene 2 resultados, menos que el tope de 10, así que la consulta con teléfono sí llega a enviarse.
- Existen `docs/security.md:27` (`## Controles por vector`), `docs/security.md:228` (`## Decisiones aparcadas`) y `docs/providers.md:113` (`## Notas de seguridad`).

**Objeciones**

1. **El rojo no demuestra que los tests espía detecten la fuga.**
   - El rojo de la Tarea 1 falla por `ImportError` de `is_publishable_phone`, y eso tumba el archivo entero al recolectarlo.
   - Esos tests pasarían a "rojo" aunque las aserciones de fuga fueran inútiles. Por ejemplo, `assert "8765" not in sent` podría estar mirando el texto equivocado y el rojo no lo mostraría.
   - El CLAUDE.md global exige confirmar que el test detecta el bug.
   - **Corrección:** dividir la Tarea 1 en dos pasos.
     - 1a: agregar solo `is_publishable_phone` en `personal_data.py`, sin tocar `web_search.py`, y hacer commit.
     - 1b: correr `verificar.sh … 1 --rojo` sobre `tests/test_phone_external_query.py`.
   - En el paso 1b el rojo tiene que cumplir dos condiciones:
     - Fallan por `AssertionError` (no por `ImportError`) estos cuatro tests: `test_mobile_of_a_person_never_reaches_the_search_engine`, `test_unclassified_phone_never_reaches_the_search_engine`, `test_resolver_flow_with_a_mobile_never_reaches_the_search_engine` y `test_no_external_provider_takes_a_phone_without_the_guard`.
     - Pasan `test_publishable_phone_only_positive_landline`, `test_corporate_landline_is_used_in_the_query`, `test_resolver_flow_with_a_landline_uses_it_in_the_query` y `test_only_the_phone_template_carries_the_phone`.
   - Agregar al plan el criterio verificable: el código de salida del rojo es 1, no 2 ni 4, y la salida no contiene `ImportError`.

2. **La comprobación de atribución a IA de la Tarea 3 puede fallar por commits del arquitecto, no del constructor.**
   - `git log c974d81..HEAD --format=%B%an%ae` incluye los commits del plan (`5a8728b`, `d39a643` y el de sellado). Sus cuerpos pueden nombrar la ruta `.superpowers/minimax/…` o mencionar Claude o Codex.
   - El patrón `minimax|claude|codex` daría un falso rojo, y el constructor no puede corregirlo porque tiene prohibido tocar commits ajenos.
   - **Corrección:** limitarlo a los commits del constructor por ruta:
     `bash -c "! git log c974d81..HEAD --format=%B%an%ae -- backend tests docs | grep -iE \"co-authored-by|generated with|signed-off-by|claude|anthropic|minimax|codex|copilot|gemini\""`.
   - Alternativa: usar como base el SHA del commit de sellado, fijándolo literalmente en el plan.

3. **Quedan teléfonos en claro en Redis y el plan no lo menciona.**
   - `search_key` (`backend/app/services/cache.py:36-37`) solo pasa la consulta por `_part` (`cache.py:24-29`). La clave queda en claro, por ejemplo `search:"dental_sur"_"+56987654321"`, mientras la consulta mida 120 caracteres o menos.
   - Las búsquedas anteriores al arreglo dejaron celulares de personas como claves en Redis hasta que venza el TTL (`cache_ttl_seconds`). El arreglo evita claves nuevas, pero no borra las existentes.
   - **Corrección:** declarar en `## Fuera de alcance` y en la subsección de `docs/security.md` que las claves `search:*` previas con celular expiran por TTL, y con qué valor. O agregar un paso operativo para el arquitecto: borrar con `SCAN` las claves `search:*` que contengan `+569`. No es tarea del constructor.

4. **La guarda de arquitectura solo mira nombres de parámetros dentro de `providers/`.**
   - No detectaría un proveedor que lea `candidate.phone` de un objeto.
   - Tampoco un servicio que hable con un tercero, como `services/meta/client.py` o `services/instagram_enrichment.py`, y le pase un teléfono. El test solo busca `backend.search(` en `services/`.
   - No pude ejecutar grep para revisar esas rutas, así que la afirmación del diagnóstico ("la auditoría no encontró otras salidas") queda sin contraprueba en el plan.
   - **Corrección:**
     - Agregar al test una aserción AST que, en `backend/app/providers` y `backend/app/services/meta`, ningún nodo `ast.Attribute` con `attr == "phone"` aparezca fuera de las funciones permitidas. La lista exacta la fija el arquitecto tras correr `grep -rn "\.phone" backend/app/providers backend/app/services/meta`.
     - Si el arquitecto lo descarta, dejarlo explícito en `## Fuera de alcance` como riesgo residual, no implícito.

5. **(Menor) La verificación de la doc en la Tarea 2 es débil.**
   - `grep -qi local` acepta cualquier palabra que contenga "local", por ejemplo "localidad".
   - **Corrección:** pedir una frase fija en la subsección, por ejemplo `solo en local para puntuar`, y verificarla con `grep -q "solo en local para puntuar"`.

6. **(Menor) La tercera aserción de `test_mobile_of_a_person_never_reaches_the_search_engine` no aporta.**
   - Compara contra el celular sin normalizar. Las dos aserciones anteriores ya cubren el caso, y esta pasaría siempre aunque se enviara el E.164.
   - **Corrección:** quitarla o cambiarla por `assert all(_digits(r.url.params.get("q") or "").find("987654321") == -1 for r in log)`. Si se mantiene la regla de copiar tal cual, que la cambie el arquitecto antes de sellar.

**Qué no pude verificar:** sin Bash no corrí `git log` sobre los commits del plan (objeción 2), el grep de teléfonos fuera de `providers/` (objeción 4), `normalize_phone` ni el PATH de `red-team-fuzzer` y `universal-pattern-detector`. El `.venv` existe.

CRITICA: OBJECIONES
