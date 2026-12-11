**Veredicto: sin objeciones.** El plan se puede ejecutar tal como está.

Lo contrasté con el código real:

1. **El diagnóstico es correcto.**
   - `scripts/ensayo_restauracion.sh:227` es la única aparición de `slug` en el script. Por eso el chequeo `! grep -n slug` sirve.
   - La línea 228 usa solo `name`.
   - La comprobación posterior (`:298-300`) busca la etiqueta solo por `name`.
   - El error coincide con `.superpowers/minimax/paperless-kit-r2/bloqueo.md:44`.

2. **El `awk` del bats extrae el bloque correcto.**
   - La línea 225 termina exactamente en `shell -c "`.
   - La línea 230 empieza por `" >/dev/null`.
   - El bloque queda sin sangría, así que `python3 -c` lo ejecuta tal cual.
   - El `sed` reemplaza `$ETIQUETA` y `$TIPO` por los valores de `:46-47`.

3. **El rojo es real y no lo provoca otra causa.**
   - El test 2 falla hoy porque el doble rechaza `slug`.
   - El doble tampoco tiene `create`, así que una variante que esquive `get_or_create` también fallaría.
   - El guard `[ -n "$bloque" ]` impide que el test pase en vacío si cambia el formato del bloque.

4. **No quedan archivos sueltos.** Al importar el doble y al correr `py_compile` en la tarea final se generan cachés de Python. `.gitignore:7,25-26` ignora `__pycache__/` y `*.pyc`, así que el chequeo `git status --porcelain … tests` de la tarea final no fallará por eso.

5. **Nada cambiará el módulo importado.** No existe ningún directorio `documents` en la raíz del repo que pudiera tapar al doble cuando `python3 -c` busca primero en el directorio actual.

6. **El chequeo de r2 sigue en verde.** `comprobar_ensayo.sh` no revisa la línea 227, y el cambio no rompe ninguna de sus comprobaciones.

7. **La CI ya lo cubre.** `.github/workflows/ci.yml:21-23,97-104` instala Python 3.12 y corre `bats tests/`. El bats nuevo entra solo, y no hace falta tocar la CI.

8. **El rescate está bien acotado.**
   - Solo borra nombres con el prefijo `hefesto-archivo-ensayo-`.
   - `ensayo_sin_restos.sh:4` también detecta `hefesto-linea-base`, pero el plan manda anotar esos recursos en `bloqueo.md` sin tocarlos.

9. **Detalle menor, no bloquea.** Si una sesión se corta, el rescate no borra `$HOME/.cache/hefesto-archivo-ensayos-r2`. Ese directorio tiene respaldos sintéticos y `.env` con claves generadas en cada corrida. Como el rescate termina en PARAR y el chequeo «después» lo detectaría, decidir qué hacer con él te corresponde a ti.

No vi riesgos de inyección, IDOR, SSRF ni secretos: solo se usan datos sintéticos, las claves se generan en cada corrida y no se lee ningún `.env` real.

CRITICA: SIN_OBJECIONES
