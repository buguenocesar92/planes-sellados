- **Desde 0.4.0 el cast falla cerrado.** Una fila en claro (sin forma de payload cifrado) lanza
  `TextoPlanoEnColumnaCifrada`, y lo mismo pasa con las cadenas vacías (`''`, que no es `NULL`).
  Un payload cifrado que no valida su MAC (otra clave, fila manipulada) lanza `DecryptException`.
  Por eso hay que cifrar lo ya escrito antes de subir a 0.4.0:

  ```bash
  php artisan privacidad:cifrar-texto-libre            # simulación: cuántas filas
  php artisan privacidad:cifrar-texto-libre --ejecutar
  ```

  El comando también cifra las cadenas vacías: solo se salta `NULL` y lo ya cifrado.
  Es idempotente: lo ya cifrado no se toca. No está agendado ni es automático a
  propósito, porque reescribe filas con la clave del sistema. El detalle de la subida
  está en `UPGRADING.md`.
