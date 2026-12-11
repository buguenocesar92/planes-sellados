# Anexo del carril req-portal-defectos-r2 — ronda 5 (11-dic-2026)

## Dónde está la ronda y por qué

La revisión 1 de Codex (slug `req-portal-defectos-r2-revision4`) devolvió CAMBIOS y el plan se reescribió solo
(plan v3): el trabajo de esta ronda va en el slug hermano `req-portal-defectos-r2-revision5`, con la base
`ARQ_BASE = 5bb5be72`, la entrada `ARQ_ENTRADA = c1a91cf8` y el SHA de entrega `ARQ_ENTREGA = dd2c218d`.
Ese slug se selló con `ARQ_CRITICA_PLAN=0` (Copilot sin créditos, DeepSeek 402, Opus no se llama desde esta
sesión y Antigravity en 429 hasta el 13-dic), con el porqué anotado en el propio plan.

El `base.txt` del slug `req-portal-defectos-r2` sigue en `3b6a34a1` (lo puso `~/Dev/tmp/reparar-base.sh`): son 50
commits más atrás y el diff arrastra trabajo ajeno. `base.txt` es del arquitecto y el plan lo deja fuera de
alcance del constructor.

## Lo que se hizo

1. **El recifrado no sobrescribe una edición (tarea 2).** Las escrituras pasan por `actualizarSiSigueIgual()`,
   que compara el valor leído: si la fila cambió entre la lectura y el UPDATE, la edición gana, se nombra el id y
   se sale con 1. Con `--revertir` el conflicto se suma a la lista de conflictos y deshace toda la operación.
   **PostgreSQL (revisión 1):** `HEX()` no existe para texto en PostgreSQL, así que el recifrado fallaría al
   escribir en ese motor. Ahora el predicado es el de cada motor: `HEX()` en MariaDB y SQLite,
   `convert_to(respuesta, 'UTF8') = convert_to(CAST(? AS text), 'UTF8')` en PostgreSQL, con el valor ligado.
   El arnés de PostgreSQL (tabla temporal con las tres columnas del comando) queda en el `beforeEach` de la
   prueba, activable con `ARQ_RECIFRADO_PG=1`.
2. **La sesión vencida en el formulario (tarea 7).** `PasoDescribir.tsx` sube la `SesionExpirada` al asistente con
   `alVencerSesion`, y `Asistente.tsx` le pasa el `fallar` estable: con la sesión vencida el cliente ve el enlace
   «Volver a iniciar sesión» con la ruta configurable. El aviso de recarga queda para los demás fallos.
3. **La evidencia (tarea 8).** Está en `.superpowers/minimax/req-portal-defectos-r2-revision5/verificacion.txt` y
   en su espejo (idénticos byte a byte): 24 bloques, con los rojos del TDD, la certificación inicial del SHA
   (`SHA inicial`, `Padre inicial`, `Árbol inicial limpio`, `Laravel instalado 13.42.0`), los verdes literal de
   las tareas 1 a 7, el inventario y los escáneres sobre los 39 archivos de las siete tareas extraídos del SHA
   de entrega (seguridad: 39 archivos, 0 alto; patrones con Semgrep: 16 archivos, `no_analizados: []`, 0 alto) y
   el cierre del árbol limpio con el mismo SHA.

## Commits

- `b3621b81` fix(requerimientos): el recifrado no sobrescribe una respuesta editada durante el comando
- `c1a91cf8` fix(portal): con la sesión vencida el formulario ofrece volver a iniciar sesión
- `dd2c218d` fix(requerimientos): compara la respuesta por bytes también en PostgreSQL

Los tres son de esta ronda y salen de `5bb5be72`. El plan v3 exige conservar los dos primeros y añadir el
tercero: se cumple.

## Dos desviaciones, con su causa

1. **El tope de 20.000 bytes del parche acumulado.** El bloque literal de la tarea 8 comprueba que el parche
   acumulado mida menos de 20.000 bytes; con el arnés de PostgreSQL que el propio plan pide, mide 21.587. El
   bloque literal queda registrado en rojo con esa causa, y el mismo bloque sin ese tope queda en verde
   imprimiendo el tamaño real. Los dos parches (`01-siete-tareas.patch`, `02-correcciones.patch`) quedan en el
   directorio temporal que imprime el bloque.
2. **El verde de PostgreSQL.** No se puede correr aquí: faltan los binarios de PostgreSQL 17
   (`/usr/lib/postgresql/17/bin`), la extensión `pdo_pgsql` y un servidor; docker está prohibido. Los dos
   intentos (el rojo del TDD y el verde) quedan registrados con esa causa, y el arnés de la prueba queda listo
   para que el CI los corra con `ARQ_RECIFRADO_PG=1`.

## Qué queda pendiente (no es del constructor)

- **El cierre de CI del PR #197 (tarea 8.3).** El bloque exige que `headRefOid` del PR sea el SHA entregado.
  `gh pr view 197 -R Hefesto-spa/hefesto-scaffold` devuelve estado `MERGED` y `headRefOid daed1d40`: el PR se
  fusionó antes de esta ronda y el SHA entregado no está publicado. El intento queda registrado con
  `CI_PR_197_PENDIENTE` y esa causa. Publicar la rama y registrar los checks es del arquitecto.
- **`base.txt` del slug `req-portal-defectos-r2`.** Sigue en `3b6a34a1`: la revisión de ese slug arrastraría 1003
  archivos de otros trabajos y quedaría siempre provisional por zona sensible. Lo arregla el arquitecto (con
  `1a427bf9`, como los carriles hermanos, el diff queda en un archivo).

## La rama se movió durante la ronda

A las 15:44 (después de registrar la evidencia) César fusionó `origin/develop` en `feature/req-portal`
(`62c3eaf4`). La fusión no toca ninguno de los cinco archivos de la ronda, pero desplaza el SHA de entrega:
la evidencia certifica `dd2c218d` y la punta de la rama es ahora `62c3eaf4`. Con la base de la ronda
(`c1a91cf8`), el diff arrastra además los cambios de `develop`, así que las comprobaciones de la tarea 8 que
comparan el diff con las rutas esperadas ya no se cumplen y la revisión solo puede dar por cerrada con un
SHA nuevo. Es un cambio de la base de la ronda, que es del arquitecto.

## Corrección de un dato del plan reescrito

El plan v2 de este slug afirma que `/usr/bin/php8.5` carga `pdo_pgsql` y `pdo_sqlite`. Comprobado en este
entorno: `php8.4` carga `pdo_mysql` y `pdo_sqlite`; `php8.6` carga `pdo_mysql` y `pdo_sqlite`; `php8.5` carga
solo `pdo_mysql`. Ningún PHP de este equipo tiene `pdo_pgsql`, y `/usr/lib/postgresql` no existe (sin los binarios
del servidor 17). Con docker prohibido, la corrida real contra PostgreSQL 17 no se puede hacer aquí; la deja el
CI o un equipo con el servidor y la extensión.

## Revisión 4 (Codex): siete ítems, cuatro no son de esta sesión

1. **El recifrado en PostgreSQL 17** — no se puede acreditar aquí: sin `pdo_pgsql` en ningún PHP de este
   equipo y sin los binarios del servidor 17 (`/usr/lib/postgresql` no existe), y docker está prohibido. El
   arnés queda instalado para el CI (`ARQ_RECIFRADO_PG=1`).
2. **El merge de `origin/develop` en la entrega** — `62c3eaf4` lo hizo César a las 15:44, después de registrar
   la evidencia; no es de esta ronda. Excluirlo de la entrega es una decisión del arquitecto sobre la rama.
3. **La secuencia de certificación** — el intento de PostgreSQL queda entre los bloques de la tarea 2; conviene
   que quede al final de la ronda.
4. **Las advertencias de SQLite** — vienen de que el worktree no tiene `.env`, y el plan prohíbe crearlo. El
   arnés aislado de las suites Pest (`tests/Generador/Modulos/Comun/Arranque.php`) es el que las evita.
5. **La prueba del 500 permite un falso positivo** — el plan congela `paso-describir.test.tsx`; hace falta que el
   arquitecto autorice el ajuste en el plan sellado.
6. **El parche acumulado supera los 20.000 bytes** — contradicción del plan sellado: el arnés que el plan
   exige y el tope no caben juntos (21.587 bytes). Los dos bloques quedan registrados con su causa.
7. **El CI del sucesor del PR #197** — exige abrir un PR sucesor sobre `feature/req-portal-recifrado` y
   acreditar sus checks: publicar es del arquitecto.
