Revisé el plan contra el código. El diagnóstico se sostiene: `pg_seguro.py` solo se llama desde `scripts/generar_linea_base.sh:77,80`. `deploy/ops/preflight.sh:8-10` exige la CA únicamente con `verify-ca|verify-full`. `scripts/ensayo_restauracion.sh:143,147` usa `POSTGRES_HOST=pg-ensayo` con `DB_SSLMODE=disable` y no llama a `pg_seguro`. Los textos que el plan reemplaza coinciden con el archivo real (`catalogo.yaml:6,96-98`, `deploy/README.md:28-29,67`, `deploy/.env.example:43-44`, `README.md:38`, `scripts/pg_seguro.py:9-10`, `docs/COOLIFY.md:17,52`). Las aserciones del nuevo bats calzan con el texto nuevo. Por ejemplo, el escalar plegado une «(scripts/pg_seguro.py)» y «solo protege …» con un espacio, así que `"solo protege scripts/generar_linea_base.sh" in secretos` se cumple. Quedan estas objeciones:

1. **Las comprobaciones de rutas dependen del orden alfabético del sistema y pueden fallar aunque el trabajo esté bien** (`plan.md:184` y `plan.md:191`). `verificar.sh:175` corre `bash -c "$comando"` sin fijar `LC_ALL`, y `sort` ordena según el idioma configurado. Con `en_US.UTF-8` o `es_CL.UTF-8`, `sort` no separa mayúsculas de minúsculas: `README.md` queda entre `docs/COOLIFY.md` y `scripts/pg_seguro.py`, no al principio. La cadena literal esperada (`"README.md catalogo.yaml deploy/.env.example …"`) solo coincide con el orden `C`. El constructor, que sigue el plan al pie de la letra, vería un falso rojo y abriría un `bloqueo.md`.
   **Corrección:** cambiar `sort` por `LC_ALL=C sort` en las dos líneas, `plan.md:184` y `plan.md:191`.

2. **El paso rojo no comprueba que fallen los tres tests, solo que el comando salga con error** (`plan.md:113` y `plan.md:178`). `--rojo` acepta cualquier salida distinta de 0 (`verificar.sh:181-184`). Un `tests/documentacion.bats` con un error de sintaxis, un heredoc mal cerrado o sin `yaml` instalado también daría «rojo». Así la evidencia de TDD no muestra que cada test detecte su problema.
   **Corrección:** antes del `--rojo`, agregar una verificación que cuente los fallos:
   `verificar.sh paperless-kit-r4 1 'test "$(bats tests/documentacion.bats | grep -c "^not ok")" = 3'`.
   Después de los cambios, agregar la misma verificación con `"^ok"` y `= 3`.

3. **Quedan dos afirmaciones que siguen sin calzar con lo que hace la receta.** Esto va contra el propio objetivo del plan: «la documentación queda fiel al código».
   - `scripts/pg_seguro.py:4`, que el plan no toca, dice «El kit se conecta al Postgres con TLS verificado.» El nuevo docstring de las líneas 9-10 dirá a continuación que la receta no lo controla, y el docstring se contradice.
   - `README.md:43` afirma «(la conexión viaja por la red interna de Docker sin TLS)» como un hecho, aunque la receta no lo impone. Es el mismo problema que el plan corrige en `README.md:38`.

   **Corrección:**
   - Agregar al paso 3 el cambio exacto de `scripts/pg_seguro.py:4`: «El kit se conecta al Postgres con TLS verificado.» pasa a «Por omision, el kit se conecta al Postgres con TLS verificado (verify-full).» Esa línea ya está en `pg_seguro.py`, que es una de las siete rutas.
   - Para `README.md:43`: «(la conexión viaja por la red interna de Docker sin TLS)» pasa a «(sin TLS: úsalo solo si el Postgres está en la red interna de Docker; la receta no lo comprueba)».
   - En el test 3, agregar `run grep -c 'la receta no lo comprueba' "$RAIZ/README.md"; [ "$output" = "1" ]`.
   - Actualizar la frase «nada más cambia en esos archivos» (`plan.md:115`) y la nota de `plan.md:165`, que hoy dice «nada más del archivo cambia», para que incluyan estas líneas.

CRITICA: OBJECIONES
