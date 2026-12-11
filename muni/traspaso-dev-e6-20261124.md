# Traspaso de dev-e6 a dev-b4: seguridad-graneros (24-nov, ~13:30)

Repo `muni-graneros/seguridad-graneros`. Para cualquier comando de `gh`:
`GH_TOKEN="$(gh auth token --user muni-graneros)"`.

Variables usadas en los comandos de abajo:

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`
- Prompt del constructor: `~/.local/share/cve-2026-126714/logs/seguridad-<slug>.prompt.txt`
- Logs de cada corrida: `~/.local/share/cve-2026-126714/logs/seguridad-<slug>.*.log`

## Carriles

| Carril | Rama | Worktree | Último commit | Estado | PR / CI |
|---|---|---|---|---|---|
| Pánico fuera de comuna (urgente) | `bugfix/claude-panico-fuera-de-comuna-20261124` | `/tmp/ai-worktrees/seguridad-panico-fuera` | `60dcd3d9` | APROBADO: Antigravity provisional, confirmado por Claude | **#317** a develop. CI en el Xeon: 6 pendientes |
| Aviso por proximidad | `feature/claude-aviso-proximidad-20261124` | `/tmp/ai-worktrees/seguridad-aviso-proximidad` | `0c74077a` | APROBADO: Antigravity provisional y Claude confirmó. El ajuste de Horizon (supervisor propio) también está aprobado | **#322** a develop. CI: 6 pendientes. **Depende del #305**, que tiene mergeado adentro |
| Geocerca de Graneros | `feature/claude-geocerca-terreno-20261124` | `/tmp/ai-worktrees/seguridad-geocerca` | `7b145a2a` | **APROBADO** (ronda 3 con Opus; Antigravity provisional, confirmado por Claude, revision-5). Faltan los ajustes del §11 | Sin push ni PR. Va encima del #322 y del #317 (los tiene mergeados) |

## Procesos vivos (pid)

Ninguno de dev-e6.

## Decisiones de César (vía dev-b4)

**Proximidad:**
1. «Tomarlo» asigna y además acepta.
2. El interruptor `aviso-por-proximidad` nace apagado y se enciende con la APK nueva.
3. Los pánicos y las `emergencia_ciudadana` se avisan solo para informar (sin tomar), y la sala ve a quién se le avisó.
4. La velocidad se calcula entre avances de la posición en vivo; sin dato previo, se avisa.
5. El aviso lleva coordenadas pero no la dirección textual.
6. La cola `proximidad` tiene supervisor propio: 1 proceso, tries 1, timeout 15 s.
   - Medido en producción: el worker usa 574 MiB de 1 GiB y el peor caso ronda los 880 MiB.

**Geocerca:**
1. Va en la APK 1.3.9, junto con la huella (`CapacidadDeLaApp` 10309).
2. Las coordenadas del pánico se muestran solo como texto, sin mapas externos.
3. Un móvil fuera de la zona puede ir de apoyo si se elige a mano.
4. **Pendiente de implementar (§11 del spec, slug `geocerca-ajustes`, todavía sin plan):**
   - **(a)** el aviso de los 15 minutos fuera también le llega al **operador**;
   - **(b)** el login con precisión peor que 100 m **no se rechaza**: entra como «ubicación sin confirmar», la sala lo
     muestra y la geocerca se aplica con la primera lectura precisa. Solo se rechaza una lectura precisa que cae claramente
     fuera.
   - Esto reemplaza el 422 `ubicacion_imprecisa` y cambia los tests sellados 2.8, 4.16 y `api-geocerca.test.ts`.

**Pánico (#317):** el pánico y el rastro se validan contra una caja regional (`despacho.bbox_terreno`). Esa caja
también cubre Santiago, a propósito.

## Despliegue: prerrequisitos (`APLICAR_MIGRACIONES=false` hoy)

- **#317:** la migración `2026_11_24_150000_agregar_fuera_de_comuna_a_incidentes` es **obligatoria**. Sin ella, el
  pánico falla al crear el incidente.
- **#322:**
  - la migración de la tabla `avisos_de_proximidad` es obligatoria;
  - el supervisor nuevo de Horizon, `proximidad`, sube el techo de procesos de producción de 4 a 5;
  - el interruptor `aviso-por-proximidad` se enciende **recién** con la APK nueva publicada.
- **Geocerca:**
  - las migraciones de zona en `turnos` y `posiciones_vehiculo.precision_m`;
  - todo queda detrás del interruptor `geocerca-de-terreno`, apagado, así que el código puede llegar antes que las
    migraciones sin romper el rastro;
  - se enciende con la flota en la 1.3.9.
- **Orden de merge:** #305 → #317 → #322 → geocerca.

## Cola, en orden

1. ~~Terminar la geocerca~~: hecho, APROBADO (revision-5).
2. Escribir y sellar `geocerca-ajustes` con el §11 de `docs/superpowers/specs/2026-11-24-geocerca-de-graneros-design.md`.
   Constructor: Sonnet u Opus (Fable sin cuota).
3. Push de la geocerca y PR a develop: va encima del #322.
4. Pasarle a dev-23 los bloques de la APK que tocó la geocerca: `terreno-nativo.js` (reajuste por modo y vigilante),
   `api.js` `ingresar()`, `turno.ts` `entrar()`, ReglasDeCaptura/ServicioDeRastro y `TokenTerrenoController`. El detalle
   está en `.superpowers/minimax/geocerca/notas.md`.
5. Pasarle a dev-26 los bloques de la geocerca en `scopeDespachables`, `registrarRastro` y `useSalaEnVivo.ts`.
6. Carril aparte, que no es de dev-e6: `RastroPorLotesConcurrenteTest` falla de forma intermitente (MariaDB 1020) y ya
   fallaba antes.

## Notas operativas

- **Correr tests desde un worktree:** se usa `seg-test.sh` con un MariaDB propio del worktree, como hacen los carriles
  hermanos. La base de test tiene que terminar en `_test`.
- **PHPStan:** se corre con `--memory 12g`; con 3g muere por OOM en el Xeon.
- **Push:** `STRIX_GUARD_PIN=/home/cesar/.local/share/cve-2026-126714/strix-pin` y
  `GIT_SSH_COMMAND='ssh -o ServerAliveInterval=15'`.
- **DeepSeek:** sin saldo, así que los planes se sellaron sin su crítica. El de la geocerca dio un falso positivo de
  secreto, por la contraseña de una factory.
- **Revisiones de Antigravity:** en el #322 citó rutas que no existen. Las confirmaciones de Claude se hicieron completas
  contra el diff.
- **Informes de cierre:** `~/Dev/reports/muni/seguridad-graneros-panico-fuera-de-comuna.md` y
  `seguridad-graneros-aviso-proximidad.md`.
