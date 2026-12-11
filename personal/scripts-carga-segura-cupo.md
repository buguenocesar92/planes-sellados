# scripts · carga-segura-cupo (29-nov)

**Estado:** aprobado (dos planes, Claude Fable 5.2) e instalado en vivo en `~/bin/carga-segura` a las 23:04.
El PR #26 a main sigue abierto y sin fusionar: https://github.com/buguenocesar92/scripts/pull/26.
El repo no tiene CI, así que no hay checks que esperar.

**Por qué:** un constructor MiniMax exportó `CARGA_MAX_TRABAJOS=9 CARGA_MAX_HOLGADO=9` y se saltó el cupo global; la
carga llegó a 34,7 con 7 GB disponibles. El script vivía solo en `~/bin`, sin versión.

## Qué cambió (repo `buguenocesar92/scripts`, carpeta `carga-segura/`)

- **Cupo:** sale de `~/.config/carga-segura.max` (hoy 4), con un techo fijo de 8. Desde el entorno solo se puede bajar.
- **Umbrales:** las 12 variables de umbral y las 2 de memoria del scope solo se endurecen. Cada intento de aflojar queda
  como `AVISO aflojar: …` en el log. Los valores raros se sanean antes de escribirlos.
- **Atajos cerrados:**
  - El log es fijo (`CARGA_LOG` se ignora y se registra).
  - El hogar sale de `getent` y no de `HOME`.
  - Las decisiones usan `PATH=/usr/bin:/bin`; el comando del trabajo conserva el PATH de quien lo lanza.
  - Los binarios de systemd van por ruta absoluta.
  - Una llamada anidada solo se salta la fila si su scope `cz-*` lo registró el script de afuera (en
    `~/.local/state/carga-segura/activos/`).
- **Prioridad `seg-`:** además del prefijo, el trabajo tiene que correr en seguridad-graneros: su cwd o un `-C <dir>` del
  comando tienen que tener el git-common-dir del repo. Si no, va a la fila normal y deja `prioridad negada` en el log.
  El log del día ya mostraba `seg-eliminar-feria`, de ferias, colándose al frente.
- **Instalador:** `instalar.sh` quita el bloque SOLO-TEST, exige los dos marcadores en orden, respalda la copia
  anterior y la reemplaza con `mv` atómico.

**Commits:** `7eee693` (script original), `6a72c91` (plan), `f3032b3` (script), `3eff849` (instalador), `3382861`
(evidencia), `14af10a` (plan v2), `ed7d6d1` (PATH, `.max`, prioridad), `16ed64a` (marcadores), `3aea35e` y `f3a5588`
(evidencia).

**Proceso:**
- **Construcción:** MiniMax sin saldo en las dos rondas, así que construyó sonnet headless.
- **Crítica del plan:** no hubo. DeepSeek dio 402 y Antigravity pide iniciar sesión.
- **Revisión:** Codex y Copilot no respondieron; aprobó Claude Fable 5.2, con aprobación definitiva.
- **Plan v2:** lo abrí porque la primera revisión mostró que un `grep` falso en PATH todavía falseaba la cuenta de
  trabajos.

## Evidencia

- **Tests:** 35 bats. Antes del código fallaban todos por «el script no tiene el bloque SOLO-TEST», sin tocar el Xeon
  real; después pasan todos. shellcheck limpio y los dos escáneres en 0.
  - Antes de sellar validé los tests contra un prototipo mío fuera del repo (28/28).
  - Los tests construidos son idénticos a los del plan.
- **Instalación:** inodo `677463 → 686223`. Respaldo en `~/.local/state/carga-segura.bak-20261129-230408`. La copia
  instalada no tiene `SOLO-TEST` ni `CARGA_TEST_` y es igual al repo sin el bloque. Los 53 procesos de la fila siguieron
  vivos, y a las 23:05 la fila arrancó un trabajo encolado con la versión vieja.
- **En vivo:**
  - `CARGA_MAX_TRABAJOS=9 CARGA_MAX_HOLGADO=9` dejó `AVISO aflojar: CARGA_MAX_TRABAJOS=9 ignorado (se usa 4)` y
    `… CARGA_MAX_HOLGADO=9 ignorado (se usa 8)`, y quedó esperando con 8 trabajos.
  - `seg-vivo-prioridad` desde un worktree de seguridad-graneros pasó al frente y terminó con rc=0.
  - `seg-vivo-falso` desde `~` dejó `prioridad negada: no corre en seguridad-graneros` y quedó en la fila.

## Transición

Los trabajos que lanza la versión vieja (los que ya estaban en la fila) no registran su scope. Sin registro, sus
llamadas anidadas harían fila contra sí mismas, que fue el cuelgue que arregló el «anidado» original.

El timer `carga-segura-transicion` (cada minuto, se apaga solo a las 6 h, el 30-nov a las 05:04) los registra y borra
los registros de scopes ya terminados con más de 2 min. Script: `~/.local/state/carga-segura-transicion.sh`.
Si quedara algún trabajo viejo después de las 05:04, se puede volver a encender.

## Límite honesto

Quien llama es el mismo usuario `cesar`. Puede editar `~/bin/carga-segura`, no usarlo, exportar funciones de bash
(`export -f grep`, o `BASH_ENV`, que el shebang `#!/usr/bin/env bash` no bloquea) o escribir el registro de scopes a
mano.

Este carril cierra el atajo por variables de entorno, HOME, PATH, el log desviado, el scope propio y el prefijo
prestado. No frena a un actor que quiera saltarse el freno a propósito; eso exigiría otro usuario o root.

## Pendiente

- **Fusionar el PR #26:** el repo no tiene CI. Antes de fusionar a main hay que avisar a dev-b4, como pide la orden.
- **Observaciones no bloqueantes de la revisión v2:**
  - Funciones exportadas y `BASH_ENV`. Se cerraría con el shebang `#!/bin/bash -p`.
  - El `sed` del instalador sin anclar con `$`.
  - `env` toma como asignación una ruta de comando que contenga `=`.
- **Revisión de otra casa:** Antigravity necesita que César inicie sesión (`agy` sin argumentos). Codex y Copilot no
  respondieron.
