# control-acceso-graneros — ci-xeon-imagen

- **Estado:** APROBADO el 22-nov-2026. Construyó Claude Haiku; la aprobación provisional quedó confirmada por Claude.
- **Cambio:** `imagen.yml`, en el job `verificar_configuracion`: `ubuntu-latest` pasa a la expresión del Xeon. Más el test `ImagenCorreEnElXeonTest`.
- **Por qué:** César pidió que todo el CI/CD corra en el Xeon.
