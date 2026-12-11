# Contrato Headless API v1

La API headless de Hefesto tiene dos versiones separadas:

- **Versión de ruta:** `v1`, configurable con `HEFESTO_HEADLESS_API_VERSION`.
- **Versión del contrato:** `1.0.0`, configurable con `HEFESTO_HEADLESS_CONTRACT_VERSION`.

La especificación canónica vive en [`schemas/openapi/headless-v1.json`](../schemas/openapi/headless-v1.json). No se debe modificar una ruta de v1 de forma incompatible: una incompatibilidad exige un nuevo documento `headless-v2.json` y una nueva versión de ruta.

## Superficie

El contrato se puede consultar en `GET /api/v1/openapi.json`, protegido por el mismo Bearer Token y la misma política de red privada que el resto de la API. La respuesta usa `application/vnd.oai.openapi+json;version=3.1`.

Las operaciones principales son:

- `GET /api/v1/schema`: catálogo de recursos y rutas estáticas.
- `GET /api/v1/resources/{resource}`: listado paginado con `limit`, `page` y filtros permitidos.
- `GET /api/v1/resources/{resource}/{slugOrId}`: detalle por slug o id.
- `POST`, `PUT`, `PATCH` y `DELETE` en recursos: requieren el scope `write:cms`.
- `POST /api/v1/webhooks/cms`: recibe eventos CMS firmados con `X-Hefesto-Event-Id`,
  `X-Hefesto-Timestamp` y `X-Hefesto-Signature`. No usa Bearer; la autenticidad
  se comprueba mediante HMAC-SHA256 y una ventana temporal.

Los listados devuelven `total`, `page`, `per_page` y `last_page`. El cliente Astro
recorre todas las páginas hasta `last_page`, por lo que un recurso con más de 200
registros no pierde rutas estáticas.

Todas las respuestas de registros tienen una forma estable: además de los atributos públicos del modelo incluyen `id`, `slug`, `title` y `attributes`. Los atributos sensibles se excluyen en el inspector de Filament.

## Cliente Astro

El preset `astro-react` copia el contrato a `frontend-astro/openapi/headless-v1.json` y genera los tipos en `src/lib/hefesto-api.generated.ts`:

```bash
npm run api:generate
npm run api:check
```

`api:check` compara el archivo generado con el contrato y `prebuild` lo ejecuta antes de compilar Astro. El cliente usa el prefijo versionado exportado como `HEFESTO_API_PREFIX`, por lo que las páginas no deben escribir `/api/v1` manualmente.

El snapshot local sigue siendo un respaldo de desarrollo; las compilaciones con `HEFESTO_API_URL` y `HEFESTO_API_TOKEN` consultan el contrato vivo y generan las rutas dinámicas desde `/schema`.

## Reglas de evolución

1. Añadir campos opcionales es compatible.
2. No eliminar ni cambiar el tipo de un campo requerido dentro de v1.
3. No cambiar los nombres de `operationId`.
4. Toda modificación del contrato debe actualizar el JSON canónico, el preset, el cliente generado, los tests y esta documentación.
5. La especificación no contiene secretos, tokens reales ni URLs privadas de infraestructura.
