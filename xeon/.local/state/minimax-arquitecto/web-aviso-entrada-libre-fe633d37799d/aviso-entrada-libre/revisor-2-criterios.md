He revisado el diff de esta ronda, el estado completo de la implementación y la evidencia de verificación. Resumen:

# Revisión ronda 2 — «aviso entrada libre»

**Alcance revisado:** `diff.patch` = 1 archivo (`app/Http/Controllers/Sitio/PortadaController.php`, commit `8edd16e`). Como el diff de esta ronda es solo el último commit, tomé además el estado completo de la feature (13 archivos) para poder marcar cada criterio del plan.

## Criterios de aceptación

**Tarea 1 — esquema, modelo, scope**
| Criterio | Cumple | Evidencia |
|---|---|---|
| 5 columnas aditivas, `down()` las borra | ✅ | `database/migrations/2026_11_26_000001_…php:24-55` (con `hasColumn` y `dropColumn`) |
| 5 columnas en `$fillable`, casts, `@property` | ✅ | `app/Models/FeriaEnVivo.php:170-186`, `:191-213`, `:50-54` |
| `scopeAvisosDeEntradaLibre` con `feria_id` y **sin** `visibles()` | ✅ | `app/Models/FeriaEnVivo.php:254-259` |
| `esAvisoDeEntradaLibre`/`tituloDelAviso`/`textoDelAviso`/`puntosDelAviso` | ✅ | `app/Models/FeriaEnVivo.php:264-311` (filtra no-strings y vacíos; cae a los 3 por omisión) |
| Estado de factory | ✅ | `database/factories/FeriaEnVivoFactory.php:87-90` |
| SQL de migración con propósito/ALTER/control/riesgo/rollback | ✅ | `docs/migraciones/2026-11-26-…sql.txt:1-33` |
| Tests 1-5 del modelo | ✅ | `tests/…/FeriaEnVivoAvisoEntradaLibreModeloTest.php:13-86` |

**Tarea 2 — portada y JSON**
| Criterio | Cumple | Evidencia |
|---|---|---|
| Portada: unión `publicables ∪ avisosDeEntradaLibre`, sin duplicados, `formulario` cargado | ✅ | `PortadaController.php:81-91` (una sola consulta con OR agrupado — sin duplicados por construcción) |
| JSON 200 en modo aviso con `puestos/inscripcion/actualizadoEn` null, `intervalo` y `ahora` | ✅ | `FeriaEnVivoController.php:44-51` + `:87-100` (mismo `Cache-Control`) |
| Sin exigir página de ferias ni formulario visible | ✅ | `FeriaEnVivoController.php:44-47` (la rama de aviso va **antes** del `abort_unless`) |
| Comportamiento no-aviso idéntico (mismos 404) | ✅ | `FeriaEnVivoController.php:53-64` sin cambios |
| Ficha `/ferias/{slug}` y consulta siguen 404 | ✅ | `tests/…/FeriaEnVivoAvisoEntradaLibrePortadaTest.php:111-123` |
| Tests 1-7 de portada | ✅ | `tests/…/PortadaTest.php:50-123` |

**Tarea 3 — vista y estilos**
| Criterio | Cumple | Evidencia |
|---|---|---|
| Chip `Entrada liberada` | ✅ | `feria-en-vivo.blade.php:360-362` + CSS `ferias.css:94` |
| Botones: «Cómo llegar» → `#idMapa`, «Ver horario» → `#id-horario`, ninguno a la inscripción | ✅ | `feria-en-vivo.blade.php:372-390`; destino `id` en `:588` |
| Sin `data-firebase` en aviso | ✅ | `feria-en-vivo.blade.php:42` (`$firebase = null`) → `:321` no lo imprime |
| Tarjeta aviso `div`, rótulo + punto `aria-hidden`, `<h3>`, párrafo, `<ul>` con check SVG | ✅ | `feria-en-vivo.blade.php:449-469` |
| Datos: Fechas/Horario, «Acceso», «Comerciantes»; sin «Inscripción» ni «Consulta tu inscripción» | ✅ | `:577-625`, `:626-641`, `:674` |
| Todo escapado, sin `style=`, SVG con `aria-hidden`/`focusable` | ✅ | `:453-467`; test `…VistaTest.php:161-181` |
| CSS nuevo con variables `--feria-*` | ✅ | `ferias.css:237-244` (aviso), `:94` (chip libre) |
| Sin modo aviso el HTML queda idéntico | ✅ | suite completa verde; `…VistaTest.php:183-196` (regresión) |

**Tarea 4 — panel**
| Criterio | Cumple | Evidencia |
|---|---|---|
| Sección «Aviso de entrada libre» después de «Dónde se muestra» | ✅ | `FeriaEnVivoResource.php:112-153` |
| Toggle con label y helperText del plan | ✅ | `:114-118` |
| `aviso_titulo` (255), `aviso_texto` (1000), `aviso_puntos` (≤6, ≤120), `aviso_comerciantes` (255) | ✅ | `:120-150` |
| Textos visibles solo con el toggle encendido | ✅ | `:124`, `:131`, `:138`, `:149`; test `…PanelTest.php:91-102` |
| `ToggleColumn` «Aviso entrada libre» | ✅ | `:398-400` (+ guarda de permiso `update`, con test `…PanelTest.php:123-145`) |
| Tests 1-4 del panel (incluye 256 chars falla) | ✅ | `…PanelTest.php:38-89` |

## Comandos de verificación del plan

| Comando | exit | Evidencia (`verificacion.txt`) |
|---|---|---|
| `pest …AvisoEntradaLibreModeloTest.php` (t1) | 0 | l.235 `fin tarea=1 rojo=0 exit=0` (rojo previo en l.221, exit=2) |
| `pest …AvisoEntradaLibrePortadaTest.php` (t2) | 0 | l.305 `fin tarea=2 rojo=0 exit=0` (rojo en l.236-290) |
| `pest tests/Feature/Ferias` (t3) | 0 | l.1158 `fin tarea=3 rojo=0 exit=0` — 331 passed (1632 assertions) |
| `pest …AvisoEntradaLibrePanelTest.php` (t4) | 0 | l.1303 `fin tarea=4 rojo=0 exit=0` (rojo en l.1245 y l.1289) |
| `pest` (suite completa) | 0 | l.20064-20067 — `10 skipped, 2435 passed (8512 assertions)`, `fin tarea=final exit=0` |
| `phpstan analyse --memory-limit=2G` | 0 | l.20169-20174 — `[OK] No errors` |
| `pint --test --dirty` | 0 | l.20175-20177 — `{"result":"passed"}` |
| `red-team-fuzzer .` | 0 | l.20068-20075 — 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 | l.20076-20127 — 0 ALTO, 0 MEDIO, 5 BAJO (olores preexistentes: clases grandes) |

La suite completa (l.1304-20067) corrió **después** de las cuatro tareas en verde (l.1303) y con el código actual: los 5 hallazgos BAJO citan líneas que coinciden con el árbol actual (`FeriaEnVivoResource.php` 479 líneas, `FeriaEnVivo.php` 528, blade l.218, `PortadaController::index` 76 líneas = l.28-103), y el red-team/UPD corrieron sobre el diff contra `a0529ba` (13 archivos). La suite en verde **no puede** ser anterior a `8edd16e`: la versión `concat` que ese commit reemplazaba generaba 3 consultas con `formularios_embebidos` y rompía el candado de `FormulariosPorZonaTest` (`tests/Feature/Sitio/FormulariosPorZonaTest.php:330-348`); la versión nueva emite 1 sola consulta (`PortadaController.php:81-91`) porque `Relation::getEager()` no dispara la consulta de carga cuando la colección va vacía (`vendor/…/Relations/Relation.php:244-249`).

## Seguridad
- **XSS:** los cuatro textos del panel salen con `{{ }}` (`feria-en-vivo.blade.php:457-458, 465, 622`); hay test con `<script>` (`…VistaTest.php:161-175`).
- **IDOR / fuga de datos del formulario no publicado:** en modo aviso se anulan `$puestos`, `$inscripcion` y `$firebase` (`feria-en-vivo.blade.php:39-43`); no hay `data-cupos`, `data-tabla=`, `data-firebase` ni `data-estado-inscripcion` (`…VistaTest.php:110-133`); la ficha y la consulta siguen 404 (`…PortadaTest.php:111-123`).
- **Endpoint JSON:** responde 200 con cinco claves y tres nulos (`FeriaEnVivoController.php:87-100`); no expone contadores de inscripción de un formulario no publicado. La ruta conserva su `throttle:60,1` (`routes/sitio.php:205-208`, sin tocar).
- **Consola/secretos:** no hay credenciales en el diff; los `firebase_*` son columnas preexistentes y en aviso no se imprimen.
- **CSP:** sin estilos en línea ni `innerHTML`; el guion no se tocó (fuera de alcance) y es defensivo con los elementos ausentes (`resources/js/feria-en-vivo.js:595-618, 711, 956-958`), y `datosValidos()` devuelve `{}` —no `null`— para el payload del aviso, así que `ajustarDesfase(crudo.ahora)` **sí** se ejecuta (`feria-en-vivo.js:544-552`): la cuenta regresiva recibe la hora del servidor, como pide el plan.
- **Permisos del panel:** el interruptor de la tabla exige `update` (`FeriaEnVivoResource.php:400`), con test (`…PanelTest.php:123-145`).

## Fuera de alcance
Los 13 archivos tocados son exactamente los del plan (migración, SQL, modelo, factory, los dos controladores, la vista, el CSS, el resource y los 4 tests) — coincide con «13 archivos analizados» del red-team (l.20071). No se tocaron `TransparenciaController`, `ConsultaDeInscripcionController`, `CatalogoDeFerias`, `routes/`, `resources/js/`, `phpunit.xml`, docker, `.githooks/` ni `composer.lock`. No se encendió el aviso en ninguna fila por migración ni seeder (la migración nace apagada; el panel lo enciende).

## Observaciones (NO bloqueantes)
1. **Contraste verificado a mano, no por el candado automático.** `ContrasteDelSitioTest` no mide ninguna regla del bloque: `ContrasteWcag::color()` (`tests/Support/ContrasteWcag.php:127-177`) devuelve `null` ante `var(--feria-*)`, así que las reglas con variables se saltan. Calculé los pares nuevos con esa misma fórmula y las tres operaciones: `--feria-acento` #F5B82E sobre `--feria-tarjeta` #0C4A4F = **5,59:1** normal, 6,84:1 con «contraste alto», 4,80:1 con «contraste alto + invertido»; `--feria-menta` 8,49:1; blanco sobre `--feria-fondo-hondo` 14,34:1; chip `--feria-verde-hondo` #2F7D3B con texto blanco **5,10:1** normal / 5,19:1 con filtro / 8,13:1 invertido. Todos ≥ 4,5:1 en los tres estados. Cumplido, pero conviene saber que el candado del repo no lo cubre.
2. En modo aviso la `<section>` conserva `data-sin-datos data-faltan-puestos data-falta-inscripcion` (`feria-en-vivo.blade.php:318-320`), porque `$puestos`/`$inscripcion` se anulan a null. Ni `feria-en-vivo.js` ni `ferias.css` leen esos atributos: es ruido inerte.
3. La URL del JSON (`/ferias/{slug}/en-vivo.json`) queda en `data-url-respaldo` (l.316), como pide el plan; el test distingue esa URL de la de la ficha (`…VistaTest.php:113-126`).

No encontré incumplimientos del plan, problemas de seguridad ni cambios fuera de alcance.

VEREDICTO: APROBADO
