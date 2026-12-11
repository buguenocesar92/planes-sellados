# dev-8c: estado al pausar (2-dic 00:37)

Pausa total por orden de César, recibida por dev-1f («para todo y solo avanza con seguridad graneros»). La levanta dev-1f
cuando seguridad esté en producción y el manual esté listo.

## Qué pasó al pausar
- El Xeon se reinició a las 00:21, así que no quedó ningún proceso de dev-8c vivo: ni constructores, ni verificaciones,
  ni colas.
- El scratchpad se borró y con él `pesado-8c.sh` y las colas `cadena-*.sh` y `cola-calidad-*.sh`. Al reanudar hay que
  recrear `pesado-8c.sh`; su contenido está en el transcript de la sesión y en `dev-8c-reglas-vigentes.md`.
- Los subagentes murieron con la sesión. Su trabajo quedó en disco: worktrees en `~/ai-worktrees`, commits locales y
  planes en `.superpowers/minimax/`.

## Antes de reanudar cualquier carril
1. Buscar en cada `verificacion.txt` un `### VERIFICAR inicio` sin su `fin`. El reinicio pudo cortar a mitad una
   verificación, y un inicio sin fin bloquea `revisar`. No editar el archivo a mano: repetir la verificación con
   `verificar.sh`.
2. Correr `git status` en cada worktree: los constructores cortados dejan cambios sin commit.
3. MiniMax estaba en el tope del plan (código 2056). Preguntar a dev-8a si volvió el cupo.

## Carriles y dónde quedaron
- **acceso 0.2.1 (SSO + acceso-marca-tipo):**
  - SSO estaba en revisión.
  - El arreglo de la marca del segundo factor sin el tipo de modelo, que afecta a 0.2.0, está aprobado y sin construir.
  - Prioridad alta: es seguridad.
- **acceso 0.3.0:** plan v9 listo para sellar; espera a que 0.2.1 esté en develop.
- **mfa 0.3.0:** 8 planes sellados en `hefesto-laravel-mfa-0-3-0`; `mfa-canales` estaba en cola.
- **núcleo con mfa y su E2E:** planes listos; esperan el tag v0.3.0.
- **candados:**
  - H-01..H-03 sellado, en cola.
  - shared-reporte-errores-host sellado.
  - H-04..H-08 sellado.
  - W01..W04 sellados.
  - logs-subidas espera a H-01..H-03.
- **barrido de calidad:**
  - arnés, onboarding, terreno y sin-herencia-muni sellados.
  - a11y y rendimiento con constructor cortado; rendimiento trae un `pint.json` que el plan no pide.
  - A11Y-3 espera el release de hefesto-laravel-ui.
- **U3:**
  - u3-correcciones en T4, con el código a cargo de sonnet.
  - Los tests con base de datos los corre el arquitecto.
  - scaffold-tema-kit-linea en borrador, con el contrato de dev-2c (una sola cookie `hf-tema` legible).
- **vectores:** sellado; su cadena estaba en cola.
- **webhook del CMS:** cms-webhook-firma-inequivoca y cms-webhook-dedup-contenido sin sellar.
- **regla de tags:** 9 planes sellados; calify estaba en construcción con sonnet.
- **Correcciones de Copilot:**
  - r9 en la ronda 3, con sonnet; la ronda 4 es la última.
  - propagacion en la ronda 6, con sonnet.
  - u5 y r8 en cola.
  - observabilidad: el agente lo reportó cerrado.
- **cobro-flow:** T1 y T2 en verde; faltan T3 y la verificación final.
- **obsidian-sync-v2:** sonnet en cola.
- **Decisiones pendientes de César:**
  - `super_admin` obligado a MFA;
  - el candado de modelos estrictos marcaría muchos modelos reales al activarse;
  - las pantallas;
  - los tags.

## Reanudación (2-dic 02:40)
- Pausa levantada por dev-1f a las 02:30. Reglas nuevas en dev-8c-reglas-vigentes.md: nada de carga en el Xeon y CI en GitHub.
- pesado-8c.sh recreado en el scratchpad.
- dev-8a ahora es dev-86. La sonda de las 02:45 dio ok: construye MiniMax.
- acceso-marca-tipo: constructor sonnet lanzado, pid 1784778 (pesado-8c → carga-segura). Log en `construye-2.log`;
  las reglas nuevas para el constructor están en `anexo-reglas-20261202.md`.
- Hay verificaciones huérfanas (inicio sin fin) en calidad-barrido, calidad-rend, obsidian-sync-v2 y cobro-flow-contrato.
  Se rehacen con slug nuevo.
