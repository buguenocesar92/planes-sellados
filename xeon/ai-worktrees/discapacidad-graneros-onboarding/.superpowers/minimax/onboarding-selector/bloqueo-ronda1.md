# Bloqueo — Tarea 1: comando de verificación contradice el paso 6 del plan

El comando verde de la Tarea 1 termina con `! grep -qF "[data-tour=" database/seeders/OnboardingToursSeeder.php`
(exit 1 registrado en verificacion.txt, tarea=1 rojo=0). El paso 6 manda cambiar SOLO los `'pre'` y "nada más cambia";
pero el seeder tiene además 11 selectores de resaltado legítimos que usan `data-tour` (los `'selector'`), y `data-tour`
sigue siendo el atributo de resaltado (plan: «data-tour solo resalta», «element_selector no se restringe»):

    grep -n -o '\[data-tour="[a-z-]*"\]' database/seeders/OnboardingToursSeeder.php
    73:[data-tour="nav-registro"]  76:[data-tour="reg-run"]  79:reg-discapacidad  82:reg-ayudas  85:reg-firma
    88:reg-guardar  91:personas-buscar  94:aten-persona  97:aten-tipo  100:aten-guardar  103:hist-buscar

Los 4 `'pre'` ya pasaron a `[data-tour-accion="..."]` (sin ningún `[data-tour=` en un `'pre'`). Las otras 3 comprobaciones
del comando (PATRON_PRE_ACCION, preAccionPermitida, regex(...), migración) pasan; solo falla la última, que exigiría
cambiar los selectores de resaltado y romper el tour. No edité el plan ni toqué los `'selector'`.

Estado: cambios de la Tarea 1 hechos en el working tree, SIN commitear (el verde no se registró). Tarea 2 y final no iniciadas.
Arquitecto: corregir el comando (p. ej. `! grep -qE "'pre' => '\[data-tour=" ...`) y resellar, o indicar otra salida.
