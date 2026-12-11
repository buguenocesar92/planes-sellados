# Bloqueo — Tarea 1

`composer update muni-graneros/laravel-muni-ui` (con `composer.json:28` en `^0.23.1`, sin `-W`) no resuelve:

    Problem 1
      - Root composer.json requires muni-graneros/laravel-muni-ui ^0.23.1, found muni-graneros/laravel-muni-ui[v0.23.1] but these were not loaded, likely because it conflicts with another require.
    Problem 2
      - muni-graneros/laravel-muni-mfa is locked to version v1.26.1 and an update of this package was not requested.
      - muni-graneros/laravel-muni-mfa v1.26.1 requires muni-graneros/laravel-muni-ui ^0.19 || ^0.20 || ^0.21 || ^0.22 -> found muni-graneros/laravel-muni-ui[v0.19.0, ..., v0.22.4] but it conflicts with your root composer.json require (^0.23.1).

El plan prohíbe mover otro paquete: se detuvo. Versiones de laravel-muni-mfa disponibles: v1.26.3, v1.26.2, v1.26.1 (lock)... Ver abajo si 1.26.2/1.26.3 aceptan ui 0.23.
El arquitecto debe replanificar (probablemente subir también laravel-muni-mfa).

Estado: prueba roja registrada (verificacion.txt, tarea 1 rojo=1); tests/Generador/ElTemaPublicadoEsElDelPaqueteDeInterfazTest.php creado (sin commit); composer.json revertido; sin commit.

## Dato verificado (composer show --available)
- laravel-muni-mfa v1.26.2 exige ui `^0.19 || ^0.20 || ^0.21 || ^0.22` (no sirve).
- laravel-muni-mfa **v1.26.3** exige ui `^0.19 || ^0.20 || ^0.21 || ^0.22 || ^0.23` (sirve).
Propuesta: la Tarea 1 debe subir también `laravel-muni-mfa` a v1.26.3 (`composer update muni-graneros/laravel-muni-ui muni-graneros/laravel-muni-mfa`, sin -W) y el criterio del lock debe permitir ese segundo bloque.
