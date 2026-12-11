# hefesto-traducciones-libretranslate · traducciones-kit

**Estado**: carril construido y verificado en local; **sin push/PR/merge**.
**Plan sellado**: base `6cf7f80`, 7 tareas. **Fecha**: 2026-12-09.
**Revisión del arquitecto**: `ARQUITECTO_CADENA=minimax bash $S/claude-arquitecto.sh revisar traducciones-kit` → **5 (BLOQUEADO)**: el cambio toca zona sensible y MiniMax no puede aprobar en zona sensible. **No es un fallo del trabajo**: las compuertas mecánicas dan **0 objeciones** (`comprobar-entrega.sh` → rc 0) y la aprobación queda **pendiente** de otra casa (Codex/Gemini/Copilot, sin cuota en esta sesión).

## Los cinco puntos del objetivo

| Punto | Qué pedía | Qué hay | Estado |
| --- | --- | --- | --- |
| 1 | **Una sola receta de despliegue** | `deploy/` con el compose **copia exacta** de la raíz (atada con `cmp`), inventarios **sin valores** y README con el orden de instalación, qué se respalda, cada cuánto y qué queda manual. El README de la raíz es la puerta breve | Hecho (`b205b94`) |
| 2 | **Respaldo y restauración probados de verdad** | Manifiesto **firmado con Ed25519**, códigos de salida reales (0/1/2/3/4/5), `--confirmar` obligatorio, destino ocupado → **5**, línea base leída **de la imagen**, y un **ensayo real con Docker** que levanta dos proyectos, restaura y comprueba los sha256 | Hecho (`a60edde`, `5d78e88`, `ee3c281`, `6e0a3e6`) |
| 3 | **Secretos fuera del repo** | `.gitleaks.toml` **sin allowlist** (ni de ruta ni de valor), suite que exige gitleaks instalado (sin `skip`), `.env` que solo viaja como nombres (`env.vars`), clave de firma privada **fuera** del repo | Hecho (`89e6fe2`, `9c71272`) |
| 4 | **Estado real de Coolify** | Consulta de **solo lectura** (un `GET`) por el extremo declarado; la API respondió y el panel declara **0 aplicaciones** → el kit **no está dado de alta**. Relato redactado en `docs/ESTADO-DESPLIEGUE.md` y en `catalogo.yaml` | Hecho (`64ab378`) |
| 5 | **Datos personales** | `docs/DATOS-PERSONALES.md`: los textos **no se archivan** (`memory://`), base de licitud, trazabilidad, retención, control de acceso y el aviso de que `translate.py` exige HTTPS y no sigue redirecciones | Hecho (`64ab378`) |

## Evidencia

**Suite completa**: 126 pruebas en verde (`bats tests/`).
**Los tres escáneres, en 0**: `red-team-fuzzer` → 0 alto/0 medio · `universal-pattern-detector --with-semgrep` → 0 alto/0 medio/6 bajo (olores: método largo y complejidad ciclomática en `restore.py`) · `gitleaks` → 0 fugas (árbol e **historial**).

**Ensayo real de respaldo y restauración** (`bash tests/ensayo-restauracion.sh`) → `ENSAYO REAL OK`:
- Dos proyectos Compose distintos (origen y destino), contenido sintético en los volúmenes.
- El respaldo se creó y `check_backup.py` dio **0**.
- La restauración devolvió los dos archivos con **el mismo sha256** que en el origen.
- La **segunda** restauración sobre el destino ocupado salió con **5** y no escribió nada.
- Línea base de la imagen (lo que Docker siembra): `/app/db` → `.gitignore`; `/home/libretranslate` → `.local`.
- El ensayo destruye sus contenedores y volúmenes (sin residuos).

**Modelos fijados por digest** (`ops/modelos.lock`): arrancando `app` **una vez** en un sandbox aparte (la única salida a Internet del kit) se descargó el par ES/EN y `verificar_modelos.py --fijar` devolvió los **cuatro digestes reales** del volumen `models`, que ya están versionados. **No se inventó ningún digest**.

**Puerta del destino de datos**: el compose declara el destino literal (`DB_DESTINO_SERVICIOS`, `TLS_DESTINO_SERVICIOS`, `PGHOST`, `PGSSLMODE`, `PGSSLROOTCERT`); un destino remoto con `sslmode=disable` se rechaza con **código distinto de cero** (bloquea, no avisa).

## Lo canónico que se copió byte a byte (no se reescribió)

| Artefacto | sha256 |
| --- | --- |
| `ops/tls_destino.sh` (guard de destino TLS) | `233cd373f5938fb28ddb72902d25473e84a2b1a2dfdf21e8d2b0ab770b05f219` |
| `scripts/estado-coolify.sh` | `aef98d291c36fc8420784d1e37072d4ddb9de9c2ad3b2cebeb4caac297e97c1a` |
| Bloque canónico de validación del destino (embebido en `scripts/verificar_base_de_datos.sh`) | `c3c49f4df9b7e0686312ef0a3ff25d0bb32329ca2330f7e8b8bba64cb245fdff` |
| `tests/tls_destino.bats` (193 primeras líneas) | `d407ac19cafe723ac883b6458849c6012e57b71450f65bc737b1ad2f6bb5de1c` |
| `tests/coolify_base_datos.bats` (341 primeras líneas, con la salvedad de abajo) | `705de0dff354bdd4318fd7b9327c2a841fa7e3afb43f6ff09135a6ea0e01028f` |

## Commits (locales, rama `coolify`)

| Commit | Hora | Qué |
| --- | --- | --- |
| `b205b94` | 10:32 | Tarea 1 — receta `deploy/` |
| `a60edde` | 10:35 | Tarea 2 — firma Ed25519 del manifiesto |
| `5d78e88` | 16:50 | Tarea 3 — contrato de respaldo firmado con códigos reales |
| `ee3c281` | 16:54 | Tarea 4 — ensayo real con Docker y fijado de modelos |
| `6e0a3e6` | 17:00 | Tarea 4b — fix que destapó el ensayo: un destino ya restaurado se rechaza con 5 |
| `89e6fe2` | 16:56 | Tarea 5 — gitleaks sin allowlist y la suite que lo demuestra |
| `64ab378` | 17:00 | Tarea 6 — estado real del panel, catálogo del portal y datos personales |
| `1d1f62a` | 17:14 | Tarea 7 — guard canónico de destino de datos, invocado y bloqueando |
| `9c71272` | 17:22 | Tarea 7b — la CI instala PyYAML (lo que el verificador canónico necesita) |
| `8ac182c` | 17:23 | Tarea 7c — la receta dice que el destino se declara y que hay una puerta |
| `0b87149` | 17:25 | Tarea 7d — el contrato del respaldo dice que el destino se comprueba |
| `46dd8b0` | 17:25 | Tarea 7d — renumerado del apartado del contrato |
| `2507ac6` | 17:27 | Fijado de los modelos ES/EN por digest (los reales, descargados en un sandbox) |
| `d7ba3d5` | 17:27 | El estado deja de declarar como deuda el fijado de los modelos |

Los 14 commits están **dentro de la base del plan** (`6cf7f80`); los commits `6e0a3e6`, `9c71272`, `8ac182c`, `0b87149`/`46dd8b0`, `2507ac6` y `d7ba3d5` son **refinamientos** que ninguna tarea pedía y quedan aquí anotados con su mensaje. **No se re-selló el plan.**

## Desviaciones y deudas (todo declarado)

1. **`scripts/tls_destino.sh` es un enlace simbólico** a `../ops/tls_destino.sh`: la suite canónica (copiada byte a byte) invoca el guard en `scripts/` y el plan lo situaba en `ops/`. El contenido es el canónico (misma sha por los dos caminos).
2. **Una línea de la suite canónica**: el canónico evolucionó el bloque y el motivo del fallo pasó de `esquema_base_no_postgres` a `tipo_base_no_confirmado` (el mismo fallo, el nombre nuevo). El kit canónico **falla ese caso tal cual**; aquí se adaptó esa única aserción y un test comprueba que, restaurando esa línea, el fichero es el canónico entero.
3. **`gitleaks` cambió su CLI**: `gitleaks dir --source .` (el comando de cierre del plan) sale con **126** (flag desconocido) desde 8.19. Para ejecutar el comando del plan **tal cual** se puso un shim de compatibilidad (en `/tmp`, **no** en el repo) que traduce `--source` a ruta posicional y delega en el gitleaks instalado (8.30.1): **el escaneo es el mismo**. El equivalente sin shim (`gitleaks dir . …`) también se ejecutó y salió 0.
4. **El pool de redes de Docker está agotado** en este host (`all predefined address pools have been fully subnetted`). El ensayo y el fijado de los modelos usan segmentos libres declarados (`10.60.0.0/24`, `10.61.0.0/24`, `10.62.0.0/24`) mediante overrides propios; **no se tocó ninguna red ajena**.
5. **AGPL `-only` vs `-or-later`**: no verificado contra el upstream (el texto del repo es la AGPL v3; la cláusula "or later" solo aparece en el apéndice de ejemplo, `LICENSE-LibreTranslate.txt:632-638`).
6. **Olor de código (bajo, no bloquea)**: `restore.py` tiene un `main` largo y con 11 ramas de decisión. No se refactorizó: el contrato (códigos de salida y orden de validación) es lo que la tarea pedía y un refactor lo cambiaría sin gain.
7. **La revisión del arquitecto queda pendiente**, no por el trabajo: zona sensible + MiniMax no aprueba zona sensible + el resto de la cadena sin cuota en esta sesión. Las compuertas mecánicas dan 0 objeciones (`comprobar-entrega.sh` → rc 0). El `revision-1.md` del estado del arquitecto es el **rechazo histórico** de esas compuertas (la verificación en rojo por el flag `--source` de gitleaks y los escáneres sin registrar): las tres objeciones están resueltas y verificadas hoy.

## Pendiente para dar el kit por entregado

Alta manual en Coolify (proyecto `hefesto`, entorno `production`, `base_directory=/`, dominio HTTPS **solo** al `gateway:8080`), carga de `BASIC_AUTH_USER`/`BASIC_AUTH_HASH` en el gestor de secretos, clave de firma Ed25519 del manifiesto en el servidor (0600, fuera del repo, `HEFESTO_CLAVE_MANIFIESTO_PRIV`), alta del respaldo diario y prueba de restauración mensual, y la **aprobación de la revisión** por una casa con cuota.
