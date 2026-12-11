# ESTADO — n8n-dolibarr-r6 (9-dic, dev-2c)

- Plan r6 escrito y **sin sellar**: corrige las objeciones de la crítica r5 (`../n8n-dolibarr-r5/critica-otra-casa.md`). Falta la crítica a la medida (Codex, 10-dic) y sellar. ~~NO CONSTRUIR todavía~~ (superado: sellado el 10-dic, ver abajo). Zona sensible: no por dominio (corregido 10-dic, ver final de plan.md); el diff toca CI y lo revisa Claude Opus. La crítica la hizo Opus vía `sellar` (10-dic).
- Plantilla n8n r5 convergida (dev-8e, 9-dic); correcciones por kit en `~/ai-worktrees/_carriles/n8n/pendientes-r6.md`.
- Para criticar: `bash ~/ai-worktrees/_carriles/n8n/criticar-kits-r5.sh` con `SUF=-r6` delante.

## 10-dic, carril c10b (Opus)
- Crítica Opus vía `sellar`: ronda 1 = 11 objeciones, ronda 2 = 7, ronda 3 = 6 (todas de endurecimiento del test y
  parámetros exactos: archivo compilado `.js` en el paquete npm, tipo de credencial HTTP/SMTP, Set v3.3+ para Config,
  `combinator: and` del IF 404, tramo Solo nuevos → Aggregate → IF → correo, parámetros de Wait y Schedule).
  Rondas 1 y 2 incorporadas en `plan.md`; la ronda 3 está en `critica-plan.md` y **falta incorporarla**.
- Tope de 3 rondas del carril alcanzado: **sin sellar, sin construir**. Siguiente paso: incorporar `critica-plan.md`
  (ronda 3) y volver a `ARQ_CRITICOS=opus sellar n8n-dolibarr-r6`.

## 10-dic, sellado y construcción
- Plan **sellado** el 10-dic 15:57 (base `215e8d8`, sellado forzado por César; ver «Sellado forzado» al final de `plan.md`).
  Lo anterior de «NO CONSTRUIR» queda superado: se construye con Sonnet headless y revisa Claude Opus.
