# hefesto-portal · api-contenido — etapa 1b-A de la API pública

**Rama:** `feature/claude-api-contenido` · **Base:** `66816a2` (develop) · **Commits:** 5, todos locales (sin push)

## Qué se hizo

| Tarea | Commit | Qué |
|---|---|---|
| 1 | `4945b81` | `App\Support\Legal\MarkdownLegal`: la conversión Markdown→HTML de los textos legales sale de `LegalController` y se reutiliza. |
| 2 | `0af3a61` | Recurso `legal` en la API pública: términos y privacidad publicados. El cuerpo solo si el abogado aprobó ESA versión, en cualquier entorno. |
| 3 | `aa9393c` | `site_contents` en base + seeder desde `lang/` + recursos `contenido-es` / `contenido-en`. |
| 4 | `8293770` | Recurso Filament «Textos del sitio», con policy y permisos Shield, auditoría y rechazo de HTML. |
| — | `985853b` | SQL revisable de la migración (ver «Desviación»). |

**Patrón:** se aplicó el Strategy que el planograﬁó, sobre el que ya existía (`RecursoPublico` = interfaz, `RecursosController` = contexto). Tres estrategias nuevas: `DocumentosLegalesPublicos`, `ContenidoDelSitio` (abstracta) y sus dos variantes por idioma (`ContenidoDelSitioEs`, `ContenidoDelSitioEn`). Agregar un recurso sigue siendo «una clase más y anotarla en `CatalogoDeRecursos::RECURSOS`»: el controlador no tiene condicionales.

## Decisiones que conviene que sepas

- **La API nunca publica el cuerpo de un borrador**, ni en local: la vista `/legal/*` sí lo muestra fuera de producción (para poder revisarlo), la API no. Es la diferencia entre «revisar el texto» y «publicarlo».
- **El cuerpo del texto del sitio es texto plano**: la lista blanca de formato está vacía. El modelo lo rechaza al guardar y la API vuelve a filtrar al leer (una fila escrita por SQL directo con etiquetas no sale).
- **La clave, la página y el idioma de un texto no se reescriben**: son su identidad en la API. La barrera va en el modelo (eventos), no en la policy.
- **El seeder no pisa lo editado**: `firstOrCreate`. Volver a sembrar solo agrega lo que falta.
- **No se tocó `lang/` ni las vistas Blade**: el sitio sigue leyendo de `lang/`; el corte a la base es una etapa posterior.

## Verificación

| Qué | Resultado |
|---|---|
| TDD | Cada tarea con su rojo registrado antes del código (`verificacion.txt`). |
| Suite completa (`tools/dev/test-aislado.sh apicont`) | **2452 passed, 80 skipped, 0 failed** |
| PHPStan nivel 8 | `[OK] No errors` |
| Pint | `PASS` en 825 archivos; `git status` limpio |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 0 BAJO |

## Desviación del plan (una, y es del entorno)

El plan ponía «generar `docs/migraciones/<fecha>.sql`» fuera de alcance. **El repo tiene un test que falla si una migración no tiene su SQL revisado** (`RevisionFinalR5RondaDosTest`: «toda migración aparece en algún SQL de docs/migraciones»), y el plan pide `0 failed` en la suite final. Se generó el archivo con el mismo mecanismo que nombra el plan (`artisan migrate --pretend` contra una base desechable):

- `docs/migraciones/2026-11-16-site-contents.sql`

**No se aplicó a ninguna base.** Revisión y aplicación en producción quedan para César, con el flujo «Migrar», exactamente como pedía el plan.

## Notas del entorno (no afectan al código)

- El worktree no tenía `vendor/` y el `composer.lock` del checkout principal difiere (tiene cambios sin commitear de otra rama), así que se hizo `composer install` en el worktree.
- El contenedor `hefesto-portal-app-frankenphp` no está corriendo: la imagen se forzaba con `TEST_AISLADO_IMAGEN`.
- `RegistryTestUpTest` necesita `git` dentro de la imagen de prueba; con `hefesto-portal-app:latest` falla por eso (no es un fallo del código). La suite final se corrió con `hefesto-portal-test:git`, que sí lo trae.

## Lo que NO se hizo (fuera de alcance, según el plan)

- FAQ administrable (`faq.*`) y `POST` de contacto (`formulario_contacto.*`): etapa siguiente.
- Cambiar las vistas Blade o `lang/`: siguen leyendo de `lang/`.
- Sitio Astro, webhook de reconstrucción, `infra-contabo`, área `/app`, asistente/chat.
- `RolesSeeder`: los permisos `*_site_content` NO se dan a `administrator`; se dan en Roles.
- `shield:generate` con la opción de policies: sobrescribiría `SiteContentPolicy`.
- Migrar producción: el SQL queda escrito y revisable; la aplicación es manual.
