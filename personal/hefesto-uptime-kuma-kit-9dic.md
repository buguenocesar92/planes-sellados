# Integración del kit Hefesto Monitor (Uptime Kuma 2.5.6) — 9-dic-2026

Repo: `/home/cesar/Dev/personal/mvp/hefesto-monitor-uptime-kuma`
Worktree: `/home/cesar/ai-worktrees/hefesto-monitor-uptime-kuma-kit-1796807752`
Rama: `feature/minimax-uptime-kuma-kit` (desde `9f7ec86`, 19 commits). Sin push, PR ni merge: el
plan sellado no los pedía.

## Los cinco puntos del Grupo A

| Punto | Estado | Qué hay |
|---|---|---|
| 1 · Receta única (`deploy/`) | HECHO | `deploy/compose.yaml` (copia exacta del compose de la raíz; `tests/deploy.bats` falla con `cmp` si se separan), `deploy/.env.example` (solo nombres, cero valores) y `deploy/README.md` con el orden de instalación, qué se respalda, la alta manual y las comprobaciones. |
| 2 · Contrato backup/restore/check | HECHO y PROBADO DE VERDAD | `scripts/check_backup.py` nuevo (0/1/2/4, no escribe nada), `scripts/restore.py` con `--confirmar` (3) y `--dry-run`, destino comparado con la **línea base de la imagen**, destino ocupado → 5 con el aborto auditado, extracción `O_CREAT|O_EXCL|O_NOFOLLOW`, escritura en el volumen como `1000:1000`, `backup.py` con manifiesto fallido explícito. |
| 3 · Secretos | DEMOSTRADO | gitleaks sin fugas sobre todo el historial; el `.env` nunca en claro (solo `env.vars` y `env.age` con receptor age); inventario de secretos en `catalogo.yaml`. |
| 4 · Entrada de catálogo | HECHO | `catalogo.yaml` + `tests/catalogo.bats` (8 tests). |
| 5 · Estado real de despliegue | HECHO | `scripts/estado-coolify.sh` + la consulta real del 9-dic: **0 aplicaciones, código 3, el kit NO está dado de alta**. |

## El ensayo real (9-dic, bajo `carga-segura`)

Levanta la imagen fijada por digest, siembra la base que trae la propia imagen
(Uptime Kuma no crea `kuma.db` sin el asistente web), arranca el panel,
respalda, destruye el origen, restaura sobre un volumen NUEVO y comprueba:

```
[ensayo] linea base de la imagen: <vacia>
[ensayo] base real sembrada (kuma.db de la imagen) y marcador puesto
[ensayo] panel de origen respondiendo (ip 10.253.240.2)
[ensayo] respaldo verificado por check_backup.py
[ensayo] destruyendo la instancia de origen
[ensayo] linea base del volumen de destino: <vacia>
[ensayo] restauracion sin --confirmar rechazada con codigo 3
[ensayo] restauracion con --confirmar: codigo 0
[ensayo] kuma.db restaurado identico al de origen
[ensayo] auditoria de restauracion: OK
[ensayo] el panel restaurado responde HTTP 200 (ip 10.253.241.2)
[ensayo] destino ocupado rechazado con codigo 5 y aborto auditado
[ensayo] ENSAYO REAL OK
```

El sandbox es `${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-monitor-ensayos`: fuera del
repo y fuera de `/tmp`. La subred se elige libre (los pools de Docker del host
están agotados).

## Los tres escáneres

| Escáner | Resultado |
|---|---|
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 3 BAJO (olores de código: método extenso en `backup.py`, lista larga de parámetros y complejidad ciclomática en `respaldo_contrato.py`; los tres aceptados, ninguno es un criterio del plan) |
| `gitleaks detect --source .` | sin fugas |

`comprobar-entrega.sh` (compuerta de entrega): salida 0. La suite completa
`bats tests/` pasa 66/66 (los dos tests nuevos de la ronda de revisión
incluidos).

## La revisión: ronda 1 (CAMBIOS), ronda 2 (APROBADO)

El revisor (opus) leyó el código, los tests y `verificacion.txt` y devolvió
**CAMBIOS** con siete puntos. Todos están corregidos y verificados:

| # | Hallazgo | Corrección |
|---|---|---|
| 1 | **Seguridad**: si el manifiesto no traía `firma`, `verificar_firma` no comprobaba nada: se podía cambiar el tar, recalcular el sha256, borrar la firma y el respaldo pasaba con la clave pública configurada. | Con clave pública configurada, un manifiesto **sin firma** se rechaza (código 2) en `check_backup.py` y en `restore.py`, **antes** de escribir nada. Test nuevo `un respaldo sin firma no pasa si hay clave publica configurada`, comprobado con y sin el arreglo. |
| 2 | El ensayo no veía las redes de Docker al elegir subred: `docker network inspect` recibía todos los ids como un argumento y fallaba, y `|| true` lo tapaba. | `mapfile` para que cada id vaya como un argumento. |
| 3 | `docs/CONTRATO-RESPALDO.md` es normativo y vive en dos repos: mi nota hacía divergir las copias. | Revertido al texto de la base `9f7ec86`. La explicación queda en `deploy/README.md` §5, `docs/RESPALDOS-TRASPASO.md` y `catalogo.yaml` → `respaldo.destino`. |
| 4 | Al catálogo le faltaba la clave `respaldo.prueba` (la del esquema de referencia). | `prueba_real` + `ultima_prueba` → `respaldo.prueba`, con el resultado fechado y el comando para repetirlo; errata «Ensaio» → «Ensayo»; test nuevo en `tests/catalogo.bats`. |
| 5 | Faltaban los dos rojos de las tareas 3 y 8. | Registrados contra el commit anterior, con un worktree temporal y sin tocar el árbol actual: tarea 3 (tests nuevos contra el código viejo) y tarea 8 (los documentos viejos no hablaban de `--confirmar CONFIRMAR_RESTAURACION`). |
| 6 | La comprobación de la base aceptaba cualquier nombre que **acabara** en `kuma.db` (`notkuma.db`, `sub/kuma.db`). | Nombre exacto en la raíz del tar, en `check_backup.py` y en `backup.py`. |
| 7 | Errata en el manual: «alertas associated». | «alertas asociadas». |


## Desviación documentada: el guard de TLS de destino no aplica

El guard canónico (`tls_destino.sh`, sha `233cd373…`) y el bloque de DSN
(`c58e51ea…`) son para destinos con **base de datos por red**. Este kit usa
SQLite **dentro del volumen**: no hay socket TLS que verificar, y el propio
informe del guard canónico lo dice (hallazgo Q: «un kit SQLite no dispara
nada; un servicio sin base no tiene destino que juzgar»).

Por eso este compose **no** declara `DB_DESTINO_SERVICIOS`, `PGHOST`,
`PGSSLMODE` ni `PGSSLROOTCERT`: declararlos sería afirmar una base de datos
por red que no existe, y el propio guard los rechazaría (`host_interpolado` /
`sin_dsn`). Queda escrito en `deploy/README.md` §2 para que nadie lo busque
después.

`scripts/estado-coolify.sh` sí es el guard canónico: se copió **byte a byte**
(sha `aef98d29…`) con una única línea distinta, la que el plan sellado exige
(«el término de búsqueda por defecto es `monitor`, el slug del kit»). Su sha
aquí es `da19b774…` y el delta contra el canónico es esa sola línea.

## Pendiente

1. **Alta en Coolify** (manual): dominio, `DATA_VOLUME` con el mismo nombre
   que el bootstrap, administrador y 2FA. La `url` del catálogo sigue vacía
   porque no hay despliegue.
2. **Copia cifrada fuera del VPS y retención**: las define Hefesto; el kit no
   las implementa (documentado).
3. **Texto de la licencia MIT**: no se versiona en el repo; el catálogo lo
   declara como NO VERIFICADO y apunta a `docs/FUENTES.md`.
4. **La CI no corre el ensayo real** (necesita Docker): queda para un runner
   con Docker.
5. Un volumen Docker huérfano de un prototipo manual
   (`hefesto-monitor-ensayo-kuma-b-data`, datos sintéticos) que no se pudo
   borrar por el permiso de `docker volume rm`.

## Veredicto

`APROBADO` en la ronda 2 (revisor de la casa de crédito de consola, sobre el
diff ya corregido; los proveedores de la cadena de la sesión —codex, gemini y
copilot— estaban sin cuota y copilot además no enruta repos en worktree).
La ronda 1 dio `CAMBIOS` con siete hallazgos; los siete están corregidos,
verificados con sus tests y con el ensayo real de nuevo.

Sin push, PR ni merge: el plan sellado no los pedía. La rama queda lista en
`feature/minimax-uptime-kuma-kit`.
