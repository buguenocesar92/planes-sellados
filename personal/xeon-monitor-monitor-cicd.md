# xeon-monitor · monitor-cicd (aprobado y activo 2026-11-22)

- **CI:** `.github/workflows/ci.yml` corre pytest, `bash -n` y `docker build` en las VMs efímeras del Xeon, en la instancia personal (`buguenocesar92`, etiqueta `xeon-ci`, `RUNNER_CI=xeon`). Los PR de forks van a `ubuntu-latest`.
- **CD:** `scripts/cd-desplegar.sh` corre con el timer de usuario `xeon-monitor-cd` cada 2 min.
  - Despliega `origin/main` solo con el CI en verde y comprueba `/healthz`.
  - Pospone si el árbol tiene cambios o la copia no está en `main`.
  - Avisa una sola vez por commit cuando el CI está en rojo o la rama diverge.
- **Repo:** `buguenocesar92/xeon-monitor`, privado, con remoto por SSH. El historial se escaneó antes de publicar: sin secretos.
- **Prueba de punta a punta:**
  - el run del commit `8e6502f` salió en verde en una VM del Xeon y el timer lo desplegó solo;
  - `/healthz` responde 200 y el verificador del panel en vivo da `panel-ok`;
  - la alerta de prueba real de Telegram se entregó (`ok: true`).
- **Revisión:**
  - **crítica del plan:** Antigravity Hydrogen, un subagente Claude y DeepSeek (sus objeciones sobre `&amp;` son un artefacto del envío);
  - **construcción:** MiniMax hasta quedarse sin saldo; después, Codex lo resolló como plan v2 y Sonnet construyó las correcciones;
  - **aprobación:** Hydrogen y confirmación de Opus.
- **Limitación:** la instancia personal del CI tiene un solo slot, con ~90 jobs en cola. Un run puede tardar en tomar VM, y ampliarla requiere sudo en `/etc/ci-xeon/config.env`.
- **Aviso:** otra sesión ya reescribió una vez `CI_REPOS` de `personal.env`. Si un run queda en cola sin que el despachador lo mencione, confirmar que `xeon-monitor` siga en la lista.

## 23-nov — revisión autónoma
- CI ya en el Xeon: variable `RUNNER_CI=xeon` puesta y repo en `CI_REPOS` de `personal.env`; último run (8e6502f) verde en el Xeon.
- El plan `monitor-cicd-pruebas` quedó obsoleto sin construir: `tests/test_cicd.py` ya cubre el `CD_REPO` por defecto (el fixture no lo fija), el token fuera de stdout/stderr, fallos de fetch/gh y el sleep tras el último intento.
- Pendiente: nada.
