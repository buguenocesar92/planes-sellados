## 2. registro-tls (plan + anexo)

1. **Alta: `validar.yml` rechaza los PEM.** `roles/islas/tasks/validar.yml:609-624` falla con cualquier valor de `islas_secretos.<slug>` que traiga salto de línea, y todo PEM es multilínea. El test del plan "certificado vigente… validar pasa" saldrá rojo, y el constructor podría aflojar el chequeo para todos, lo que reabre la inyección en `app.env.j2:52`.
   **Corrección:** excluir de ese chequeo solo las variables declaradas en `secretos_archivos`, que nunca van al `.env` (`app.env.j2:43-49`). Agregar un test que pruebe que un valor multilínea no archivado sigue fallando.

2. **Alta: regresión que el plan no corre.** `tests/hefesto-islas.bats:86-93` y `tests/hefesto-desplegar.bats:384-387` validan las islas reales con `tests/fixtures/esquemas/secretos-prueba.json`. Tras la Tarea 4 fallan: `validar.yml:581-600` exige `REGISTRO_TLS_*` y el chequeo x509 necesita un PEM real. Ni la Tarea 4 ni la final los corren.
   **Corrección:**
   - Agregar al fixture `REGISTRO_TLS_CERT` y `REGISTRO_TLS_CA` como certificados de prueba reales: de larga vigencia, con SAN 172.31.251.1 y AKI = SKI.
   - Poner en `REGISTRO_TLS_CLAVE` un relleno que no sea PEM, para no disparar gitleaks.
   - Sumar ambos bats a la verificación de la Tarea 4 y a la final.

3. **Alta: muchas negaciones no verifican nada.** Bash con `set -e` ignora un `! cmd` que no sea la última instrucción.
   - En `sin_claves_expuestas` (plan 180-182) solo cuenta la última línea.
   - En `temporales_0600` (189) el chequeo de 0600 no cuenta.
   - Tampoco cuentan las líneas 214, 260, 365, 382, 420, 749 y 753: fugas de clave, rotación de CA y de clave, límite de vigencia y PEM en `control.env`.
   **Corrección:** usar `run ! cmd` o `if cmd; then return 1; fi`, y en las funciones del ayudante devolver explícitamente en cada chequeo.

4. **Media: el orden de `revisar` choca con su test.** El orden "falta → firma → SAN → vencido", hecho con `openssl verify`, reporta un certificado vencido como "no lo firmó la CA", porque verify también mira las fechas. El test "vencido" saldría rojo.
   **Corrección:** hacer el chequeo de firma con `openssl verify -no_check_time -CAfile`.

5. **Media: el plan y el anexo se contradicen.** El contrato del plan (líneas 791, 817 y 822: `samenet`, "sin subnet fija", `host all all all scram-sha-256`) quedó reemplazado tres veces por el anexo.
   **Corrección:** escribir en el contrato solo la versión final consolidada.
   - pg_hba, en este orden:
     - `local all postgres peer`
     - `local all portal_reader,portal_panel_reader reject`
     - `local all all scram-sha-256`
     - `hostssl hefesto_registry portal_reader,portal_panel_reader 10.210.2.112/28 scram-sha-256`
     - `host all all 10.210.2.112/28 reject`
     - `host all portal_reader,portal_panel_reader all reject`
     - `host n8n n8n_app 10.210.2.96/28 scram-sha-256`
     - `host hefesto_registry n8n_writer 10.210.2.96/28 scram-sha-256`
     - `host all all 127.0.0.1/32 scram-sha-256`
     - `host all all all reject`
   - Compose: `pgtls` con subred fija 10.210.2.112/28 y `datos` con 10.210.2.96/28.

6. **Media: las subredes fijas del anexo caen dentro del pool automático del dockerd.** El pool es `daemon-isla.json.j2:5` (base `.0/25`, tamaño 28), así que pueden chocar con redes asignadas solas. Además, cambiar la subred de `datos`, que ya existe, obliga a recrear la red.
   **Corrección:** documentar en el contrato `docker compose down` (sin `-v`) antes del `up`, o sacar esas /28 del pool de la isla control.

7. **Media: no se comprueba que `REGISTRO_TLS_CLAVE` corresponda a `REGISTRO_TLS_CERT`.** Si no corresponden, Postgres con `ssl=on` no arranca y se cae el registro.
   **Corrección:** comparar las claves públicas en `revisar`, descifrando la clave a un temporal 0600, o en `validar.yml` con `community.crypto.openssl_privatekey_info` y `no_log: true`.

8. **Media: el diseño bloquea aplicar cualquier isla.** Apenas se mergea, `validar.yml` exige `REGISTRO_TLS_*` y bloquea `make apply` de TODAS las islas hasta que César corra `ca` y `emitir`. Si el certificado vence, también bloquea.
   **Corrección:** decirlo en el README y en el PR (pasos 1 a 3 antes de cualquier apply posterior al merge) y en el aviso de 30 días.

9. **Baja: la validación usa `assert` contra la convención del repo.** `validar.yml:608` pide `fail` con mensaje fijo, no `assert`. Además, "firma (AKI = SKI)" no verifica ninguna firma.
   **Corrección:** usar `ansible.builtin.fail` y llamar a ese chequeo "identificador de la CA" en mensajes y docs.

10. **Baja: los servidores nuevos no podrán crear su CA.** `scripts/nuevo-servidor.sh:69` crea la regla de sops sin `pki/<nombre>/`, así que `registro-tls-ca` falla en un servidor nuevo.
    **Corrección:** sumar `|pki/$nombre/[^/]+\.sops\.yaml` a esa regla, con su test.

11. **Baja: la clave de la CA no es "offline".** Está cifrada con la misma clave age que todo lo demás (`.sops.yaml:4`).
    **Corrección:** documentarlo tal cual o cifrarla con otro destinatario age.

