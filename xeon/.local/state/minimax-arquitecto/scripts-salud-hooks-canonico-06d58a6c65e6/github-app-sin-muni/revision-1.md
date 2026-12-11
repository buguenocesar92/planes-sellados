**Revisión ronda 1 — `github-app-sin-muni`**

Sin ítems de CAMBIOS: lo implementado coincide con el plan sellado. Contrasté el plan con los archivos actuales del worktree, con el diff y con `verificacion.txt`; no ejecuté nada.

**Tarea 1 — `gha_paquetes`**
- `github-app/lib.sh:135-174` es literalmente la función del plan: tres orígenes en el orden decidido, `gha_seguro "$f" f` solo en el origen local, y los mensajes con `$nombre`. El bucle no cambió.
- `github-app/gh-app-token:103` llama a `gha_paquetes` antes de `gha_pedir_token`, así que el rechazo «antes de llamar a la API» de los tests 36 y 37 es real. Ese archivo no se tocó.
- `ayudante.bash:21-34` y los tests 35–37 (`token.bats:315-338`) son los del plan.
- `paquetes-muni-graneros.txt` está borrado.
- El rojo es legítimo: los tres fallan por la funcionalidad ausente, no por el stub.

**Tarea 2 — tests**
- `token.bats` e `instalar.bats` ya no traen nombres `laravel-muni-*` ni `<algo>-graneros`; solo quedan `muni-graneros` y `paquetes-muni-graneros.txt`.
- El test 25, `piloto.bats` (sin `M`, sin «muni 1–7», test «entidades» nuevo), `pasos.bats` 3 y 4 y `entidades.bats` son los textos del plan.
- No se debilitó ninguna aserción existente: solo cambian las fixtures.

**Tarea 3 — guía**
- Los seis cambios de `PASOS-CESAR.md` están aplicados (líneas 52-56, 95-97, 105-106, 152/162, 176-178, 214-218, 270-275) y los once títulos se conservan.
- `paquetes-buguenocesar92.txt:2` quedó como pide el plan.
- `docs/github-app/piloto-muni-graneros/` está borrado: 3.131 líneas menos en `afe70eb`.

**Verificación y alcance**
- `verificacion.txt` trae los cinco bloques esperados con los comandos textuales del plan: T1 rojo `exit=1`, T1 verde, T2 con 68 tests, T3 con 79 y final, todos `exit=0`. Los conteos cuadran con los archivos (37+25+8+6+3 = 79).
- Los dos escáneres salen 0; `universal-pattern-detector` analizó 0 archivos (no cubre shell), así que no aporta evidencia.
- Los cuatro commits tocan solo los archivos que el plan lista, más la evidencia en `.superpowers/`. No hay secretos en el diff ni cambios en `gh-app-token`, `instalar-gh-app-secretos`, los stubs o el piloto personal.
- El tramo central del diff (las eliminaciones de los tres archivos del piloto) no lo leí línea a línea; lo doy por bueno por el `--stat` de `afe70eb` y porque el directorio ya no existe.

**Observaciones no bloqueantes**
1. `linea-base-rojos.txt` entró en el commit de evidencia de MiniMax (`a9ccb78`), no en el del plan. Su contenido coincide con lo que el plan describe (3 rojos de `tests/copilot-review.bats`), pero no puedo confirmar quién lo generó. Si no lo creaste tú antes de construir, la comparación de línea base de la verificación final se valida contra sí misma.
2. Hay artefactos sin versionar del carril anterior en `.superpowers/minimax/github-app-tokens/` (`reporte.md`, `revision-1..3.md`, `verificacion.txt`, logs). No los abrí; por su origen es probable que nombren repos y paquetes municipales, y `entidades.bats` no escanea `.superpowers/`. Conviene revisarlos o borrarlos antes de cualquier `git add -A` o del push.
3. La historia de la rama sigue llevando el material municipal de commits anteriores. Está fuera de alcance por el plan, pero un push de la rama sin squash lo publica en el repo personal: esa decisión es tuya y va antes del push.
4. `PASOS-CESAR.md:130` sigue diciendo «repos que no están en `paquetes-<entidad>.txt`», que para la entidad municipal ahora es `~/.config/gh-app/<entidad>/paquetes.txt`. El plan no lo pedía; es un ajuste menor para otra pasada.

VEREDICTO: APROBADO
