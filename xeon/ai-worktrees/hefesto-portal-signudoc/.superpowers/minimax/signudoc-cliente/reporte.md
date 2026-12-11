# Reporte de construcción — signudoc-cliente

Rama `feature/signudoc-cliente`, base `3b062ed`. Commits locales (sin push):

| Commit | Tarea |
|---|---|
| `4fd4f48` | T1 — config, `Firmante`, `DocumentoFirmable`, `SignuDocClient`, excepciones, `.env.example` |
| `6434b79` | T2 — migraciones, `EstadoDeFirma`, `SolicitudDeFirma`, `EnviarAFirma` |
| `1c12ea3` | T3 — `VerificadorDeWebhook`, `SignuDocWebhookController`, `GuardarPdfFirmado`, ruta y limitador |
| `8630ed7` | T4 — `docs/firma-signudoc.md`, CHANGELOG |
| `667a972` | SQL de revisión `docs/migraciones/2026-11-27-solicitudes-de-firma.sql` (lo exige `RevisionFinalR5RondaDosTest`) |

## Verificación (todo en verificacion.txt con verificar.sh)

- T1: rojo, luego 26 verdes. T2: rojo, luego 37 verdes (incluye los dos tests de aislamiento). T3: rojo, luego 54 verdes en `tests/Feature/Firma`. T4: `DOCS_OK`.
- Final: PHPStan `[OK] No errors` (exit 0), `pint --test` passed (exit 0).
- Pest completo: exit 2, con **85 failed / 74 skipped / 2693 passed**. La línea base es 85 failed / 74 skipped / 2629 passed; ninguna falla queda en Firma.
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep .`: exit 0, solo hallazgos BAJO de métodos largos.
- `comprobar-entrega.sh` deja como único motivo el Pest final con exit≠0, que el anexo del coordinador da por esperado.

## Desvíos y decisiones menores

1. **Ids de sobre en los tests**: el regex del plan `/^[A-Za-z0-9-]{8,64}$/D` no admite `_`. Por eso los tests usan `env-…`. Si SignuDoc emitiera ids con `_`, el cliente los rechazaría. Conviene confirmar el formato real de los ids (¿UUID?).
2. **`EnviarAFirma` no retrocede estados**: un reenvío de una solicitud que ya pasó de `enviada` (vista, completada…) no la vuelve a `enviada` ni a `error`. El plan no lo pedía; tiene su test.
3. **Evidencia con lista blanca**: de `auditChain` se guardan solo `valid`, `headHash` y `events[]` con `sequence`, `type`, `createdAt`, `prevHash` y `rowHash`, según la spec §5.3 de SignuDoc. Cualquier otro campo se descarta, IP y correos incluidos.
4. **Orden en el controlador**: se valida el JSON y el sha256 *antes* de registrar el `webhook-id`. Así, un 400 no deja el id marcado como visto, y la columna `tipo` sale del cuerpo ya parseado. Un `webhook-id` de más de 64 caracteres da 400.
5. **SQL de migraciones**: `migrate:fresh` quedó denegado por el guard. El SQL salió de `DB::pretend()` sobre cada `up()`, que no ejecuta nada.
6. Se restauró `resources/js/consola/types/typescript-transformer-manifest.json` después de la suite. Ya venía modificado al empezar, por la corrida de la línea base.

## Riesgo para el arquitecto (zona sensible)

- **`Idempotency-Key` sin tenant.** El plan exige `Idempotency-Key = referenciaDeFirma()`. Como el portal es un solo tenant de SignuDoc y la unicidad local es por (`tenant_uuid`, `referencia`), dos clientes del portal con la misma referencia (p. ej. `cotizacion-42` con numeración por tenant) chocarían en SignuDoc: el segundo recibiría el sobre del primero. Hoy la mitiga el `unique` de `envelope_id`: la segunda actualización falla con excepción en vez de atar el sobre ajeno, pero la solicitud queda en `pendiente` y la excepción no está tipada. Lo dejé documentado en `docs/firma-signudoc.md` (usar el `uuid` del modelo). Corregirlo de raíz es sencillo: derivar la clave de `tenant_uuid` + referencia, por ejemplo con un hash. Pero cambia los tests de aceptación T1.2 y T2.2, así que la decisión es tuya.
- Sentry/reportes de excepciones: el controlador no registra cuerpo ni cabeceras. No revisé si la integración de Sentry adjunta las cabeceras de la petición cuando hay una excepción en esta ruta.

## Fuera de alcance (no tocado)

Modelos de cotización, contrato y orden; UI/Filament; llaves por cliente; `hefesto-signudoc`; despliegue.

## Ronda de corrección (revision-4)

1. Re-verificado sobre el HEAD que incluye `bea3281` (y el commit de docs de abajo): T1 28 verdes (incluye los dos tests nuevos de la clave por tenant), T2 71 verdes, PHPStan `[OK] No errors`, Pint passed, Pest completo **85 failed / 74 skipped / 2695 passed** (exit 2 por las 85 fallas de la línea base; 0 en Firma), `pest-contra-linea-base.sh` exit 0, `red-team-fuzzer` 0 ALTO/0 MEDIO, `universal-pattern-detector` 0 ALTO/0 MEDIO (ya ubica `SignuDocClient.php:47`).
2. `2daa084` docs: `docs/firma-signudoc.md` (comentario del ejemplo y párrafo de unicidad por tenant), docblock de `DocumentoFirmable::referenciaDeFirma()` y línea en `CHANGELOG.md` sobre la clave `hp:` + sha256(tenant + referencia).
