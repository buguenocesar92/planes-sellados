# Bloqueo r7-whatsapp-r5 — C1 (push) cortado por strix-guard (10-dic-2026)

Construcción completa y verificada (Tarea 1: 9 verificaciones exit=0; Tarea final: 3 exit=0; merge `6255055b` con
dos padres, el segundo `f61ce626` = origin/develop). El push de C1 lo rechaza el pre-push (strix-guard, gitleaks
8.30.1 con reglas por defecto) sobre el rango `6255055b --not --remotes=origin`:

    [generic-api-key] tests/Feature/WhatsApp/BajaAtrasadaTest.php:27 — valor redactado

La línea es `config()->set('whatsapp.app_secret', '<valor de prueba inventado>');`, introducida en `9efdd20c`
(r2). Es un fixture falso, no una credencial, pero está en la historia: cambiar el archivo ahora no la saca del rango.

No se rodea el hook (nada de STRIX_GUARD_HOOK_ACTIVADO=0 ni STRIX_GUARD_BIN). Salida propuesta, para un plan
`r7-whatsapp-r6` sellado o decisión de César:
1. Agregar la huella de ese hallazgo a `.gitleaksignore` con su justificación escrita (como exige su cabecera), y
   actualizar `tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php`, que fija la lista exacta.
2. Además, cambiar el valor del test a uno que no parezca clave (p. ej. sin la palabra secreto) para que no reaparezca.
Sin push no hay PR, CI (C2) ni revisión C3.


## Desbloqueo (10-dic, slug gitleaks-huellas-sinteticas)

La PR Hefesto-spa/hefesto-scaffold#270 (rama `fix/gitleaks-huellas-sinteticas`, PR a `develop`, sin merge: zona
sensible, decide César tras la confirmación de otra casa) agrega a `.gitleaksignore` las huellas de esta rama:
- `9efdd20c…:tests/Feature/WhatsApp/BajaAtrasadaTest.php:generic-api-key:27`
gitleaks lee `.gitleaksignore` desde el árbol de trabajo que hace push: esta rama se desbloquea al **fusionar
`develop` después de que se fusione la #270**. No se cambió código en esta rama.
