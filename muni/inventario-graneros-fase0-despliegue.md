# inventario-graneros — Fase 0 del primer despliegue (carril inv-fase0-despliegue)

Fecha: 2026-12-01. Rama `bugfix/dev-68-fase0-despliegue`, empujada a `graneros` (muni-graneros/inventario-graneros)
en **`467cdbb`**. Worktree `~/ai-worktrees/inv-fase0-despliegue`. PR **no abierta** (la bloquea un hook): título y
cuerpo propuestos abajo.

## Veredicto

**APROBADO definitivo** (ronda 7).

| Ronda | Revisor | Resultado |
|---|---|---|
| 1-2 | Codex | CAMBIOS, después APROBADO-PROVISIONAL (zona sensible) |
| 3 | Opus (confirmación) | CAMBIOS: guía de proxies (nombre de la red, IP de Caddy) y errata en desplegar.yml |
| 4-5 | compuerta mecánica | CAMBIOS: «verificación interrumpida (tarea 10)» |
| 6 | Gemini (gemini-4-neon-high) | APROBADO-PROVISIONAL |
| 7 | Claude Opus (confirmar) | **APROBADO**, la cola queda vacía |

Corrección de la ronda 3: commit `467cdbb`. La red se busca por sufijo (`docker network ls -q --filter
name=inventario-graneros_network`), porque el prefijo es la carpeta del checkout (`repo_…`). `TRUSTED_PROXIES` se
confirma con la dirección de origen que ve el contenedor de la app ante una petición a `/up` de Caddy, y nunca con la
IP del registro de Caddy. Hay dos tests nuevos que lo bloquean.

### Nota sobre la compuerta (rondas 4-5)

La detención de los relevos que corrían en Fable dejó en `verificacion.txt` dos líneas `### VERIFICAR inicio tarea=10`
sin su `fin` (líneas ~4245 y ~10382). `comprobar-entrega.sh` marca para siempre todo `inicio` sin `fin`. Con la regla
del 1-dic (verificacion.txt es de solo anexar), esas líneas no se pueden corregir. Los dos motivos eran solo esos: lo
comprobé corriendo `comprobar-entrega.sh` a mano. La misma orden de la tarea 10 se volvió a correr completa y salió con
exit 0 (98 pasados). Por eso la ronda 6 se corrió con el interruptor documentado `ARQ_COMPUERTA_ENTREGA=0`, sin editar
el archivo. Los dos revisores de modelo vieron las líneas huérfanas y las dieron por no bloqueantes.
**Mejora pendiente de la skill:** que la regla 2 de la compuerta ignore un `inicio` huérfano cuando, más adelante,
el mismo par (tarea, cmd) tiene un bloque completo.

## Evidencia (verificacion.txt)

- Las tareas 1 a 11 tienen su rojo y su verde registrados. Tarea 10 (orden literal del plan): 98 pasados, exit 0.
- Suite completa en contenedor: 2312 pasados, 61 saltados, 0 fallidos. PHPStan sin errores. Pint al día. bats 1..9 ok.
- `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`: 0 hallazgos.
- Bloque final del arquitecto, que Opus pidió en la ronda 7: repetí en host los comandos de las tareas 2, 3 y 4, con
  los tests de bash sin saltarse. Los tres salieron con exit 0 (72 pasados más 1 saltado en el combinado).

## Observaciones que no bloquean (para un PR aparte o para el release)

1. `app/Support/Seguridad/ArranqueDeProduccion.php:200-201`: el docblock de `problemasDeLosTopes()` es impreciso y
   trae la errata «attaque».
2. `.github/workflows/desplegar.yml`, comentario del ACL de Redis: con rootless, el gid 1000 del contenedor no es el
   grupo de la isla. Funciona igual; lo impreciso es solo el comentario.
3. **Decisión para César: la tarea 6 («segundo factor sin Telegram ni WhatsApp»)** se planificó antes de que el
   veto se revocara el 1-dic («todos los canales en Hefesto y muni»). Antes de fusionar, confirmar si este candado se
   mantiene en inventario o se revierte en otro PR.
4. Al integrar en `develop` hay un conflicto, solo en `CHANGELOG.md` (develop avanzó 17 commits desde la base
   `26d35e5`). Se resuelve en la PR.

## PR propuesta (no abierta)

**Título:** `fix(despliegue): fase 0 del primer despliegue de inventario a la isla pública`

**Base:** `develop` · **Rama:** `bugfix/dev-68-fase0-despliegue`

**Cuerpo:**

```markdown
## Qué resuelve

Con lo que hay en `develop`, el repo no se puede desplegar: los archivos de despliegue son los del scaffold, sin
adaptar a la isla municipal. Esta PR es la Fase 0 del plan del primer despliegue: el repo queda listo para el
servidor, y además cierra los hallazgos altos de la auditoría de seguridad previa.

## Cambios

- **Compose de producción** sin herencia del de desarrollo: worker con su entrypoint de producción, imagen del OCR,
  límites y redes propias (H2, H5, H6, H7, H14).
- **Workflow de despliegue**: entra a ghcr, publica también la imagen del OCR, materializa los secretos desde
  `secretos-graneros` (`.env` y `.env.host`) y genera el ACL de Redis (H1, H3, H4, H5).
- **Respaldo previo** al despliegue con `mariadb-dump` (H8).
- El aprovisionamiento **no siembra** el mapeo recinto→dirección (H9).
- **Segundo factor** solo por canales propios, con candado por rol y por superficie (H10).
- **El arranque en producción falla** si las cookies, los topes de intentos o `TRUSTED_PROXIES` no están sanos
  (H11, H12, A1). Nunca imprime los valores.
- La telemetría responde **413** a un cuerpo demasiado grande (H13).
- **README de despliegue** para la isla pública (rootless, runner de usuario) y plantilla de Caddy con el registro
  redactado. Guía para obtener `TRUSTED_PROXIES` sin adivinar (H4, H9, H15).
- El job de despliegue pasa por el environment `produccion` y el runner tiene candado. El primer administrador se
  crea con terminal interactiva (A2, M3).

## Verificación

- Suite completa: 2312 pasados, 0 fallidos. PHPStan nivel 8 sin errores. Pint al día. bats 1..9 ok.
- Escáneres estáticos (`red-team-fuzzer`, `universal-pattern-detector --with-semgrep`) sin hallazgos.
- Revisión: Codex, Gemini y Claude Opus; aprobación definitiva en la ronda 7.

## Antes de fusionar

- Resolver el conflicto de `CHANGELOG.md` con `develop`.
- Confirmar si el candado del segundo factor (sin Telegram ni WhatsApp) se mantiene, después de la decisión del 1-dic.
- `RUTA_DESPLIEGUE` sigue **sin definir** hasta que el runner de la isla esté en línea. Si se define antes, el job
  queda en cola y bloquea el grupo.
```

## Pendiente del despliegue (fuera de este carril)

Detalle en `inventario-graneros-primer-despliegue-plan.md`. Resumen de lo que falta después de fusionar:

1. CI verde en la punta de `develop` con esta PR adentro (G1) y decidir qué PR abiertas entran al release (G2).
2. Isla en el VPS: usuario `app-inventario` rootless, `linger`, Docker de usuario, llaves de despliegue de solo lectura
   (repo y `secretos-graneros`), puerto de loopback libre (V2) y runner de usuario con la etiqueta `despliegue`.
3. Secretos: `inventario/produccion.enc.env` en `secretos-graneros`, con la llave age de la isla en `.sops.yaml`;
   variables obligatorias según README; `TRUSTED_PROXIES` con la puerta de enlace o la subred de la red del compose,
   vista desde el contenedor app.
4. GitHub: environment `produccion`, variables `RUTA_DESPLIEGUE`, `URL_SALUD`, `RUTA_SECRETOS` y
   `APLICAR_MIGRACIONES` (estas solo con el runner ya en línea).
5. DNS (nombre definitivo, decisión de César) y bloque de Caddy desde la plantilla, con `caddy validate` antes de
   recargar.
6. Release `develop` → `main` (gitflow) y primer despliegue; crear el administrador con `-it`.
