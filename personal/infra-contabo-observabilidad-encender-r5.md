# infra-contabo: observabilidad-encender-r5 (PR #84)

- Fecha: 2026-12-04. Fusionado en `feature/hefesto-desplegar` (HEAD de la rama: `86ed193`).
- r4 (`a77c976`): la Tarea 11 pasa a yamllint sobre los 2 archivos (objeción de Opus a lintar el repo entero).
- r5: corrige el SSRF en `scripts/chequeo-externo.sh`.
  - Resuelve con `getent` y filtra las IP no públicas con `ipaddress`.
  - Solo acepta el puerto 443 y fija la IP en `curl --resolve` y en `openssl -connect ip -servername`.
- r5 también deja `monitoreo_digest_verificado` comentado, con su instrucción, en `docs/plantillas/vigia/vars.yml.ejemplo`.
- Merges con la base, sin rebase: `b7adcd7`, `8d969a7` y `52221b1`.
  - Resolución del párrafo de purga del README: «de `recuperacion/llaves.sops.yaml`», como exige `tests/recuperacion-llaves.bats:204`.
- Revisión con base `f14f805`, de modo que cubre las resoluciones del merge.
  - Codex: APROBADO provisional.
  - Claude: confirmación APROBADO.
- CI: «Tests (bats)», «Lint (yamllint, ansible-lint, shellcheck)» y «Secretos (gitleaks)» en pass.
- Pendiente: nada en este carril.
