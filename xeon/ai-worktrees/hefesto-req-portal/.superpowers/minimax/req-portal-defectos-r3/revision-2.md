Revisé el diff completo desde `3b25cf94`, comparándolo con el plan sellado y con `verificacion.txt`. No encontré nada que haya que corregir.

**Revisión anterior:** `revision-1.md` aprobó sin ítems pendientes, así que no hay nada que arrastrar.

**Evidencia de esta ronda (r3)**
- Están registrados con `verificar.sh` y `exit=0` todos los comandos verdes de las Tareas 1 a 7, la Verificación final (`red-team-fuzzer`: 0 ALTO / 0 MEDIO; `universal-pattern-detector`: 0 ALTO / 0 MEDIO) y `git status` limpio.
- Las Tareas 4 y 6 volvieron a pasar con `ContratoOpenApiTest`, que era lo que motivó esta ronda.
- No hay bloques sin cierre ni texto pegado a mano.
- Todos los tests de Pest salen con un `!` de aviso, no como fallos. El aviso viene de un `file_get_contents` que falla porque el worktree no tiene `.env`, y el plan pide expresamente no crearlo. Las aserciones sí se ejecutaron (81, 78, 443, 240 y 58 según la corrida), y el plan solo exige 0 fallos.
- Esta ronda no tiene commits de código: el diff solo agrega los planes r2 y r3, y el código es el de los commits que van de `64febd02` a `81d511f6`.

**Código frente a cada tarea**
- **Tarea 1 (cifrado de respuestas):** el cast está en `RequerimientoClarificacion.php` como pide el plan. El arnés de pruebas solo restringe las migraciones cuando corre en SQLite, y fija una clave aleatoria de prueba únicamente si falta y sin imprimirla.
- **Tarea 2 (comando `requerimientos:cifrar-respuestas`):** trabaja solo con la tabla directa (columnas `id` y `respuesta`, por bloques de 500), es idempotente y `--dry-run` no escribe. `--revertir` es todo o nada dentro de una sola transacción y sale con 1 nombrando solo el id de la fila que no descifra. Como extra, si falla una escritura muestra un mensaje fijo sin los valores de la consulta, y eso tiene sus dos tests. Es un refuerzo de seguridad dentro del alcance.
- **Tarea 3 (lista blanca por tenant):** el parseo `tenant:sistema=owner/repo` falla cerrado ante formato viejo, tenant inválido, repetidos o `nuevo_modulo`. El puente resuelve el repo con el tenant del requerimiento y la búsqueda del webhook sigue cubriendo todos los tenants, como decide el plan.
- **Tarea 4 (`/sistemas`):** el endpoint exige permiso de crear y no expone owner, repo ni tenant. Al crear, `sistema_destino` solo acepta sistemas del propio tenant más `nuevo_modulo`, y nada si no hay tenant. El contrato y los tipos generados coinciden (`api:check` en verde). El cambio del patrón OpenAPI a `^[a-z0-9][a-z0-9_-]{0,63}$` corrige la incoherencia con lo que acepta el servidor.
- **Tareas 5, 6 y 7:**
  - El campo Sistema es ahora un selector deshabilitado mientras carga; si la lista falla lo dice en texto y no envía.
  - El aviso de datos personales ya no usa redacción municipal.
  - La paginación lee lo que manda el servidor, sin valores por defecto, y al cambiar de página el foco va al título de la tabla.
  - «Copiar huella» anuncia el éxito o el fallo en una región de estado.
  - La ruta de ingreso sale del layout y una ruta inválida hace fallar el build.

**Seguridad:** no veo IDOR (hay tests del tenant B en el listado y al crear), inyección, SSRF ni secretos en el código, y el comando no saca valores de `respuesta` por la salida.

**Desviaciones menores, sin impacto:**
- En `sesion.test.tsx` el archivo del layout se lee con `join(process.cwd(), …)` en vez de `new URL(…, import.meta.url)`. Funciona porque vitest corre desde el directorio del portal.
- La propiedad `enviando` de `PasoDescribir` quedó opcional, porque el test del plan monta el componente sin ella.

Fuera de alcance no se cambió nada.

VEREDICTO: APROBADO
