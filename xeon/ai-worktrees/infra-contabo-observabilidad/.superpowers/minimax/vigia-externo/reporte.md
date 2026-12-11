# Reporte vigia-externo

Commits locales (sin push): 9f5195d (T1), 4857c7f (T2), 6f2f4a3 (T3). Verificaciones registradas en verificacion.txt
(rojo y verde por tarea; `final`: alcance del diff, red-team-fuzzer, universal-pattern-detector, todos exit 0).

## Aplicado del anexo y de critica-opus.md
- Dominio de ejemplo `<dominio-estado>` (DNS fuera de Cloudflare); tests con `estado.ejemplo.org`; test que falla si
  una config del repo termina en `hefesto-studio.cl` o trae `ns.cloudflare.com`.
- `make vigia-apply` (playbooks/vigia.yml) con test `make -n`; sección `## Contratar VPS y DNS`.
- Aserciones negativas con `run !`; firewall del vigía sin `fw_puertos_solo_cloudflare`; Caddy con volumen `/config`;
  la página usa monitores de grupo y el runbook trae la verificación del heartbeat.

## Pendiente / deuda
- **Final remoto (CI del PR)**: no corrido (bloqueo de Actions); lo corre el arquitecto. Suite bats completa,
  ansible-lint, shellcheck del repo entero y gitleaks quedan para el CI. Local solo: los 4 archivos bats del plan y
  yamllint de playbooks/vigia.yml y roles/monitoreo.
- `monitoreo_caddy_digest` es un MARCADOR de ceros (no inventé un digest) y la versión 2.10.2 sale de memoria: NO
  VERIFICADO; validar.yml rechaza el despliegue con dominio público mientras siga el marcador.
- `playbooks/vigia.yml` no incluye el rol `docker` (el plan fija la lista); el rol monitoreo exige Docker + compose ya
  instalados en el VPS. Queda anotado en docs/vigia.md.
- docs/vigia.md cita `make monitoreo-listo` (viene del plan; no verifiqué que el target exista en este checkout).
- Fuera del listado de archivos del plan, tocados por necesidad: Makefile (anexo), validar.yml (largo de línea de
  yamllint en T3).
- `universal-pattern-detector` marcó un olor de complejidad en un `main` ajeno a este diff (exit 0).
