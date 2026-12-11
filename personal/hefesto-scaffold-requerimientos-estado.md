# hefesto-scaffold — módulo requerimientos: estado para publicar (27-nov)

Spec: `docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md` (rama `feature/requerimientos-spec`, e73e8a7).
Todo lo que sigue está aprobado por Opus (salida 0 de `revisar`), commiteado en local y sin CI nuevo.

## Ramas y orden de publicación

| Orden | Rama | Punta | Estado | Espera |
|---|---|---|---|---|
| 1 | `feature/req-nucleo` (R2) | 4d0730e | PR #145 abierto, al día con origin | CI (slots) + #146 en develop (composer audit) |
| 2 | `feature/req-datapy` (R3) | 24a4aa2 | PR #143 abierto; **4 commits sin push** (troceo del anonimizador) | push + CI + #146 |
| 3 | `feature/req-api` (sobre integración; trae R4+R5+anon+API) | 8b71c6a | sin remoto | #145 en develop → PR |
| — | `feature/req-integracion` / `req-github` / `req-filament` | d351fcd / 2f8aa5c / 8d2f947 | contenidas en `req-api` | no publicar por separado |
| 4 | `feature/req-contrato` (R1) | fa01586 | sin remoto | `feature/sm-contrato` (o `cierres-aceleracion` #144) en develop → rebase |
| 5 | `feature/req-mejoras` | 1fb5a16 | sin remoto, sobre R1 | R1 en develop |

Gitflow: cada PR a develop con CI verde estricto (`gh pr checks` sale 0, todos los checks en pass o skipping, `headRefOid` = HEAD), merge sin `--delete-branch`.

## Bloqueos externos

- Slots de CI: reservados para seguridad-graneros (dev-49). Después va el resto de muni y al final Hefesto.
- `composer audit` rojo en develop (symfony / league/csv): lo cierra el PR #146 de otra sesión.
- El CI personal no tiene slots propios, solo prestados. La causa probable es `CI_SLOTS_SIN_CACHE` ausente o ilegible en `/etc/ci-xeon/config.env`, y requiere root (César).

## Decisiones o acciones de César

- Reconectar v0 (`/mcp`) para R6 UI: asistente de 3 pasos y seguimiento, contra `presets/modulos/requerimientos/resources/openapi/requerimientos-v1.json`. Hay parada obligatoria para mostrártelo antes de integrar.
- `.env` de cada despliegue: `REQUERIMIENTOS_COMPROBANTE_KEY`/`_KID`, `REQUERIMIENTOS_ANONIMIZADOR_URL`/`_TOKEN`, `REQUERIMIENTOS_GITHUB_REPOS` y el token de GitHub de la entidad. Sin ellos el módulo falla cerrado.
- Despliegue por entidad (Hefesto / muni con `entidad: muni`): pendiente de decidir; fuera de alcance de esta fase.

## Pendiente técnico

- R7 `hefesto_schema_map`: espera que `mcp-contexto` entre a develop.
- `@modulo/@ui/@table/@flow` en `requerimiento.tsp`: espera la librería de `md-contrato`.
- R8 cierre: `schema:verify`, `test`, `lint --strict`, `security --sbom --sast --sca`, `/security-review` y una revisión Opus del diff integrado, todo una vez haya CI.
- UI Filament sin capturas en navegador real: requiere `module add` (carril de import) para registrar el plugin.
- PHPStan del scaffold completo no corrido en local (más de 10 min); solo se corrió por carril y lo cubre el CI.
- DeepSeek no criticó ningún plan (sin saldo o freno de secretos).

## Cambio de modelos (27-nov, tras agotarse Fable a las 17:43; vuelve el 4-dic)

Desde ahora: Opus 5.5 arquitecto; construyen haiku, sonnet o MiniMax según la tarea; revisa Antigravity y, si no responde, Opus.
No queda ningún carril de código lanzable: R6 espera que se reconecte v0 (comprobado 27-nov: «needs to be reconnected»), R7 espera `mcp-contexto` y `@modulo/@ui` espera `md-contrato`.

## 28-nov: develop integrado, R6 portal y CI

- develop integrado en local en R2 (e2c4c5b), R3 (ca87908), req-api (b346090), R1 (39e6cf9) y mejoras (8091a97). Verificado: Pest del módulo 242, data-py 575, Generador 604, statemachine 61 y PHPStan del módulo OK. Construyeron sonnet (merges) y haiku (verificación).
- R6 `feature/req-portal` (d19684a, sobre req-api): portal Astro 7 + React 19 en `presets/modulos/requerimientos/portal/` y `HefestoFlow` en el preset astro-react. Construyó MiniMax-M3 (llegó al tope de 150 turnos con las 6 tareas commiteadas) y lo aprobó Antigravity (gemini-4-argon-high). Haiku agregó el subrayado de enlaces (WCAG 1.4.1). Resultados: Vitest 24, Playwright 27 (24 capturas con axe WCAG 2.2 AA, contraste incluido) y prueba de teclado. **Espera el visto bueno de César sobre las capturas** (`.superpowers/minimax/req-portal/capturas/`).
- CI: #145 y #143 empujados. Los jobs «Proyecto generado» del #145 fallan porque GitHub borró la caché `composer-Linux` y el paso de PR no tiene token para los paquetes privados. dev-01 la está recreando; después se relanzan solo los jobs fallidos (`gh run rerun <id> --failed`).
