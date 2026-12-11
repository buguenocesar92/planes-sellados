# Plan sonda-ritmo: separar límite de ritmo, límite de plan y falta de saldo en MiniMax

Worktree: `/home/cesar/ai-worktrees/config-claude-sonda-ritmo`. Rama: `feature/sonda-ritmo`, sacada de `main` en 48b9783.
Construido como arreglo urgente por pedido de los coordinadores (1-dic). Este plan se escribe después de construir para
que la revisión independiente tenga una especificación contra la cual juzgar el commit 111f6e8.

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/minimax-cuentas.sh:106` (en 48b9783) clasifica TODO HTTP 429, y todo
  cuerpo con «token plan», como `sin_saldo`. Los límites de ritmo («Token Plan rate limit reached (2062)», «rate limit
  exceeded(TPM) (1039)») enfriaban la cuenta 30 min, de forma GLOBAL para todas las sesiones.
- `elegir_cuenta` devolvía rc 6 tanto si faltaba saldo como si todas las cuentas estaban enfriadas, y los lanzadores
  leían el 6 como falta de saldo y pasaban a Claude, contra la orden vigente (ante ritmo se espera, no se cae a Claude).
- `minimax-construye.sh` no veía el bucle de reintentos que hace la propia CLI: un constructor estuvo 90 min reintentando
  un 2056 hasta que lo cortaron a mano. Las salidas no dejaban motivo en el log.
- Respuestas reales: principal HTTP 429 status_code 2056; cuenta2 HTTP 402 status_code 1008.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una clasificación con orden fijo y un manejo de códigos de salida.

## Reglas para el constructor

- Solo este worktree. Nada de docker, red real, keys reales, `.env`, `~/.config-claude` (instalación viva) ni sus hooks.
- Prohibido `pkill -f`; matar solo el grupo propio. Commit con `git commit --only`, sin atribución a IA.

## Tarea 1: sonda, elección de cuenta, constructor y cadena

**Criterios de aceptación:**
1. `sondear_cuenta` imprime exactamente uno de `ok | sin_saldo | limite_plan | limite_ritmo | error` y sale 0. Los
   códigos explícitos van antes que las palabras: 1008, HTTP 402 o «insufficient balance» → `sin_saldo`; (2056) o
   «usage limit» → `limite_plan` (aunque el cuerpo traiga `rate_limit_error`); (2062), (1039), «rate limit» u otro 429 →
   `limite_ritmo`; 200 sin error → `ok`; lo demás → `error`. Escribe a stderr una línea
   `minimax-sonda: cuenta=… http=… status_code=… clase=…` sin la key y con el mensaje redactado (≤120 caracteres).
2. `elegir_cuenta`: `sin_saldo` y `limite_plan` enfrían la cuenta con claves distintas que recuerdan la causa;
   `limite_ritmo` nunca enfría y reintenta la misma cuenta con las esperas de `MINIMAX_RITMO_ESPERAS` (por omisión
   «15 30 60»). `MINIMAX_IGNORAR_ENFRIAMIENTO=1` sondea aunque haya enfriamiento. Salidas: 0 ok; 7 si alguna cuenta está
   solo en ritmo (prioridad); 8 si ninguna tiene saldo y alguna está en límite de plan; 6 si todas están sin saldo; 1 si
   hay errores o no hay cuentas. Cada salida tiene un mensaje distinto.
3. `minimax-construye.sh`: el constructor corre como grupo propio (`setsid`). Se vigila la salida en vivo: ante la
   primera línea con (2056)/«usage limit reached» o (1008)/«insufficient balance» se corta SOLO ese grupo (TERM, KILL a los
   10 s) sin reintentar MiniMax. Ante ritmo no se corta y, si el constructor falla con la sonda en ritmo, se relanza la
   misma cuenta hasta `MINIMAX_RITMO_REINTENTOS` (4). Toda salida posterior a crear `$LOG` deja
   `minimax-construye: fin rc=<n> motivo=<texto> cuenta=<nombre>` en `$LOG` y en stderr.
   `MINIMAX_RESPALDO_CLAUDE=1` por omisión (decisión del coordinador, 1-dic: no depender de que cada lanzador implemente
   la regla de roles de César; un carril parado sería un fallo silencioso): ante 6 u 8 cae en la misma corrida a
   `claude -p` con sonnet o haiku (otro modelo: rc 2). Nunca ante el 7 ni si el plan sellado contiene
   «## Datos de cliente: sí»: ahí sale con su código. Con `=0` sale con 6 u 8 y el respaldo lo decide el lanzador.
4. `proveedores.sh`: en la cadena de revisores, un rc 7 u 8 de MiniMax salta al siguiente proveedor sin enfriar al
   proveedor `minimax`.
5. `SKILL.md` documenta clases, códigos 6/7/8 y variables nuevas.

**Verificación:**
- `bash $S/verificar.sh sonda-ritmo final 'bats skills/minimax-con-arquitecto-claude/tests/ && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/minimax-cuentas.sh skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh skills/minimax-con-arquitecto-claude/scripts/proveedores.sh'` sale 0.

## Fuera de alcance

- stream-json, trap de señales, ledger, auditoría y máscara de Docker: plan `arnes-endurecido`.
- La prohibición del respaldo por `zonas-sensibles.txt` antes de construir (no hay diff todavía).

PLAN_LISTO
