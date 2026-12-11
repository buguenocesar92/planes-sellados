# ai-quota-monitor — aqm-cicd (22-nov-2026)

**Estado:** APROBADO (Claude/opus, ronda 3), rama `feature/aqm-cicd` lista para que el arquitecto la fusione.
**Qué:** CI en las VMs efímeras del Xeon (`.github/workflows/ci.yml`, mínimo privilegio, acciones clavadas al commit) y despliegue continuo desde el host con un timer de `systemd --user` (`scripts/cd_deploy.sh`): solo avanza si el CI de ese commit está verde, y si el servicio no responde vuelve a la versión anterior y avisa.
**Por qué el CD no sale de Actions:** las VMs del Xeon no ven el host (nftables bloquea la red del host, la LAN y Tailscale), así que el despliegue lo hace un timer en el Xeon que tira de GitHub, sin credenciales entrantes.
**Verificado:** bats 11/11, suite de `app` 133, `tests_correccion` 61, `shellcheck` sin avisos, `red-team-fuzzer` y `universal-pattern-detector` sin hallazgos altos ni medios. Todo con su código de salida real en `verificacion.txt`.
**Rondas:** la compuerta mecánica frenó la primera entrega (la tarea 3 del plan no tenía verificación en verde). La ronda 2 encontró un fallo real: la URL de salud se resolvía después del `merge --ff-only`, así que sin `AQM_HEALTH_URL` ni `TAILSCALE_BIND_IP` el script salía con 1 con el checkout ya avanzado y sin desplegar —el disco quedaba con un código que no corría y la reversión apuntaba a un commit nunca desplegado. Corregido y con test.

**Pendiente de decisión del arquitecto:**
1. **Candado.** El plan prescribe `mkdir "$AQM_STATE.lock"` en `~/.local/state`, que sobrevive a un reinicio: un despliegue muerto a mitad lo deja puesto y el CD se detiene en silencio. Se mantiene el mecanismo y el código de salida del plan, y se agregó el aviso en el log cuando el candado lleva más de una hora, con el comando para despejarlo. Pasarlo a `flock` o a `$XDG_RUNTIME_DIR` es decisión del arquitecto.
2. **Tarea 3 del plan** ("config sin secretos en su repr"): no se hizo, porque choca con `aqm-pulido`, que también toca `app/aqm/config.py`. Queda abierta allá: `Config` es un `dataclass` con `token`, `deepseek_api_key`, `telegram_bot_token` y `github_token`, así que su `repr` de hoy expone secretos.
3. **Fuera de alcance por plan:** instalar el timer en el host y hacer push/PR.
