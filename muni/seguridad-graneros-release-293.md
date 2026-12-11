# seguridad-graneros: release #293 (MFA 1.26.1) en producción, 23-nov-2026

- **Merge:** #293 se mergeó a main el 23-nov a las 11:48 (c5f7569).
- **CI de main:** el run 45198237380 quedó 4 horas en la cola del Xeon antes de pasar en verde.
- **Despliegue:** «Imagen y despliegue» (run 45245620927) terminó en verde a las 16:17.
  - `APLICAR_MIGRACIONES` estuvo en true solo durante el despliegue y volvió a false.
  - Se aplicaron 4 migraciones de MFA: telegram_chat_id, dispositivos confiables, ajustes y canales confirmados.
- **Verificación en vivo (dev-26, solo lectura):** el informe está en `seguridad-graneros-release-293-verificacion.md`. Salieron verdes los 6 puntos:
  - contenedores healthy con la imagen c5f75699;
  - `/up` responde 204;
  - sin migraciones pendientes;
  - laravel-muni-mfa en v1.26.1;
  - política propia con `intentos_por_dia=30`;
  - `/mfa/ajustes` sin sesión responde 302 a `/login`.
- **Detalles menores:**
  - frankenphp registró 3 líneas de error durante el reinicio y no se repitieron.
  - La etiqueta `revision` de la imagen (26505a0) no corresponde a ningún commit del repo. Falta revisarlo en el workflow de imagen.
- **Siguiente:** dev-10 hace el release de #292 y #294 (triangulación), autorizado por César en su chat.
