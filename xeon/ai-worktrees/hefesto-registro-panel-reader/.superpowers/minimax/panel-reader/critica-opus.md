VEREDICTO: CAMBIOS

# Crítica de `panel-reader` (0022), solo lectura, base `8b69ea3`

Verifiqué el plan contra `8b69ea3`, la 0020 (`325f4a1`, que solo reemplaza vistas y no agrega ninguna) y los planes hermanos
`mora-calendario` y `registro-tls`. El rol y la vista están bien planteados: los privilegios coinciden con lo declarado. Aviso: el
constructor ya empezó (`tests/00_carga.bats` modificado y `tests/99_rol_panel.bats` sin seguimiento).

## BLOQUEANTES

### B1. Quedan rastros del pg_hba viejo `host all all all scram-sha-256` (Tarea 3 y «Carril aparte registro-tls»)
Según la sesión de infra, el único pg_hba válido es el del anexo final: lectores del portal solo por `hostssl` desde
`10.210.2.112/28`, rechazados en `local`, y `host all all all reject` al final.
- **Tarea 3 (líneas 669-706):** «entra por la red interna `datos` (`pg_hba.conf:23`, `host all all all scram-sha-256`)». El test
  `init + 0022` entra con `psql_como` por `datos` y espera éxito, `permission denied for database` y `password authentication
  failed`. Con el pg_hba del anexo los tres casos dan `pg_hba.conf rejects connection`. El test fija un camino de acceso que el
  contrato elimina, y la nota «si registro-tls cambia esa regla, ese carril adapta este test» deja la contradicción para el rebase.
- **«Carril aparte registro-tls» (líneas 775-832):** trae un borrador de pg_hba obsoleto (`local all all reject`, `host all all all
  scram-sha-256`, `hostnossl … reject`, `<red-pg>`/`samenet`). Ese borrador ya fue reemplazado. Si alguien lo usa como referencia,
  reabre el puerto a todos los roles.
- **Corrección:**
  - El test de la Tarea 3 debe verificar solo lo que no depende del camino de red: con `psql_db`, atributos, `LOGIN` y clave tras init
    → migrar → init, y `NOLOGIN` sin clave y `LOGIN` con clave. También `has_table_privilege` de `v_panel_tenants` y de
    `v_portal_tenants`. La entrada por la red queda en el test de `registro-tls` que ya existe para `portal_panel_reader`, hoy en
    `skip` hasta la 0022.
  - Borrar el borrador de pg_hba de la Parte B y reemplazarlo por una referencia al plan `registro-tls` y al anexo final.

## MENORES

- **M1. Dos aserciones negativas no hacen nada.** En `bats`, `! cmd` en medio de un test no hace fallar el test, porque `set -e`
  ignora la negación. Pasa en la línea 527 (`! grep -qF "$clave" "$sql" "$sql.llamadas"`: «la clave nunca viaja en la SQL ni en
  argv») y en la 536 (`! grep -qF 'getenv clave …'`). Hay que escribirlas como `run grep -qF …; [ "$status" -eq 1 ]`. La línea 581
  sí funciona, porque es la última del test.
- **M2. Las líneas citadas de `control-init.sh` no coinciden con el archivo.** Corresponden así: `RESERVADOS` está en :30 (no :28),
  `clave_valida … OPS` en :66 (no :71), los `unnest` en :107 y :110 (no :101 y :104), `login_sql ops_reader` en :115 (no :110),
  `GRANT CONNECT` en :141 (no :158) y `login_sql()` en :69-77 (no :75-84). El texto ancla sin ambigüedad, pero conviene corregirlas
  para que el constructor no dude.
- **M3. Conteo de la Tarea 1.** «Los 13 `panel:` y `carga:`» en realidad son 13 `panel:` más 1 `carga:`, o sea 14.

## NOTAS (verificado)

- **Mínimo privilegio:** `portal_panel_reader` queda con `CONNECT`, `USAGE registry` y `SELECT` de `v_panel_tenants`. Nada más:
  ni `EXECUTE` (pgcrypto vive en `registry` y 0019 le quitó `PUBLIC`), ni `TEMP`, ni `CREATE`, ni permisos por defecto. Los
  `ALTER DEFAULT PRIVILEGES … REVOKE` no crean entradas, igual que en 0019, así que `60_portal_estudio.bats:203-216` sigue verde.
  `50_roles.bats:71-80` también se cumple: `portal_reader` no lee `v_panel_tenants`.
- **Lo que el rol puede cambiar en su sesión:** `default_transaction_read_only` y `statement_timeout`. No hay riesgo de escritura
  porque no tiene ningún privilegio de escritura. `CONNECTION LIMIT 10` acota el abuso.
- **Rebase:**
  - Con la 0020 y la 0021 el conteo de 13 vistas se mantiene, porque ninguna de las dos agrega vistas.
  - Las funciones nuevas de la 0021 nacen sin `EXECUTE` de `PUBLIC`, así que el test de «no ejecuta funciones» sigue valiendo.
  - Con `registro-tls` hay conflictos triviales en `tests/isla/helpers.bash`, en el final de `10_compose.bats` y en el README.
  - La sección «Dependencias» de `registro-tls` debe ajustarse si se aplica B1.
- **Orden:** la 0022 se aplica después de la 0021, porque `bin/migrar:190` rechaza una pendiente anterior a la última aplicada.
  Está bien declarado.
