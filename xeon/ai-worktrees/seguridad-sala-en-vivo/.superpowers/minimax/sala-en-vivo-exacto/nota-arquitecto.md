# Nota del arquitecto (sala-en-vivo-exacto)

- El constructor cambió `BASE_URL=http://127.0.0.1:8077` por `http://localhost:8077`. Está anotado en
  `nota-constructor.md`. El arquitecto lo acepta: el Reverb compartido, en `localhost:8080`, solo admite el origen
  `localhost` y responde 4009 «Origin not allowed» con `127.0.0.1`. Con ese origen la prueba 2 del plan no puede pasar
  en este entorno. El cambio es solo de entorno local; CI usa su propio stack.
- Por eso los comandos de `verificacion.txt` no son literalmente los del plan, y se revisa con
  `ARQ_COMPUERTA_ENTREGA=0`.
- El primer `--rojo`, con `127.0.0.1`, también falló en el `rejects.toThrow` de la prueba 1. Queda como antecedente.
- Este carril no tiene cambios de producto: solo `e2e/tests/`.
