# Revisión de rescate-diagnostico-r2 (ronda 1): hacen falta cambios

Lo que MiniMax construyó cumple el plan y el anexo casi entero, pero quedan cuatro defectos que corregir, el más serio en el chequeo de la prueba de dominio.

**Lo que está bien:**
- **Tareas 1 a 5:** el rojo de cada una falla porque faltan las clases, y el verde de cada una pasa. Todo eso está registrado en `verificacion.txt` y coincide con los tests del repo.
- **Cambios de MiniMax a los tests y fixtures del plan:** todos están justificados en `reporte.md` y los cubre `anexo-arquitecto.md`. Son la clave `origen_https`, el gap `prueba_de_dominio_vencida` en los schemas y en `CodigoGap`, las fixtures más hostiles y el test «byte a byte», que en el plan creaba dos rescates con ids distintos.
- **Hallazgos de la crítica:**
  - Del 1 al 10 están aplicados y cada uno tiene su test: plazo total con reloj monotónico, `failed()`, tope de URLs del sitemap, `UrlSegura` sobre los `loc`, gaps acotados, cabeceras numéricas, `LimiteAlcanzado`, BOM y *billion laughs*, dataset SSRF ampliado y nada del sitio en lo que se reporta.
  - El 11 está aplicado, pero con el defecto del ítem 1.
- **Escáneres:** `red-team-fuzzer` no da hallazgos altos. Su único MEDIO es el `Http::get` puesto a propósito en el test de arquitectura. `universal-pattern-detector` solo da hallazgos BAJO.
- **Seguridad:** no hay secretos, todo sale por `ClienteDeOrigen` y no aparece SSRF nuevo.

## CAMBIOS

1. **`packages/hefesto-rescate/src/Jobs/DiagnosticarRescate.php:72` — el chequeo de la prueba falla abierto.**
   - Cuando `prueba_vence_en` es `null`, el trabajo diagnostica igual y sale a la red.
   - El anexo dice «el trabajo **exige** `prueba_vence_en > now()`», y la columna admite nulos (`2026_11_29_000001_crear_tablas_del_rescate.php:36`).
   - Un rescate sin prueba es justo el caso que no debe rastrearse. `Despachador.php:228` siempre llena la fecha, así que en producción no se pierde nada al cerrarlo.
   - **Corrección:**
     - Cambiar la condición a `if ($rescate->prueba_vence_en === null || $rescate->prueba_vence_en->lte(now()))`.
     - En `tests/Feature/Diagnostico/TrabajoDeDiagnosticoTest.php:36-39`, que `rdjRescate` ponga por omisión `'prueba_vence_en' => now()->addDay()`, con `$atributos` ganando sobre ese valor.
     - En `:240-246`, separar el caso `null` en su propio test: sin fecha de prueba, el rescate queda en `diagnostico_fallido`, la fila tiene `motivo_fallo = prueba_de_dominio_vencida` y no sale ninguna petición. El caso `vigente` sigue terminando en `diagnostico_listo`.

2. **`packages/hefesto-rescate/src/Jobs/DiagnosticarRescate.php:117-137` — la causa de una falla vieja queda pegada.**
   - `fallar()` sin motivo no toca la fila de `rescate_diagnosticos`.
   - Ejemplo: un rescate falla por prueba vencida, después se reintenta y falla por otra causa (`ApiNoResponde`). La fila sigue diciendo `motivo_fallo = prueba_de_dominio_vencida`, una causa falsa.
   - **Corrección:**
     - Cuando `$motivo === null`, dentro de la misma transacción, `RescateDiagnostico::query()->whereKey($actual->id)->whereNotNull('motivo_fallo')->delete()`. La otra opción es poner `motivo_fallo` en `null`.
     - Test: un rescate con una fila `motivo_fallo = prueba_de_dominio_vencida` y prueba vigente, sobre `nadie.example`. Tras `dispatchSync`, queda en `diagnostico_fallido` y sin esa fila (o con `motivo_fallo` nulo).

3. **`packages/hefesto-rescate/src/Diagnostico/Diagnosticador.php:268` — un corte del sitemap puede quedar sin anotar.**
   - Si el índice llega justo a `maxUrlsSitemap` al terminar un hijo, el `break` deja de leer los hijos que quedan sin llamar a `marcarTope('urls_sitemap')`.
   - El hallazgo 2 pide anotar `limite_alcanzado {tope: urls_sitemap}` siempre que se corte.
   - **Corrección:**
     - Antes del `break`, si `count($urls) >= $this->limites->maxUrlsSitemap`, llamar a `$sonda->marcarTope('urls_sitemap')`.
     - Test en `DiagnosticadorLimitesTest`: un índice de 2 hijos con 4 000 locs cada uno y `maxUrlsSitemap: 4000`. Se espera un plan de 4 000 filas, `limites_alcanzados === ['urls_sitemap']` y que `h2.xml` no se pida.

4. **`packages/hefesto-rescate/src/Diagnostico/LectorDeSitemap.php:71-86` — la defensa contra codificaciones distintas de UTF-8 tiene un hueco.**
   - El docblock (`:12-14`) promete rechazar «una codificación distinta de UTF-8 (UTF-16/32 esconden esos bytes)». Pero un UTF-16 o UTF-32 **sin BOM** pasa:
     - libxml detecta la codificación por los primeros bytes (`<\0?\0`).
     - El texto `<!DOCTYPE` queda intercalado con bytes nulos y la regex no lo ve.
     - La regex de `encoding` exige `<?xml` en ASCII, así que tampoco salta.
   - **Corrección:**
     - En `exigirTextoSeguro`, rechazar con `SitemapInvalido` si `str_contains($xml, "\0")`. Un UTF-8 válido de sitemap nunca lleva bytes nulos.
     - En el dataset de `tests/Feature/Diagnostico/ReglasTest.php:22-33`, agregar `'xxe en UTF-16LE sin BOM' => [mb_convert_encoding('<?xml version="1.0" encoding="UTF-16"?><!DOCTYPE urlset [<!ENTITY x SYSTEM "file:///etc/hostname">]><urlset><url><loc>&x;</loc></url></urlset>', 'UTF-16LE', 'UTF-8')]`.

## Pendiente, no lo debe MiniMax

- **Final remoto (CI del PR):** falta `gh pr checks` y, con él, PHPStan nivel 8, `pint --test`, gitleaks, la suite completa del motor y el Pest del carril 2. El plan lo deja en manos del arquitecto y el CI está bloqueado por facturación. Antes de cerrar hay que registrarlo.
- **Decisiones para César o el arquitecto, sin resolver:**
  - ¿Basta la columna `rescate_diagnosticos.motivo_fallo` para guardar la causa de la falla? El portal solo recibe `estado_cambiado → diagnostico_fallido`, sin el gap.
  - ¿Reintentar el diagnóstico reinicia el presupuesto de URLs (la clave `rescate-red:urls:<id>:diagnostico`)? Es el hallazgo 7, que quedó fuera de alcance.

VEREDICTO: CAMBIOS
