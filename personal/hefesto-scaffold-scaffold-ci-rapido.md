# hefesto-scaffold: scaffold-ci-rapido (PR #231)

- El CI hospedado corre en ubuntu-24.04 y ya no usa RUNNER_CI. `ci.yml` se puede reutilizar con `workflow_call`. Los 5 jobs corren en paralelo, con caché de vendor, npm y Playwright, y concurrency por PR.
- El token de Composer entra solo en la instalación, sin scripts ni plugins. No se usa en PR de forks, no hay `pull_request_target` ni `secrets: inherit`, y los checkouts llevan `persist-credentials: false`.
- Codex construyó 89803bd y 1f0b424. Opus criticó el plan (10 objeciones) y lo revisó: APROBADO, definitivo.
- El CI dio 26 de 26 verdes sobre 1f0b424. Fusiona dev-8e.
- Pendiente: agregar «Pint + PHPStan + audit» a los checks requeridos, pasar el acceso de Actions a organization tras el merge, y el piloto en calify con medición.
