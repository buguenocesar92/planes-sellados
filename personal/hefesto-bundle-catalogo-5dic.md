# Hefesto-spa/hefesto-bundle — catálogo de kits (carril del meta-repo)

Fecha: 2026-12-06

Repo: Hefesto-spa/hefesto-bundle (meta-repo de las herramientas de Hefesto)
Estado inicial: rama local `feature/catalogo-herramientas` sobre `develop` (base `e943f85`), sin commits publicados.
Qué hice: definí el formato de la entrada de catálogo, su esquema, un generador, un validador con tests y
publicación por el protocolo (PR a `develop`, CI, merge, release a `main`).

## Qué construí

| Artefacto | Ruta |
|---|---|
| Esquema de la entrada | `catalogo/esquema.json` |
| Catálogo consolidado | `catalogo/catalogo.json` (8 entradas) |
| Documentación del catálogo | `catalogo/README.md` |
| Generador (arma el catálogo desde los kits) | `scripts/generar-catalogo.py` |
| Validador | `scripts/validar-catalogo.py` |
| Tests | `tests/catalogo/test_catalogo.py` |
| Objetivos de Make | `test-catalogo`, `validar-catalogo`, `validar-catalogo-esquema` |
| CI | `.github/workflows/ci.yml`: pasos `validar-catalogo-esquema` y `test-catalogo` |

Todo está en la rama `feature/catalogo-herramientas` del worktree
`/home/cesar/Dev/ai-worktrees/hefesto-bundle-catalogo` (clon del meta-repo, base `e943f85` + `develop` actual).

## Formato de la entrada de catálogo

Cada kit tiene una entrada con ocho campos obligatorios (`catalogo/esquema.json` es la fuente de verdad; el
validador lo aplica antes de mirar el disco):

- `nombre` — el kit (carpeta del repo hermano).
- `software` — `nombre`, `version`, `fuente`: qué software de terceros despliega el kit.
- `receta` — `repositorio`, `compose`, `env_example`: dónde está la receta de despliegue.
- `variables_entorno` — `requeridas` y `secretas` (solo nombres, nunca valores).
- `estado_despliegue` — `estado` y `fuente` (de dónde sale el estado).
- `url` — la URL del despliegue, `null` si no consta.
- `contrato_respaldo` — `estado`, `scripts`, `piezas`, `test`, `probado`, `fuente`.
- `licencia_tercero` — `spdx`, `declaracion`, `fuente` y `ley_17_336` (`estado`, `nota`), que es la revisión
  jurídica de redistribución, avisos y atribuciones (Ley 17.336).

Regla: lo que no consta en el kit queda `null`; no se rellena por inferencia.

## El validador

`scripts/validar-catalogo.py` revisa tres cosas:

1. Que cada entrada tenga los campos obligatorios y respete `catalogo/esquema.json` (validador de JSON Schema
   propio, sin dependencias: la CI no puede depender de instalar paquetes).
2. Que cada variable de entorno declarada exista en el `.env.example` del kit.
3. Que el compose del kit sea válido (`docker compose --env-file .env.example -f compose config --quiet`).

Uso:

```sh
make validar-catalogo-esquema                      # solo esquema: no necesita los kits hermanos (es lo que corre en CI)
make validar-catalogo INVENTARIO_RAIZ=/ruta        # completo: además .env.example y docker compose config
make test-catalogo                                 # tests del esquema y del validador
```

Evidencia local (rama `feature/catalogo-herramientas`):

```
$ make test-catalogo
Ran 5 tests in 0.005s
OK

$ make validar-catalogo-esquema
catálogo válido: 8 entrada(s) (solo esquema)

$ python3 scripts/validar-catalogo.py --catalogo catalogo/catalogo.json --raiz-inventario /home/cesar/Dev/personal/mvp
catálogo válido: 8 entrada(s)          # exit 0, con docker compose config real sobre los 8 kits

$ # prueba negativa: quitar un campo obligatorio y agregar una variable que no está en el .env.example
$ python3 scripts/validar-catalogo.py --catalogo roto.json --raiz-inventario /home/cesar/Dev/personal/mvp
error: catalogo.entradas[0]: falta el campo obligatorio 'licencia_tercero'
error: entradas[0]: falta el campo obligatorio 'licencia_tercero'
error: entradas[1].variables_entorno: VAR_QUE_NO_EXISTE no está declarado en .../.env.example
catálogo inválido: 3 error(es)          # exit 1
```

## Catálogo consolidado

`catalogo/catalogo.json` tiene **8 entradas**, generadas desde los `scripts/kit.json` que ya dejaron los otros
carriles: academia-moodle, analitica-metabase, atencion-chatwoot, boletines-listmonk, enlaces-shlink,
ideas-fider, notas-memos, reuniones-rallly.

El generador (`scripts/generar-catalogo.py`) recorre `*/scripts/kit.json` del inventario y arma la entrada con lo
que hay en el kit: scripts de respaldo, piezas, test de respaldo, `.env.example` y compose. Los metadatos de
software y licencia (nombre, versión, SPDX) están en una tabla del generador para los 8 kits conocidos; para un
kit nuevo cae al `software`/`version` del propio `kit.json` y deja la licencia en `null` hasta que alguien la
cargue. Por eso el catálogo **no está cerrado**: depende de los `kit.json` que sigan llegando de los demás
carriles.

## Plantilla por tenant y contrato de secretos (revisado, sin cambios)

- `make render ID=c7k2m9x SLUG=ferreteria-sur PLAN=intermedio DOMINIO=hefesto.example` → renderiza
  `salida/c7k2m9x/compose.yml` con los 5 servicios del pack (wordpress, wp-cli, wp-db, odoo, odoo-db).
- `docker compose -f salida/c7k2m9x/compose.yml config --quiet` → exit 0.
- El compose renderizado solo lleva placeholders (`${WP_DB_PASSWORD}`, `${WP_DB_ROOT_PASSWORD}`,
  `${ODOO_DB_PASSWORD}`, `${RESEND_SMTP_KEY}`); cero valores literales de secreto.
- `scripts/verificar-sops.sh --estricto` → exit 0: el contrato SOPS+age sigue coherente.

## Publicación

- PR a `develop`: #21 → https://github.com/Hefesto-spa/hefesto-bundle/pull/21
  - Commits: `018f976` (formato, generador y validador) y `9aa122a` (el esquema manda y la CI lo comprueba).
  - CI del PR: run 47634278387, `Pruebas y lint (sin servicios externos)` **success** y
    `n8n contrato Flow (contenedores)` **success**.
  - Merge a `develop`: **776d256** (merge commit), 2026-12-06 09:49.
- Release a `main`: PR #22 → https://github.com/Hefesto-spa/hefesto-bundle/pull/22
  - CI del PR: run 47635245223, `Pruebas y lint` **success** (8m7s) y `n8n contrato Flow` **success** (9m33s).
  - Merge a `main` con `AUTORIZAR_MAIN=1 gh pr merge --merge`: **3a859b8** (merge commit), 2026-12-06 10:00.
- En `main` quedan `catalogo/README.md`, `catalogo/catalogo.json` y `catalogo/esquema.json` (verificado por la API).
- **Despliegue**: este repo no despliega desde GitHub (sus workflows son `ci.yml`, `e2e-n8n.yml`,
  `fixture-registro.yml` y `n8n-pendientes.yml`; no hay `imagen.yml` ni flujo de despliegue). No hay nada que
  verificar en producción para este carril.
- **Fallo previo en `main`, no de este cambio**: el workflow `E2E n8n` falla por entorno, igual que antes del
  merge: el secret `REGISTRO_READ_TOKEN` del environment `e2e-n8n` no lee `Hefesto-spa/hefesto-registro`
  (HTTP 404, "Invalid API Token" no: 404 del recurso). Falta un fine-grained PAT con la organización
  `Hefesto-spa` como dueña, repositorio `hefesto-registro`, permiso Contents: Read-only. Es del carril que
  cierra `hefesto-registro`.

## Qué quedó a medias

1. **Codex quedó sin cuota a mitad del carril.** La corrida de Codex murió con
   "You've hit your usage limit ... try again at Dec 10th, 2026 9:37 AM" (cuota de la cuenta ChatGPT, no del
   repo). Lo que había hecho quedó a medias y lo terminé a mano: el commit, el PR, la CI y el merge.
2. **El ciclo de alta contra la API real no se pudo ejecutar.** `scripts/ciclo/alta.sh` nunca se ha corrido contra
   un servicio real (lo dice el README) y hoy no se puede:
   - el token de Cloudflare en `~/.config/cloudflare/cf.token` **no sirve**: la API responde
     `Invalid API Token` (código 1000) en `/user/tokens/verify`; sin él no hay `dns.web` ni `dns.erp`;
   - no hay token de Chatwoot Platform (`CHATWOOT_PLATFORM_TOKEN_FILE`) si el plan usa Chatwoot;
   - no hay un dominio, slug y `CLIENT_ID` de prueba designados, ni un destino DNS público real: el único
     servidor de Coolify es `localhost` (`i8gy1ttwvt37u84nvudpgejo`, ip `host.docker.internal`);
   - falta `tenants/<id>/secretos.sops.env` (el paso `secretos.generar` lo crea, pero `secretos.env` queda
     cifrado con sops y hay que descifrarlo).
   Con eso listo, el ciclo es: `scripts/ciclo/alta.sh --ejecutar --id <id> --slug <slug> --plan <plan>
   --dominio <zona>` y después `scripts/ciclo/eliminar.sh`.
3. **`alta.sh` despliega un pack, no un kit.** El ciclo renderiza `packs/<rubro>` (hoy `minimarket`) y crea un
   servicio Coolify del tenant; no es la ruta de despliegue de los 58 kits de software, que traen su propia
   receta en su repo (`deploy/compose.yaml`). Los kits de prueba que se propusieron
   (`hefesto-utilidades-it-tools`, `hefesto-suscripciones-wallos-sqlite`) todavía no tienen `scripts/kit.json`,
   así que tampoco están en el catálogo.
4. **El catálogo tiene 8 de 58 kits.** Faltan los `kit.json` de los demás carriles.
5. **`licencia_tercero.ley_17_336.estado` está en `pendiente` en las 8 entradas**: es revisión jurídica de
   redistribución, avisos y atribuciones (Ley 17.336), no técnica.
6. **El fixture `tests/n8n/fixtures/hefesto-registro/` no se tocó** en este carril (lo cierra otro carril).
