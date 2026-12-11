# hefesto-observabilidad-ia-langfuse · langfuse-kit (Grupo A)

**Estado**: carril construido y verificado en local; **sin push/PR/merge/release/despliegue**.
**Plan sellado**: slug `langfuse-kit`, base `a37468c` (`origin/main`), 7 tareas. **Fecha**: 2026-12-10.
**Rama**: `feature/minimax-langfuse-kit` (worktree propio `/home/cesar/ai-worktrees/hefesto-observabilidad-ia-langfuse-kit`; el checkout principal tenía otra rama con trabajo de otro carril). **HEAD**: `1590c40`. **12 commits locales**.
**Revisión del arquitecto**: `ARQUITECTO_CADENA=minimax bash $S/claude-arquitecto.sh revisar langfuse-kit` → **5 (BLOQUEADO)**: el diff toca zona sensible (`compose.yaml`, `deploy/`) y MiniMax no puede aprobar ahí. **No es un fallo del trabajo**: `comprobar-entrega.sh` → **rc 0** y la aprobación queda **pendiente** de otra casa (Codex/Gemini/Copilot, sin cuota en esta sesión).

## Los cinco puntos del objetivo

| Punto | Qué pedía | Qué hay | Estado |
| --- | --- | --- | --- |
| 1 | **Receta única de despliegue** | `deploy/compose.yaml` **byte a byte** el de la raíz (atado con `cmp`), `deploy/.env.example` **solo nombres** (los mismos que los del `.env.example` raíz) y `deploy/README.md` con orden de instalación, qué se respalda y cada cuánto, pasos manuales, secretos y destinos | Hecho (`6b8465e`) |
| 2 | **Contrato de respaldo y restauración probado** | Manifiesto canónico **firmado con Ed25519** (clave pública fijada en `certs/respaldo-firma.pub`), payload **cifrado con age** (sin receptor **aborta** antes de crear nada), `check_backup.py`, destino ocupado → **código 5** con auditoría, destino alterado → **código 6**, línea base leída **de la imagen** (`docker run --pull=never --network none`) y **ensayo real con Docker** | Hecho (`11ae94b`, `c256fc1`) |
| 3 | **Secretos fuera del repo** | `.gitleaks.toml` con allowlist **de valor** (nunca de ruta) y anclada al valor exacto; `deploy/.env.example` sin un solo valor; clave de firma privada **fuera** del repo (`~/.config/hefesto/respaldo-firma-llave.pem`); **ninguna clave de proveedor** (OpenAI/Anthropic) en el repo, ni en las plantillas, ni en los logs | Hecho (`11ae94b`) |
| 4 | **Entrada en el catálogo** | `catalogo.yaml` con software, licencias y SPDX (núcleo MIT + partes `ee/` con Enterprise License → `NOASSERTION` para el conjunto), componentes, receta, variables, respaldo, secretos y datos personales | Hecho (`f9ebe7f`) |
| 5 | **Estado real de despliegue** | Consulta de **solo lectura** al panel de Coolify por el peer WireGuard con la guard canónica: **0 aplicaciones** → el kit **NO está dado de alta**; el alta es manual (recurso Compose desde `deploy/compose.yaml`, dominio, certificados y cuenta) | Hecho (`f9ebe7f`) |

## Lo que este kit exige por ser observabilidad de IA

- **Las trazas guardan prompts y respuestas**: pueden llevar datos personales y secretos del prompt (Ley 21.719). Por eso el payload del respaldo **no puede quedar en claro**: va cifrado con `age` y **sin receptor el respaldo aborta** (no hay modo degradado en claro), y el manifiesto va **firmado** (el cifrado no es autenticación: sin firma verificada **no se restaura**).
- **Ninguna clave de proveedor** (OpenAI, Anthropic, Azure…) en el repo, ni en `deploy/.env.example` (solo nombres), ni en los logs, ni en los mensajes de error: se configuran en la consola de Langfuse y quedan cifrados en la base.
- **El cliente nunca decide a qué host se conecta**: los destinos (Langfuse → PostgreSQL/ClickHouse/Redis/MinIO y **el host del LLM**) van **declarados en el compose** (`LANGFUSE_LLM_CONNECTION_ALLOWED_HOSTS`, `LANGFUSE_WEBHOOK_ALLOWED_HOSTS`, `LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT`), y el destino de la base lo juzga la guard canónica: destino remoto solo con `verify-full` y CA dedicada.

## Lo canónico que se copió byte a byte (no se reescribió)

| Artefacto | sha256 |
| --- | --- |
| `scripts/tls_destino.sh` | `c075b94caede7efa994874efafef9d2240e0c6d0a855167c713f4cfbb67cc65d` |
| `scripts/verificar_base_de_datos.sh` | `64e11e5d13124a17fa0d8806ebb7209930077b3d2b8da85c81a21ea943a3e4a6` |
| `scripts/estado-coolify.sh` | `46dbfa082e985e67edb41efddcdb24b1658690af623b1fd6245137e0e62781e6` |

Los tres SHA quedan fijados **dentro del repo** (en `tests/guardas.bats` y en `scripts/coolify-check.sh`), que **llama** al verificador por subproceso y **propaga su código de salida** (distinguiendo «no se pudo ejecutar» de «el destino no cumple»). El `ops/preflight.sh` del kit lleva la mitad de runtime: `PGSSLMODE` declarado y exportado (sin él **aborta**), `PGHOSTADDR` como host efectivo con `PGHOST` como nombre del certificado, rechazo **por variable** de los overrides con las fronteras de su formato, y **CA saneada con frescura** (se borra antes de la guard y se exige que la guard la vuelva a escribir).

## Ensayo real del contrato de respaldo (`bash scripts/ensayo_respaldo.sh`) → `ENSAYO OK`

Dos PostgreSQL 17 **aislados** levantados con el compose del kit (proyectos y segmentos de red distintos):
- Origen con tabla sintética y **3 filas**; destino **vacío**.
- El respaldo sale **cifrado (age) y firmado (Ed25519)**: el `postgres.dump` **no queda en claro** en el directorio del respaldo.
- `check_backup.py --completo` → **0**.
- Un manifiesto **alterado** → la restauración sale con **código 6** y la base destino **sigue intacta** (la firma se verifica antes de descifrar y antes de `pg_restore`).
- La restauración sobre la base **vacía** devuelve **las 3 filas**.
- Un **segundo** intento sobre el destino ocupado → **código 5** y la auditoría del aborto escrita.
- El ensayo borra sus contenedores y volúmenes (sin residuos; no toca nada ajeno).

## Verificación

- **Suite completa**: `bats tests/` → **76 pruebas en verde**.
- **Los tres escáneres, en 0**: `red-team-fuzzer` → 0 alto/0 medio · `universal-pattern-detector --with-semgrep` → **0 alto / 0 medio / 0 bajo** · `gitleaks` → 0 fugas (árbol e historial).
- **Refactor de `check_backup.py` en pasos pequeños, un commit por paso** (suite en verde antes de cada uno): el `main` bajó de **149 líneas a 53** (umbral del detector: 50) y los **BAJO de «método extenso» y «complejidad ciclomática» quedaron en 0**. Pasos: `bf24930` (manifiesto y firma → funciones propias) · `056a2b7` (payload cifrado) · `2b09a93` (interior del payload y bucle de artefactos) · `7b292fe` (identidad de age) · más `1590c40` (shellcheck limpio y código 2 para los errores de uso, como dice la cabecera). **Comportamiento idéntico**: mismos mensajes, mismos códigos y mismo orden.
- **`npm test` / `typecheck` / `build`: no existen en este kit** (no hay `package.json`; es un kit Docker con bash y Python). Sus equivalentes: `bats tests/` (76 en verde) · `python3 -m py_compile scripts/*.py` (ok) · `shellcheck -S warning scripts/*.sh ops/*.sh` (**0 avisos**) · `docker compose -f deploy/compose.yaml config -q` **renderiza** con valores de prueba y **falla a propósito** con `deploy/.env.example` (solo nombres: el compose aborta si falta una credencial).

## Lo pendiente

1. **Aprobación de otra casa**: `revisar` quedó en **5** por zona sensible. Codex/Gemini/Copilot no tenían cuota en esta sesión; la cola está vacía y `confirmar` no procede. Reanudar con `ARQUITECTO_CADENA=codex,gemini,copilot … revisar langfuse-kit`.
2. **Limitación conocida (documentada en `catalogo.yaml` y `deploy/README.md`)**: la regla canónica de extracción admite **solo miembros regulares** y rechaza symlinks; el volumen real de **ClickHouse** trae enlaces simbólicos (`preprocessed_configs`, `users.xml`), así que la restauración de **ese** volumen se rechaza. El respaldo no se ve afectado. Decisión pendiente de César: relajar la regla a symlinks contenidos o archivar el volumen con `--dereference`.
3. **La clave privada de firma** (`~/.config/hefesto/respaldo-firma-llave.pem`) y el **receptor age** los define el custodio: el kit aborta sin receptor, y sin clave no firma el manifiesto.
4. **Alta en Coolify**: manual (recurso Compose desde `deploy/compose.yaml`, dominio, certificados y cuenta del cliente); el panel declara hoy **0 aplicaciones**.
5. La evidencia del slug se regrabó desde cero con comandos que **afirman** (el de la Tarea 7 comprobaba el código 3 esperado, «el kit no está dado de alta»): el comando anterior devolvía ese 3 como resultado y no afirmaba nada, y la compuerta de entrega lo leía como verificación en rojo. Corrección anotada en el plan (`## Correcciones del plan durante la ejecución`).
