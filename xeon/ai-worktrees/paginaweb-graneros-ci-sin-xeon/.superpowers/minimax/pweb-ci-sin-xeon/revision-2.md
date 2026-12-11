La implementación cumple el plan sellado y no encontré nada que corregir.

**Contra el plan:**
- **Jobs de prueba:** los 8 jobs que podían irse al Xeon quedan en `runs-on: ubuntu-latest`. Son `tests`, `seguridad`, `e2e` y `redis-reinicio` de `ci.yml`, `vigencia` y `construir` de `desplegar.yml`, `limpiar` de `limpieza-ghcr.yml` y `secretos` de `secretos.yml`. Coinciden exactamente con las 8 líneas del diagnóstico.
- **Despliegue intacto:** el job `desplegar.yml:desplegar` sigue en `[self-hosted, municipal]` sin cambios, y el paso `if: runner.environment == 'github-hosted'` de `ci.yml` se conserva tal cual.
- **Input `runner`:** ningún workflow tenía un input `runner` en `workflow_dispatch`, así que no había nada que quitar.
- **Comentarios:** los dos bloques sobre `RUNNER_CI` y el Xeon quedan reemplazados por la línea exacta que pide el plan. Las menciones sueltas se reescribieron sin cambiar el sentido: `desplegar.yml:55`, «VM» en `ci.yml:538` y «VM propia» en `secretos.yml`.
- **Test nuevo:** `tests/Unit/CiSinXeonTest.php` es idéntico byte a byte al contenido exacto del plan.
- **Test borrado:** se borró `tests/Feature/NingunJobFijoEnGithubTest.php` y el mensaje del commit lo explica. Su segundo caso (`vigencia` y `construir` con el mismo runner) queda cubierto porque `CiSinXeonTest` exige `ubuntu-latest` en los dos.
- **Alcance:** solo cambiaron `.github/workflows/*` y esos dos tests. No se tocaron `dependabot.yml`, `.githooks`, `vendor` ni la carpeta `docs/`.

**Tests:**
- Revisé los otros tests que leen los workflows (`CiE2eBloqueaEnPushAMainTest`, `PaquetePrivadoEnCiYDespliegueTest`). Ninguno depende de la expresión de `runs-on` que se quitó.
- MiniMax corrió `CiSinXeonTest` junto con otros 6 tests de contrato de workflows: 39 pasan.
- `verificacion.txt` coincide con el plan: el rojo sobre la base salió con código 1 y las verificaciones de la tarea 1 y la final, con 0. Los dos escáneres no reportan hallazgos altos.
- En la comprobación de contrato hay un `fatal: ruta '.github/workflows/imagen.yml' no existe` contra la base. Viene del script del arquitecto, no del cambio, y el resultado sigue siendo el esperado: verde ahora y rojo en la base.

**Seguridad:** no hay secretos nuevos, ni expresiones que el usuario pueda inyectar, ni cambios de permisos. Que los PR de forks y de Dependabot vayan siempre a `ubuntu-latest` reduce la exposición frente a la configuración anterior.

**Para tener en cuenta (no bloquea):** el comentario que se quitó de `vigencia` contaba que el 2026-10-13 la cuenta se quedó sin minutos de GitHub y el despliegue no llegó a arrancar. Ahora todos los jobs, incluido el que construye la imagen de despliegue, gastan minutos de GitHub. Conviene revisar el límite de gasto de la organización antes del próximo release a `main`.

VEREDICTO: APROBADO
