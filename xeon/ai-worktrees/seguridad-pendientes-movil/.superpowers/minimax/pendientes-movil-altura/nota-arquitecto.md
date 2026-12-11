# Nota del arquitecto (revisión de pendientes-movil-altura)

- El único rojo de `verificacion.txt` es `consola-sala.spec` («un aviso creado en otra pestaña aparece en la cola sin
  recargar…»). Es una prueba de tiempo real, y el contenedor efímero `seg-pmv-app` no tiene Reverb: la página muestra
  «Conectando» o «Sin conexión en vivo». La prueba no toca el Tablero. El job E2E del CI, que tiene el stack completo,
  la vuelve a correr y la compuerta de la PR lo exige en verde. Por eso se corre con `ARQ_COMPUERTA_ENTREGA=0`.
- El arquitecto midió con su propio Playwright, con 16 pendientes y `reduced-motion`.
  - A 390×844, en claro y en oscuro: la lista tiene 16 `li`, `clientHeight` = `scrollHeight` = 4592, el documento
    mide 844 de alto y el ancho es 390 (sin scroll horizontal).
  - A 1440×900, en claro y en oscuro: la lista mide 351/391 de 4708, así que se desplaza por dentro, y el documento
    mide 900. El escritorio no cambia.
  - El fondo cambia de tema: rgb(248,245,236) en claro y rgb(8,20,24) en oscuro.

## Ronda 1 → 2: el rojo de `consola-sala.spec` era estado del contenedor, no el cambio (medido)

- **El mismo spec pasa en develop.** Con el build de `679b7189` (worktree `seg-pmv-base`, contenedor nuevo en el puerto
  8078), `verificar.sh … 1 --rojo '… playwright test auth.setup consola-sala.spec'` dio 5 passed. Va registrado en
  `verificacion.txt` como entrada `--rojo`, porque se esperaba un fallo y no lo hubo.
- **El fallo con el arreglo vino del contenedor.** Sobre el contenedor del arreglo (`seg-pmv-app`), que llevaba más de
  1 h y unas 6 corridas E2E encima, el spec falló igual que antes. La captura muestra «Sin conexión en vivo ·
  actualizando cada 10 s», así que el WebSocket no conectó.
  - La aserción de la línea 30 (`/en vivo/i`) no lo detecta, porque «Sin conexión en vivo» también la cumple. Es un
    defecto preexistente del spec y queda fuera de alcance; lo reporto aparte.
- **El reinicio lo despeja.** Tras `docker restart seg-pmv-app`, sin tocar ningún archivo, el mismo spec dio 5 passed.
  Después, el comando EXACTO del plan (línea 179) quedó registrado con `exit=0`, 8 passed.
- Conclusión: el bloque `exit=1` anterior es estado acumulado del contenedor efímero (conexión en vivo caída) y no una
  regresión del cambio. En `xl`, el viewport por defecto del spec, las clases efectivas son idénticas.
