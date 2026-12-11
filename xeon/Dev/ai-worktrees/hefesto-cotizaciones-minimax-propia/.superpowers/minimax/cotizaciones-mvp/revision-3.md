Los ítems 2 a 5 de la ronda anterior quedaron corregidos, pero el ítem 1 sigue sin corregirse.

1. [REPETIDO] **Cambio fuera de alcance: sigue el trabajo del job `coolify`.**
   - `scripts/coolify-despliegue.sh` y `tests/workflow-coolify.test.mjs` siguen en `archivos.txt` (líneas 140 y 172). Ese archivo lista lo que cambió respecto a la base. `scripts/coolify-despliegue.sh` aparece además en el glob del repo.
   - No hay ningún commit de revert en el incremental. `desplegar.yml` y las secciones de coolify en `docs/DESPLIEGUE.md` siguen modificados.
   - La tarea 5 del plan dice «no cambia el workflow», y `## Fuera de alcance` dice que el job `coolify` no se toca.
   - **Corrección exacta:** `git revert 368c4f5 944fae4` en esta rama. Después, `.github/workflows/desplegar.yml` debe quedar idéntico al de la base 2ee6a5b. Deben desaparecer `scripts/coolify-despliegue.sh`, `tests/workflow-coolify.test.mjs` y las secciones «Cómo se maneja el token de Coolify», «La política del destino» y «El runner self-hosted» de `docs/DESPLIEGUE.md`.
   - Revertir puede arrastrar cambios de `tests/despliegue.test.mjs` y `tests/ci.test.mjs`. Hay que conservar solo lo que exige la tarea 5 y volver a correr `npm test` con `verificar.sh`.
   - Si esas mejoras de seguridad se quieren, van en un plan propio.

Lo que sí quedó corregido:
- **Ítem 2 (sha del guard):** `verificacion.txt` registra `sha256sum` con tres hashes iguales (`233cd373…`), y `docs/TLS.md` documenta las rutas exactas de origen. El plan fijaba `d87d5bfd…`, así que ese cambio de sha queda a decisión de César: el hash es consistente entre los tres kits y está documentado. Si el canónico definitivo del otro carril cambia, hay que actualizarlo.
- **Ítem 3 (pruebas de BLOQUEA):** `tests/tls_destino.bats` ahora exige `status -eq 1` y `ERROR` en la salida. La corrida de bats está en verde, 13/13.
- **Ítem 4 (RUT):** la prueba `el buscador no indexa el RUT` volvió a `tests/buscador.test.mjs`, con la regex `/rut/i` sobre `lib/buscador.ts`. Salió `ok 6`.
- **Ítem 5 (verificación visual):** `verificacion.txt` tiene la corrida de `scripts/verificacion-visual.mjs` con salida 0 y 13/13 comprobaciones. Cubre Enter que abre, Esc que cierra, anillo de foco de 2 px, texto de privacidad con `aria-describedby`, contraste y 390 px, con capturas en `~/Dev/reports/personal/capturas`.
  - Los valores de contraste en modo oscuro son idénticos a los de claro, así que esa comprobación no demuestra un tema oscuro real. No lo exijo, porque el plan no define uno.

VEREDICTO: CAMBIOS
