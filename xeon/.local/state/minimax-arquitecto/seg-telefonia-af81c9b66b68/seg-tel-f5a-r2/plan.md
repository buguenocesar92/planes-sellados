# seg-tel-f5a-r2 — hallazgos de Codex (segunda casa) sobre la transcripción en vivo

Worktree `/home/cesar/ai-worktrees/seg-tel-f5`, rama `feature/telefonia-1511-transcripcion`, base = HEAD actual (F5a aprobado por Opus @b930f9fe). Sin push. Codex revisó como segunda casa (30-nov) y pidió cambios. Fuente: `/home/cesar/ai-worktrees/_logs/codex2-codex-f5a.md`.

El hallazgo 4 de Codex (HMAC antes del throttle y nonce consumido antes de validar la firma) se corrige en la rama base `feature/telefonia-1511`, en la ronda `seg-tel-f1f3-r2`, y llega acá al fusionarla. **No** lo toques en esta ronda.

## Diagnóstico

1. **Interruptor abierto con un horario viejo.**
   - `infra/asterisk/scripts/sincronizar-horario.sh:15-25` conserva para siempre el último horario bueno si Laravel no responde.
   - `infra/asterisk/scripts/transcripcion-activa.sh:9` solo mira `.transcribir == true`, sin la antigüedad del archivo.
   - Consecuencia: si Laravel queda inaccesible después de un `true`, las llamadas nuevas se siguen transcribiendo aunque alguien apague el interruptor.
2. **La guarda llega tarde.** `infra/asterisk/tests/humo.sh:37-44` genera secretos y hace `compose up` (recrea `asterisk-1511`) antes de que `humo-transcripcion.sh:12` rechace el contenedor reservado. Con `TRANSCRIBIR_LAB=1` y sin `ASTERISK_CONTENEDOR`, la prueba puede reiniciar el laboratorio de César, cambiarle el secreto y habilitar el dialplan de transcripción.
3. **Puente AudioSocket sin topes.**
   - `infra/asterisk/docker-compose.asterisk.yml:67` acepta conexiones de toda la subred `/24`.
   - `infra/transcripcion-1511/puente/servidor.py:129` acepta cargas sin límite de tamaño, ritmo, duración ni cantidad de conexiones; el largo de la trama es de 16 bits.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: son guardas y topes sobre el código existente.

## Tarea 1 — El interruptor se cierra si el horario está viejo

1. **Tests primero (bats, `infra/asterisk/tests`):**
   - **(h1)** `transcripcion-activa.sh` imprime `0` si el archivo tiene `"transcribir": true` pero su mtime supera `HORARIO_MAX_EDAD_S` (por omisión 300 s). Usar `touch -d '-10 minutes'`.
   - **(h2)** Imprime `1` con `true` y mtime reciente.
   - **(h3)** Con `HORARIO_MAX_EDAD_S` no numérico, cae al valor por omisión y no falla abierto.
2. **Implementación:** comparar `date +%s` contra `stat -c %Y`. `sincronizar-horario.sh` sigue conservando el último horario bueno para el **modo** (auto/sala/guardia), pero la transcripción exige frescura. Documentar en el README que el modo tolera horarios viejos y la transcripción no.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f5a-r2 1 [--rojo] 'bats infra/asterisk/tests'`

Commit: `fix(telefonia): la transcripción se apaga sola si el horario de Laravel tiene más de 5 minutos`.

## Tarea 2 — La guarda del contenedor reservado va antes de todo

1. **Tests primero (bats):**
   - **(g1)** Con `TRANSCRIBIR_LAB=1` y `ASTERISK_CONTENEDOR` vacío o igual a `asterisk-1511`, `humo.sh` sale con un valor distinto de 0 y un mensaje claro, **antes** de cualquier `docker` o `compose` y antes de generar secretos. Comprobarlo con un `docker` falso en el PATH que escriba en un archivo testigo, y verificar que el testigo queda vacío.
   - **(g2)** Sin `TRANSCRIBIR_LAB`, `humo.sh` mantiene su comportamiento actual (los casos bats existentes siguen en verde).
2. **Implementación:** mover la comprobación al inicio de `humo.sh`, antes de la sección «1.». Exigir además `COMPOSE_PROJECT_NAME` distinto del proyecto del laboratorio de César.

Verificación: `verificar.sh seg-tel-f5a-r2 2 [--rojo] 'bats infra/asterisk/tests'`

Commit: `fix(telefonia): la prueba de transcripción se niega a tocar el laboratorio en uso antes de levantar nada`.

## Tarea 3 — Topes del puente AudioSocket

1. **Tests primero (pytest, `infra/transcripcion-1511/tests`):**
   - **(a1)** Una trama de audio de más de `PUENTE_MAX_TRAMA` bytes (por omisión 640, es decir, 20 ms de slin16 a 8 kHz más margen) cierra la conexión y lo anota sin contenido.
   - **(a2)** Más de `PUENTE_MAX_CONEXIONES` simultáneas (por omisión 4): la siguiente se rechaza en el acto.
   - **(a3)** Una conexión que supera `PUENTE_MAX_SEGUNDOS` (por omisión 1800) de audio se cierra.
   - **(a4)** Una conexión sin tramas durante `PUENTE_INACTIVIDAD_S` (por omisión 15) se cierra.
   - **(a5)** Una conexión desde una IP que no es la de Asterisk se rechaza. La lista pasa a ser una IP exacta (`PUENTE_ORIGENES_PERMITIDOS` acepta IP o CIDR, y el compose fija la IP estática del contenedor de Asterisk en la red `lab`, no la `/24`).
2. **Implementación:** topes en `servidor.py`, IP fija del servicio Asterisk en `docker-compose.asterisk.yml` (`ipv4_address` en la red `lab`) y `PUENTE_ORIGENES_PERMITIDOS` igual a esa IP. Las variables nuevas, solo con su nombre, en `.env.example`.

Verificación:
- `verificar.sh seg-tel-f5a-r2 3 [--rojo] '~/bin/carga-segura seg-tel5-pytest -- docker run --rm -v /home/cesar/ai-worktrees/seg-tel-f5:/repo -w /repo/infra/transcripcion-1511 python:3.12.15-slim-bookworm sh -c "pip install -q -r requirements-dev.txt && pytest -q"'`. Si la imagen exacta difiere, usar la misma de las verificaciones anteriores de F5a, copiada de `verificacion.txt`.
- `verificar.sh seg-tel-f5a-r2 3 'bats infra/asterisk/tests'`

Commit: `fix(telefonia): el puente de transcripción acota tamaño, conexiones, duración e inactividad, y solo acepta a Asterisk`.

## Verificación final

- `verificar.sh seg-tel-f5a-r2 final 'bats infra/asterisk/tests'`
- `verificar.sh seg-tel-f5a-r2 final '<pytest de la Tarea 3>'`
- `verificar.sh seg-tel-f5a-r2 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

**Reglas:**
- No subir `CARGA_MAX_TRABAJOS`.
- Comandos en primer plano; repetir un comando fallido **idéntico**.
- **Nunca** editar `verificacion.txt` a mano.
- **No tocar ni recrear** `asterisk-1511` ni el proyecto compose del laboratorio de César. La prueba de humo **no** se corre en esta ronda.

## Fuera de alcance

El middleware HMAC y el throttle (van en `seg-tel-f1f3-r2`), el panel F5b, Laravel, push, PR y merge.

## Crítica del plan

Correcciones pedidas por la segunda casa (Codex); se sella con ARQ_CRITICA_PLAN=0. Construye Codex y revisa Opus.

PLAN_LISTO
