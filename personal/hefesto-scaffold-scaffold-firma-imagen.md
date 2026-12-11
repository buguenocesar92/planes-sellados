# hefesto-scaffold: scaffold-firma-imagen (aprobado 29-nov)

Rama local `feature/scaffold-firma-imagen` (HEAD 0fd4a2d), desde develop. Parte del carril 2 de
`hefesto desplegar` (spec en infra-contabo, 2026-11-28-hefesto-desplegar-design.md §4.5).

- Los proyectos generados traen `.github/workflows/imagen.yml`: publican en GHCR con etiqueta `<sha>` (inmutable) y
  de canal (`estable` desde main, `adelantado` desde develop), firman por digest con cosign keyless y adjuntan el SBOM
  CycloneDX como atestación; identidad del certificado = el workflow del propio repo.
- Constructor MiniMax. Revisión: Codex (ronda 1 a ciegas por bwrap, descartada; ronda 2 y 3 APROBADO), confirmó Fable.
- Pendiente: push/PR a develop cuando haya slot de CI de Hefesto; primera corrida real en el repo de un cliente (necesita
  COMPOSER_GH_TOKEN). isla-desplegar consume la imagen en el carril desplegar-firma-canales.
