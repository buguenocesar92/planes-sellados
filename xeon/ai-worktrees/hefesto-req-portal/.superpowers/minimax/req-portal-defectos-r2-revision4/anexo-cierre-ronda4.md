# Anexo del carril req-portal-defectos-r2 — ronda 4 (11-dic-2026)

## Dónde está la ronda

El plan lo reescribió otra sesión (plan v2, sellado en el estado de `req-portal-defectos-r2` a las 09:48) y
manda el trabajo de esta ronda en el slug hermano `req-portal-defectos-r2-revision4`, con la base
`ARQ_BASE = 5bb5be72` (el HEAD cuando se escribió el plan) y el SHA de entrega `ARQ_ENTREGA = 8c168f69`.
El slug hermano se selló con `ARQ_CRITICA_PLAN=0` (Copilot sin créditos, DeepSeek 402, Opus no se llama desde
esta sesión y Antigravity en 429 hasta el 13-dic), con el porqué anotado en el propio plan.

El `base.txt` del slug `req-portal-defectos-r2` sigue en `3b6a34a1` (lo puso `~/Dev/tmp/reparar-base.sh` a las
04:51): son 50 commits más atrás y el diff arrastra trabajo ajeno. `base.txt` es del arquitecto y el plan v2 lo
deja fuera de alcance del constructor.

## Lo que se hizo (revisión 1 de Codex y suyas)

1. **Tarea 2, el recifrado.** `M/src/Consola/CifrarRespuestas.php` escribe solo por `actualizarSiSigueIgual()`,
   que compara el valor leído en hexadecimal: si la fila cambió entre la lectura y el UPDATE, la edición gana,
   se nombra el id y se sale con 1. Con `--revertir` el conflicto se suma a la lista de conflictos y deshace toda
   la operación (la excepción se lanza dentro de la transacción).
   **Revisión 1:** la comparación con `HEX()` no existe en PostgreSQL para texto, así que el recifrado fallaría
   al escribir en ese motor. Ahora la comparación es la de cada motor: `HEX()` en MariaDB y SQLite, y
   `convert_to(respuesta, 'UTF8') = convert_to(CAST(? AS text), 'UTF8')` en PostgreSQL, con el valor ligado.
   Prueba: `CifrarRespuestasTest.php` comprueba que PostgreSQL usa `convert_to` y que MariaDB y SQLite siguen
   usando `HEX()`. La corrida real contra un PostgreSQL vivo la hace el CI (aquí no hay servidor ni el driver
   `pdo_pgsql`, y docker está prohibido).
2. **Tarea 7, la sesión vencida.** `PasoDescribir.tsx` sube la `SesionExpirada` al asistente con
   `alVencerSesion`, y `Asistente.tsx` le pasa el `fallar` estable: con la sesión vencida el cliente ve el
   enlace «Volver a iniciar sesión» con la ruta configurable, en vez de un aviso de recarga que no lleva a
   ninguna parte. El aviso de recarga queda para los demás fallos. Prueba en `P/tests/sesion.test.tsx`: un 401
   real de `GET /sistemas` al abrir un requerimiento nuevo muestra el enlace configurado.
3. **Tarea 8, el alcance.** La evidencia de la ronda está en
   `.superpowers/minimax/req-portal-defectos-r2-revision4/verificacion.txt` (y su espejo): 26 bloques, con los
   rojos del TDD, el bloque inicial del SHA, los verdes focalizados de las dos regresiones, los verdes literales
   de las tareas 1 a 7, el inventario y los escáneres sobre los 39 archivos de las siete tareas extraídos del
   SHA de entrega (seguridad: 39 archivos, 0 alto; patrones con Semgrep: 16 archivos de producción,
   `no_analizados: []`, 0 alto) y el cierre del árbol limpio con el mismo SHA. Los dos parches
   (`01-siete-tareas.patch`, `02-correcciones.patch`) quedan en el directorio temporal que imprime el bloque.

## Commits

- `4204e69b` fix(requerimientos): el recifrado no sobrescribe una respuesta editada durante el comando
- `8c168f69` fix(portal): con la sesión vencida el formulario ofrece volver a iniciar sesión

Los dos son de esta ronda y salen de `5bb5be72` (la base del plan v2). Antes de esta ronda había dos commits
equivalentes (`c23a105c`, `a6d139ac`) que quedaron sin publicar; se reemplazaron por estos, que ya siguen el
contrato literal del plan v2 y lo corrigen en PostgreSQL.

## Qué queda pendiente (no es del constructor)

- **El cierre de CI del PR #197 (tarea 8.3).** El bloque exige que `headRefOid` del PR sea el SHA entregado.
  `gh pr view 197 -R Hefesto-spa/hefesto-scaffold` devuelve estado `MERGED` y `headRefOid daed1d40`: el PR se
  fusionó antes de esta ronda y el SHA entregado (`8c168f69`) no está publicado. El intento quedó registrado
  en la evidencia con ese impedimento. Publicar la rama y registrar los checks es del arquitecto; el
  constructor no publica.
- **`base.txt` del slug `req-portal-defectos-r2`.** Sigue en `3b6a34a1`, con lo que la revisión de ese slug
  arrastraría 1003 archivos de otros trabajos y quedaría siempre provisional por zona sensible. Lo arregla el
  arquitecto (con `1a427bf9`, como los carriles hermanos, el diff queda en un archivo).
