# Estado para el 10-dic

## [P2-GRANEROS-BRIEF]

| Plan | sha256 de la copia sellada | simbolos.sh | BRIEF.md | Rutas personales | Secretos |
|---|---|---|---|---|---|
| discapacidad-graneros-respaldo-cifrado/respaldo-cifrado-obligatorio-a | fd4b1a5d143734a5… | 0 (299 líneas) | sí | 0 | 0 |
| discapacidad-graneros-respaldo-cifrado/respaldo-cifrado-obligatorio-b | 06b7544d84b1704b… | 0 (299 líneas) | sí | 0 | 0 |
| ferias-api-graneros-respaldo-cifrado/respaldo-cifrado-obligatorio-a | 61d5d59045194d6e… | 0 (299 líneas) | sí | 0 | 0 |
| seguridad-graneros-volcado-cifrado/volcado-previo-cifrado | 15755dba8e916afa… | 0 (299 líneas) | sí | 0 | 0 |
| plataforma-graneros-volcado-cifrado/volcado-previo-cifrado | f55a47a3b199ccde… | 0 (299 líneas) | sí | 0 | 0 |
| mfa-passkey-admin/mfa-minimo-por-rol-a | 850ff8e58e366c8c… | 0 (299 líneas) | sí | 0 | 0 |
| mfa-passkey-admin/mfa-minimo-por-rol-b | faa64f4c1a227aa3… | 0 (299 líneas) | sí | 0 | 0 |

MFA -a/-b: el BRIEF dice que WhatsApp es solo clasificación/compatibilidad (fuerza 1) y no es factor principal de los roles administrativos. strix-guard no se corrió (escanea rangos de git en el push; no hay push). Los secretos se buscaron con rg.


## [P3-XEON-MIGRACION]
Runbook de migración del Xeon antes de venderlo: `~/Dev/reports/migracion-xeon.md` (solo documento; nada destructivo se ejecutó).
Script de solo lectura para la identidad git por carpeta: `~/bin/identidad-git-carpeta.sh`.
1. Host `xeon-x99`: 2 NVMe de 1 TB (WD Blue SN570 → `/` al 95 %, 47 GB libres; WD Green SN3000 → `/srv/rapido`), 60 GB RAM, Docker rootful, 35 stacks compose activos.
2. **~1.719 commits sin push** en 91 repos (50 en `personal`, 41 en `muni`; 62 repos con trabajo sin publicar; los clones `seguridad-graneros-mfa` y `ferias-api-despliegue-20261026` inflan la suma).
3. **36 stashes en 11 repos** (27 distintos; no van en ningún push) y **58 repos con árbol de trabajo sucio**; `hefesto-scaffold` acumula 250 commits y 316 ramas, `seguridad-graneros` 390 y 271, `venta-puestos` 367 y 214.
4. **Identidad git por carpeta** (`~/bin/identidad-git-carpeta.sh`, solo lectura): `~/Dev/muni` → **41 de 41** correctos en la cuenta `muni-graneros` (el `includeIf` municipal funciona); `~/Dev/personal` → **47 de 50**, y 3 firman con otro correo local (`hefesto-pos` y `wt-hefesto-pos` con `cesar@hefesto.cl`, `infra-contabo` con `cesar.bugueno@hefesto.studio`) que hay que verificar contra la cuenta antes de entregar.
5. `~/ai-worktrees` tiene **1.367 entradas** (1.197 son worktrees) y ocupa **285 GB**, pero es un **bind mount del segundo NVMe** (`/srv/rapido/cesar/ai-worktrees`), junto a `/var/lib/ci-xeon` (27 GB de imágenes QEMU de CI); con `~/Dev/muni` 78 GB, `~/.claude` 20 GB y `~/Dev/personal` 22 GB el peso bruto es ~435 GB → con bundles de git basta un disco de **80 GB**, con copia literal 500 GB.
6. Docker: 168 imágenes (85 GB), **345 volúmenes (44,7 GB, 23,3 GB reclamables)** y 192 contenedores (78 activos); **no hay Docker rootless**.
7. Bases: MariaDB en 13 instancias (la mayor, `seguridad-graneros`, 114 MB útiles + ~100 bases de prueba), PostgreSQL en 4 (todas de pruebas), Redis en 21 contenedores **más el Redis del sistema** (41 claves, 4,5 MB) que guarda estado de sesión.
8. age/sops: 6 identidades privadas en 7 archivos (`~/.age/` y `~/.config/sops/age/`: 5 en `~/.config/sops/age/` más `~/.age/key.txt` y `~/.age/keygen.log`, este último es la bitácora de creación), 6 recipients en `secretos-graneros`, 2 en `infra-contabo`; **11 `.enc.env`** (5 en el repo canónico + 6 en el worktree `~/Dev/muni/.worktrees/secretos-ferias-sops-20261109/`, contenido cubierto por el bundle) y **74 `.env` en claro** (34 no vacíos), 12 de ellos en `~/Dev/muni/.worktrees/`.
9. Tailscale: nodo `xeon-x99` (100.88.136.51) en `tail864b6d.ts.net` con 5 peers, sin exit node ni rutas; WireGuard instalado con llave privada en `~/.wg/` (`wg show` no inspeccionado: requiere root).
10. `systemctl --user`: **27 timers** (CD cada 2–5 min, `strix-guard` 03:40, `minimax-nocturno` 02:30, `xeon-limpieza` cada 6 h) y ~19 servicios habilitados, incluido el **runner de Actions**.
11. GitHub: **1 solo runner en el Xeon** (`venta-puestos-munigraneros` en `Graneros-Municipalidad/venta-puestos`) y 5 deploy keys que **no** coinciden con ninguna llave local del Xeon (son del VPS/Contabo); los 3 tokens de `gh` (`repo`+`workflow`) **no** tienen `admin:public_key` ni `user`: hay que hacer `gh auth refresh -s admin:public_key -s user` antes de poder listar y revocar las llaves SSH de cuenta y verificar los correos vinculados.
12. El respaldo debe ir **directo al disco externo** (`/` está al 95 %): dumps cifrados con `age -R`, bundles de git, parches de stashes y `SHA256SUMS` por archivo, más prueba de descifrado con `age -d … | sha256sum` contra el hash del original.
13. Checklist de salida: 12 rutas que **no pueden quedar en el Xeon** (identidades age, `secretos-graneros`, `~/.config-claude`, memorias de `~/.claude/projects/*/memory`, `~/Dev/reports`, `.env`, tokens) — se respaldan cifradas y después se destruyen; **decisión pendiente de César**: si la copia cifrada de las llaves age se protege con contraseña o solo con la custodia física del disco.
14. Sanitización (día de la entrega): revocar llaves y deploy keys, revocar los 3 tokens de gh + Cloudflare + MiniMax + Codex, deregistrar el runner (antes de `gh auth logout`), `tailscale logout`, y **retirar los dos NVMe sin borrarlos**; solo si algún disco se entrega: desmontar sus dos bind mounts (`~/ai-worktrees` y `/var/lib/ci-xeon`), comentar sus líneas del `/etc/fstab` y `nvme format --ses=1` o `nvme sanitize --sanact=2|4` ( **`blkdiscard --secure` no aplica a NVMe** ) previa verificación de modelo **y serial**. Todo comando destructivo va tras la compuerta `guard` (§3.0.0).
15. **No inventariado:** llaves SSH de cuenta en GitHub (falta el scope `admin:public_key`), correos vinculados a `buguenocesar92` (falta `user`), runners a nivel de organización (falta `admin:org`), `wg show` y `/var/lib/tailscale` (requieren root), `/etc` y `/srv/rapido` (fuera de alcance), y 9 directorios `storage/` de `~/ai-worktrees` con dueño root que `du` no pudo leer (el total de 285 GB los excluye).

## [P1-STRESS]

hefesto-determinismo-100 está INSTALADA en config-claude (merge 7911d3e, cabeza 43a2097). Gemini la confirmó como otra casa en la ronda r8, con los 5 hallazgos corregidos y run-all en verde sin omitidos. Los timers systemd siguen sin activar.
