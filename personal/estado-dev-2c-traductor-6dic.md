# Estado dev-2c (traductor), 6-dic-2026: pausa hasta el 10-dic (decisión de César vía dev-8e)

Nada corre: constructores detenidos con TaskStop sobre tareas propias (sin pkill). Ningún proceso vivo verificado.

## Kits Odoo (César: se TERMINAN)

| Kit | Worktree | Rama / PR | Estado |
|---|---|---|---|
| cotizaciones | `~/ai-worktrees/kit-cotizaciones-odoo` | `feature/ci-kit`, PR #1 en rojo | Plan sellado `kit-cotizaciones-odoo`, base `64b8e99`. Sin código construido |
| arriendos | `~/ai-worktrees/kit-arriendos-odoo` | `feature/ci-kit`, PR #1 en rojo | Plan sellado `kit-arriendos-odoo`, base `279b47d`. Sin código construido |

- **Por qué el PR está en rojo:** es un rojo real. La rama solo trae `docs/`, sin `compose/ odoo/ mappings/ seed/ scripts/`.
- **Qué hace el plan:**
  - especificación: el plan de octubre del repo más `docs/SPEC.md`; patrón: `~/ai-worktrees/_ref/hefesto-reservas-odoo`;
  - test de estructura sin Odoo en `tests/test_estructura_kit.py`;
  - job de CI que instala el módulo en `odoo:19.0` y corre sus tests en GitHub.
- **Críticas:** se sellaron sin crítica externa (`ARQ_CRITICA_PLAN=0`, motivo escrito en el plan): gemini vetado, Copilot en enfriamiento, DeepSeek sin saldo y Codex hasta el 10-dic.
- **Generador de los planes:** `~/ai-worktrees/_carriles/kits-odoo/generar-planes.py`. Sellar con `commitear-y-sellar.sh <kit>`, que usa `ARQ_CRITICOS=copilot,deepseek` y nunca gemini.
- **Para retomar:**
  - `bash ~/ai-worktrees/_carriles/kits-odoo/construir-tras-enfriamiento.sh <kit> 0` (MiniMax, no sensible).
  - Revisa MiniMax meticuloso. Después, push de `feature/ci-kit` y `ci-github.sh`.
- **MiniMax:** la sonda devuelve rc=0 siempre y el resultado real está en lo que imprime. A las 14:18 del 6-dic la cuenta principal respondía «ok» y cuenta2 «sin_saldo».

## Kits n8n (César: workflows POR KIT, JSON importable en el n8n del cliente, sin alojar n8n)

- **Inventario:** 54 filas en `~/Dev/personal/mvp/hefesto-mvps-coolify/apps.tsv`, que corresponden a 53 repos.
  - 48 tienen API o webhooks.
  - Quedan fuera los 6 que no: boveda, velocidad, diagramas, utilidades, reuniones y studio.
- **Referencia de formato:** `~/Dev/reports/personal/worktrees/reference-hefesto-bundle/n8n/`.
  - Los JSON van con `active:false` y credenciales por nombre, sin secretos.
  - Sin nodos Code; firma HMAC con `X-Hefesto-Signature`.
  - Tests con `node --test` y bats.
- **Cobros (sensible, espera a Codex el 10-dic):** taller, arriendos, cotizaciones, distribuidora, academia, crm, eventos, publicaciones, tiempo y ordenia.
- **Licencia:** entregar JSON importable está bien. Alojarle n8n al cliente no está permitido (Sustainable Use License); el README del bundle lo deja solo para uso interno.
- **Sin plan escrito todavía.** Siguiente paso: plantilla de plan más tandas de MiniMax, en un worktree por kit.

## Hefesto Bolsillo (César: SOLO bencina, piloto de 10-20 usuarios)

- **Repo local:** `~/ai-worktrees/hefesto-bolsillo` (rama `main`; `develop` en el mismo commit).
  - Generado con `scaffold new` desde `hefesto-scaffold` develop `5ede6e46` (`--shared=hefesto --frontend=astro-react --db=postgres`).
  - Commits: `09769fd` (generado) y `53fa873` (spec).
- **Spec:** `docs/superpowers/specs/2026-12-06-bolsillo-bencina-mvp-design.md`.
  - Laravel solo, sin data-py.
  - Radio de 5, 10 y 20 km; ordena por precio y luego por distancia.
  - Piloto cerrado con código de invitación.
  - No guarda ubicación ni texto de los mensajes; `BAJA` borra todo.
- **Remoto:** `Hefesto-spa/hefesto-bolsillo` creado privado y **vacío**.
  - El push de `develop` lo bloquea strix-guard por `sk_live_abc123`, el ejemplo falso de `laravel-best-practices/rules/config.md:35` que copia el scaffold.
  - La allowlist la decide César y el arreglo de origen va en el scaffold el 10-dic.
  - El push directo a `main` lo bloquea el pre-push, así que `main` sale por PR de release.
- **Prerrequisitos de César:** el token de la API de la CNE (v3, va en la query) y un número de WhatsApp Business con la app de Meta verificada.
- **Siguiente paso:** plan del cliente CNE con fixtures y la búsqueda de las 3 más baratas. No es sensible: puro PHP, Pest Unit, que corre local sin base de datos (la suite Unit dio 53 passed).
  - La parte de WhatsApp y el piloto (teléfonos cifrados, firma del webhook) es sensible: construye sonnet y revisa otra casa.

## Avisos para el arnés (dev-74)

- `claude-arquitecto.sh sellar` lanza agy por defecto (`CRITICOS_DEFECTO='gemini,copilot,deepseek,opus'` en `criticos.sh`). Hay que usar siempre `ARQ_CRITICOS` sin gemini.
- El 6-dic maté los agy de mis sellados; en esa pasada pude haber matado alguno de otra sesión.
- Todo repo nuevo del scaffold va a chocar con strix-guard por el ejemplo de la skill.
