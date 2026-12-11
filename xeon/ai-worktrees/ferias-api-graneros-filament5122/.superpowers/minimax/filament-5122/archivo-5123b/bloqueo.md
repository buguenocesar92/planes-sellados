# Bloqueo filament-5122 (Tarea 1, verificación 1, tras el rojo del piso)

Comando: la verificación 1 de la Tarea 1:
`grep -qF "admite 5.10.0" piso-rojo.log && grep -qF "está bajo 5.12.3" piso-rojo.log && grep -qE "Tests: .*2 failed" piso-rojo.log` -> exit 1.

Salida real de `piso-rojo.log` (el rojo salió ≠ 0 como esperaba el plan, 2 fallos):
- `filament/filament en require admite 5.10.0 (^5.10): por debajo de 5.12.2 quedan avisos...`  (calza)
- `filament/actions v5.12.1 está bajo 5.12.2`  (el plan espera «está bajo 5.12.3»)
- `Tests: 2 failed, 1 warning (6 assertions)`  (calza)

Causa: el test esperado `PisoDeFilamentTest.esperado.php` (sha be14dbac…, fijado por el plan) escribe «está bajo 5.12.2»
(piso 5.12.2), pero el literal de la verificación pide «5.12.3». Es una incoherencia interna del plan; no puedo
editar el plan ni el test esperado (el sha está fijado en las verificaciones 2 y Final 8).
Estado: Paso 0 completo y en verde; copiado `tests/Feature/PisoDeFilamentTest.php` (sin commit); `composer.json` y
`composer.lock` intactos; sin commits. Detenido por la regla de parada general.
Sugerencia al arquitecto: cambiar el literal de la verificación 1 a `está bajo 5.12.2`.
