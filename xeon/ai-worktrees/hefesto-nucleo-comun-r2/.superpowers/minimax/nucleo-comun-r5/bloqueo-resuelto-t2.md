# Bloqueo nucleo-comun-r5 — Tarea 2

## Estado
- Tarea 1 completa: commit `87e0d7dc` (rojo exit=1, verde exit=0 con 4 aserciones, pint passed; marcas en verificacion.txt).
- Tarea 2: el comando prescrito salió con **exit=2** (verificacion.txt, marca `VERIFICAR fin tarea=2 rojo=0 exit=2`).
  Paro aquí según las reglas duras («si un test de comun falla: bloqueo.md con la salida y PARA»).

## Qué falla
Un solo caso, de `HistorialDeTransicionesTest`, con `Illuminate\Encryption\MissingAppKeyException`
(«No application encryption key has been specified»), lanzado desde
`presets/modulos/comun/src/Estados/RegistrarTransicion.php:33` vía
`packages/hefesto-php/src/StateMachine/HasDeclarativeStateMachine.php:84`.
Resultado: `Tests: 1 failed, 72 warnings (122 assertions)`.

## Diagnóstico
- No es un defecto del módulo: el worktree no tiene `.env` (fuera de alcance; no lo creé ni lo leí), así que
  `APP_KEY` está vacía y el cifrado no arranca. Antes de r5 este test se saltaba (por eso no se veía).
- Corrida de diagnóstico **no registrada** en verificacion.txt, con el mismo comando más una
  `APP_KEY` efímera aleatoria (`APP_KEY="base64:$(head -c32 /dev/urandom | base64)"`):
  `Tests: 73 warnings (126 assertions)`, **0 failed**, salida 1. Esa salida 1 es la que el plan anticipa
  por el salto intencional de `ThrowsResuelveClasesDelModuloTest` con `--fail-on-skipped`.
- Ojo: todos los casos se informan como «warning» y no como «passed» por el aviso de phpdotenv
  (`.env` ausente), también fuera de alcance. Ese aviso tapa la diferencia visual entre pasado y saltado;
  la que sí distingue es la salida de `--fail-on-skipped` (rojo T1 = 1, verde T1 = 0).

## Qué necesita decidir el arquitecto
1. Autorizar `APP_KEY` efímera en el comando de la Tarea 2 (y en la corrida sin `ThrowsResuelve…`), o
   que `Arranque`/la config de tests fije una clave de prueba (hoy fuera de lo tocable).
2. Con eso, la Tarea 2 se completa como dice el plan: suite sin `ThrowsResuelveClasesDelModuloTest`
   con `--fail-on-skipped` y ese archivo aparte sin la bandera.

## Salida registrada del fallo (extracto de verificacion.txt)
```
   FAILED  Tests\Generador\Modulos\Comun\HistorialDe…  MissingAppKeyException   
  No application encryption key has been specified.

  at vendor/laravel/framework/src/Illuminate/Encryption/EncryptionServiceProvider.php:83
     79▕     protected function key(array $config)
     80▕     {
     81▕         return tap($config['key'], function ($key) {
     82▕             if (empty($key)) {
  ➜  83▕                 throw new MissingAppKeyException;
     84▕             }
     85▕         });
     86▕     }
     87▕ }

      +22 vendor frames 
  23  presets/modulos/comun/src/Estados/RegistrarTransicion.php:33
      +5 vendor frames 
  29  packages/hefesto-php/src/StateMachine/HasDeclarativeStateMachine.php:84


  Tests:    1 failed, 72 warnings (122 assertions)
  Duration: 4.45s

### VERIFICAR fin tarea=2 rojo=0 exit=2
```

## Resolución del arquitecto (dev-a3, Opus, 2026-12-03 13:47:24)
APP_KEY efímera en el entorno del proceso (como el CI), sin .env ni cambio del comando. Tarea 2 registrada con verificar.sh: suite sin ThrowsResuelve con --fail-on-skipped (71 tests, 125 aserciones, exit 0) y ThrowsResuelve aparte (exit 0).
