# Pendiente del coordinador (10-dic)

- Construido: `0421cf97` y `d673376d` sobre develop `46a15124`. Push hecho y PR #436 abierta.
- `ci-github.sh --sha d673376d…`: 20 checks verdes y 2 no verdes. Solo falla «Pint + PHPStan» en el paso `composer audit`
  (avisos de laravel/framework y guzzle, que también tiene develop); «CI listo» falla por arrastre. Pint, PHPStan nivel 8 y Pest pasan.
- El plan pide `ci-github.sh` en exit=0 antes de `revisar`, así que no se revisa todavía.
- Siguiente: cuando develop tenga la PR #437 (fix/deps-cve-laravel-1346), correr `gh pr update-branch 436`, volver a correr ci-github.sh y después `revisar`.
  Zona sensible: no hacer merge.

- Resuelto (10-dic, tarde): #437 fusionada en develop (fe170b46), `gh pr update-branch 436` hecho (4c51864b), `ci-github.sh` 22/22 verdes tras re-ejecutar el E2E del APK, que falló una vez de forma intermitente.
