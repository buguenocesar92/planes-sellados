# Crítica Codex 1 de observabilidad-encender-r5 (2026-12-04 07:06, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

No encontré defectos reales. Leí el plan entero, `construir-b.py` y el código que cita: `scripts/chequeo-externo.sh`, los stubs `chequeo-curl` y `chequeo-openssl`, `tests/chequeo-externo.bats`, `tests/vigia.bats`, `validar.yml`, los defaults del rol `monitoreo`, `docs/vigia.md`, la plantilla y el `Makefile`. El hook no me dejó correr comandos, así que no ejecuté nada: el veredicto sale de la lectura del código.

- **Reemplazos de texto:** cada cadena vieja de los bloques Python está exactamente una vez en el código actual (`chequeo-externo.sh` líneas 12, 29, 53-54, 68, 74-75, 79-80, 135-142, 156-161 y 221-224; el bats en 4, 22, 203-204 y 226-229; `vars.yml.ejemplo` 5-6; `docs/vigia.md` 49). Mirar primero la cadena nueva hace que reaplicar no cambie nada.
- **Rojos:** los cinco del filtro de la Tarea 1 fallan por el motivo pedido con el script actual:
  - acepta cualquier puerto, así que `:8443` sale con 0;
  - no consulta el resolver ni pasa `--resolve`;
  - y con DNS `-` contacta igual.

  El rojo de la Tarea 2 falla en `grep -qx '# monitoreo_digest_verificado: true'`. El orden de los tests (1 = configuración inválida, 2-5 = SSRF) coincide con lo que el guion busca en `verificacion.txt`.
- **Verdes:** ninguno pasaría sin el cambio. El stub de curl toma como URL solo los argumentos `https://…`, así que el valor de `--resolve` no lo confunde. El de openssl registra `openssl s_client -connect <ip>:443 -servername <host>`, que es justo el formato que comprueba el test 3. En el test 5 el aviso por ntfy no contiene `$P` ni `s_client`, así que el `run ! grep` final vale.
- **Tests existentes:** `setup` exporta `GETENT_BIN`, y el stub devuelve `1.1.1.1` cuando no hay fila, así que los 35 tests actuales y el de objetivos versionados no hacen DNS real. Ningún otro archivo de tests ejecuta el script.
- **Tarea 2:** la copia de la plantilla pasa todos los asserts de `validar.yml` salvo el de `monitoreo_digest_verificado`: el latido viene apagado por omisión, el dominio de prueba cumple la regex y el digest de Caddy de prueba no es el marcador de ceros. Las líneas nuevas miden como mucho unos 116 caracteres y no contienen palabras del veto de `vigia.bats:31`.
- **Comandos de `verificar.sh`:** los del guion son idénticos a los del cuerpo del plan (líneas 189-196 contra 474/651-655, 228-235 contra 714/761-765, y 248-266 contra 774-791).
- **Verificación final:** la línea 51 del `Makefile` coincide con el `grep -qxE`. Los dos tests filtrados existen (`recuperacion-llaves.bats:204` y `monitoreo-listo.bats:95`), y el de Vaultwarden excluye `.superpowers`.
- **Árbol, Docker, secretos y servidores:** los `git status` esperados están bien ordenados con `LC_ALL=C`. El stub queda en `100755` tras `chmod` y `git add`. Docker aparece solo como texto. No hay secretos ni contacto con servidores reales.

Hay dos cosas que no pude comprobar por lectura y que el paso 0 o la verificación final cortarían si fallan: que `make -n` de las recetas de los merges no deje nada en stderr, y que el objeto `65f0bbe` exista en el repo.

VEREDICTO: APROBADO
