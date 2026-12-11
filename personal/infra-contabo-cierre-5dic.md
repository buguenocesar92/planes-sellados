# infra-contabo: cierre de PRs en borrador, 6-dic-2026

Repo: Hefesto-spa/infra-contabo (solo tiene `main`, no tiene `develop`)
Estado inicial: cinco PR en borrador (#71, #67, #66, #65, #53). `main` con la CI en verde (run 47629580644, merge del #90).

| PR | Decisión | Detalle |
|----|----------|---------|
| #53 «fix(vpn): correcciones de la auditoría del acceso VPN por isla» | **(c) cerrado, ya integrado** | La punta de `feature/claude-vpn-auditoria-fixes` es ancestro de `origin/main` (`git merge-base --is-ancestor` → verdadero). Entró por `feature/claude-integracion-20261121`, y su base #51 está fusionada. Fusionarlo no aportaría nada. Rama conservada. |
| #65 «Tests: línea base de secretos al merge del #64» | **(c) cerrado, superado** | En `main`, `tests/multi-servidor.bats` ya fija `BASE_SECRETOS=f70fc0a`, posterior a la `3f3bf55` del PR, y la CI de `main` está en verde. Rebasarlo haría retroceder la línea base. Rama conservada. |
| #66 «hefesto desplegar: esquemas, graduacion-v1, …» (→ `main`) | **(d) en borrador** | 177 commits propios, 80 atrás de `main`, `CONFLICTING`, sin CI. El cuerpo exige «No fusionar ni aplicar sin revisar estos tres puntos» (decisión de César). |
| #67 docs al día (apilado sobre #66) | **(d) en borrador** | Depende del #66: su base es `feature/hefesto-desplegar`. |
| #71 respaldos encendidos (apilado sobre #66) | **(d) en borrador** | Depende del #66. Bats en rojo, 90 commits atrás de `main`. Exige la integración con Docker real en la VPS de restauración desechable y que `respaldos-listo` dé verde en Contabo antes del `make apply`. |

## Preguntas exactas para César (bloquean #66, y con él #67 y #71)
1. ¿Se acepta que el primer `make apply` **active** `hefesto-restauracion@{portal,control,calify}.timer` (sábados 05:30, contenedores de 2 GB), o debe instalarse apagado?
2. La excepción de firma de portal, control y calify **vence el 2026-12-29**, y después esas islas fallan cerrado al desplegar. ¿Se extiende la fecha o se compromete la publicación de imágenes firmadas antes?
3. ¿Se acepta que `make apply` instale cosign y escriba `desplegar.json` por isla?
Además falta la revisión de otra casa y `ci-github.sh`, como pide el comentario de la ola del 4-dic, y traer `main` a `feature/hefesto-desplegar`, que tiene conflictos en 248 archivos. Es trabajo de un carril propio, no de cierre.

Producción: no se aplicó nada, ni `make apply` ni cambios en Contabo.
