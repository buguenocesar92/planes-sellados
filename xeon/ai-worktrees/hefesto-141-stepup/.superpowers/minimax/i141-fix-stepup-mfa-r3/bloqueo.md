# Bloqueo: i141-fix-stepup-mfa-r3, Tarea 2 paso 2 (comprobar el recuento del rojo)

## Estado
- Tarea 1: terminada y commiteada en `2b64e6c`, con todas sus verificaciones en verde en `verificacion.txt`.
- Tarea 2: `tests/Generador/Importador/Emisores/ComoTenantPostgresTest.php` está creado, idéntico al plan (comprobado
  con `cmp` contra las líneas 150-296 del plan.md) y SIN commit. El rojo con `--rojo` está registrado y salió distinto de 0.
  El emisor está sin tocar.
- Tareas 3 y final: no empezadas.

## Qué choca
El paso 2 exige `grep -qE "Tests:.*7 failed.*2 passed"`. La salida real, ya registrada en `verificacion.txt` con salida 1:

```
  ⨯ it en PostgreSQL fija app.tenant_id ANTES de correr el closure y lo… 0.36s
  ⨯ it en PostgreSQL restaura el valor anterior aunque el closure lance… 0.03s
  ⨯ it en PostgreSQL, si restaurar falla después de un error del closur… 0.03s
  ⨯ it en PostgreSQL, si restaurar falla sin error previo, el fallo sal… 0.03s
  ⨯ it en PostgreSQL, dentro de una transacción, si restaurar falla sin… 0.03s
  ⨯ it en PostgreSQL, dentro de una transacción, si restaurar falla no…  0.03s
  ⨯ it en PostgreSQL sin valor previo deja la sesión en cadena vacía al… 0.03s
  ! it fuera de PostgreSQL no toca la sesión de la base → file_get_cont… 0.04s
  ! it el tenant vacío sigue rechazándose antes de tocar la sesión → fi… 0.03s
  Tests:    7 failed, 2 warnings (45 assertions)
```

Los dos tests de regresión pasan, pero Pest los resume como «warnings» porque el worktree no tiene archivo de entorno
(aviso `file_get_contents` del dotenv). Es el mismo problema que tumbó los greps de conteo de r2 (diagnóstico 2 del
plan). El rojo es el esperado: 7 fallan y 2 no fallan. La verificación es imposible en este entorno, porque el plan
prohíbe crear el archivo de entorno.

## Consecuencia
Ese comando quedó con un bloque rojo en `verificacion.txt` (no se edita). Para destrabar, el arquitecto decide:
- re-planear con un patrón que acepte las dos formas, p. ej. `grep -qE "Tests:.*7 failed.*2 (passed|warnings)"`, o que
  cuente `⨯` = 7 y `✓|!` = 2, y regenerar la evidencia de ese comando según la compuerta (memoria
  «compuerta-bloque-rojo-por-typo»); o
- autorizar copiar el ejemplo de entorno al worktree (sin commit) y repetir el mismo comando.

No construí el emisor: el paso 3 va después de esta comprobación del rojo.
