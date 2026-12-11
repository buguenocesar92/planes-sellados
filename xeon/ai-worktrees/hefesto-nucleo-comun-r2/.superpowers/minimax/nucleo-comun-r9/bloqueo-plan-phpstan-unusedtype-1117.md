# bloqueo nucleo-comun-r9 (opción B)

el commit falló (pre-commit u otro motivo)

```
[90m11:17AM[0m [32mINF[0m [1m0 commits scanned.[0m
[90m11:17AM[0m [32mINF[0m [1mscanned ~3228 bytes (3.23 KB) in 257ms[0m
[90m11:17AM[0m [32mINF[0m [1mno leaks found[0m
pre-commit: formateando 3 archivo(s) PHP con Pint…
pre-commit: PHPStan sobre 2 archivo(s)…
Note: Using configuration file /home/cesar/ai-worktrees/hefesto-nucleo-comun-r2/phpstan.neon.
Instructions for interpreting errors
---------

Each error has an associated identifier, like `argument.type`
or `return.missing`.

Each error identifier has documentation at URL https://phpstan.org/error-identifiers/<identifier>
This page contains code example, explanation why is this an error
and instruction how to fix it.
Before fixing the error, fetch the documentation page for its identifier.

The error usually indicates a real bug or incorrect type in the code. Fix the underlying cause, do not just make the error go away.
Do not add `@phpstan-ignore` comments, `@phpstan-ignore-next-line` comments, or baseline entries to suppress the error.
Do not use assert() or inline @var PHPDoc tag to override PHPStan's inferred type.
Do not add type casts just to silence errors.
Do not widen parameter or return types just to make the error go away.
 ------ ---------------------------------------------------------------------- 
  Line   TenantDelMensaje.php                                                  
 ------ ---------------------------------------------------------------------- 
  14     Method Hefesto\Modulos\Comun\Outbox\TenantDelMensaje::tenantActual()  
         never returns null so it can be removed from the return type.         
         🪪  return.unusedType                                                 
 ------ ---------------------------------------------------------------------- 


 [ERROR] Found 1 error                                                          

❌ pre-commit: PHPStan encontró errores en los archivos staged. Se canceló.
   Arréglalos antes de commitear. Si es deuda heredada del archivo y no
   de tu cambio: git commit --no-verify, y déjalo anotado.

```
