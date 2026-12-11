# infra-contabo — v6-infra-doctor (aprobado 2026-11-13)

- **Rama:** `feature/codex-v6-infra-doctor`, 5 commits sobre `origin/main` `921b29b`. PR abierto a `main`, **sin fusionar**.
- **Qué entrega:** `hefesto-doctor --check [--json]` (9 verificadores de lectura, 8 omitidos por tener efectos), `make doctor`, gateway `hefesto-gw` opcional y apagado en el rol `islas`, plantilla de compose, runbook y correcciones de documentación.
- **Quién hizo qué:** plan redactado por un subagente Opus (dos correcciones) y sellado por Claude (Fable); construcción Codex con sandbox y sin red (no puede alcanzar el VPS); commits hechos por el arquitecto desde la lista del constructor; revisión Gemini (2 cambios, luego aprobado) y Claude (Opus sin defectos de código, pidió la regresión en verde; Sonnet aprobó).
- **Verificación:** 73 tests nuevos, `tests/islas.bats` 85/86 (falla el 86 por falta de `yq`, conocido), shellcheck, yamllint, ansible-lint, gitleaks y escáneres en 0. Nada se ejecutó contra el servidor.
- **Incidente durante la construcción:** el aislamiento de Ansible que mandaba el plan v1 no aislaba y el constructor leyó claves públicas de `llaves/` antes de detenerse; una corrida posterior de la regresión leyó el inventario real desde el archivo de configuración. Sin red, sin conexión a ningún host.
- **Sin probar:** `make test` completo y la sintaxis de los playbooks con el inventario real.
- **Pendiente:** merge a `main` y despliegue por el runbook (decisión de César); ninguna isla activa es solo API; fecha del comentario del borde sin verificar; plan aparte para `group_vars/hefesto-pos/secrets.yml` (valores de relleno y despliegue sin validación).
