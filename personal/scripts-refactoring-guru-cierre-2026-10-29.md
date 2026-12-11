# scripts — refactoring-guru: cierre de la segunda tanda (2026-10-29)

> **Actualización (noche del 29-oct):** los pendientes de «Seguridad» y «Pendiente de decisión» ya están resueltos e instalados. Ver «Tercera tanda» al final.

Rama `feature/minimax-refactoring-guru-arquitecto` (worktree `~/Dev/worktrees/scripts-refactoring-guru`), 48 commits
desde `f1cf612`. **Sin push ni merge.** Suite: **260 tests OK** (skipped=1); la suite ya no ensucia `api-exports/`.

## Frentes (cada uno: plan sellado → constructor → revisión del arquitecto → reproducción por ejecución → cherry-pick)
| Frente | Planificó | Construyó | Revisión |
|---|---|---|---|
| M4 paridad LONG_METHOD | Sonnet | Sonnet (claude-api) | APROBADO (Opus) |
| Auditor: exit 3, cobertura | Sonnet | Sonnet (claude-api) | APROBADO (Opus) |
| Extractor: validar antes de escribir, escritura atómica, caché | Opus | Opus (claude-api) | APROBADO (Opus) |
| M5 paridad real (declare, self/cls, arrays, alcance git) | Opus | Sonnet (claude-api) | APROBADO (Opus) |
| M7 bordes auditor/extractor (10 fixes) | Opus | Sonnet (claude-api → suscripción) | APROBADO (Opus) |
| **M6 seguridad detectores** | Opus | Opus + Sonnet (suscripción) | APROBADO en ronda 2 |
| M6b blindaje git | Opus (arquitecto) | Sonnet (suscripción) | APROBADO (Opus) |

## Seguridad — lo importante
- **RCE corregido**: ambos detectores ejecutaban `core.fsmonitor` y filtros `clean/process` (también de submódulos) del
  `.git/config` del repo analizado. Ahora se neutralizan por `GIT_CONFIG_COUNT`, el diff ignora submódulos,
  `GIT_NO_LAZY_FETCH=1`, y con git < 2.31 fallan cerrado. Verificado ejecutando el ataque en todos los modos.
- **El binario instalado `/usr/local/bin/universal-pattern-detector` SIGUE VULNERABLE** (es el que corre el flujo único).
  Instalar con `/home/cesar/Dev/reports/personal/preparar/instalar.sh` (idempotente, con .bak y sha256) — requiere tu autorización.
- Misma vulnerabilidad en herramientas fuera de control de versiones: `/usr/local/bin/red-team-fuzzer`,
  `~/Dev/scripts/copilot-review` y `publicar-ramas/commitear.sh` (sin seguimiento). Parches probados en
  `/home/cesar/Dev/reports/personal/parches-fsm/*.patch` (no aplicados).

## Pendiente de decisión
1. Instalar los detectores corregidos en /usr/local/bin y aplicar los 3 parches fsmonitor.
2. `~/Dev/mani.yaml`: 3 rutas obsoletas; propuesta en `/home/cesar/Dev/reports/personal/mani.yaml.patch` (rescate-admin-muni → muni/…, borrar muni-kit-host y sistema-universal).
3. Merge en `~/.config-claude` (fix SIGPIPE + subcomando patron + tests de pipe real): secuencia segura en `/home/cesar/Dev/reports/personal/preparar/merge-config-claude.md`.
4. 8 ALTO del fuzzer en `strix-guard/tests`: clave de ejemplo pública de AWS; propuesta en `/home/cesar/Dev/reports/personal/strix/propuesta.md`.
5. Crédito de la consola Anthropic (`claude-api`) y saldo MiniMax agotados; los constructores finales corrieron con la suscripción.

## Tercera tanda (2026-10-29, tarde-noche): todo lo pendiente cerrado

Los planes los escribió y selló Claude (arquitecto). Los construyeron Sonnet o Haiku según la dificultad, los revisó Opus y la seguridad la auditó Opus de forma independiente. Cada vector de ataque lo reproduje con un marcador y su control positivo.

| Frente | Resultado |
|---|---|
| M8 / M9 / M10 detectores (sin fallos silenciosos, rutas semgrep, deduplicación) | APROBADO; integrado e **instalado** |
| M11 `red-team-fuzzer` versionado y blindado | APROBADO; **instalado**. Antes ejecutaba filtros `clean`, `include.path` y la descarga perezosa del repo analizado. Su salida de detección es la misma que antes |
| `copilot-review` y `copilot-worker` (lista blanca, PII en contenido, diff, nombres y lockfiles; NUL; factories/seeds; filtros e includes; partial clone; log 0600) | APROBADO; re-auditoría Opus: los 6 huecos CERRADOS; integrado e **instalado** |
| Skill del arquitecto: `git_seguro` (includes, gpg.program por firmas falsas, descarga perezosa) | APROBADO; merge a `main` de `~/.config-claude` |
| Skill del arquitecto: contexto de Copilot (diff con PII, nombres, RUT con clave, seeds, NUL, fsmonitor) | APROBADO en ronda 2; merge a `main` (suite 162/162) |
| Fixtures de strix-guard (clave AWS armada en runtime) | Integrado en la rama (63/63) |
| `~/.local/bin` tapaba binarios corregidos (`pattern-detector.py`, `copilot-review`, `copilot-worker`, `drive-reporter`, `frontier-architect`, `api-reverse`) | Reemplazados por enlaces a `/usr/local/bin`; respaldos en `~/.local/bin/.respaldo-obsoletos-20261029/` |
| Reporte del ecosistema | Regenerado con los detectores finales: `reports/patrones-ecosistema-2026-10-29.md` (133 repos, 0 errores); observaciones en `reports/personal/observaciones-ecosistema-2026-10-29-v2.md` |

**Descartado con evidencia:** el hallazgo de Codex «git cita la ruta en el aviso de directorio ilegible». Con git 2.43 la ruta sale cruda; quedó un test de regresión.

## Límites que quedan (decisión tuya, no de código)
- **El prompt de `copilot-worker` es visible en `ps`.** Una sonda real (texto inocuo, cuenta personal) mostró que la CLI `copilot` 1.0.104 ignora el stdin cuando se usa `-p` y que `--attachment` no acepta texto. No se puede arreglar en el script; quedó documentado en su cabecera. La única mitigación real es montar `/proc` con `hidepid=invisible`. Requiere root y conviene probarla antes, porque afecta a otros servicios. `copilot-review` ya minimiza y enmascara antes de llamar.
- La regex de PII no reconoce un RUT de 9 dígitos sin guion y sin la palabra rut/run cerca (por ejemplo `'dni' => 181818188`). Es así a propósito, para evitar falsos positivos con teléfonos e ids.
- TOCTOU entre la comprobación y el `cp` en el contexto de Copilot: riesgo bajo (sesión local de un usuario).
- `drive-reporter` y `publicar-ramas/commitear.sh` siguen sin versionar. Tienen la neutralización de fsmonitor y de la descarga perezosa, pero no la de filtros, y solo corren sobre repos propios.
- Nada tiene push. La rama integrada de `~/Dev/scripts` queda lista para que la lleves a su destino.
- Algunos tests de seguridad (los controles positivos de fsmonitor) se cuelgan si se lanzan con el stdin abierto: el `pwn.sh` hace `cat`. Hay que correr las suites con `</dev/null`. Así quedan: Python 301 OK; bats de copilot 0 `not ok`; skill 162/162.
- Worktrees retirados. Su evidencia (`.superpowers`) quedó en `reports/personal/evidencia-20261029/`. Las ramas se conservan.

## Cuarta tanda (noche del 29-oct)
- **M12, APROBADO:** `publicar-ramas/` (55/55 tests) y `drive-reporter` quedan versionados, idénticos a las copias en uso. Un test comprueba que neutralizan fsmonitor y la descarga perezosa antes de su primer `git`. `enmascarar_ruta` conserva la extensión (`[EMAIL].pdf`) y no reintroduce un RUT disfrazado de extensión. El `copilot-review` nuevo está **instalado**.
- **M13, APROBADO:** el reporte del ecosistema nombra la regla de semgrep; antes salía `?`. Se está regenerando `reports/patrones-ecosistema-2026-10-29-semgrep.md` en segundo plano.
- **Medición con semgrep:** 29 ALTO en 14 repos, casi todos municipales. Detalle en `reports/personal/altos-semgrep-ecosistema-2026-10-29.md`. Es un mínimo: 13 de esos repos tienen archivos con timeout. `paginaweb-graneros` figura como `personal` en el manifiesto; conviene revisar a qué entidad pertenece.
- **`sav-recuperacion-20261020` no está en la corrida con semgrep** porque otra sesión lo movió a `~/Dev/papelera-worktrees-20261029/`. No es un bug del auditor.
- **`hidepid`:** runbook listo, sin aplicar, en `reports/personal/runbook-proc-hidepid-2026-10-29.md`. Antes del remount hay que crear un grupo de excepción para polkit y logind. No se pudo probar sin root (AppArmor bloquea los namespaces de usuario).
- **Riesgo latente en `drive-reporter`:** si algún día se configura un remoto `gdrive` en rclone, cada reporte quedaría compartido por enlace público (`rclone link`), en una sola cuenta para todas las entidades, y ese enlace iría a Telegram. Hoy no hay ningún remoto configurado, así que no está activo. Antes de configurarlo, hay que separar el remoto por entidad y quitar el enlace público.

## Quinta tanda (30-oct, madrugada)
- **Triage de los 28 ALTO de semgrep:** cuatro auditores Sonnet rastrearon cada valor hasta su origen. **Los 28 eran falsos positivos.** Detalle en `reports/muni/triage-semgrep-altos-2026-10-30.md`.
- **M14, APROBADO e instalado:** las reglas de semgrep quedan versionadas en `semgrep/reglas.yml` e instaladas en `~/.config/universal-pattern-detector/`.
  - `php-exec-variable` y `laravel-raw-sql-concat` bajan a MEDIO.
  - Entran dos reglas taint en ALTO, `php-exec-taint` y `laravel-raw-sql-taint`. Solo se disparan cuando un dato real de la request llega al shell o al SQL sin sanitizar. Cuentan como request los helpers, cualquier parámetro tipado `*Request` (tenga el nombre que tenga) y los métodos de un FormRequest; métodos como `user()` no cuentan.
  - En feria, seguridad y licencias quedan 0 ALTO. Los mismos puntos siguen visibles como MEDIO.
  - Comprobado sobre fixtures con el detector instalado: el controlador vulnerable sale ALTO y el falso positivo, no.
  - Límite conocido: un `$request` sin tipo, por ejemplo en una closure sin type hint, no se detecta como fuente.
- **Corrección en el detector:** `--semgrep-rules` con una ruta relativa ya funciona. El detector reinstalado sigue sin ejecutar código del repo que analiza.
- **hefesto-scaffold (personal), APROBADO:** `tools/repos-locales.php` ahora llama a `composer update` con `--no-plugins`. Antes, los plugins del `composer.json` destino ejecutaban código.
  - Va con test (rojo y luego verde) y PHPStan nivel 8 en contenedor aislado.
  - Rama `fix/repos-locales-no-plugins` (9defaf8), **sin push ni merge**.
- **Pendiente por diseño (BAJO):**
  - `RestaurarBackup` deja la clave de la BD en el argv en 4 repos municipales. Se arregla con `Process::env(['MYSQL_PWD'=>…])`. No lo construí porque probar el cambio exige una BD aislada en repos con otras sesiones activas.
  - `personasFantasma()` carga todos los RUT del maestro en memoria.
- **paginaweb-graneros:** es municipal (`muni-graneros/...`), pero está en `~/Dev/personal/` y fuera de `mani.yaml`.
- **Actualización (30-oct):** `RestaurarBackup` ya está corregido y aprobado en los 4 repos municipales: clave por `MYSQL_PWD`, `forever()` y bug de `fopen`. Ver `reports/muni/restaurar-backup-sin-clave-en-argv-2026-10-30.md`. `paginaweb-graneros` quedó registrado en `mani.yaml` con la etiqueta `muni`, sin mover la carpeta.
