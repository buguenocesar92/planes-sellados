# Bloqueo dte-d0-r6 (corrección 3 / regla 7)

Tras las correcciones, `$STAN` queda en 1 error dentro de `peticion()` (comando de la verificación verde 1, rc=1):

```
dte-spike/spike.php:267: Parameter #3 $value of function curl_setopt expects non-empty-string|null, string given.
ERRORES_DTE_SPIKE=1
```

Es `@curl_setopt($curl, CURLOPT_CUSTOMREQUEST, $metodo);` (`$metodo` es `string`). El plan manda parar sin probar otros tipos.
Los otros 23 errores desaparecieron; el `:157` (solo CI) se corrigió con el `foreach`.

Estado: commit único ed767808 hecho. Verdes 2-5 en rc=0. Finales: tests/Pint/política/gitleaks OK;
`red-team-fuzzer` sale 1 por `spike.php:155` (`'apikey' => 'spike-key-invalida-000000'`, clave falsa de la línea 09-key-invalida, preexistente en la base; no se tocó);
`universal-pattern-detector` rc=0 (solo propone Builder/DTO, sin acción).
Sin push. Falta decidir el tipo de `$metodo` (p. ej. no-vacío), lo que exige criterio del arquitecto.
