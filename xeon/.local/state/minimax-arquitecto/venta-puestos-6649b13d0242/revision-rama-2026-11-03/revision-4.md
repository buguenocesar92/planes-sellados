Revisé la ronda 4 de `revision-rama-2026-11-03`. El código de la Tarea 1 cumple el plan, pero no hay una sola corrida en verde sobre el árbol actual, así que no puedo aprobar.

**Lo que sí quedó bien**
- **Reglas del cupo** (`app/firestore.rules:281-301`): `cupoSubeLoVendido()` exige una sola clave nueva, ninguna borrada ni cambiada, aumento de 1, `ventaId` de 1 a 60 caracteres, la clave `<puestoId>_<ventaId>` y valor `true`. El modo antiguo de `cupoSubeExacto()` sigue igual. Toma el `ventaId` del puesto escrito en el mismo commit (`getAfter`) en vez de `request.resource`; en el contexto del puesto es equivalente y, si falla, rechaza.
- **Cliente** (`app/src/hooks/useFirestore.js:1309-1361`): la constante del mensaje existe con el texto del plan. `registrarVentasConCupo()` rechaza una lista de más de un puesto antes de abrir `runTransaction()`, y `estadoCupoDelDia()` exige un solo puesto y conserva el mapa previo.
- **Tests** (`app/tests/reglas/panelVentas.rules.test.js:173-277`): están las tres ventas unitarias seguidas, el rechazo del cliente sin escribir nada y los ataques de clave extra y de valor `false`, tal como los pide el plan. Además se vieron fallar antes del arreglo (`verificacion.txt:709-721`).

**Ítems de la revisión 3**
- **Ítems 1, 2 y 3:** los retiro. El diagnóstico del propio plan da esos cambios por aplicados, citando las líneas del diff. Son de la v1 del mismo plan (commits `4bdb297`, `ebe60a4` y `eda3b0d`), no una invasión de alcance.
- **Ítem 4:** corregido. El commit `9073890` tiene exactamente el asunto `chore(ventas): …` que pide la Tarea 5.
- **Ítem 5:** corregido. La variante con `--stdin` exige las tres rutas en una sola llamada y sale 0 (`verificacion.txt:1311-1321`).

**Cambios pedidos**

1. `verificacion.txt:1699-1772`: la última corrida de la Tarea 1 no llegó a ejecutar ningún test. Primero falló por red (`EAI_AGAIN`, exit 1) y después el sandbox impidió abrir los puertos del emulador (`EPERM`, exit 2). Las corridas en verde (`verificacion.txt:866-889`, 3 de noviembre) son anteriores a cambios posteriores sobre el código que prueba esta tarea:
   - `fb41c48` reescribió `cupoSubeLoVendido()`;
   - `20348d6` y `544e3ba` tocaron `firestore.rules`;
   - `daf459e` cambió el puerto en `app/firebase.test.json` y en `inscripciones.rules.test.js`.

   **Corrección:** correr con `verificar.sh` el comando exacto de la Tarea 1 sobre el árbol actual, fuera del sandbox o con un config temporal de puertos libres, hasta obtener `exit=0` con los cuatro archivos en `passed`.

2. `verificacion.txt:1795-1882`: la última corrida de `./verificar.sh` (Tarea 4) terminó con `exit=1`. Fallaron dos tests de `tests/unit/verificarBundle.test.js:185,204` por `spawnSync … EPERM`, y la suite de reglas ni siquiera llegó a correr. El plan exige código 0 y `VERIFICACION_OK`. **Corrección:** repetir `./verificar.sh` en un entorno que permita lanzar procesos y abrir puertos, y registrar una corrida completa con `exit=0`.

3. `verificacion.txt:2185-2186`: el bloque `tarea=1 rojo=1` con `git show 4aaa520:app/firestore.rules | grep -c …` no es un rojo válido. Busca un texto en una versión antigua del archivo y no ejecuta ningún test contra las reglas, así que no prueba nada. **Corrección:** retirar ese bloque a un archivo aparte, sin borrarlo. El rojo real de la Tarea 1 ya está en `verificacion.txt:697-721`.

4. Alcance del conjunto revisado (`archivos.txt` y `log.txt`): desde la base `a105b64` el diff arrastra unos cuarenta commits ajenos a este plan, de precios, MFA y sesión, seed, documentación con binarios y el merge de `origin/develop`. Entre ellos hay cambios que la sección «Fuera de alcance» prohíbe: `app/firebase.json`, `.github/workflows/ci-cd.yml`, `emuladores/Dockerfile`, `emuladores/docker-compose.yml` y reglas no relacionadas (`20348d6`, `3a2b975`, `91326eb`). **Corrección:** no revertirlos, porque son trabajo ajeno. Hay que acotar la revisión a los commits de este slug (`4aaa520`, `4bdb297`, `ebe60a4`, `eda3b0d` y `9073890`, más el ajuste `fb41c48` del cupo, que necesita su propia evidencia en verde, ver ítem 1). Lo demás debe quedar cubierto por sus propios planes.

VEREDICTO: CAMBIOS
