**Revisión ronda 2: plane-graneros**

Contrasté el diff con el plan sellado, con los tests y con `verificacion.txt`.

**Criterios de aceptación**

- **Tests:** los cinco archivos de test son copia literal del plan. No hay ningún test debilitado ni saltado.
- **Rojo previo:** cada tarea tiene su corrida en rojo antes de la verde (T1 sin `compose.yaml`, T2 y T4 sin scripts, T3 sin módulo).
- **Corridas en verde:** coinciden con lo esperado.
  - T1: 25 passed.
  - T2: 13 ok + 4 passed.
  - T3: 21 passed.
  - T4: 11 ok + 4 passed.
  - Final: `compose OK`, 46 passed, 24 bats ok, shellcheck sin salida.
  - Escáneres: 0 ALTO incluso con `--base 4cd563e` sobre los 16 archivos. El único MEDIO es la clave ficticia del plan, en `plan.md:826`.
- **Contratos de los scripts:** se cumplen.
  - `bin/gen-env`: escritura atómica con `umask 077` + `mv`, no sobrescribe, no imprime valores.
  - `bin/up`: exige permisos 0600 y que el dueño sea el usuario actual; corre `config -q` antes de `up -d` y propaga el código de salida.
  - `bin/check`: rechaza bind fuera de las IP permitidas, suma de memoria sobre 4 GiB e imágenes sin digest; sale 1 con el motivo.
  - `bin/backup-db`: escribe a `.partial`, comprueba que empiece por `PGDMP`, aplica retención solo tras éxito y solo sobre sus propios archivos, y se niega a usar directorios de Hefesto o `/personal/`.
  - Las unidades systemd son idénticas a las del plan.
- **Seed:** cumple el contrato.
  - Usa una lista blanca de hosts y rechaza URLs con usuario o clave.
  - Ignora el proxy de entorno (`ProxyHandler({})`) y no sigue redirecciones (`_NoRedirect`), así que no reenvía `X-API-Key` a otro host.
  - Exige el archivo de clave en 0600 y no hace ninguna petición antes de validar URL y clave.
  - La clave no aparece en mensajes ni excepciones (`from None`), y los códigos de salida son 0/1/2/3.

**Desviaciones del compose de referencia (justificadas)**

El propio test del plan obliga a ellas. La regex `SECRET_ASSIGN` de `tests/test_no_secrets.py` marca `DB_PASSWORD:?}@…` dentro de una URL. La primera corrida verde de T1 falló justo por eso (7 ocurrencias desde `compose.yaml:23`). El plan dice que los tests mandan si hay discrepancia. Por eso:

- `compose.yaml:206-216`: las credenciales de Postgres y RabbitMQ van en `POSTGRES_*` / `RABBITMQ_*`, no dentro de `DATABASE_URL` / `AMQP_URL`.
- `REDIS_URL` y `RABBITMQ_DEFAULT_PASS` quedan sin `:?`. Cada variable sigue siendo obligatoria en otra aparición: `compose.yaml:333` y `:215`.
- Se omite `API_KEY_RATE_LIMIT`; el commit lo documenta.

Todas las variables requeridas siguen fallando si faltan. Que Plane v1.5.1 lea `POSTGRES_*` / `RABBITMQ_*` y que su `API_KEY_RATE_LIMIT` por defecto sea 60/minute es lo que afirma MiniMax, no algo que yo haya confirmado.

**Ítem de la revisión 1 ("Tarea 5 sin verificación en verde")**

Hay una entrada `tarea=5` con salida 0. Solo comprueba que el puerto 8290 está libre y que `bin/check` pasa; no es la verificación del plan (`curl` → 200, y fallo desde la LAN). Esa verificación solo puede correrla el arquitecto después de la aprobación, porque el plan prohíbe al constructor desplegar, y el puerto libre muestra que no desplegó. No la cuento como bloqueo, pero queda pendiente para quien ejecute la Tarea 5.

**Fuera de alcance y seguridad**

- Solo cambian los archivos del plan; `.superpowers/` no está commiteado.
- No hay secretos en el código.
- Solo publica el proxy, en `100.88.136.51:8290`; no se publica nada en `0.0.0.0` ni la consola de MinIO.

**Observaciones menores (no bloquean)**

- `seed/plane_seed.py:566,570-577`:
  - Una respuesta que no sea JSON, o un timeout durante `resp.read()`, termina en traceback en vez de salir con código 1. El traceback no expone la clave.
  - Si la API devuelve siempre `next_page_results` verdadero, `get_all` entra en un bucle sin fin.
- `bin/gen-env:150`: entre la comprobación de que el archivo existe y el `mv` hay una ventana en la que podría sobrescribirse un `.env` creado al mismo tiempo. Con `mv -n` se evita.
- Al desplegar (Tarea 5, paso 3), confirmar en los logs de `migrator` y `api` que Plane se conecta a la base de datos y a RabbitMQ usando las variables separadas.

VEREDICTO: APROBADO
