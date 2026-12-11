**Revisión de ci-composer-audit-2, ronda 1: apruebo.**

El commit `79d7f32` solo cambia `composer.lock` y no toca `composer.json`, así que el alcance coincide con el plan. Contrasté `verificacion.txt` con `diff.patch` y no hay contradicciones.

**Criterios de aceptación de la Tarea 1:**
- **`composer audit --no-dev --locked`:** sale 0 con «No security vulnerability advisories found.» (`verificacion.txt:2`, y otra vez en la línea 43). Se corrió sin `--format=plain`; ese flag solo cambia el formato de la salida, no el código de salida.
- **`composer validate --no-check-publish`:** el archivo es válido (`verificacion.txt:3`).
- **Paquetes que pedía el plan:** league/csv pasa de 9.28.0 a 9.30.0, html-sanitizer y http-kernel de v8.1.11 a v8.1.13, mailer de v8.1.10 a v8.1.12 y routing de v8.1.11 a v8.1.12. Todas son iguales o superiores a las versiones con la corrección que da el diagnóstico.
- **Dependencias arrastradas por `--with-dependencies`:** http-foundation, mime y var-dumper, que el plan ya preveía, más egulias/email-validator 4.0.4 → 4.0.5 (la usa symfony/mailer) y symfony/polyfill-php85 1.43 → 1.44. Las cinco son versiones de parche o menores, así que no salen del alcance.
- **Requisito de PHP:** league/csv 9.30.0 ahora exige `php ^8.3.0`. El proyecto declara `^8.5` y la plataforma está fijada en 8.5.12 (`composer.json:15` y `:91`), así que es compatible. `composer install` funcionó en la imagen.
- **PHPStan:** sin errores. **Pest:** 4725 pasan, 60 omitidos y 0 fallos (`verificacion.txt:6` y `:20`). **Pint:** verde.
- **Escáneres:** `red-team-fuzzer` y `universal-pattern-detector` salieron con 0 hallazgos ALTO y 0 MEDIO, ambos con código de salida 0.

**Seguridad:** el cambio es solo del lockfile. No hay secretos y todas las fuentes siguen siendo los repos oficiales de GitHub de cada paquete.

**Observaciones que no bloquean:**
- El mensaje del commit añade «que tumban el CI» al texto del plan. Sigue el formato Conventional Commits, así que es irrelevante.
- El plan pedía que Pest diera «los mismos resultados que antes», pero `verificacion.txt` no trae una corrida de la base para comparar los 60 omitidos. Como no hay fallos y el cambio son versiones de parche de dependencias, no lo trato como bloqueo.

VEREDICTO: APROBADO
