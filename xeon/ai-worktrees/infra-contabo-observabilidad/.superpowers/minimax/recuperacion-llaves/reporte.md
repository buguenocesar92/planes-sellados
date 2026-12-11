# Reporte recuperacion-llaves

Commits locales: 1c260e7 (tarea 1), 347ac50 (tarea 2). Sin push, PR ni stash.

## Hecho
- T1: regla de `.sops.yaml` para `recuperacion/llaves.sops.yaml` con el marcador `age1PENDIENTE_LLAVE_OFFLINE` (nunca CLAVE_CONTABO),
  `scripts/recuperacion-listo.sh` (FALTA llave_offline, FALTA <ruta>, NO_CIFRADO si no hay bloque sops o hay una hoja sin `ENC[`),
  `recuperacion/llaves.ejemplo.yaml`, `recuperacion/LEEME.md`, target `recuperacion-listo`, `.gitignore` con `*.age-identity`.
- T2: `docs/recuperacion-perdida-contabo.md` y reemplazo de todas las menciones a Vaultwarden fuera de historial
  (`docs/superpowers/**`, `RELEASE-NOTES-*`). `git grep -i vaultwarden` fuera de eso da 0.

## Desviaciones del plan (por el anexo del coordinador, que manda)
- El encabezado `## Dónde vive Vaultwarden` pasó a `## Dónde vive la bóveda de Hefesto` (el anexo exige 0 menciones); el test se ajustó.
- Se tocaron más archivos que los del plan (Makefile, scripts/nuevo-servidor.sh, docs varios, plantilla dedicado, roles/respaldos/tasks) porque el grep los halló.
- Los reemplazos de claves que no tienen nombre fijo en `llaves.sops.yaml` (Origin CA, token DNS, contraseña de root, token del gateway)
  remiten a la copia offline / a `recuperacion/`; la compuerta solo exige los nombres fijos. César decide si les crea clave propia.

## Pendiente
- Final remoto (CI del PR: bats completo, yamllint, ansible-lint, shellcheck, gitleaks, `tests/sops-estructura.bats`,
  `tests/documentacion-desfasada.bats`): no corrido por la regla de carga y el bloqueo de CI; lo corre el arquitecto.
- El rojo de la tarea 2 se registró contra un worktree temporal de HEAD~ (sin doc ni ediciones); hay una corrida verde previa
  y un yamllint en rojo (línea larga) corregido y repetido en verde, todo en verificacion.txt.
- `universal-pattern-detector` sugiere Chain of Responsibility para un método con 11 ramas (aviso, no hallazgo; salida 0).
- César: generar la llave offline, reemplazar el marcador, crear `llaves.sops.yaml`, token R2 de solo lectura.
