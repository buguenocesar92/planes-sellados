Revisé todo el diff desde `1a47cdd` contra el plan sellado. No encontré nada que corregir.

- **Los cinco jobs de prueba y construcción** quedan en `runs-on: ubuntu-latest`. Son `tests`, `seguridad` y `e2e` de `ci.yml`, `construir` de `desplegar.yml`, `limpiar` de `limpieza-ghcr.yml` y `secretos` de `secretos.yml`. Ninguna expresión elige runner por la variable `RUNNER_CI` ni por el actor (dependabot).
- **Los dos jobs de despliegue** del VPS municipal no se tocaron: `desplegar.yml:desplegar` y `publicar-apk.yml:publicar` siguen en `[self-hosted, despliegue]`.
- **Comentarios:** en `ci.yml:31` y `desplegar.yml:43` los bloques que hablaban del Xeon quedan reemplazados por la línea exacta que pide el plan. El cambio en `secretos.yml:40` quita la alusión a la «VM efímera» del runner del Xeon y no cambia ningún comportamiento. Ya no quedaban inputs `runner` ni condiciones que dependieran del runner del Xeon.
- **El test** `tests/Unit/CiSinXeonTest.php` es idéntico al del plan. Sus dos reglas sí atrapan el comportamiento: fallan si vuelve a aparecer una mención a `RUNNER_CI`/Xeon o un `runs-on` distinto de `ubuntu-latest`, salvo los dos despliegues permitidos.
- **Alcance:** solo cambiaron `.github/` y el test nuevo. El commit está en español, explica el porqué y no lleva atribución a la IA. No hay push.
- **Verificación:** `verificacion.txt` trae el rojo antes del cambio (exit 1, sus 15 menciones coinciden con el diagnóstico del plan), el verde de la tarea 1 con el mismo comando del plan (exit 0) y los tres comandos de la verificación final (exit 0, sin hallazgos de los escáneres). Lo que dice cuadra con el diff.
- **Seguridad:** no aparecen secretos, inyección ni cambios de permisos. Sacar los jobs del Xeon quita runners propios, así que la superficie de ataque se reduce.
- **Revisión anterior:** había aprobado sin observaciones, así que no queda nada pendiente de ella.

Hay una observación menor que no bloquea: en `desplegar.yml:43` la línea del plan aparece justo encima de un archivo que también tiene el job `desplegar` en runner propio. No es un error, porque la línea habla solo de los jobs de prueba y de construcción.

VEREDICTO: APROBADO
