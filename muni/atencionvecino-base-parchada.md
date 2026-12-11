# atencionvecino — imagen sobre la base municipal parchada, PHP 8.4 (2026-11-16)

- **PR (borrador):** https://github.com/muni-graneros/atencionvecino/pull/168 (`feature/claude-base-parchada` → `develop`), commits `3225c3a` y `69e6919`.
- **Estado:** todo hecho menos el digest. La base `ghcr.io/muni-graneros/muni-php-runtime:1.13.5-php8.4-2026.11` no estaba publicada (`manifest unknown`); el `FROM` lleva `@sha256:PENDIENTE_DE_PUBLICACION` y el candado `test_la_imagen_base_esta_fijada_por_digest` queda en rojo a propósito.
- **Prueba local (base `-local`, revisión db6cd1f del scaffold):** mismas versiones (FrankenPHP 1.13.5, PHP 8.4.27, Laravel 13.42.0), las 8 extensiones, entrypoint de producción y worker arrancan igual; Trivy imagen HIGH,CRITICAL pasa de 1 (CVE-2026-116587, go-jose) a 0; tamaño 496 → 616 MB.
- **Hallazgo para el scaffold:** la base lleva el binario de FrankenPHP en tres capas (~60 MB cada una): 120 MB de más.
- **Revisión:** Codex pidió cambios en tres rondas (expectativa 182 en vez de 181 tests, error de suma del plan; y el detector de patrones analizando 0 archivos) y replanificó dos veces sin tocar criterios; aprobó provisional en la ronda 4 y Claude Opus confirmó (salida 0).
- **Pendiente:** publicar la base, fijar el digest real (una línea, `Dockerfile:69`), dar acceso de lectura del paquete GHCR al repo, pasar la PR a lista, merge y despliegue (César).
