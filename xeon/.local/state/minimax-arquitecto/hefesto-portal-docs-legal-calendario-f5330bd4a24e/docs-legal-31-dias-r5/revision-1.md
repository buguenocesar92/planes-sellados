# Revisión 1 — panel MiniMax meticuloso (provisional)
## Revisor 1: criterios
# Revisión — `docs-legal-31-dias-r5` (ronda 1/4)

**Alcance revisado:** commit `022b15a` sobre la base `9004482`, rama `feature/borradores-31-dias-responsable`. Todo lo verificado contra el árbol de trabajo y `verificacion.txt`; los comandos git no son reproducibles en esta sesión (Bash no está expuesto en ningún agente), así que la evidencia de git viene del `diff.patch`/`log.txt` que genera el arnés y de lecturas directas de `.git/config`, `.git/HEAD` y el reflog.

## Criterios de aceptación — recorrido uno por uno

| # | Criterio del plan | Estado | Evidencia |
|---|---|---|---|
| 1 | `terminos-servicio.md:1` = `> **Borrador — no usar sin la aprobación del responsable.**` | CUMPLE | `resources/legal/borradores/terminos-servicio.md:1` |
| 2 | `terminos-servicio.md:31` (4.3) con el literal exacto | CUMPLE | `terminos-servicio.md:31` — character a character igual al plan |
| 3 | `terminos-servicio.md:32` (nota interna) literal | CUMPLE | `terminos-servicio.md:32` |
| 4 | `terminos-servicio.md:33` (4.4) + nota entre corchetes conservada | CUMPLE | `terminos-servicio.md:33` — termina con `` `[Nota interna: el diseño ya incluye la purga…` `` |
| 5 | `politica-privacidad.md:1` literal | CUMPLE | `politica-privacidad.md:1` |
| 6 | `politica-privacidad.md:32` (fila de conservación) literal | CUMPLE | `politica-privacidad.md:32` |
| 7 | `politica-privacidad.md:37` (nota interna) literal | CUMPLE | `politica-privacidad.md:37` |
| 8 | No cambian `:35` (4.6), `politica:12` (vigencia 21.719), ni las menciones al abogado `términos:57,68,76` / `política:40,52,65` | CUMPLE | los 4 hunks del diff把这些 líneas como contexto, sin `+`/`-`; línea 12 sigue diciendo «15 de octubre de 2027» (`politica-privacidad.md:12`) |
| 9 | Test creado **tal cual** | CUMPLE | `tests/Feature/Legal/BorradoresLegalesPlazosTest.php` (37 líneas) idéntico al bloque de código del plan |
| 10 | Rojo real (falla con el texto viejo) | CUMPLE | `verificacion.txt:1-50` → exit=1; el fallo reportado es exactamente `- '> **Borrador — no usar sin revisión de abogado.**'` |
| 11 | Verde del test nuevo | CUMPLE | `verificacion.txt:51-60` → exit=0, `2 passed (15 assertions)` — el conteo coincide con las 8+7 aserciones del archivo |
| 12 | `TextosLegalesTest` → 0 | CUMPLE | `verificacion.txt:61-92` → exit=0, 24 passed (73 assertions), sin skipped/risky |
| 13 | `SinVigenciaDeLaLey21719Test` → 0 | CUMPLE | `verificacion.txt:93-220` → exit=0, 120 passed (162 assertions); conté 120 líneas `✓` |
| 14 | `chk.sh` → 0 | CUMPLE | `verificacion.txt:221-223` → `OK`, exit=0; el script (`.superpowers/minimax/docs-legal-31-dias-r5/chk.sh:1-11`) es una comprobación real, no trivial |
| 15 | Pint sobre lo tocado → 0 | CUMPLE | `verificacion.txt:224-226` → `{"tool":"pint","result":"passed"}`, exit=0 |
| 16 | `git status --porcelain` sin cambios versionados | CUMPLE | `verificacion.txt:227-228` → salida vacía (`.superpowers/` está ignorado en `.gitignore:54`) |
| 17 | Escáneres estáticos | CUMPLE *con salvedad* | `verificacion.txt:229-244` → 0 hallazgos; **el segundo escáner分析了 0 archivos** (`verificacion.txt:238`) |
| 18 | Commit local, en español, con el porqué, sin atribución a IA | CUMPLE | `log.txt`: «docs: borradores legales a 31 días y aprobación del responsable» + el porqué; autor `buguenocesar92`; sin `Co-Authored-By` |
| 19 | Sólo los 3 archivos del plan, nada fuera de alcance | CUMPLE | `diff.patch`: `politica-privacidad.md`, `terminos-servicio.md`, `BorradoresLegalesPlazosTest.php` — 7 líneas cambiadas en total, ninguna más |
| 20 | Sin push / PR / merge | CUMPLE | no existe `refs/remotes/origin/feature/borradores-31-dias-responsable` |
| 21 | Sin tocar `core.hooksPath` / `--no-verify` / `SKIP_*` | CUMPLE | `.git/config` → `hooksPath = .githooks` (valor del repo); el hook `commit-msg` rechaza `Co-Authored-By: Claude` y el commit pasó |

**Seguridad:** el único código nuevo es un test que lee dos ficheros del repo con `base_path()` (`BorradoresLegalesPlazosTest.php:9`). Sin inyección, IDOR, SSRF, secretos ni PII. `phpstan.neon:12-15` excluye `tests/`, así que no hay riesgo de PHPStan nivel 8. CI corre la suite Pest completa (`.github/workflows/ci.yml:246-247`), donde sí se detectaría una colisión de función global — **verificada: no la hay**; la única función global parecida es `borradorDeSubencargados()` en `tests/Feature/Legal/ListaDeSubencargadosTest.php:22`, nombre distinto.

**No hay ítems de CAMBIOS.** Ningún criterio falla, ningún comando de verificación quedó sin su salida esperada, ningún test existente se debilitó y nada se cambió fuera de alcance.

## Riesgos que debe cargar el arquitecto (no bloquean este PR)

1. **La nota interna apunta a documentos que no están en este repo.** `terminos-servicio.md:32` y `politica-privacidad.md:37` dicen «cambiarlo también en … el contrato de encargo §10 y el RAT §5», pero `contrato-encargado.md` y el RAT no existen aquí (`Glob contrato*.md` → sin resultados; `*rat*.md` → sólo reglas de Laravel). NO VERIFICADO si viven en otro repo. Texto sellado por el plan, no defecto del constructor.
2. **El conjunto legal queda con dos criterios de aprobación.** Términos y privacidad ahora dicen «aprobación del responsable»; `aviso-logo.md:1`, `aviso-maqueta.md:1` y `subencargados.md:1` siguen diciendo «no usar sin revisión de abogado (L19)». El plan los declaraba fuera de alcance, pero es una inconsistencia del material que se publica.
3. **La rama quedó con upstream = `develop`.** `.git/config`: `[branch "feature/borradores-31-dias-responsable"] remote = origin, merge = refs/heads/develop`. Con `push.default=simple` un `git push` a secas se rechaza (bien), pero `git push origin HEAD:develop` publicaría directo a develop saltándose el PR. Publicar con refspec explícito a rama homónima.
4. **La rama no está empujada** y la base es `origin/develop` en el momento del reset (9004482), no el tip actual. El test de aceptación afirma **índices de línea absolutos** (`$lineas[0]`, `[11]`, `[30]`, `[31]`, `[32]`, `[34]`, `[36]`): si al integrar develop cambiara una línea por encima, el test falla aunque el texto sea correcto. Re-ejecutar el test tras integrar develop.
5. **«lo que hace hoy el workflow d de n8n» es un hecho externo a este repo.** NO VERIFICADO aquí (el workflow vive en n8n; en el repo sólo está `docs/n8n/chat-publico.workflow.json`). Es la premisa del plan, no una definición del constructor, pero queda afirmada en texto legal publicado.
6. **`universal-pattern-detector --with-semgrep .`文件名 0 archivos** (`verificacion.txt:238`): ese escáner no revisó nada del diff y su «0 hallazgos» es trivial. La cobertura real de los escáneres quedó solo en `red-team-fuzzer` (3 archivos).
7. **La salida de Pint quedó normalizada** por el runner a JSON (`verificacion.txt:225`); no es la salida cruda de Pint.
8. **`chk.sh` no es versionable** (vive bajo `.superpowers/`, ignorado en `.gitignore:54`), así que su contenido no es auditable por diff. Leí su contenido y cumple su propósito.
9. **Falta la nota del carril futuro.** El plan remite el calendario 30/60/120 a `~/Dev/reports/personal/hefesto-portal-pendiente-calendario-120.md`; NO VERIFICADO si existe (fuera de mi alcance de lectura).

**Límite del entorno que informe:** en esta sesión de revisión no hay Bash expuesto (ni en los subagentes, ni vía `codex:codex-rescue`), así que no pude reproducir la salida literal de los comandos git; la evidencia de git es la que genera el arnés más lecturas directas de `.git`.


Verificación completada de la cadena de publicación. Esto no cambia el veredicto, pero añade el hallazgo más importante de la revisión.

## Qué añadí en esta ronda

Rastreé el camino completo que va del fichero Markdown a lo que el público ve, porque el plan nunca lo explicita y es donde está el riesgo real.

**La cadena de publicación (verificada con archivo:línea):**

| Eslabón | Fuente | Efecto de este commit |
|---|---|---|
| Fichero del repo | `resources/legal/borradores/*.md` | **Sí cambia** (7 líneas) |
| Carga automática | `CargarBorradoresLegales.php:30` — `if (LegalDocument::where('kind',$kind)->exists()) continue;` | **No**: solo carga tipos que **no** tienen ninguna versión |
| Publicación | `LegalDocumentResource.php:58` — `Textarea::make('body_md')` | **Manual**: un humano pega el texto en el panel |
| Fila en base | `LegalDocument.php:93-94` — «Una versión legal no se reescribe: publica una versión nueva» | **Inmutable**: un cambio exige v2 |
| Publicación web | `LegalController.php:83` → `MarkdownLegal::html($documento->body_md)` | De la base, no del repo |
| API pública / sitio Astro | `DocumentosLegalesPublicos.php:84` → `cuerpo_html` de la base | De la base, no del repo |

**→ Este PR cambia la fuente, no lo publicado.** Los textos que el público ve en `/legal/terminos`, `/legal/privacidad` y en el sitio Astro salen de `legal_documents.body_md`; esa fila ya existe en producción y es inmutable, y `legal:cargar-borradores` no la pisa. Para que el sitio diga «día 31» hay que **crear una v2 en el panel con el texto nuevo y aprobarla con tipo «Responsable»** (`LegalDocumentResource.php:103`, `TipoDeAprobador.php:10`). El plan lo declara fuera de alcance («textos en la base de datos»), así que **no es un CAMBIOS del constructor**, pero es el paso que falta para que el PR tenga efecto y hay que dejarlo escrito. NO VERIFICADO qué dice hoy la versión vigente en la base de producción.

## Comprobado que el cambio no rompe nada aguas arriba

- `CargarBorradoresLegales.php:38` sólo exige la subcadena `Borrador` → la línea 1 nueva la conserva ✓. El test que lo vigila (`TextosLegalesTest.php:244`) usa la misma subcadena, no «revisión de abogado» ✓.
- `VerificarTextosLegales.php:23-41` y `TextosLegales.php` son puramente de base de datos; no parsean los borradores ✓.
- `DocumentosLegalesPublicos.php:84` publica el cuerpo **sólo si está aprobado**, y `TextosLegalesTest.php:196-203` comprueba que en producción un borrador no viaja ✓.
- `AprobacionDelResponsableTest.php:168-177` (no estaba en la lista de verificación del plan) sigue verde: crea su propio `body_md` y no lee los borradores ✓.

## Dos riesgos nuevos que el arquitecto debe cargar

1. **El borrador del repo no es publicable tal cual.** `MarkdownLegal::html()` convierte el cuerpo entero y `legal.blade.php:43` lo imprime: la línea 1 («**Borrador — …**») y la nota interna «⚠ Nota interna: … aprobado por César como responsable el 4-dic-2026…» viajarían al sitio **si alguien pega el fichero entero en el panel y lo aprueba**. El repo ya tiene su propio aviso en la vista (`legal.blade.php:32-37`, «BORRADOR — en revisión legal»), así que la línea 1 es redundante dentro de un documento aprobado. El riesgo es que la nota interna (una fecha de aprobación y referencias a documentos internos) quede en un texto legal público. Es preexistente en su forma, pero el PR la reescribe y la deja más «interna». **Quien publique la v2 tiene que quitar la línea 1 y la nota interna.**
2. **El vocabulario de la app quedó a medias.** El panel ya habla del nuevo modelo (`LegalDocumentResource.php:70,83,96,103` — «Aprobación del responsable», «Quién aprobó»), pero el sitio público, el verificador diario y la config siguen hablando solo de abogado: `legal.blade.php:35` («todavía no está aprobado por un abogado»), `legal.blade.php:50` («cuando el abogado lo apruebe»), `VerificarTextosLegales.php:21,34,37`, `config/legal.php:9-11`, `TextosLegales.php:11,37,44`. Y la columna sigue llamándose `approved_by_lawyer_at` (`LegalDocument.php:29`). Nada de eso lo toca este diff —el plan limita el alcance a 3 archivos— y el propio PR #56 ya migró el panel a medias—, pero el sitio público sigue diciendo «abogado» mientras los borradores ya dicen «responsable».

## Estado final

Sin cambios en el veredicto: **ningún criterio de aceptación falla, ningún comando de verificación quedó sin salida esperada, ningún test existente se debilitó, nada se tocó fuera de alcance.** El único código nuevo es un test que lee dos ficheros con `base_path()`; sin inyección, IDOR, SSRF, secretos ni PII, y `phpstan.neon:12-15` excluye `tests/`. La colisión de función global que la suite completa habría detectado está descartada (`borradorDeSubencargados()` en `ListaDeSubencargadosTest.php:22` es un nombre distinto).

Los puntos 1 y 2 de arriba, más los riesgos 1-9 del informe anterior, son para el cierre del arquitecto: publicar la v2 desde el panel, decidir si la línea 1 y la nota interna se quedan o se quitan, y alinear el vocabulario del sitio.
## Revisor 2: seguridad
He verificado el cambio contra el plan, el diff, el commit y la evidencia, de forma independiente (no me fié de `verificacion.txt`).

## Qué se implementó

Un solo commit `022b15a` sobre `9004482`, con exactamente los 3 archivos que el plan autoriza (`diff.patch`: 2 `.md` + 1 test nuevo; nada fuera de alcance).

## Cumplimiento de la Tarea 1 (punto por punto)

| Línea del plan | Estado verificado |
|---|---|
| `terminos-servicio.md:1` → banner «aprobación del responsable» | ✓ literal |
| `terminos-servicio.md:31` → 4.3 «día 31» | ✓ literal |
| `terminos-servicio.md:32` → nota interna | ✓ literal |
| `terminos-servicio.md:33` → 4.4 + nota entre corchetes sin cambios | ✓ literal |
| `politica-privacidad.md:1` / `:32` / `:37` | ✓ literal |
| «No cambian» `:35` (4.6), `:12` (vigencia 21.719), y las menciones al abogado | ✓ intactos |
| Test `tal cual` | ✓ carácter por carácter idéntico al bloque del plan |

Contraste cruzado (no confío en la evidencia): comprobé a mano que cada aserción del test se satisface con el contenido actual — índices 0/11/30/31/32/34/36 de ambos `.md`, «abogad» = 3 en cada uno, cero `60`/`120` con `\b` (el `1209272` de `idNorma` no hace match porque no hay frontera de palabra), cero «revisión de abogado». El bloque rojo muestra *esperado = texto nuevo / actual = texto viejo*, o sea que el rojo fue real y no manufactured.

## Seguridad

Sin superficie nueva (texto + un test que lee una ruta fija; sin entrada de usuario, sin SQL, sin shell, sin secretos, sin PII). **Minimización a favor**: la retención baja de 60/120 a 31 días y ahora coincide con lo que el sistema hace. **Ningún control se debilitó**: el candado, la inmutabilidad y la auditoría de la aprobación quedan intactos (`app/Models/LegalDocument.php:112-124`, `app/Policies/LegalDocumentPolicy.php:33-36`, `app/Filament/Resources/LegalDocumentResource.php:106-116` — permiso Shield + `portal_audit`); `TipoDeAprobador::Responsable` ya existía (PR #56, migración `2026_12_04`). En producción el borrador **no se publica** (`app/Http/Controllers/Sitio/LegalController.php:71`), así que las notas internas («workflow d de n8n», «César») no salen al público. PHPStan no ve el cambio (`phpstan.neon:12-15` excluye `tests/`).

## Observaciones (no bloquean este PR; van al cierre)

1. `resources/views/sitio/legal.blade.php:35` y `:50` (y `frontend-astro/src/components/Legal.astro:41`) — la copy **publicada** sigue diciendo «todavía no está aprobado por un abogado» / «cuando el abogado lo apruebe», mientras los dos borradores ahora dicen «aprobación del responsable» y el panel ya rotula «Aprobación del responsable» (`LegalDocumentResource.php:70,83,96`). Corrección sugerida para el carril de copy: «todavía no está aprobado» / «cuando se apruebe». El plan lo saca de alcance (§Fuera de alcance: «la pantalla 503 «revisión legal»»).
2. `resources/legal/borradores/aviso-logo.md:1`, `aviso-maqueta.md:1`, `subencargados.md:1` — los otros tres borradores del mismo folder siguen con «no usar sin revisión de abogado» (y `subencargados.md:1` con «hasta que el abogado la apruebe»). Fuera de alcance según el plan; el folder queda con dos criterios de aprobación.
3. `docs/decisiones-pendientes.md:15` — la fila A sigue pidiendo «que el abogado revise términos, privacidad y encargo». Con la decisión del 4-dic el pendiente real es que apruebe César como responsable y que el abogado revise los puntos que el borrador le deja. No lo tocó nadie porque el plan limitó la tarea a 3 archivos.
4. `terminos-servicio.md:31` — la redacción nueva ya no dice qué pasa con la facturación si el cliente vuelve dentro de los 30 días; la anterior sí («se le cobra solo desde que vuelve»). Sumar al aviso a César que el plan ya manda (además de `:68`, `:76-77` y `politica-privacidad.md:52`).
5. `terminos-servicio.md:33` — 4.4 promete purgar los respaldos y su propia nota dice «falta verificarla cuando esté construida». Preexistente, no es regresión de este cambio, pero es una promesa publicable que el sistema aún no verifica.
6. **Nada de esto llega al público solo**: `CargarBorradoresLegales.php:30` no recarga un tipo que ya tiene versiones y `LegalDocument.php:93` impide reescribir → hay que publicar una v2 en el panel y aprobarla con `approver_kind = responsable`. El fixture de Astro (`frontend-astro/src/fixtures/legal.json`) es un mock, no el texto real.
7. La nota nueva (`terminos-servicio.md:32`, `politica-privacidad.md:37`) manda cambiar «el contrato de encargo §10 y el RAT §5», pero **esos documentos no están en el repo**: `resources/legal/` solo tiene `borradores/` con 5 archivos. NO VERIFICADO: que exista `~/Dev/reports/personal/hefesto-portal-pendiente-calendario-120.md` con la decisión del carril futuro (fuera del repo; no lo puedo leer desde aquí). Si no existe, la decisión 30/60/120 queda sin registro en el repo, porque la única nota que la contenía es la que este commit reemplazó.
8. `tests/Feature/Legal/BorradoresLegalesPlazosTest.php:16-23,30-36` — el guardia `\b(60|120)\b` cubre el archivo entero: si mañana el plazo ARCOP de `politica-privacidad.md:57` pasa de 30 a 60 días, el test se pone rojo aunque el texto esté bien. Conviene acotarlo a las líneas del calendario en el próximo carril.
9. `tests/Feature/Legal/BorradoresLegalesPlazosTest.php:7` — el helper `lineasDelBorrador()` va en el archivo de test y no en `tests/Pest.php` (donde viven los compartidos). Sin colisión: el nombre no existe en ningún otro archivo y el diff solo añade este test; mismo patrón que `SinVigenciaDeLaLey21719Test.php:61,81,92,124`. La suite completa lo confirma en el CI.

## Puerta pendiente antes de mergear

Suite completa, PHPStan 8 y Playwright/E2E **no se corrieron**: el plan los delega al CI del PR («El arquitecto registra el CI del PR con `ci-github.sh`») y prohibió el push al constructor. El CI tiene que pasar sobre este commit antes de fusionar. Confirmado que el cambio no rompe las pruebas que el plan no corrió: `PaginaDeSubencargadosTest.php:138` afirma una línea de la política que no se tocó, y `ListaDeSubencargadosTest.php:91,354` afirman sobre `subencargados.md` y la salida de artisan, intactos.


El último punto abierto quedó confirmado por el barrido del subagente: **no hay colisión de función global**.

- `lineasDelBorrador` aparece en **un solo archivo** de todo el repo: el test nuevo (`tests/Feature/Legal/BorradoresLegalesPlazosTest.php:7,13,27`). Ni `tests/Pest.php`, ni `tests/TestCase.php`, ni `tests/bootstrap.php`, ni `phpunit.xml` la mencionan. Sin `processIsolation`, el fatal `Cannot redeclare` no puede ocurrir.
- `composer.json` no tiene sección `files` de autoload: no hay helper globalmente autocargado que chocar.
- **Corrijo mi observación 9**: el helper **sí sigue la convención del folder**. En `tests/Feature/Legal/` la convención es helper de alcance de archivo con nombre único (`ListaDeSubencargadosTest.php:22,28,33`; `SinVigenciaDeLaLey21719Test.php:23,40,51,61,81,92,124,165,214,237`), no helper compartido en `tests/Pest.php` — ese archivo aloja los que usa más de un test (`documentoLegal`, `aprobarTextosLegales`, `abrirCandadoDeMaquetas`…). `lineasDelBorrador` lo usa solo su archivo. Ese punto queda cerrado como correcto, sin observación.
- Riesgo residual real, acotado: el helper es una función global en el proceso único de la suite, así que depende de que el nombre siga siendo único — exactamente lo que advierte el comentario de `tests/Pest.php:60-62,173-174`. Verificado único hoy; lo vigila el CI con la suite completa.

Esto no cambia el veredicto: la implementación cumple el plan, la evidencia es consistente con el diff y los tests, no hay superficie de seguridad nueva ni control debilitado, y lo único que falta es la puerta del CI (suite completa, PHPStan 8 y Playwright/E2E) que el propio plan delega al arquitecto.
## Revisor 3: tests
Now let me verify the actual files in the worktree against the plan's literal requirements.
El revisor tests no emitió veredicto: se cuenta como CAMBIOS.
VEREDICTO: CAMBIOS
