# ci-xeon: instancia personal (Hefesto) en el Xeon — 2026-11-22

- ci-xeon #29 (098c93d): lanzar-vm amarra slot↔entidad (slot 6 sólo personal, sin caché municipal), CI_ENTIDAD en el despachador, instalar-puerta.sh (único sudo, huella sha256, sin git como root), instalar-personal exige la puerta al día. 116 bats + test-despachador + shellcheck verdes. Gemini aprobó; auditoría sin altos (slot 06 y huella corregidos).
- Workflows con runs-on condicional (RUNNER_CI=xeon, nunca forks): hefesto-cotizador #4 → develop (c854948), calify-fit #11 → main (210610d), infra-contabo #56 → main (f317ff2). hefesto-scaffold y calify-fit-api ya lo tenían. Gemini provisional + Claude confirmó.
- Pendiente: César corre `sudo ~/Dev/scripts/ci-xeon-personal/instalar-puerta.sh`; luego instalar-personal.sh --activar y RUNNER_CI=xeon en los 5 repos.
- Riesgos: imagen dorada compartida (solo lectura) y RAM del host; la instancia personal tiene 1 slot. calify-fit, infra-contabo y ci-xeon no tienen develop (PR a main).
