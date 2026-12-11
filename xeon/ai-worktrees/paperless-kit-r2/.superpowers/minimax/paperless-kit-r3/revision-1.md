## Revisión de paperless-kit-r3, ronda 1

**Lo que el plan pide en este slug está bien hecho.**

- **Tarea 1:**
  - Los tres archivos nuevos coinciden con el texto literal del plan: `tests/stubs/paperless/documents/models.py`, `tests/ensayo_datos.bats` y el `__init__.py` vacío.
  - `scripts/ensayo_restauracion.sh:227` quedó exactamente como `Tag.objects.get_or_create(name='$ETIQUETA')`.
  - El commit `c5d0fcd` lleva el mensaje literal y toca solo las cuatro rutas del plan.
  - El rojo quedó registrado antes del cambio: falló solo el test 2, como predijo el plan. Después hay 3/3 en verde, 49/49 en la suite y no quedan apariciones de `slug`.
- **Tarea 2:**
  - Antes del ensayo no había restos.
  - El ensayo real cumplió los criterios de aceptación: las dos instancias quedan sanas, `check_backup` pasa, el destino con una tabla ajena se rechaza con el código 5 y la restauración sobre la línea base termina.
  - Después de restaurar, el servicio responde 200, la etiqueta está en la base y el archivo volvió a media.
  - El ensayo salió con 0 y no dejó ni recursos ni directorios.
- **Tarea final:** las ocho verificaciones están registradas y todas salen con 0. Ninguno de los escáneres de seguridad tiene hallazgos altos ni medios. El chequeo de autoría y el del working tree limpio pasan.

El plan fija la base `0625372` para que esta revisión cubra el kit entero, que nunca se había revisado. Al hacerlo aparecen dos problemas ajenos a las dos tareas de este slug. Según el «Fuera de alcance» del plan, el constructor no debe tocarlos aquí, así que necesitan un plan de corrección propio:

1. **`catalogo.yaml:96-98` y `deploy/README.md:28-29` afirman una protección de TLS que el kit no tiene.**
   - **Qué dicen:** que el TLS del Postgres «falla cerrado», y que `scripts/pg_seguro.py` rechaza `sslmode=disable` en cualquier destino que no sea local.
   - **Qué pasa en realidad:** solo `scripts/generar_linea_base.sh:76-82` llama a `pg_seguro.py`. No lo usan `backup.py`, `restore_db.py`, `restore_files.py`, `deploy/ops/preflight.sh:8-10` (que acepta `disable`, `allow`, `prefer` y `require` sin chequear el host) ni `deploy/compose.yaml`.
   - **Las pruebas:** el propio ensayo corrió con `POSTGRES_HOST=pg-ensayo` y `DB_SSLMODE=disable`. `pg-ensayo` no está en `HOSTS_EFIMEROS` (`scripts/pg_seguro.py:27-34`), y aun así pasó.
   - **La documentación se contradice:** `README.md:43` recomienda `DB_SSLMODE=disable` en Coolify, y eso es justo lo que `deploy/README.md:28-29` dice que se rechaza.
   - **Es un riesgo:** el catálogo que consume el portal promete un control de seguridad que no existe.
   - **Corrección (elegir una):**
     - **(a)** Dejar la documentación fiel al código. `catalogo.yaml:96-98` y `deploy/README.md:28-29` deben decir que `pg_seguro.py` solo protege `generar_linea_base.sh`, y que la receta acepta `DB_SSLMODE=disable` únicamente para el Postgres de la red interna de Docker de Coolify, bajo responsabilidad de quien opera. Dejar `README.md:43` coherente con eso.
     - **(b)** Hacer que el preflight falle cerrado con un test bats. Fuera de `verify-ca` o `verify-full`, `preflight.sh` saldría con un código ≠ 0 salvo que una variable explícita declare un destino interno.

   En los dos casos debe quedar un test que impida que el catálogo vuelva a afirmar esa protección mientras no esté conectada.

2. **Erratas introducidas en la documentación:**
   - `docs/COOLIFY.md:17`: el original decía «cierre abrupto» y quedó «cierre abrupdo». Volver a «abrupto».
   - `docs/COOLIFY.md:52`: «No se ha toca ninguna rama remota» debe quedar «No se ha tocado ninguna rama remota».
   - `catalogo.yaml:6`: «para studies de vecinos» debe quedar «para estudios de vecinos» o el término que corresponda al producto. Como la descripción se publica en el portal, conviene que César confirme el término.

VEREDICTO: CAMBIOS
