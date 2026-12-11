# laravel-muni-mfa — canal de WhatsApp: payload de autenticación y carrera real del código (2026-11-17)

Rama `feature/claude-mfa-whatsapp-20261116` (local, sin push: el push lo hace César).
Commit `1d8e010`. Revisión del arquitecto: **APROBADO** (Codex, aprobación final, sin cola
provisional).

## Qué se hizo

El plan `mfa-canal-whatsapp-2` tenía una sola tarea, con tres partes.

### 1. Payload de la plantilla de autenticación

`src/Canales/WhatsApp.php` — `cuerpo()` ahora manda dos componentes:

- `body`, con el código de seis dígitos como parámetro de texto (ya estaba);
- `button` (`sub_type: url`, `index: '0'`), con el código como parámetro.

El botón es el que copia el código en la plantilla de autenticación de Meta. Sin ese
componente el botón sale con la URL sin código, así que el mensaje llega pero no sirve
para autenticarse.

### 2. Opción `boton_copiar`

`config/muni-mfa.php` — `muni-mfa.canales.whatsapp.boton_copiar`, con
`MFA_WHATSAPP_COPY_BUTTON`, **encendida por omisión** (interruptor leído con
`VariableDeEntorno`, como los demás del paquete: una variable vacía no la apaga).

Con la opción apagada va solo el `body`: es lo que corresponde a las plantillas que no
tienen ese botón (Meta rechaza el componente si la plantilla no lo tiene).

### 3. Carrera real del código

El test «concurrente» del canal tomaba el cerrojo a mano y comprobaba en secuencia: no
probaba ninguna carrera. Ahora son **dos procesos PHP de verdad**
(`tests/Fixtures/bin/comprobar-otp-en-proceso.php`), con el mismo código vigente del
canal y la misma cuenta, arrancados a la vez: sale exactamente un `1` y un `0`, y después
el código ya no existe.

## Lo que había que arreglar y no estaba en el plan

El test de carrera fallaba con `[0, 0]`: nadie gastaba el código. La causa no estaba en el
canal sino en el modelo en memoria del proceso hijo — con `$incrementing = true` (el valor
por omisión de Eloquent) la llave primaria se castea a entero, así que `getKey()` devolvía
`0` en vez del id de la cuenta y la huella del código se calculaba sobre otro id que el que
sembró el proceso padre. Se corrigió en el fixture
(`tests/Fixtures/bin/comprobar-otp-en-proceso.php`: `$incrementing = false`, `$keyType =
'string'`).

**`ChannelOtp`, `DesafioMfa` y `CerrojoDeCuenta` no se tocaron**: la carrera real no
demostró ningún defecto en ellos.

## Fuerza del test de carrera

Para comprobar que el test no es vacío, se le quitó el cerrojo a `CerrojoDeCuenta` de forma
temporal: el test falla en 5 de 5 corridas (los dos procesos gastan el código). Con el
cerrojo, pasa en 5 de 5. Detecta de verdad la regresión.

## Verificaciones (todas con su código de salida real)

| Qué | Resultado |
|---|---|
| `pest tests/Feature/WhatsAppChannelTest.php` (rojo, antes del código) | 3 tests en rojo (el test rojo del TDD) |
| `pest tests/Feature/WhatsAppChannelTest.php` | 18 tests, 0 fallos |
| `pest` (suite completa) | 601 tests, 0 fallos |
| `phpstan analyse --memory-limit=2G` | sin errores |
| `pint --test` | correcto |
| `red-team-fuzzer .` | 0 alto, 0 medio |
| `universal-pattern-detector --with-semgrep .` | 0 alto, 0 medio, 10 bajo |

## Pendiente que decide el arquitecto

`universal-pattern-detector` marca **BAJO** `src/Canales/WhatsApp.php` por «clase masa»
(361 líneas, umbral 350). La clase ya estaba en 339 líneas antes de esta tarea y el
componente del botón son 22. Dividirla es un cambio estructural que el plan excluyó
explícitamente y que necesita su propio plan; no se hizo aquí.

## Fuera de alcance (no se tocó)

Encender WhatsApp, otros canales, README/CHANGELOG de versión, `ChannelOtp`, `DesafioMfa`,
`CerrojoDeCuenta`.
