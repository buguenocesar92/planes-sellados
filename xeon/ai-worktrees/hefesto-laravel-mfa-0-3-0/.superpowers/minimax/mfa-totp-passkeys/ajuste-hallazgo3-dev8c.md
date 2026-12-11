# Ajuste de dev-8c al hallazgo 3 de revision-1.md (2-dic)

La lista explícita de casts aceptados para el secreto TOTP (`src/Metodos/Totp.php`, `secretoProtegido`) se compara
por clase exacta (FQCN), nunca por substring. Debe aceptar:
- `'encrypted'` y `'encrypted:*'` (nativos de Laravel);
- `\Hefesto\Shared\Casts\EncryptedSeguro::class` (cast estándar del ecosistema, vendor/hefesto/laravel-shared/src/Casts/EncryptedSeguro.php:36);
- `\Hefesto\Shared\Privacidad\CifradoCast::class` (el cast estricto del mismo paquete, que falla cerrado);
- `AsEncryptedArrayObject` y `AsEncryptedCollection` no aplican a un secreto string: no se aceptan.
Opcionalmente, una lista configurable `hefesto-mfa.totp.casts_cifrados` vacía por omisión, también por FQCN exacto.

`tests/Feature/TotpCastCifradoTest.php` debe tener al menos estos casos:
- un cast `EncryptedSeguro` se acepta: `registrar` no lanza y `registrado()` da true;
- un cast `UnencryptedString` (clase de fixture que no cifra) se rechaza: `registrar` lanza `LogicException` y `registrado()` da false.

## Agregado de dev-8c
- `TotpCastCifradoTest` también lleva un caso propio para `CifradoCast`: aceptado.
- README del paquete mfa: recomendar `Hefesto\Shared\Privacidad\CifradoCast` para el secreto TOTP, con una línea de
  por qué: falla cerrado ante un valor que no puede descifrar, mientras que `EncryptedSeguro` devuelve el valor crudo.
- No se toca `EncryptedSeguro` ni nada de laravel-shared.
