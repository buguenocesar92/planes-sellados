# Reporte: seg-bitacora-ruido (B-4)

Rama `bugfix/claude-seg-bitacora-ruido-20261127`. Sin push, sin PR.

## Commits

| Tarea | Hash | Mensaje |
|---|---|---|
| 1 | `abfd2160` | Agrega el candado de la bitácora de rechazos (B-4), todavía en rojo |
| 2 | `ec81aff9` | Tope propio para el registro de descartes de audio |
| 3 | `e05b8881` | La bitácora agrega los rechazos repetidos por ventana en vez de una fila por petición |
| 4 | `95f1cc9f` | Documenta la agregación de rechazos en la bitácora |

## Verificación (salida real en `verificacion.txt`, toda con `verificar.sh`)

- Tarea 1: rojo con 11 pruebas fallidas; hash del test `fc3bcdf0…e321` OK.
- Tarea 2: `--filter=descartado` 2 pruebas verdes; `DictadoTest`, `SubidaDeAudioTest`,
  `AbilidadesTokenTerrenoTest` verdes (38).
- Tarea 3: test de aceptación 11 verdes (842 aserciones); las ocho baterías de regresión verdes (92);
  PHPStan `[OK] No errors`; Pint `PASS` en 5 archivos.
- Tarea 4: `DocumentacionAlDiaTest` verde (8).
- Final: `red-team-fuzzer` 0 ALTO / 0 MEDIO; `universal-pattern-detector --with-semgrep` salida 0 (sólo
  BAJO de método largo en `AppServiceProvider`, anteriores a este carril); Pest final verde (47);
  hash del test sin cambios. `git status --short` limpio.
- Pest marca todas las pruebas como «warning» por el aviso de phpdotenv que el plan ya declara del
  entorno; no hay ninguna fallida.

## Desviaciones del plan

1. **Listener de `Failed`: `HuellaDeCuenta::paraLimitador()` va dentro de un `try`.** El plan no lo
   pide. La huella lanza `InvalidArgumentException` con un correo que queda vacío tras normalizar
   (sólo espacios Unicode: `trim()` no los corta) y `RuntimeException` sin `APP_KEY`; sin el `try`,
   ese rechazo respondería 500 en vez del error de credenciales. Con el `try` se hace `report()` y se
   agrega sólo por IP.
2. **`CerrarVentanaDeRechazos` usa `Illuminate\Foundation\Queue\Queueable`** (el de los demás jobs del
   repo, que ya trae `Dispatchable` e `InteractsWithQueue`) más `InteractsWithQueue` explícito, como
   escribe el plan. Pint los ordena `use InteractsWithQueue, Queueable;`.
3. **`anotar()` tampoco deja escapar un fallo de `report()` ni de la fila de respaldo** (cada uno en su
   `try`): es la lectura estricta del punto 7.
4. No se ejecutó `sesion tomar`: el marcador del worktree es de otra sesión (`feature/queue-prefork`,
   12:20) y no se tocó.

## Para el arquitecto

- **Aviso del revisor automático de seguridad (MEDIO), no corregido porque es el contrato del plan:**
  en los ingresos, una IP NUEVA que ataca una cuenta que ya tiene su ventana abierta no deja ninguna
  fila con su `ip_hash` (paso 3: la fila suelta sólo se escribe si TODAS las dimensiones dieron 1, y
  la fila por cuenta no lleva `ip_hash`). El rechazo queda contado en la fila por cuenta, pero no se
  puede saber desde cuántas ni cuáles IP vino. Lo exige el test de aceptación («treinta IP nuevas no
  son treinta filas», ≤ 5 filas). Alternativas si se quiere cerrar: un `ips_distintas` en la fila por
  cuenta, o escribir la fila suelta cuando la dimensión `ip` da 1 (rompe ese test).
- Con una dimensión a la que le falla el segundo `Cache::add` después de contar la primera, se escribe
  la fila de siempre (punto 7) y el contador de la primera ya quedó en 1: ese rechazo puede quedar
  contado dos veces (fila suelta + agregada posterior). Sobrecuenta, nunca subcuenta.
- El cierre depende de que la cola `default` esté atendida; sin worker las filas quedan `abierta` con
  su cota inferior (a lo sumo la mitad por debajo de lo real).
- Fuera de alcance, sin tocar: `TokenTerrenoController::anotarElRechazo()` sigue con una fila por fallo.
