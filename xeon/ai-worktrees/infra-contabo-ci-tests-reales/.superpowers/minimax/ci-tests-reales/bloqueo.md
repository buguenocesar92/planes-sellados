# Bloqueo: Tarea 1 (ci-tests-reales), test de aceptación imposible tal como está escrito

## Motivo exacto
El primer test literal del plan («guardas: ningún test salta por docker, compose, imagen o unshare sin pasar por
saltar_o_fallar») exige:

    [ "$(grep -rhoE 'saltar_o_fallar "sin (docker|docker compose|la imagen|unshare)' "$RAIZ"/tests/*.bats | wc -l)" -eq 25 ]

El glob `tests/*.bats` incluye el mismo `tests/ci-tests-reales.bats`, y el segundo test literal del plan trae
la sonda `saltar_o_fallar "sin la imagen x en este equipo"`, que también coincide con la regex. Después de convertir
las 25 guardas reales, el conteo da 26:

    tests/borde.bats:3  hefesto-gw-compose.bats:1  islas-admin-vpn.bats:2  islas.bats:6
    islas-cloudflared.bats:5  islas-ip-cliente.bats:2  portal-tunel-compose.bats:2  vpn-acceso-caddy.bats:4  (= 25)
    tests/ci-tests-reales.bats:1  (la sonda)  → total 26

Salida del verde (registrada en verificacion.txt):
    not ok 1 ... line 12: `[ "$(grep -rhoE ... | wc -l)" -eq 25 ]' failed
    ok 2 guardas: sin TESTS_REALES el test se salta; con TESTS_REALES=1 falla y dice por qué

Para pasarlo habría que cambiar el test literal o quitar/alterar una guarda real, y ambas cosas quedan fuera del
mandato del constructor.

## Estado del trabajo (sin commit)
- `tests/ci-tests-reales.bats` creado literal (rojo registrado con --rojo).
- `tests/ayudante.bash`: `saltar_o_fallar` agregada literal.
- Las 25 guardas convertidas en 8 archivos (solo `skip` → `saltar_o_fallar`, mismo mensaje).
- La Tarea 2 no se empezó.

## Arreglos posibles (los decide el arquitecto en el plan)
- Excluir el propio archivo del conteo: `grep ... --exclude=ci-tests-reales.bats "$RAIZ"/tests/*.bats`, o
- Esperar 26 y documentar que la sonda cuenta, o
- Armar la sonda sin que coincida con la regex (p. ej. `saltar_o_fallar "sin  la imagen x"` o con el texto partido).
