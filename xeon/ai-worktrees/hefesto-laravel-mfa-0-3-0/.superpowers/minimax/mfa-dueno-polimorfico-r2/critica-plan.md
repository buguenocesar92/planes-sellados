Comparé el plan con el código del worktree. Lo central se sostiene:

- **Tarea 1:**
  - La revisión previa está en `src/Metodos/Passkey.php:101` y la segunda barrera en `:114`. Cada `grep -c` da 1, así que las dos mutaciones caen donde deben.
  - `encodeCredentialId` usa `mb_convert_encoding`, que da siempre lo mismo (`vendor/spatie/laravel-passkeys/src/Models/Passkey.php:62-71`). Por eso el sexto caso encuentra la fila y el cuarto (`cred-1`) no.
  - `CredentialRecord::create` recibe 9 argumentos en el orden que usa el test (`vendor/web-auth/webauthn-lib/src/CredentialRecord.php:43-57`).
  - `MetodoMfaCambiado::toArray` y la acción `suspendido` existen (`src/Notifications/MetodoMfaCambiado.php:27,66-69`).
  - `ContadorDeFirmas.php:44` tiene un solo `throw`.
- **Tarea 2:** la tabla de llaves coincide con `AjustesMfa.php:39`, `ContadorConCerrojo.php:37` y `ContadorDeIntentosTest.php:34,42`. La llave nueva `hefesto-mfa:ajustes` no choca con la de caché `hefesto-mfa.ajuste.<clave>` (`AjustesMfa.php:540-543`).
- **Tarea 4:** las llaves de la tabla del README existen (`CodigoPendiente.php:60,65,71,76`, `VerificarMfa.php:403,1174`).
- **Migraciones:** la de purga ya comprueba que la columna exista (`purgar_los_codigos_mfa_en_claro.php.stub:40`). Que `codigo_por_correo` lleve fecha 2026_12_02 no rompe una instalación nueva.

Las seis objeciones de la ronda anterior están aplicadas. Quedan tres objeciones nuevas. Las tres son **menores**: no tocan seguridad ni hacen que un test pase con código malo.

1. **La Tarea 2 le pasa a la Tarea 4 trabajo que la Tarea 4 no tiene.** La Tarea 2 (líneas 280-281 del plan) dice que todo el texto del README del rango `:567-574` va a la Tarea 4: pasos 3 y 8, «un solo MFA por panel» y la réplica. La Tarea 4 se basa en `mfa-dueno-polimorfico/plan.md:699-709`, que no los incluye, y solo agrega el paso 3 (ii) y la lista de etiquetas (iii).
   - El paso 8 (`README.md:66-78`) seguiría diciendo que `hefesto-mfa-migrations` publica solo recuperación, dispositivos, respaldo, corte y ajustes. Faltarían TOTP, `passkeys`, el tipo de dueño y las columnas del código por correo.
   - Tampoco se exige la advertencia de que, con los dos factores activos, los paquetes se pisan los códigos.
   - Ninguna comprobación lo detecta.
   - **Corrección:** agregar a la Tarea 4 un punto (iv):
     - el paso 8 nombra también `users.totp_*`, `passkeys`, `authenticatable_type` y `two_factor_code`/`two_factor_expires_at`;
     - en la sección de convivencia, la frase literal «con los dos segundos factores activos se pisan los códigos: no es una integración soportada»;
     - en la verificación, `grep -qF` de esa frase y `grep -q "passkeys" README.md` dentro del bloque del paso 8.
     - Si se usan otros nombres de columna, tomar los reales de los stubs `agregar_totp_a_users`, `crear_passkeys` y `agregar_tipo_de_dueno_a_credenciales_mfa`.

2. **El commit de la Tarea 2 no incluye los tests que el plan autoriza a cambiar.** Las líneas 475-478 permiten cambiar cualquier test con `'mfa-ajustes'` o `'mfa-cerrojo:'` escrito tal cual. El `commit --only` de la línea 482 tiene una lista cerrada y solo nombra `ContadorDeIntentosTest.php`. Si otro test cambia, queda sin commitear y el CI de la PR corre la versión vieja, que falla.
   - **Corrección:** agregar al commit de la Tarea 2 «más los archivos de `tests/` cambiados por la regla de llaves fijas (listarlos con `git -C <ruta> diff --name-only -- tests/`)», igual que en la Tarea 1.

3. **Un comentario de `AjustesMfa` queda desactualizado.** El docblock de `src/Support/AjustesMfa.php:323` dice «cerrojo global (`mfa-ajustes`)». El grep del tercer test no lo ve, porque las comillas son invertidas, pero tras el cambio a `hefesto-mfa:ajustes` el comentario mentiría.
   - **Corrección:** en la Tarea 2, cambiar `mfa-ajustes` por `hefesto-mfa:ajustes` en `AjustesMfa.php:323`. Comprobarlo con `bash $S/verificar.sh mfa-dueno-polimorfico-r2 2 '! grep -n "mfa-ajustes" src/Support/AjustesMfa.php'`.

Ninguna es mayor según el criterio de la línea 18 del plan («con una objeción mayor nueva queda BLOQUEADO»). Se pueden aplicar antes de sellar sin abrir otra ronda.

CRITICA: OBJECIONES
