# Estado de dev-c9 (antes dev-6a) al pausar el 6-dic-2026, hasta el 10-dic

Detenido todo lo propio: el reintento automático de MiniMax (viña e imprenta) y la espera del Controller del scaffold. No
quedan agentes ni constructores de este chat corriendo. No se construyó nada: MiniMax sin saldo (rc=6).

## Cerrado
- **Bugs del encargo** (los tres ya estaban corregidos en develop, cada uno con su test):
  - parqueadero, cobro de salida: 3010b03. Ya publicado en main (PR #2, merge 55e2edf9, CI y CodeQL en verde).
  - ferretería, venta de mostrador: 13f910e.
  - panadería, doble suma del lote: 53c278b.
- Ninguna de las tres tiene isla: no se despliegan.
- **Rojos de decisión de negocio** de ferretería (unidad base por familia) y panadería (receta vacía rinde 0): los lleva
  dev-24 [5b7a5b], en los worktrees `ferreteria-unidad-familia` y `panaderia-receta-vacia`.
- **Viña:** se creó la rama `develop` desde main (7a9e23b4), por orden de dev-8e.

## Pendiente al retomar (10-dic, con MiniMax y Codex)
| Slug | Worktree / rama | Estado | Siguiente paso |
|---|---|---|---|
| cierre-ci-vina | ~/ai-worktrees/cierre-vina · feature/ci-vina | SELLADO, base 7a9e23b. El worktree conserva cambios sin commitear de la sesión anterior; el plan dice retomarlos | `minimax-construye.sh cierre-ci-vina`, revisar, push, PR a develop, `ci-github.sh`, plan -r2 si la suite remota sale roja |
| imprenta-suite-real | ~/ai-worktrees/imprenta-suite-real · bugfix/suite-real-imprenta | SELLADO, base 7ce54896 | construir, push, PR a develop, pegar el log del job api en `ci-log.txt` para la Tarea 4 |

- **Ambos planes:**
  - crítica de Opus (los otros críticos no estaban disponibles), con sus 11 objeciones incorporadas;
  - sellados con `ARQ_CRITICA_PLAN=0` y la sección «Sellado».
- **Al sellar de nuevo:** `ARQ_CRITICOS=copilot,deepseek,opus`, nunca gemini.

## Zona sensible (espera a Codex)
- **Paso 2, `AuthorizesRequests` en el Controller base:**
  - De las 27 hefesto-app-*, 22 ya lo tienen.
  - imprenta y viña llaman `$this->authorize` en 8 y 6 controladores, así que toda acción con permiso da 500.
  - almacén, ferretería y parqueadero no lo usan.
  - Esperar el fix de dev-da en el scaffold y propagarlo.
- **Hallazgo de FK entre empresas** (imprenta, migraciones `000006:61-64` y `000014:68,90`): `pedidos.cliente_id` es una FK simple y la RLS no la cubre. Lo lleva dev-da en el scaffold y el generador, con un barrido de las 27 apps. La propagación por app vuelve a este chat cuando dev-da tenga la lista.

## Worktrees huérfanos sin tocar
- `~/ai-worktrees/cierre-imprenta`: superado, porque main ya tiene su cierre-ci. Tiene cambios sin commitear.
- `~/ai-worktrees/hefesto-app-almacen`: superado, porque main ya tiene su cierre-ci. Tiene cambios sin commitear.

Ninguno se borró. Conviene que el coordinador decida si se podan.

## Avisos enviados
- **A dev-74:** `sellar` sin `ARQ_CRITICOS` lanza agy/Gemini (`criticos.sh:36`). Lo corté con TaskStop.

## Actualización (6-dic, después de la pausa)
- dev-24 avisa que los 4 rojos de ferretería y panadería ya están en main y verdes: ferretería 6a2cf59, panadería 8bcb1d5. No lo verifiqué con ci-github.sh. Ya no usa ramas en esas apps.

## 7-dic: pausa confirmada
- **Planes sin escribir todavía:** el contrato de isla (parqueadero como plantilla, luego ferretería y panadería; datos de dev-71: uid 2113/2114/2115, puertos 18015/16/17, subredes 10.210.13-15.0/24) y la propagación de AuthorizesRequests (scaffold #248, 0b4644e4). Quedan para el 10-dic: zona sensible y sin crítico de otra casa disponible.
- **ESTADO.md** dejado en cierre-ci-vina e imprenta-suite-real.
- **Incidente:** el 6-dic ~14:05 llamé agy por la copia del arnés: un `sellar` sin ARQ_CRITICOS. Lo corté a los ~10 minutos.
