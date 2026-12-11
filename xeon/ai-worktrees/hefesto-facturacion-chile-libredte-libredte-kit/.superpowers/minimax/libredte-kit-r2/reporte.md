# Reporte del constructor · libredte-kit-r2

## Tarea 1 — scripts de mutación

### mutacion-libredte-rut.sh
```bash
#!/usr/bin/env bash
# Con un campo extra en la llamada a auditar, el test de la lista blanca tiene que caer.
set -uo pipefail
REPO=/home/cesar/ai-worktrees/hefesto-facturacion-chile-libredte-libredte-kit
t="$(mktemp -d)"; trap 'rm -rf "$t"' EXIT
cp -r "$REPO" "$t/r"
sed -i 's/destino=str(RAIZ), resultado="restaurado", sha256=sha)/destino=str(RAIZ), resultado="restaurado", sha256=sha, extra="x")/' "$t/r/tests/Dev/backup_restore.bats"
grep -q 'extra="x"' "$t/r/tests/Dev/backup_restore.bats" || { echo "la mutacion no se aplico"; exit 2; }
out="$(cd "$t/r" && bats tests/Dev/backup_restore.bats --filter 'campos del contrato' 2>&1)"
printf '%s\n' "$out"
grep -q '^not ok 1' <<<"$out"
```

### mutacion-libredte-rut-restore.sh
```bash
#!/usr/bin/env bash
# Con rut=1 en la llamada real de auditar de restore.py, el test tiene que caer.
set -uo pipefail
REPO=/home/cesar/ai-worktrees/hefesto-facturacion-chile-libredte-libredte-kit
t="$(mktemp -d)"; trap 'rm -rf "$t"' EXIT
cp -r "$REPO" "$t/r"
sed -i 's/destino=str(RAIZ), resultado="restaurado", sha256=sha)$/destino=str(RAIZ), resultado="restaurado", sha256=sha, rut=1)/' "$t/r/scripts/restore.py"
grep -q 'sha256=sha, rut=1)' "$t/r/scripts/restore.py" || { echo "la mutacion no se aplico"; exit 2; }
out="$(cd "$t/r" && bats tests/Dev/backup_restore.bats --filter 'campos del contrato' 2>&1)"
printf '%s\n' "$out"
grep -q '^not ok 1' <<<"$out"
```

## Tarea 2 — paso 0 (descubrimiento del esquema)

Ensayo --conservar: rc=0 (salida abajo).
```
[ensayo] === 1. Red y sandbox
[ensayo] red del ensayo: libredte-ensayo-net en 10.216.100.0/24
[ensayo] === 2. Proyecto origen: stack arriba y datos sinteticos dentro
[ensayo] job de instalacion terminado
[ensayo] datos sinteticos dentro (contribuyente, fichero de media y secreto de state)
[ensayo] === 3. Respaldo
[ensayo] respaldo en /home/cesar/.cache/hefesto-libredte-ensayos/ensayo/respaldo/libredte-20261210T200025132640Z
[ensayo] === 4. Verificacion del respaldo
[ensayo] respaldo integro, firmado y sin piezas en claro
[ensayo] === 5. Destino NUEVO (base recien creada desde la imagen, volumenes vacios)
[ensayo] tablas en el destino antes de restaurar: 0
[ensayo] === 6. Restauracion sobre el destino
[ensayo] restauracion terminada
[ensayo] === 7. Comprobaciones
[ensayo] el contribuyente volvio con su RUT
[ensayo] el fichero de media volvio
[ensayo] el secreto de state volvio
[ensayo] === 8. Un destino ocupado se rechaza (codigo 5)
[ensayo] destino ocupado rechazado con codigo 5
[ensayo] === 9. El log de auditoria y el informe no llevan el RUT
[ensayo] ni el log de auditoria ni el informe llevan el RUT
[ensayo] [ensayo] OK: el contrato de respaldo se cumple de punta a punta
[ensayo] conservando el sandbox en /home/cesar/.cache/hefesto-libredte-ensayos/ensayo (--conservar)
```

### FKs a libredte_contribuyente
```
                 conrelid                 |                                        pg_get_constraintdef                                        
------------------------------------------+----------------------------------------------------------------------------------------------------
 libredte_contribuyenteactividadeconomica | FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
 libredte_sucursal                        | FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
 billing_emisor                           | FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
 billing_itemcategoria                    | FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
 billing_item                             | FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
 billing_receptor                         | FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
 billing_dterecibido                      | FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
 billing_dteemitido                       | FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
 billing_caffolio                         | FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
 billing_caf                              | FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
 billing_borrador                         | FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
(11 rows)

```

### d billing_dteemitido
```
                                    Table "public.billing_dteemitido"
       Column        |           Type           | Collation | Nullable |             Default              
---------------------+--------------------------+-----------+----------+----------------------------------
 id                  | bigint                   |           | not null | generated by default as identity
 folio               | bigint                   |           | not null | 
 periodo             | integer                  |           | not null | 
 fecha               | date                     |           | not null | 
 neto                | bigint                   |           |          | 
 exento              | bigint                   |           |          | 
 iva                 | bigint                   |           | not null | 
 total               | bigint                   |           | not null | 
 xml_base64          | text                     |           | not null | 
 track_id            | bigint                   |           |          | 
 revision_estado     | character varying(100)   |           | not null | 
 revision_detalle    | text                     |           | not null | 
 fecha_hora_creacion | timestamp with time zone |           | not null | 
 contribuyente_id    | integer                  |           | not null | 
 usuario_id          | integer                  |           | not null | 
 receptor_id         | integer                  |           | not null | 
 tipo_dte_id         | smallint                 |           | not null | 
Indexes:
    "billing_dteemitido_pkey" PRIMARY KEY, btree (id)
    "billing_dteemitido_contribuyente_id_f5bf58b8" btree (contribuyente_id)
    "billing_dteemitido_receptor_id_75c5ee56" btree (receptor_id)
    "billing_dteemitido_tipo_dte_id_503f0f5a" btree (tipo_dte_id)
    "billing_dteemitido_usuario_id_c77a1104" btree (usuario_id)
    "dte_emitido_unico_por_contribuyente_tipo_dte_y_folio" UNIQUE CONSTRAINT, btree (contribuyente_id, tipo_dte_id, folio)
Check constraints:
    "billing_dteemitido_periodo_check" CHECK (periodo >= 0)
Foreign-key constraints:
    "billing_dteemitido_contribuyente_id_f5bf58b8_fk_libredte_" FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
    "billing_dteemitido_receptor_id_75c5ee56_fk_billing_receptor_id" FOREIGN KEY (receptor_id) REFERENCES billing_receptor(id) DEFERRABLE INITIALLY DEFERRED
    "billing_dteemitido_tipo_dte_id_503f0f5a_fk_billing_tipodte_id" FOREIGN KEY (tipo_dte_id) REFERENCES billing_tipodte(id) DEFERRABLE INITIALLY DEFERRED
    "billing_dteemitido_usuario_id_c77a1104_fk_auth_user_id" FOREIGN KEY (usuario_id) REFERENCES auth_user(id) DEFERRABLE INITIALLY DEFERRED
Referenced by:
    TABLE "billing_dteemitidoreferencia" CONSTRAINT "billing_dteemitidore_emitido_id_5990f24e_fk_billing_d" FOREIGN KEY (emitido_id) REFERENCES billing_dteemitido(id) DEFERRABLE INITIALLY DEFERRED
    TABLE "billing_dteemitidoreferencia" CONSTRAINT "billing_dteemitidore_referencia_id_02ce8134_fk_billing_d" FOREIGN KEY (referencia_id) REFERENCES billing_dteemitido(id) DEFERRABLE INITIALLY DEFERRED

```

### d billing_dterecibido
```
                                    Table "public.billing_dterecibido"
       Column        |           Type           | Collation | Nullable |             Default              
---------------------+--------------------------+-----------+----------+----------------------------------
 id                  | bigint                   |           | not null | generated by default as identity
 folio               | bigint                   |           | not null | 
 periodo             | integer                  |           | not null | 
 fecha               | date                     |           | not null | 
 neto                | bigint                   |           |          | 
 exento              | bigint                   |           |          | 
 iva                 | bigint                   |           | not null | 
 total               | bigint                   |           | not null | 
 xml_base64          | text                     |           | not null | 
 fecha_registro_rcv  | timestamp with time zone |           |          | 
 fecha_hora_creacion | timestamp with time zone |           | not null | 
 contribuyente_id    | integer                  |           | not null | 
 usuario_id          | integer                  |           | not null | 
 emisor_id           | integer                  |           | not null | 
 tipo_dte_id         | smallint                 |           | not null | 
Indexes:
    "billing_dterecibido_pkey" PRIMARY KEY, btree (id)
    "billing_dterecibido_contribuyente_id_f864e639" btree (contribuyente_id)
    "billing_dterecibido_emisor_id_341cc086" btree (emisor_id)
    "billing_dterecibido_tipo_dte_id_e3a90032" btree (tipo_dte_id)
    "billing_dterecibido_usuario_id_5b214c73" btree (usuario_id)
    "dte_recibido_unico_por_contribuyente_emisor_tipo_dte_y_folio" UNIQUE CONSTRAINT, btree (contribuyente_id, emisor_id, tipo_dte_id, folio)
Check constraints:
    "billing_dterecibido_periodo_check" CHECK (periodo >= 0)
Foreign-key constraints:
    "billing_dterecibido_contribuyente_id_f864e639_fk_libredte_" FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
    "billing_dterecibido_emisor_id_341cc086_fk_billing_emisor_id" FOREIGN KEY (emisor_id) REFERENCES billing_emisor(id) DEFERRABLE INITIALLY DEFERRED
    "billing_dterecibido_tipo_dte_id_e3a90032_fk_billing_tipodte_id" FOREIGN KEY (tipo_dte_id) REFERENCES billing_tipodte(id) DEFERRABLE INITIALLY DEFERRED
    "billing_dterecibido_usuario_id_5b214c73_fk_auth_user_id" FOREIGN KEY (usuario_id) REFERENCES auth_user(id) DEFERRABLE INITIALLY DEFERRED
Referenced by:
    TABLE "billing_dterecibidorcvevento" CONSTRAINT "billing_dterecibidor_dte_recibido_id_e5a1dabe_fk_billing_d" FOREIGN KEY (dte_recibido_id) REFERENCES billing_dterecibido(id) DEFERRABLE INITIALLY DEFERRED

```

### count de las tablas referenciadas por FK NOT NULL
```
 billing_receptor 
------------------
                0
(1 row)

 billing_emisor 
----------------
              0
(1 row)

 billing_tipodte 
-----------------
              11
(1 row)

 auth_user 
-----------
         1
(1 row)

```

### d de las tablas referenciadas y otras candidatas
```
                                     Table "public.billing_receptor"
        Column         |          Type          | Collation | Nullable |             Default              
-----------------------+------------------------+-----------+----------+----------------------------------
 id                    | integer                |           | not null | generated by default as identity
 rut                   | integer                |           | not null | 
 dv                    | character varying(1)   |           | not null | 
 codigo_interno        | character varying(20)  |           | not null | 
 razon_social          | character varying(100) |           | not null | 
 giro                  | character varying(40)  |           | not null | 
 telefono              | character varying(30)  |           | not null | 
 correo                | character varying(80)  |           | not null | 
 direccion             | character varying(70)  |           | not null | 
 ciudad                | character varying(20)  |           | not null | 
 numero_identificacion | character varying(20)  |           | not null | 
 comuna_id             | smallint               |           |          | 
 contribuyente_id      | integer                |           | not null | 
 pais_id               | smallint               |           | not null | 
Indexes:
    "billing_receptor_pkey" PRIMARY KEY, btree (id)
    "billing_receptor_comuna_id_96105274" btree (comuna_id)
    "billing_receptor_contribuyente_id_a31d19c4" btree (contribuyente_id)
    "billing_receptor_pais_id_cbf0964c" btree (pais_id)
    "receptor_unico_por_contribuyente_y_codigo_interno" UNIQUE CONSTRAINT, btree (contribuyente_id, codigo_interno)
Foreign-key constraints:
    "billing_receptor_comuna_id_96105274_fk_libredte_comuna_id" FOREIGN KEY (comuna_id) REFERENCES libredte_comuna(id) DEFERRABLE INITIALLY DEFERRED
    "billing_receptor_contribuyente_id_a31d19c4_fk_libredte_" FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
    "billing_receptor_pais_id_cbf0964c_fk_libredte_pais_id" FOREIGN KEY (pais_id) REFERENCES libredte_pais(id) DEFERRABLE INITIALLY DEFERRED
Referenced by:
    TABLE "billing_borrador" CONSTRAINT "billing_borrador_receptor_id_1158bea2_fk_billing_receptor_id" FOREIGN KEY (receptor_id) REFERENCES billing_receptor(id) DEFERRABLE INITIALLY DEFERRED
    TABLE "billing_dteemitido" CONSTRAINT "billing_dteemitido_receptor_id_75c5ee56_fk_billing_receptor_id" FOREIGN KEY (receptor_id) REFERENCES billing_receptor(id) DEFERRABLE INITIALLY DEFERRED

                                      Table "public.billing_emisor"
        Column         |          Type          | Collation | Nullable |             Default              
-----------------------+------------------------+-----------+----------+----------------------------------
 id                    | integer                |           | not null | generated by default as identity
 rut                   | integer                |           | not null | 
 dv                    | character varying(1)   |           | not null | 
 codigo_interno        | character varying(20)  |           | not null | 
 razon_social          | character varying(100) |           | not null | 
 giro                  | character varying(80)  |           | not null | 
 telefono              | character varying(30)  |           | not null | 
 correo                | character varying(80)  |           | not null | 
 direccion             | character varying(70)  |           | not null | 
 ciudad                | character varying(20)  |           | not null | 
 numero_identificacion | character varying(20)  |           | not null | 
 comuna_id             | smallint               |           |          | 
 contribuyente_id      | integer                |           | not null | 
 pais_id               | smallint               |           | not null | 
Indexes:
    "billing_emisor_pkey" PRIMARY KEY, btree (id)
    "billing_emisor_comuna_id_7d15961f" btree (comuna_id)
    "billing_emisor_contribuyente_id_a17db382" btree (contribuyente_id)
    "billing_emisor_pais_id_d9374f93" btree (pais_id)
    "emisor_unico_por_contribuyente_y_codigo_interno" UNIQUE CONSTRAINT, btree (contribuyente_id, codigo_interno)
Foreign-key constraints:
    "billing_emisor_comuna_id_7d15961f_fk_libredte_comuna_id" FOREIGN KEY (comuna_id) REFERENCES libredte_comuna(id) DEFERRABLE INITIALLY DEFERRED
    "billing_emisor_contribuyente_id_a17db382_fk_libredte_" FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
    "billing_emisor_pais_id_d9374f93_fk_libredte_pais_id" FOREIGN KEY (pais_id) REFERENCES libredte_pais(id) DEFERRABLE INITIALLY DEFERRED
Referenced by:
    TABLE "billing_dterecibido" CONSTRAINT "billing_dterecibido_emisor_id_341cc086_fk_billing_emisor_id" FOREIGN KEY (emisor_id) REFERENCES billing_emisor(id) DEFERRABLE INITIALLY DEFERRED

                                Table "public.billing_tipodte"
   Column    |         Type          | Collation | Nullable |             Default              
-------------+-----------------------+-----------+----------+----------------------------------
 id          | smallint              |           | not null | generated by default as identity
 codigo      | smallint              |           | not null | 
 glosa       | character varying(50) |           | not null | 
 glosa_corta | character varying(50) |           | not null | 
 categoria   | character varying(11) |           | not null | 
 operacion   | character varying(5)  |           | not null | 
 compra      | boolean               |           | not null | 
 venta       | boolean               |           | not null | 
 cedible     | boolean               |           | not null | 
Indexes:
    "billing_tipodte_pkey" PRIMARY KEY, btree (id)
    "billing_tipodte_codigo_key" UNIQUE CONSTRAINT, btree (codigo)
Check constraints:
    "billing_tipodte_codigo_check" CHECK (codigo >= 0)
Referenced by:
    TABLE "billing_borrador" CONSTRAINT "billing_borrador_tipo_dte_id_83790c54_fk_billing_tipodte_id" FOREIGN KEY (tipo_dte_id) REFERENCES billing_tipodte(id) DEFERRABLE INITIALLY DEFERRED
    TABLE "billing_caf" CONSTRAINT "billing_caf_tipo_dte_id_4b9bbde7_fk_billing_tipodte_id" FOREIGN KEY (tipo_dte_id) REFERENCES billing_tipodte(id) DEFERRABLE INITIALLY DEFERRED
    TABLE "billing_caffolio" CONSTRAINT "billing_caffolio_tipo_dte_id_1e61dd0a_fk_billing_tipodte_id" FOREIGN KEY (tipo_dte_id) REFERENCES billing_tipodte(id) DEFERRABLE INITIALLY DEFERRED
    TABLE "billing_dteemitido" CONSTRAINT "billing_dteemitido_tipo_dte_id_503f0f5a_fk_billing_tipodte_id" FOREIGN KEY (tipo_dte_id) REFERENCES billing_tipodte(id) DEFERRABLE INITIALLY DEFERRED
    TABLE "billing_dterecibido" CONSTRAINT "billing_dterecibido_tipo_dte_id_e3a90032_fk_billing_tipodte_id" FOREIGN KEY (tipo_dte_id) REFERENCES billing_tipodte(id) DEFERRABLE INITIALLY DEFERRED

                                     Table "public.billing_borrador"
       Column        |           Type           | Collation | Nullable |             Default              
---------------------+--------------------------+-----------+----------+----------------------------------
 id                  | bigint                   |           | not null | generated by default as identity
 fecha               | date                     |           | not null | 
 datos               | jsonb                    |           | not null | 
 extra               | jsonb                    |           |          | 
 xml_base64          | text                     |           | not null | 
 neto                | bigint                   |           |          | 
 exento              | bigint                   |           |          | 
 iva                 | bigint                   |           | not null | 
 total               | bigint                   |           | not null | 
 fecha_hora_creacion | timestamp with time zone |           | not null | 
 contribuyente_id    | integer                  |           | not null | 
 usuario_id          | integer                  |           | not null | 
 receptor_id         | integer                  |           | not null | 
 tipo_dte_id         | smallint                 |           | not null | 
Indexes:
    "billing_borrador_pkey" PRIMARY KEY, btree (id)
    "billing_borrador_contribuyente_id_f1d34620" btree (contribuyente_id)
    "billing_borrador_receptor_id_1158bea2" btree (receptor_id)
    "billing_borrador_tipo_dte_id_83790c54" btree (tipo_dte_id)
    "billing_borrador_usuario_id_b4538760" btree (usuario_id)
Foreign-key constraints:
    "billing_borrador_contribuyente_id_f1d34620_fk_libredte_" FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
    "billing_borrador_receptor_id_1158bea2_fk_billing_receptor_id" FOREIGN KEY (receptor_id) REFERENCES billing_receptor(id) DEFERRABLE INITIALLY DEFERRED
    "billing_borrador_tipo_dte_id_83790c54_fk_billing_tipodte_id" FOREIGN KEY (tipo_dte_id) REFERENCES billing_tipodte(id) DEFERRABLE INITIALLY DEFERRED
    "billing_borrador_usuario_id_b4538760_fk_auth_user_id" FOREIGN KEY (usuario_id) REFERENCES auth_user(id) DEFERRABLE INITIALLY DEFERRED

                            Table "public.billing_caffolio"
      Column      |   Type   | Collation | Nullable |             Default              
------------------+----------+-----------+----------+----------------------------------
 id               | bigint   |           | not null | generated by default as identity
 siguiente        | bigint   |           | not null | 
 disponibles      | integer  |           | not null | 
 alerta           | integer  |           | not null | 
 alertado         | boolean  |           | not null | 
 contribuyente_id | integer  |           | not null | 
 tipo_dte_id      | smallint |           | not null | 
Indexes:
    "billing_caffolio_pkey" PRIMARY KEY, btree (id)
    "billing_caffolio_contribuyente_id_8f2e7dc1" btree (contribuyente_id)
    "billing_caffolio_tipo_dte_id_1e61dd0a" btree (tipo_dte_id)
    "caf_folio_unico_por_contribuyente_y_tipo_dte" UNIQUE CONSTRAINT, btree (contribuyente_id, tipo_dte_id)
Foreign-key constraints:
    "billing_caffolio_contribuyente_id_8f2e7dc1_fk_libredte_" FOREIGN KEY (contribuyente_id) REFERENCES libredte_contribuyente(id) DEFERRABLE INITIALLY DEFERRED
    "billing_caffolio_tipo_dte_id_1e61dd0a_fk_billing_tipodte_id" FOREIGN KEY (tipo_dte_id) REFERENCES billing_tipodte(id) DEFERRABLE INITIALLY DEFERRED

```

## Tarea 3 — script de mutación

### mutacion-libredte-checker.sh
```bash
#!/usr/bin/env bash
# Con la llamada al verificador neutralizada, el test 1 tiene que fallar (no hay marca).
set -uo pipefail
REPO=/home/cesar/ai-worktrees/hefesto-facturacion-chile-libredte-libredte-kit
t="$(mktemp -d)"; trap 'rm -rf "$t"' EXIT
cp -r "$REPO" "$t/r"
sed -i 's|^if ! bash "\$VERIFICADOR"|if false \&\& bash "$VERIFICADOR"|' "$t/r/scripts/coolify-check.sh"
grep -q '^if false && bash "\$VERIFICADOR"' "$t/r/scripts/coolify-check.sh" || { echo "la mutacion no se aplico"; exit 2; }
out="$(cd "$t/r" && bats tests/Dev/coolify-check.bats --filter 'verificador del destino falla' 2>&1)"
printf '%s\n' "$out"
grep -q '^not ok 1' <<<"$out"
```
