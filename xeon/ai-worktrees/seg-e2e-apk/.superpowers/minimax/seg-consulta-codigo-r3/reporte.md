# Reporte seg-consulta-codigo-r3

## Cambio de valor por omisión (Tarea 1)
`CanjeDeCodigo::activo()` solo es `true` con un string no vacío que parsee como fecha y con «ahora» dentro de los 90 días desde el corte.
Un corte ausente, `false`, `true`, `null`, `''`, `'basura'` o un número deja el canje **cerrado** (antes, sin corte, quedaba abierto).
Antes de la fecha de corte `activo()` también es `false`. Anotado en el CHANGELOG.

## Código en sesión (Tarea 2)
- El código viaja cifrado (`Crypt::encryptString`) como flash; `DenunciaRecibidaData::desdeLaSesion()` lo descifra. Un cifrado ilegible se trata como ausente (comprobante sin código).
- Es un flash: se borra tras la petición del comprobante. Recargar el comprobante muestra folio y mensaje sin código. Se usa `get()`, no `pull()`, porque Inertia puede resolver las props dos veces.
- Revisión 1: el Blade `denuncia/sin-javascript` leía `session('codigo')` y mostraba el cifrado; ahora recibe `$recibida` (`DenunciaRecibidaData`) y la rama sin código cae al `@else`. Dos tests HTTP lo cobran (`/denuncia/sin-javascript` y `/denuncia` con `denuncia-en-react` apagada).

## Pendiente fuera de alcance
`EmergenciaCiudadanaController.php:103` y `denuncia/emergencia.blade.php` siguen con el código en claro en sesión: plan aparte.
