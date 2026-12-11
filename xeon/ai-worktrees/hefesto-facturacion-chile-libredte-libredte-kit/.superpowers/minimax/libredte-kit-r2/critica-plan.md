La crítica encuentra **3 objeciones**. Comprobé las líneas que cita el plan contra el código y coinciden casi todas. Algunas de las que verifiqué: `backup_restore.bats:96-101`, `ensayo-restauracion.sh:202/206-213/223-224/268-273/275-279`, `coolify-check.sh:22-23/106-115/191/194-196`, `restore.py:336-340`, `backup.py:150/235-239/241-242`, `kit_entorno.py:59`, `respaldo_contrato.py:351-369`, `compose.yaml:222-224/331/351-356` y `setup.sh:90`.

Los `sed` de las tres mutaciones aplican sobre una sola línea y hacen caer el test que corresponde. La lista blanca y el `ast` de la Tarea 1 cuadran con `auditar` y `escribir_informe`. Las dos aserciones de estado de la Tarea 3 son alcanzables con o sin Docker. Las tres objeciones están en la Tarea 2, pasos 1b y 2.

1. **La tabla de tipos del paso 2 no usa los nombres que imprime `\d`, y el constructor parará sin motivo.** El plan dice que si un tipo "no está en esta tabla" hay que escribir `bloqueo.md`. Pero `\d` de PostgreSQL muestra `character varying(n)`, `character(n)`, `integer`, `bigint`, `smallint`, `numeric(p,s)`, `double precision`, `timestamp with time zone` y `timestamp without time zone`. Nunca muestra `varchar(n)` ni `timestamptz`. Un constructor literal verá `character varying(50)` y se detendrá.
   **Corrección:** reescribir la tabla con los nombres exactos de `\d`:
   - `character varying(n)` y `character(n)` → `left('ENSAYO', n)`
   - `text` → `'ENSAYO'`
   - `integer`, `bigint`, `smallint`, `numeric(p,s)`, `double precision` y `real` → `0`, salvo folio `1` y tipo de documento `33`
   - `boolean` → `false`
   - `date`, `timestamp with time zone` y `timestamp without time zone` → `now()`
   - `json` y `jsonb` → `'{}'`
   - `uuid` → `gen_random_uuid()`
   - `bytea` → `''::bytea`

   Añadir: "las columnas con `generated … as identity` o `nextval(…)` en la columna Default de `\d` se omiten del `INSERT`".

2. **La regla "NOT NULL sin default con un `CHECK` → parar" bloquea casi seguro.** Django crea `CHECK ("<col>" >= 0)` para cada `PositiveIntegerField` y `PositiveSmallIntegerField`. Ese es el tipo habitual de folio y de tipo de documento en un modelo de DTE. Además, Django no pone defaults en la base, así que todas esas columnas cuentan como "sin default".
   **Corrección:** cambiar la frase por esta: "Si una columna NOT NULL tiene un `CHECK` distinto de `("<col>" >= 0)`, o un tipo que no esté en la tabla, parar y escribir `bloqueo.md` con la salida de `\d`. Los `CHECK (… >= 0)` se aceptan: los valores 0, 1 y 33 los cumplen."

3. **El paso 1b descarta el diagnóstico justo en el caso en que el plan pide parar y reportar.** `compose "$PROY_ORIGEN" up -d --wait --no-deps web caddy >/dev/null 2>&1 || die …` tira la salida. Luego `limpiar` hace `compose down` y borra el sandbox. Si `web` o `caddy` no llegan a healthy, a `bloqueo.md` no llega nada útil.
   **Corrección:** usar `… web caddy > "$SANDBOX/web-caddy.log" 2>&1 || { cat "$SANDBOX/web-caddy.log"; compose "$PROY_ORIGEN" ps; compose "$PROY_ORIGEN" logs --no-color --tail 50 web caddy; die "web y caddy no quedaron healthy"; }`. Sigue dentro de «Docker permitido», que ya incluye `ps` y `logs`. Agregar al paso 6 que esta forma reemplaza a la del paso 1b.

CRITICA: OBJECIONES
