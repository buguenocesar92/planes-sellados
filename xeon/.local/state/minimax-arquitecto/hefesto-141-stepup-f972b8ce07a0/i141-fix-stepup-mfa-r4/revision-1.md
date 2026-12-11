He revisado el trabajo de MiniMax contra el plan sellado r4 y está aprobado. Revisé `diff.patch` (desde `2b64e6c5`), el commit de la Tarea 1 a través de los archivos actuales, `log.txt` y `verificacion.txt`. No ejecuté nada: todo el resultado de los comandos viene de `verificacion.txt`, escrito por MiniMax.

**Tarea 1 (commit `2b64e6c5`, credenciales con nombre en castellano)**
- **Código:** `generador/Importador/Ir/NombreDeCredencial.php:20` (`ULTIMA_PALABRA`) y `:31` (las cuatro secuencias nuevas) coinciden con `data-py/src/hefesto_data/importer/security_tagger.py:119-121` y `:156-159`. Las dos listas quedan iguales en PHP y en Python, y el PHPDoc trae la línea que pide el plan.
- **Tests:** el dataset `credenciales-nombres.json` tiene las 7 filas verdaderas antes de `token_count` y las 5 falsas al final, con las comas bien puestas. Los dos casos nuevos `internal` están en `NombreDeCredencialTest.php:48-49` y el `parametrize` de Python en `test_importer_credenciales_nombres.py:58-60`.
- **Verificaciones:** todas salieron 0. El Pest de `tests/Generador/Importador` está registrado con la etiqueta 1 después del commit de la Tarea 2, como pide el plan. Los rojos están en la evidencia de r3, tal como se acordó.

**Tarea 2 (commit `159875f5`, `comoTenant` en PostgreSQL)**
- **Plantilla `SCOPE`:** los dos `use` nuevos (`DB`, `Throwable`) están, la lógica es la exigida en el orden pedido y el PHPDoc es el literal del plan.
- **Desconexión:** solo se cierra la conexión con `transactionLevel() === 0`. Si el closure falla, sale su error original aunque restaurar también falle.
- **SQL:** las dos cadenas son idénticas a las constantes del test, y la de fijar es igual a la del middleware (`AlcanceDeTenantEmitter.php:259`).
- **Dorados:** los dos `AlcanceDeTenant.php` son idénticos entre sí (`cmp` sale 0) y regenerados con el comando real. En el manifiesto cambia una sola línea (numstat `1 1`).
- **Rojo:** registrado antes de tocar el emisor, con salida 2 y `7 failed, 2 warnings`. El grep corregido sale 0. Después, todos los verdes salen 0: Pest focal y de regresión, Pint, el `diff -r` de regeneración, PHPStan del fixture y alcance `HEAD~1..HEAD`.
- **Test:** `ComoTenantPostgresTest.php` difiere del literal en un solo punto: `AuthorizationException` pasó a un `use` importado. Es el reformateo que exige `pint --test` y no cambia el comportamiento. Los siete tests de PostgreSQL comprueban de verdad el orden (`ordered()`), los valores, la desconexión y que el contexto estático no quede pegado (`tenantActual()` nulo).

**Tarea 3 (commit `b95a9ab2`, `CHANGELOG.md`):** la sección queda primera bajo `## Sin publicar` con el texto literal y solo agrega líneas. Los 13 SHA de respaldo son ancestros de HEAD y la línea de la FK compuesta está.

**Tarea final:** los once comandos salen 0. Hay exactamente 3 commits y 11 archivos, todos dentro del alcance. PHPStan completo y el del fixture salen limpios, igual que Pint sobre todo el diff. No se agregó ningún `phpstan-ignore`. `red-team-fuzzer` da 0 ALTO y 0 MEDIO, y `universal-pattern-detector` da 0 hallazgos. El árbol queda limpio.

**Seguridad:** no veo inyección: el tenant va como parámetro enlazado y el SQL es fijo. Tampoco veo IDOR, SSRF ni secretos en código. No se tocó el gate de step-up (`FilamentResourceEmitter.php`), ni `.github/`, `composer.*` ni `phpstan.neon`.

**Lo que queda pendiente y ya está declarado en «Fuera de alcance»:**
- Con réplicas de lectura, `set_config` se fija solo en la conexión de lectura.
- Si restaurar falla dentro de una transacción que quien llama captura y confirma, el tenant queda en la sesión.
- No hay prueba contra PostgreSQL real: el doble de conexión solo comprueba el SQL enviado.
- B1: un `password` fuera de `users`/`usuarios` se cifra (`encrypted`) en vez de hashearse.

Siguen las condiciones de zona sensible: CI verde en la PR a `develop` y la confirmación de otra casa antes de cualquier merge.

VEREDICTO: APROBADO
