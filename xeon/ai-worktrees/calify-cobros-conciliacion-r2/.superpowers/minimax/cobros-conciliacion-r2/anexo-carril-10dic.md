# Anexo del carril — cobros-conciliacion-r2 (10-dic-2026)

Worktree: `/home/cesar/ai-worktrees/calify-cobros-conciliacion-r2`
Rama: `bugfix/claude-cobros-conciliacion-r2` · HEAD `629dc07` · base sellada `6ea5f7e`

## 1. Qué se encontró al abrir el carril

El slug `cobros-conciliacion-r2` estaba en ronda 2 con `revision-2.md` = **CAMBIOS** (6 ítems).
Los seis ítems **ya estaban aplicados y commiteados** en la rama por la ronda anterior de este
mismo carril, con el mensaje literal del plan y `git commit --only`:

- `abd9111` — «fix(cobros): la acción de devolución sin añadidos y la prueba lee la descripción del modal» (ítems 2 y 3)
- `629dc07` — «fix(cobros): reversada y anulada son rechazos definitivos y el contador de cerradas no cuenta huérfanas en cola» (ítems 1 y 6)

No hubo que escribir código ni commits nuevos: **sin cambios**.

## 2. Comprobación propia de los seis ítems (comando → salida real)

Sobre el árbol, en el worktree (rutas absolutas: el hook de shell bloquea rutas relativas bajo `app/` y `tests/`):

| Ítem | Comprobación | Resultado |
|---|---|---|
| 2 | `grep -cE "modalContent\|extraAttributes\|HtmlString" …/ViewBillingOrder.php` | `0` → sin añadidos |
| 2 | `grep -c "use Illuminate\\Support\\HtmlString;" …/ViewBillingOrder.php` | `0` → import fuera |
| 3 | `grep -c "/\*\*" …/ViewBillingOrder.php` | `2` → docblock de clase + uno solo de `getHeaderActions` |
| 3 | `grep -c "modalDescription" …/ViewBillingOrder.php` | `1` → la descripción sigue en `:37` |
| 2 | `grep -n "assertActionExists\|mountAction" …/BillingOrderResourceTest.php` | aserción en `:396`, `mountAction` en `:397` (antes) |
| 2 | `grep -c "assertSee(.ya se devolvió fuera del sistema" …/BillingOrderResourceTest.php` | `0` → aserción vieja fuera |
| 2 | `grep -c "^use Filament\\\\Actions\\\\Action;" …/BillingOrderResourceTest.php` | `1` → import presente |
| 1 | `test "$(grep -A1 '^- Devolución pendiente:' CHANGELOG.md \| grep -c REVERSED)" -eq 1` | `exit 0` |
| 1 | `CHANGELOG.md:16` dentro de «Sin publicar», justo después de `:15` | correcto, 1 línea agregada, 0 borradas |
| 6 | `git log -1 --format=%s 629dc07` | mensaje literal del plan |

## 3. Bloqueo técnico del slug r2 (con causa, medido)

```
bash verificar.sh cobros-conciliacion-r2 4 '~/bin/carga-segura r2-4 -- … test-aislado.sh …'
→ exit 65
verificar.sh: bloque abierto en verificacion.txt (línea 18681: ### VERIFICAR inicio tarea=4 rojo=0 cmd=…):
  la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero.
```

`comprobar-entrega.sh` sobre el slug r2 (lectura, sin gastar modelo) devuelve `exit 1` con cinco motivos:

1. «Verificación interrumpida (tarea 4)» — el bloque abierto de la línea 18681.
2. «Verificación en rojo (tarea 4, exit 2)» — la corrida anterior a la corrección (la aserción iba después de `mountAction`).
3. y 4. dos `grep` de prechequeo re-registrados por el arquitecto sin la barra escapada (`|` en vez de `\|`): salen 1 y quedan como pares distintos.
5. «Tarea 4 sin verificación en verde».

Causa: `verificacion.txt` es de solo anexar y `verificar.sh` **se niega a anexar encima de un bloque abierto**; cerrarlo a mano está prohibido («no se maquilla la evidencia»). Por diseño, la salida que prescribe la propia herramienta es «rehaz con un slug r2 y evidencia desde cero». El slug r2 no puede volver a revisarse ni con `ARQ_COMPUERTA_ENTREGA=0`: la evidencia que el revisor leería muestra la tarea 4 en rojo y la verificación final de r2 nunca se registró.

## 4. Dónde quedó el carril (slug con evidencia válida)

El carril se rehízo en el slug `cobros-conciliacion-r4` (mismo worktree, misma rama, mismos dos commits), que es la salida prescrita por la herramienta:

- Plan sellado, evidencia fresca: 23 bloques `### VERIFICAR`, 23 `fin`, ninguno abierto; espejo `verificacion.espejo` idéntico byte a byte.
- `comprobar-entrega.sh` sobre r4 → **exit 0** (sin motivos).
- Revisión ronda 2 con `ARQUITECTO_CADENA=claude` (Claude Opus, cadena sin Copilot/Codex por cuota) y `ARQ_REPLAN_AUTO=0` (para no reescribir el plan sellado):
  `revision-2.md` del slug r4 → **VEREDICTO: APROBADO**. «ARQUITECTO: claude (opus)», salida del script `0`.
- El revisor anota: «Cobros es zona sensible. Esta aprobación es provisional hasta que la confirme otra casa, y la PR no se fusiona antes de eso.» El slug no queda en la cola de provisional (`pendientes.tsv` no lo tiene): con Claude la aprobación es final para el script.
- Verificación final (cola de `.superpowers/minimax/cobros-conciliacion-r4/verificacion.txt`):

```
### VERIFICAR inicio tarea=final rojo=0 cmd=bash …/ci-github.sh --repo Hefesto-spa/calify-fit-api
success	CI listo	…/runs/48631245961/job/149459246689
success	Construir y revisar la imagen	…/runs/48631245790/job/149455461479
success	Pint + Pest	…/runs/48631245961/job/149455462364
success	Playwright E2E	…/runs/48631245961/job/149455461851
success	Política de workflows	…/runs/48631246249/job/149455461986
success	SBOM CycloneDX	…/runs/48631246249/job/149455461340
success	Secretos (gitleaks)	…/runs/48631245961/job/149455462181
success	Trivy (vulnerabilidades)	…/runs/48631245961/job/149455462219
ci-github: Hefesto-spa/calify-fit-api@629dc07: 10 checks, 10 verdes, 0 no verdes, 0 pendientes
### VERIFICAR fin tarea=final rojo=0 exit=0
```

## 5. Qué no se hizo (por contrato)

- No se editó `~/.local/state/minimax-arquitecto/**` (ni `plan.md`, ni `revision-N.md`, ni `base.txt`): es el estado sellado.
- No se editó `verificacion.txt` a mano; solo `verificar.sh` escribió evidencia.
- No hubo `push`, `PR` ni `merge`. No se tocó `.github/`, `tools/`, migraciones ni `composer.*`.
- No se usó Docker ni se inspeccionaron contenedores ajenos.
- El `bloqueo.md` del slug r2 se conserva: describe el estado real de la evidencia de r2.
