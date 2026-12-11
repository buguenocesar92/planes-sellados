# Estado de dev-dd (paquetes Hefesto), 6-dic: pausa hasta el 10-dic

Carril: los paquetes hefesto-laravel-* (shared, ui, mfa, candados, arcop-panel, acceso).

## Cerrado hoy
- **Fusionados:**
  - releases: shared 0.3.1 (#25, a757b6b), ui 0.4.0 (#36, fc37d19) y candados 0.3.0 (#26, 81b76f3);
  - back-merges: mfa #24, arcop-panel #13 y acceso #27.
- **Tags:** creados en local, los empuja César (dev-8e ya le pasó los comandos):
  - shared v0.3.0 (e6e5105) y v0.3.1 (a757b6b);
  - ui v0.4.0 (fc37d19);
  - candados v0.3.0 (81b76f3).
- **signudoc #1:** se cerró sin fusionar, porque develop ya contiene sus imágenes.

## En curso al pausar (solo terminan la corrida)
- Back-merges main → develop: shared #26, ui #37 y candados #27. El CI de los tres está corriendo; cuando dé rc=0, le
  mando la cabeza de cada uno a dev-8e para que los fusione.
- Después: verificar que el CI de develop quede verde.

## Pendiente al 10-dic
| Qué | Dónde | Siguiente paso |
|---|---|---|
| shared #21: 0.4.0, cifrado que falla cerrado (sensible) | worktree `~/ai-worktrees/hefesto-laravel-shared-cifrado-mayor` | Codex revisa; luego merge de develop, corregir CHANGELOG y docblock, release 0.4.0 |
| mfa #14 (sensible) | borrador | espera a Codex |
| ui #19 (solo docs) | `~/ai-worktrees/hefesto-laravel-ui-docs19`, slug `docs-kit-multistack` (sellado) | `claude-arquitecto.sh revisar docs-kit-multistack` con MiniMax meticuloso. Falló hoy porque MiniMax no tenía saldo. Además, César tiene que leer la declaración de procedencia y titularidad |
| ui #26 (densidad) | `~/ai-worktrees/hefesto-laravel-ui-densidad`, con develop integrado (3a9165b) y el CI 4/4 verde | revisión de MiniMax meticuloso; después, el hito |
| Carril (a): bitácora encadenada SHA-256 (sensible) | `~/ai-worktrees/hefesto-laravel-shared-bitacora-cadena`, plan borrador `bitacora-cadena` | traer develop por merge, escribir los tests de aceptación y sellar con `ARQ_CRITICOS=copilot,deepseek,opus`. Codex construye |
| Carril (b): crypto-shredding por tenant (sensible) | `~/ai-worktrees/hefesto-laravel-shared-crypto-shredding`, plan borrador `crypto-shredding` con las decisiones D1-D3 de César incorporadas | después de la 0.4.0: traer develop por merge, escribir los tests y sellar con `ARQ_CRITICOS=copilot,deepseek,opus`. Codex construye |
| Sala limpia shared #7 y arcop-panel #7 | sus PR | después de producción: MiniMax trae develop por merge y revisa MiniMax meticuloso. Si tocan cifrado o autorización, esperan a Codex |
| Cast local en hefesto-portal y recordatorios | — | un carril por app después de la 0.5.0 de shared |

No dejo agentes ni procesos propios corriendo, salvo el vigilante de CI de los tres back-merges, que termina solo.
