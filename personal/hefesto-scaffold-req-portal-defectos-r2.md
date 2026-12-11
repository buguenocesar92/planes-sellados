# req-portal-defectos-r2 — cierre de la ronda 5 (11-dic-2026)

Repo: `hefesto-scaffold` (worktree `/home/cesar/ai-worktrees/hefesto-req-portal`, rama `feature/req-portal`).
Ronda de esta sesión: slug `req-portal-defectos-r2-revision5` (el plan v3 lo pide así; el slug
`req-portal-defectos-r2` quedó con la base `3b6a34a1`, 50 commits más atrás, y su compuerta arrastraría trabajo ajeno).

## Qué se entregó

- `b3621b81` fix(requerimientos): el recifrado no sobrescribe una respuesta editada durante el comando.
- `c1a91cf8` fix(portal): con la sesión vencida el formulario ofrece volver a iniciar sesión.
- `dd2c218d` fix(requerimientos): compara la respuesta por bytes también en PostgreSQL.

Cinco archivos: el comando de recifrado y su prueba, `PasoDescribir.tsx`, `Asistente.tsx` y `sesion.test.tsx`.

## Verificación

24 bloques con `verificar.sh` (`.superpowers/minimax/req-portal-defectos-r2-revision5/verificacion.txt`, espejo
idéntico byte a byte). La compuerta de entrega sale con 0. Los escáneres sobre los 39 archivos de las siete
tareas extraídos del SHA de entrega: seguridad 39 archivos, 0 alto; patrones con Semgrep 16 archivos de
producción, `no_analizados: []`, 0 alto.

## Lo que queda abierto (y de quién es)

- **El verde de PostgreSQL**: aquí faltan los binarios de PostgreSQL 17, la extensión `pdo_pgsql` y un servidor
  (docker está prohibido). El arnés de la prueba queda listo (`ARQ_RECIFRADO_PG=1`), con tabla temporal y las
  nueve columnas del comando; lo corre el CI.
- **El cierre de CI del PR #197**: el PR está `MERGED` y apunta a `daed1d40`; el SHA entregado no está publicado.
  El intento queda registrado con `CI_PR_197_PENDIENTE` y esa causa. Publicar la rama es del arquitecto.
- **`base.txt` del slug `req-portal-defectos-r2`**: sigue en `3b6a34a1`. Con `1a427bf9` (como los carriles
  hermanos) el diff queda en un archivo y la revisión deja de ser provisional por zona sensible.
- **El tope de 20.000 bytes del parche acumulado**: con el arnés de PostgreSQL que el propio plan pide, el parche
  mide 21.587 bytes. El bloque literal queda en rojo con esa causa y el mismo bloque sin el tope, en verde,
  imprime el tamaño real.

## La rama se movió durante la ronda

A las 15:44, después de registrar la evidencia, César fusionó `origin/develop` en `feature/req-portal`
(`62c3eaf4`). La fusión no toca ninguno de los cinco archivos de la ronda, pero desplaza el SHA de entrega: la
evidencia certifica `dd2c218d` y la punta de la rama es `62c3eaf4`. Con la base de la ronda (`c1a91cf8`), el diff
arrastra además los cambios de `develop`, así que las comprobaciones de la tarea 8 que comparan el diff con las
rutas esperadas ya no se cumplen. Es un cambio de la base de la ronda: del arquitecto.

## Un dato del plan reescrito que no se cumple

El plan afirma que `/usr/bin/php8.5` carga `pdo_pgsql` y `pdo_sqlite`. En este equipo: `php8.4` carga
`pdo_mysql` y `pdo_sqlite`; `php8.6` carga `pdo_mysql` y `pdo_sqlite`; `php8.5` carga solo `pdo_mysql`. Ningún PHP
tiene `pdo_pgsql` y `/usr/lib/postgresql` no existe: la corrida real contra PostgreSQL 17 no se puede hacer aquí
(docker está prohibido). El arnés de la prueba queda listo (`ARQ_RECIFRADO_PG=1`) para el CI.

## Revisión 4 (Codex): siete ítems

Cuatro no son de esta sesión: el verde de PostgreSQL 17 (sin `pdo_pgsql` ni servidor 17 en este equipo), el
merge de `origin/develop` que César hizo en la rama a las 15:44, la autorización del arquitecto para tocar
`paso-describir.test.tsx` y el PR sucesor que hay que abrir para acreditar el CI. De esta sesión quedan el
orden de la secuencia de certificación y el origen del driver en el comando.
