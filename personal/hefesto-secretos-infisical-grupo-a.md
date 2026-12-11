# hefesto-secretos-infisical — cierre del Grupo A (traspaso de MVP)

Repo: `/home/cesar/Dev/personal/mvp/hefesto-secretos-infisical`
Rama: `feature/minimax-infisical-kit-20261209` (base `hefesto/develop` = `b2c5cef`)
Sin push, PR ni merge (los hace el coordinador). Plan: `.superpowers/minimax/infisical-kit/plan.md`
(8 tareas, sellado con `ARQ_CRITICA_PLAN=0`: la cadena de críticos no tenía cuota).

## Estado de partida (importante)

El directorio de trabajo era una copia **sin git y más vieja** que el repositorio
canónico (`Hefesto-spa/hefesto-secretos-infisical`): le faltaban `deploy/`,
`catalogo.yaml`, `tests/` y la CI, que ya existían desde el 2026-12-06. Se
verificó el contenido contra el remoto (la copia local era estrictamente
anterior) y se tomó `origin/develop` como base, sin perder nada.

## Los cinco puntos

| # | Punto | Qué quedó | Evidencia |
|---|---|---|---|
| 1 | Receta única en `deploy/` | Ya existía (compose idéntico al canónico, `.env.example` solo con nombres, README). Se completó con la clave pública fijada, el contrato cifrado y firmado, y las variables del destino TLS. | `tests/deploy.bats` (10) |
| 2 | Contrato de respaldo/restauración | **Nuevo y probado de verdad**: `scripts/backup.py`, `check_backup.py`, `restore.py`, `respaldo_contrato.py`, `instancia.py`. Payload cifrado con `age` (sin receptor → código 5, no sale nada), manifiesto firmado con Ed25519 (clave pública fijada en `deploy/keys/manifest-firma.pub`, la privada fuera del repo en 0600), restore con `--confirmar`, destino ocupado → 5, destino con otra `ENCRYPTION_KEY` → 5, `restore-report.json` y `logs/restore-audit.log` **sin secretos**. | `tests/contrato.bats` (15), `tests/restore.bats` (14), `tests/volcado.bats` (6) y **ensayo real** |
| 3 | Secretos | `.gitleaks.toml` con allowlist **de valor anclada** (no de ruta); `.env.example` sin valores; el `.env` no viaja al respaldo (solo sus nombres); la `ENCRYPTION_KEY` solo con su huella. | `tests/secretos.bats` (7) + `gitleaks detect` en 0 |
| 4 | Catálogo | `catalogo.yaml` con el contrato nuevo, el script del preflight en el orden de instalación, la evidencia sin secretos y el estado de despliegue. | `tests/catalogo.bats` (9) |
| 5 | Estado de despliegue | **Verificado hoy**: `scripts/estado-coolify.sh` (solo lectura, token en 0600 que no viaja en el argv, URL parseada, sin redirecciones, `curl -q` primero). Resultado: **0 aplicaciones** en el panel de Hefesto → el kit **NO** está dado de alta (código 3). | `tests/estado_coolify.bats` (10) + consulta real |

## El ensayo real (Docker)

`tests/contrato_respaldo_real.sh`, con PostgreSQL y Redis efímeros y proyecto de
Compose propio: fila testigo → respaldo cifrado y firmado → se destruye la base
→ restauración sobre una base vacía → **la fila vuelve**. Además: sin receptor
`age` el respaldo no sale (5); con otra `ENCRYPTION_KEY` se niega (5); un
destino ocupado se rechaza (5) y el aborto queda auditado; el informe y la
auditoría no llevan ningún secreto; el payload descifrado lleva el volcado.

## Los tres hallazgos del revisor (corregidos)

1. **HIGH — el payload no llevaba los datos.** Se empaquetaba `raiz_trabajo`
   (el padre) y `empacar_respaldo` solo listaba el primer nivel: el manifiesto
   se **firmaba** aunque el payload no contuviera el `pg_dump`. Un respaldo que
   no se puede restaurar es peor que no tener respaldo. Ahora se empaqueta el
   directorio del volcado, el empaquetado baja a los subdirectorios y **falla
   cerrado antes de firmar** si el payload no cubre los artefactos declarados.
2. **MEDIUM — el marcado de "fallido" roto** (constantes no importadas que
   enmascaraban el error) y `ejecutar()` dejando salir tracebacks con código
   1: ahora usa `marcar_fallido()` y un fallo inesperado sale con **código 2**.
3. **MEDIUM — el volcado en claro podía quedar en disco**: barrido de
   volcados viejos, manejadores de `SIGTERM`/`SIGINT`, borrado con `shred` o
   sobrescritura, `umask 077` en el script de volcado y **fallo cerrado (5)**
   si no se puede borrar.

## Guard de TLS (invocado, no escrito)

`ops/tls_destino.sh` es el **canónico del ecosistema**
(sha `233cd373f5938fb28ddb72902d25473e84a2b1a2dfdf21e8d2b0ab770b05f219`, el
que está rehaciendo el carril `a10db9a64cdfaada4`). Este kit declara lo que
el guard exige: `DB_DESTINO_SERVICIOS`, `PGHOST`, `PGSSLMODE` y
`PGSSLROOTCERT` **de forma literal** (no dentro de una URL interpolada), y
`ops/preflight.sh` juzga los valores **efectivos** del compose renderizado y
**aborta el arranque** (código distinto de cero) si el destino no es admisible.

## Verificación

- Suite: **79 pruebas bats, 0 fallos**.
- Escáneres: `gitleaks detect` **0** · `red-team-fuzzer --todo` **0 ALTO, 0
  MEDIO** · `universal-pattern-detector --todo --with-semgrep` **0 ALTO, 0
  MEDIO** (5 BAJO de estilo: funciones largas y complejidad).
- `claude-arquitecto.sh revisar infisical-kit` (cadena `minimax`): **salida 5**
  — las compuertas mecánicas pasan y el bloqueo es el de zona sensible
  (`deploy/`, `.github/workflows/`, `.env.example`, `compose.yaml`), que
  aprueba otra casa.

## Lo que NO se pudo probar (dicho, no disimulado)

- **Que un secreto siga siendo legible después de restaurar.** El ensayo llega
  hasta la base de datos: la comprobación de extremo a extremo (la interfaz de
  Infisical leyendo un secreto restaurado) exige un despliegue. Está anotado
  en `docs/CONTRATO-RESPALDO.md` y en `catalogo.yaml`.
- **El despliegue en Coolify**: no se da de alta (necesita dominio y cuenta de
  administrador del cliente). Solo se verificó el estado, que es "no
  desplegado".
- **El plan no tuvo crítica**: la cadena de críticos (Codex, Gemini, Copilot)
  estaba sin cuota; el plan lo escribió esta sesión con el formato que exige
  la compuerta de patrones y se selló con `ARQ_CRITICA_PLAN=0` y el porqué
  escrito dentro.

## Pendiente para el coordinador

1. Aprobar la zona sensible (otra casa) y publicar la rama.
2. **Sustituir `ops/tls_destino.sh` por la versión final del carril
   `a10db9a64cdfaada4`** cuando entregue su sha nuevo: la que está aquí es la
   canónica de las 06:10.
3. La clave privada de firma de este kit está en
   `~/.config/hefesto/infisical/manifest-firma.pem` (0600, fuera del repo):
   decidir si la genera el operador por instalación en vez de vivir en el host
   de Hefesto.
4. Cerrar el `docker volume rm` de `infisical_pg_data` e
   `infisical_redis_data`: son volúmenes vacíos que dejó una ejecución de
   depuración de esta sesión (el permiso de borrado fue denegado); el ensayo
   ya no los toca porque usa su propio proyecto de Compose.
