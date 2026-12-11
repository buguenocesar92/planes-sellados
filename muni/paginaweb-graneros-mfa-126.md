# paginaweb-graneros — mfa-126 (adopción de laravel-muni-mfa 1.26.0)

- **Estado:** APROBADO el 22-nov-2026. Construyó MiniMax; el revisor lo aprobó de forma provisional y Claude lo confirmó.
- **Cambios:**
  - Sube el paquete a 1.26 y publica las 4 migraciones.
  - Ajusta el tope diario y oculta `telegram_chat_id`.
  - Agrega el enlace a los ajustes en el menú.
  - Rehace el lock con Composer 2.11.
- **Verificación:** 2360 tests pasados.
- **Nota:** tiene tres enlaces simbólicos versionados que apuntan a `/app/`, la ruta del contenedor. El carril los quita y los restaura alrededor de cada revisión.

## Despliegue (22-nov, 21:15, release de dev-c9 junto con sus topes seguros)

- Imagen `522c4b2` healthy y `/up` responde 200.
- Migraciones del lote 45 aplicadas: `telegram_chat_id`, `dispositivos_mfa_confiables`, `ajustes_mfa` y `canales_mfa_confirmados`.
- `APLICAR_MIGRACIONES` volvió a `false`.
