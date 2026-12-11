# Contrato CMS → Astro

El preset `--frontend=astro-react` trata el contenido de Filament como un contrato
de compilación, no como JSON arbitrario. En cada build se consultan:

- `GET /api/v1/schema` para descubrir recursos y sus campos.
- `GET /api/v1/resources/{resource}?limit=200&page=N` para obtener todas las
  páginas de registros que alimentan `getStaticPaths()`.

Los eventos externos pueden solicitar una reconstrucción mediante
`POST /api/v1/webhooks/cms`. El cuerpo contiene `resource`, `action` y
opcionalmente `key`; la petición debe incluir los tres headers HMAC descritos en
el contrato OpenAPI. El `event_id` se guarda en un outbox idempotente.

## Invariantes

Cada recurso debe tener un `slug` URL-safe (`a-z`, números y guiones simples),
ser único y declarar `endpoints.collection` y
`endpoints.item_template` coherentes con ese slug. El descriptor canónico también
incluye `aliases`, `model`, `plural_label`, `slug_key`, `fields`, `count` y
`static_paths`. Cada registro debe tener un `slug` URL-safe único dentro de su
recurso, un título y atributos serializables. Si existe
`attributes[slug_key]`, debe coincidir con `record.slug`.

Estas reglas evitan que un dato nuevo genere una ruta ambigua, una colisión en
Cloudflare Pages o un enlace que no pueda compilar Astro. Las rutas previstas se
validan antes del build y se materializan como:

```text
/<resource>/<slug>/
```

## Validación local

Desde un proyecto generado:

```bash
npm --prefix frontend-astro run test:contract
npm --prefix frontend-astro run validate:cms
npm --prefix frontend-astro run check
npm --prefix frontend-astro run build
```

`test:contract` incluye un snapshot válido y casos negativos de slug duplicado,
slug inseguro y desalineación entre `slug` y `attributes[slug_field]`. `validate:cms`
permite validar el snapshot directamente y falla con un mensaje accionable.

## Preview por Pull Request

El workflow específico del preset (`.github/workflows/astro-cloudflare-pages.yml`)
se ejecuta en PR hacia `main` o `develop`. Siempre corre el contrato, TypeScript y
el build. Si el PR proviene del mismo repositorio y existen los secretos de
Cloudflare, publica además en la rama Pages `pr-<número>`; el log de Wrangler
contiene la URL de preview.

Los PR provenientes de forks nunca reciben tokens. En ese caso se compila contra
`content/snapshot.json`, se ejecutan las mismas pruebas y se omite solamente el
deploy de preview.

## Flujo de un cambio en Filament

1. Filament guarda un recurso mediante la API privada.
2. El observador dispara `repository_dispatch` (`hefesto-scaffolding-updated`).
3. GitHub Actions ejecuta el contrato, descubre los slugs nuevos y compila Astro.
4. Si un slug incumple el contrato, el build falla antes de publicar; la versión
   anterior de Pages permanece intacta.

No se modificó el workflow CI general del scaffold. El contrato y el preview viven
en el blueprint que viaja únicamente con los proyectos que eligen Astro + React.

## Relevo del outbox

La fila del rebuild (`headless_rebuild_outbox`) la escribe el observador de forma
síncrona, dentro del mismo `save()` o `delete()` y después de la sentencia que guarda
el cambio. Comparte transacción con el cambio de negocio solo si quien guarda abrió una
transacción (`DB::transaction`, o `->databaseTransactions()` en el panel de Filament, que
este scaffold no activa): en ese caso deshacerla se lleva también la fila y el aviso a la
cola. Sin transacción abierta son dos escrituras independientes: si la del outbox falla,
el cambio queda guardado sin fila en el outbox, la excepción llega a quien guardó y ese
rebuild hay que pedirlo de nuevo (volver a guardar el registro o
`POST /api/v1/webhooks/cms`).

El job de la cola entrega la fila en el acto; el relevo agendado
(`hefesto:rebuild-outbox relevar`, cada minuto) barre lo que la cola perdió —
Redis vaciado, worker muerto a mitad de una entrega, reintento vencido— y el
reclamo con `FOR UPDATE SKIP LOCKED` sobre la fila impide la doble entrega.

- Reintentos: `base · 2^(intentos-1)`, con techo y tope de intentos
  (`HEFESTO_REBUILD_MAX_ATTEMPTS`, `HEFESTO_REBUILD_BACKOFF_BASE_SECONDS`,
  `HEFESTO_REBUILD_BACKOFF_CAP_SECONDS`, `HEFESTO_REBUILD_STALE_AFTER_SECONDS`).
- `X-Hefesto-Event-Id` es la clave de idempotencia: el destino debe usarla para
  descartar duplicados.
- `hefesto:rebuild-outbox estado|relevar|reintentar` diagnostica y recupera;
  `reintentar <event_id>` devuelve una fila fallida al relevo.
- Los motivos de error son códigos (`github_dispatch:http_503`, `connection`,
  `unexpected:<Clase>`), nunca mensajes de excepción ni URLs.

**Aviso:** las filas y los registros anteriores a este cambio pueden contener la
ruta del deploy hook de Cloudflare, y con ella su secreto. Ese secreto se rota
del lado de Cloudflare y las filas anteriores se pueden purgar a mano.
