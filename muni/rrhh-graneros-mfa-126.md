# rrhh-graneros — mfa-126 (adopción de laravel-muni-mfa 1.26.0)

- **Estado:** APROBADO el 22-nov-2026. Construyó MiniMax; la aprobación provisional quedó confirmada por Claude.
- **Cambios:**
  - el paquete sube a 1.26 y se publican sus 4 migraciones;
  - la configuración publicada queda intacta;
  - menú de ajustes;
  - lock regenerado con el Composer del CI.
- **Verificación:** 731 tests pasados.
- **Bloqueo para main:** faltan `RUTA_DESPLIEGUE` y `URL_SALUD`, que tiene que definir César.

## Para cuando se cree la isla (decisión de César del 22-nov: por ahora solo imagen)

rrhh no está instalado en el VPS municipal: no tiene usuario `app-rrhh`, ni `/srv/app-rrhh`, ni contenedores, ni sitio en el Caddyfile. Valores propuestos, siguiendo el patrón de las demás islas:

- `RUTA_DESPLIEGUE=/srv/app-rrhh/repo`. Así lo tienen dispositivos (`/srv/app-dispositivos/repo`), seguridad (`/srv/app-seguridad/repo`) y discapacidad (`/srv/app-inclusion/repo`).
- `URL_SALUD=http://127.0.0.1:8100/up`, con `APP_PUERTO=8100` en la isla. El 8100 estaba libre el 22-nov. El 8051, que rrhh usa por omisión, lo ocupa el reverb de seguridad.
- Antes de crear las variables hay que montar la isla: usuario, checkout, runner y Caddy con su dominio.
- El primer deploy aplicará juntas las migraciones de 1.25 y 1.26.
