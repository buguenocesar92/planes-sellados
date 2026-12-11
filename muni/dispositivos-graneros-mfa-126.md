# dispositivos-graneros — mfa-126 (adopción de laravel-muni-mfa 1.26.0)

- **Estado:** APROBADO el 22-nov-2026 en la revisión 3: Gemini lo aprobó de forma provisional y Claude lo confirmó. Lo construyó Claude Sonnet.
- **Cambios:**
  - el paquete sube a 1.26;
  - se publican las 4 migraciones, cada una con su etiqueta;
  - con el tope diario en 0 queda un intento;
  - los ajustes aparecen en el menú, solo para `super_admin`.
- **Verificación:** 1169 tests pasados.
- **Prerrequisito del deploy:** confirmar que producción no tenga `MFA_TOPE_DIARIO=0`.
- **Nota del entorno:** el stack local de pruebas había perdido su red con el reinicio de hace 4 días; se recrearon `db` y `redis`.

## Despliegue (23-nov 02:05, release de dev-c9)

- Imagen `ec3b1ce` healthy; `/up` responde 200.
- 4 migraciones aplicadas en el lote 4.
- `APLICAR_MIGRACIONES` volvió a `false`.
