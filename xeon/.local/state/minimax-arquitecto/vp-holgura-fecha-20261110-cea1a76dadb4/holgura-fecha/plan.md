# Plan: estabilizar el costo de `fechaEnUtcMenos`

## Diagnóstico

La base sellada es `origin/main` = `6f77dce9e9b35767677406454c5994b11aaf7bb9`.

- En `app/firestore.rules:321-325` la base construye `YYYY-MM-DD` con dos ternarios independientes para mes y día.
- `app/firestore.rules:326-327` usa `fechaEnUtcMenos()` desde `esDiaDelServidor()`.
- `app/firestore.rules:1425` aplica esa función al escribir `cupos_diarios`.
- `app/firestore.rules:355-356` ya contiene `dosDigitos()` y `fechaIso()`, que producen el mismo formato con costo constante.
- `app/tests/reglas/mutacionesPresupuesto.rules.test.js:540-585` mide la holgura S44 y exige que todos los caminos alcancen su piso.
- Con fecha falsa `2026-11-10`, el camino `venta nueva en modo tolerante...` mide `19 < 20`; con `2026-12-05` mide `20`. La diferencia la provocan las ramas de los ternarios, no el contrato funcional de la fecha.
- El worktree inspeccionado ya contiene el cambio objetivo en `app/firestore.rules:321-323`, en el commit `3de7bad`. El plan queda definido contra la base sellada para no duplicar modificaciones.

## Patrones de diseño (Refactoring Guru)

**No**. La solución es reutilizar una función existente para eliminar lógica duplicada y costo variable; no introduce una familia de objetos, una estrategia intercambiable ni una nueva abstracción de dominio.

## Cambios al plan

- Se corrige el punto `[REPETIDO]`: el primer comando registrado por `verificar.sh` debe ser `cd app && npm ci`, antes de cualquier sonda o test.
- Se corrige la prueba roja: no usar `npm run test:reglas -- <archivo>`, porque el script ya fija el comando de Firebase y produce `Too many arguments`. Usar directamente `firebase-tools emulators:exec`.
- Se conserva la semántica de aceptación: la prueba roja debe mostrar `19 < 20`, las pruebas verdes deben terminar con código `0`, y el envoltorio `verificar.sh --rojo` debe terminar con código `0`.
- Los escáneres deben usar explícitamente la base `6f77dce9e9b35767677406454c5994b11aaf7bb9`.

## Tarea 1: Reutilizar `fechaIso` en `fechaEnUtcMenos`

### Archivos

Modificar únicamente:

- `app/firestore.rules:321-323`

Usar como test existente, sin modificar:

- `app/tests/reglas/mutacionesPresupuesto.rules.test.js:540-585`

El comando `verificar.sh` generará o actualizará:

- `.superpowers/minimax/holgura-fecha/verificacion.txt`

### Qué cambiar

Conservar la firma:

```text
function fechaEnUtcMenos(horas)
```

Conservar el contrato:

- Entrada: cantidad numérica de horas.
- Operación: `request.time - duration.value(horas, 'h')`.
- Salida: cadena con regex exacta `^[0-9]{4}-[0-9]{2}-[0-9]{2}$`.
- Debe mantener los desplazamientos existentes de 3 y 4 horas usados por `esDiaDelServidor`.

Reemplazar exactamente el cuerpo de la base:

```rules
function fechaEnUtcMenos(horas) {
  let t = request.time - duration.value(horas, 'h');
  return string(t.year()) + '-' + (t.month() < 10 ? '0' : '') + string(t.month())
    + '-' + (t.day() < 10 ? '0' : '') + string(t.day());
}
```

por:

```rules
function fechaEnUtcMenos(horas) {
  return fechaIso(request.time - duration.value(horas, 'h'));
}
```

No modificar `dosDigitos`, `fechaIso`, `esDiaDelServidor`, los pisos S44 ni otras reglas. No mover funciones: el compilador de reglas resuelve `fechaIso` dentro del mismo ámbito y el código inspeccionado ya valida ese orden.

### Test TDD completo

El test existente que debe ejecutarse, sin cambios, es:

```js
describe("S44 (§2): la holgura del presupuesto de expresiones", () => {
  it("mide los caminos de escritura y dice cuál es el peor", async () => {
    const mediciones = [];
    for (const camino of CAMINOS) {
      mediciones.push(await medirHolguraDe(camino));
    }

    const peor = mediciones.reduce((a, b) => (a.holgura <= b.holgura ? a : b));
    const bajoPiso = mediciones.filter((m) => m.holgura < pisoDe(m));

    const reporte = [
      "=== HOLGURA DEL PRESUPUESTO DE 1000 EXPRESIONES (S44, §2) ===",
      "Relleno: `&& (1 == 1)` en el camino, cada vez más grande, hasta que la operación",
      "se cae por el tope. La venta medida es la del esquema entero (26 campos) y, en la",
      "venta nueva, la del esquema entero sin gestión (11 campos: sin las claves de",
      "PII, que es lo que escribe la app desde S38).",
      "",
      "La holgura se mide en el estado MÁS CARO de cada camino, no en el más barato:",
      "el día con 40 ventas, la reserva propia vigente, el techo de tarifa puesto y el",
      "interruptor de minimización encendido (con una venta sin las claves de PII, que",
      "es la única que pasa con el interruptor encendido) y la reventa de un anulado.",
      "S49 (H6): más el lote de 10 puestos con tarifa. Los estados más cargados del lote",
      "no están aquí: los corta el límite de accesos y tienen su propio registro.",
      "",
      "| camino | repeticiones que caben | piso |",
      ...mediciones.map((m) => `| ${m.nombre} | ${m.holgura} | ${pisoDe(m)} |`),
      "",
      `PEOR CAMINO: ${peor.nombre} — ${peor.holgura} repeticiones.`,
      `CRITERIO DEL ARQUITECTO: ${PISO_CRITERIO} repeticiones o más (front viejo legado: ${PISO_FRONT_VIEJO}).`,
      `CUMPLE: ${bajoPiso.length === 0 ? "sí" : `NO (${bajoPiso.map((m) => `${m.nombre}: ${m.holgura} < ${pisoDe(m)}`).join("; ")})`}.`,
      "",
      "ERROR DEL CORTE (texto exacto del emulador):",
      `${peor.corte?.error ?? ""}`,
      "",
      "=== FIN DE LA HOLGURA ===",
      "",
    ].join("\n");

    process.stdout.write(`\n${reporte}`);
    mkdirSync(CARPETA, { recursive: true });
    writeFileSync(INFORME, reporte, "utf8");

    expect(peor.corte?.error ?? "").toMatch(/1000 expressions/);
    expect(
      bajoPiso.map((m) => `${m.nombre}: ${m.holgura} < ${pisoDe(m)}`),
      "caminos bajo su piso de holgura",
    ).toEqual([]);
  }, 1800000);
});
```

### Verificación exacta

El primer comando registrado debe ser este; no ejecutar antes otra verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 'cd app && npm ci'
```

Salida esperada:

```text
### VERIFICAR inicio tarea=1 rojo=0 cmd=cd app && npm ci
...
### VERIFICAR fin tarea=1 rojo=0 exit=0
```

Si la librería no existe, comprobar primero:

```bash
test -r /tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1
```

Solo si falla, instalarla sin root:

```bash
mkdir -p /tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib
cd /tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib
apt-get download libfaketime
dpkg -x ./libfaketime_*.deb .
```

Comprobar después que la fecha falsa llega a Node:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 'cd app && env TZ=UTC LD_PRELOAD="/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1" FAKETIME="@2026-11-10 19:30:00" FAKETIME_DONT_RESET=1 node -e '\''const s=new Date().toISOString(); if (!s.startsWith("2026-11-10T19:30")) { console.error("fecha falsa no aplicada:", s); process.exit(1); } console.log(s);'\'''
```

Salida esperada: una línea que empiece por `2026-11-10T19:30`.

Antes del cambio, ejecutar la prueba roja usando directamente Firebase, no `npm run test:reglas -- archivo`:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 --rojo 'cd app && env TZ=UTC LD_PRELOAD="/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1" FAKETIME="@2026-11-10 19:30:00" FAKETIME_DONT_RESET=1 npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/mutacionesPresupuesto.rules.test.js --no-file-parallelism"'
```

Salida esperada:

```text
| venta nueva en modo tolerante (PII en la venta, con reserva, tarifa y minimización apagada) | 19 | 20 |
CUMPLE: NO (... 19 < 20 ...)
Test Files  1 failed
```

El comando interno debe terminar distinto de `0`; por eso el proceso completo de `verificar.sh --rojo` debe terminar `0`.

Después del cambio, comprobar el diff:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 'git diff --check && git diff -- app/firestore.rules'
```

Salida esperada: código `0`; el único diff debe ser el reemplazo del cuerpo de `fechaEnUtcMenos`.

Ejecutar S44 en verde con fecha de día de dos cifras:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 'cd app && env TZ=UTC LD_PRELOAD="/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1" FAKETIME="@2026-11-10 19:30:00" FAKETIME_DONT_RESET=1 npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/mutacionesPresupuesto.rules.test.js --no-file-parallelism"'
```

Salida esperada:

```text
| venta nueva en modo tolerante (PII en la venta, con reserva, tarifa y minimización apagada) | 20 | 20 |
CUMPLE: sí.
Test Files  1 passed
```

Ejecutar la misma prueba con día de una cifra:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 'cd app && env TZ=UTC LD_PRELOAD="/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1" FAKETIME="@2026-12-05 19:30:00" FAKETIME_DONT_RESET=1 npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/mutacionesPresupuesto.rules.test.js --no-file-parallelism"'
```

Salida esperada: código `0`, S44 con `CUMPLE: sí.` y la holgura del modo tolerante igual o superior a `20`.

Ejecutar las pruebas relacionadas con la fecha y el cupo:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 'cd app && env TZ=UTC LD_PRELOAD="/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1" FAKETIME="@2026-11-10 19:30:00" FAKETIME_DONT_RESET=1 npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/sondaDiaServidor.rules.test.js tests/reglas/cupoLegado.rules.test.js tests/reglas/cupoNoPierdeClaves.rules.test.js tests/reglas/cuposCodigos.rules.test.js --no-file-parallelism"'
```

Salida esperada: código `0` y todos los archivos listados en verde.

Ejecutar la suite completa de reglas:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 'cd app && env TZ=UTC LD_PRELOAD="/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1" FAKETIME="@2026-11-10 19:30:00" FAKETIME_DONT_RESET=1 npm run test:reglas'
```

Salida esperada: código `0`, todos los tests de reglas en verde y S44 con `CUMPLE: sí.`.

### Verificación final

Ejecutar cada comando por separado mediante `verificar.sh`:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha final 'cd app && npm run test:unit'
```

Esperado: código `0`, todos los tests unitarios pasan.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha final 'cd app && npm run build'
```

Esperado: código `0`, build completado.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha final 'red-team-fuzzer . --base 6f77dce9e9b35767677406454c5994b11aaf7bb9'
```

Esperado: código `0`, `0 ALTO`, `0 MEDIO`, alcance contra la base `6f77dce9e9b35767677406454c5994b11aaf7bb9`.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha final 'universal-pattern-detector --with-semgrep . --base 6f77dce9e9b35767677406454c5994b11aaf7bb9'
```

Esperado: código `0`, `0 ALTO`, `0 MEDIO`, alcance contra la misma base sellada.

### Criterios de aceptación

- La primera marca de `.superpowers/minimax/holgura-fecha/verificacion.txt` corresponde a `cd app && npm ci` y termina con `exit=0`.
- La prueba roja usa `firebase-tools emulators:exec` directamente y muestra `19 < 20`.
- La prueba roja hace que el envoltorio `verificar.sh --rojo` termine `0`.
- El cuerpo final de `fechaEnUtcMenos` coincide exactamente con el fragmento indicado.
- S44 pasa con `2026-11-10` y `2026-12-05`.
- La suite completa de reglas, los tests unitarios y el build terminan con código `0`.
- Solo cambia `app/firestore.rules`; `git diff --check` no reporta errores.
- Ambos escáneres terminan con código `0` y comparan contra la base sellada.
- El diff queda por debajo de 20 KB.

## Fuera de alcance

- Modificar `app/tests/reglas/mutacionesPresupuesto.rules.test.js`, pisos, fixtures o mensajes S44.
- Cambiar otras reglas de Firestore, expresiones, límites, zonas horarias o formatos de fecha.
- Modificar `app/firebase.test.json`, `package.json`, lockfiles, funciones, frontend o documentación funcional.
- Leer, imprimir, resumir o restaurar secretos, `.env`, certificados, llaves o archivos SOPS.
- Cambiar ramas no relacionadas, hacer push, abrir PR, fusionar, desplegar o enviar notificaciones externas.
- Usar `npm run test:reglas -- <archivo>` para pruebas selectivas.

PLAN_LISTO
# Plan: estabilizar el costo de `fechaEnUtcMenos`

## Diagnóstico

La base sellada es `origin/main` = `6f77dce9e9b35767677406454c5994b11aaf7bb9`.

- En `app/firestore.rules:321-325` la base construye `YYYY-MM-DD` con dos ternarios independientes para mes y día.
- `app/firestore.rules:326-327` usa `fechaEnUtcMenos()` desde `esDiaDelServidor()`.
- `app/firestore.rules:1425` aplica esa función al escribir `cupos_diarios`.
- `app/firestore.rules:355-356` ya contiene `dosDigitos()` y `fechaIso()`, que producen el mismo formato con costo constante.
- `app/tests/reglas/mutacionesPresupuesto.rules.test.js:540-585` mide la holgura S44 y exige que todos los caminos alcancen su piso.
- Con fecha falsa `2026-11-10`, el camino `venta nueva en modo tolerante...` mide `19 < 20`; con `2026-12-05` mide `20`. La diferencia la provocan las ramas de los ternarios, no el contrato funcional de la fecha.
- El worktree inspeccionado ya contiene el cambio objetivo en `app/firestore.rules:321-323`, en el commit `3de7bad`. El plan queda definido contra la base sellada para no duplicar modificaciones.

## Patrones de diseño (Refactoring Guru)

**No**. La solución es reutilizar una función existente para eliminar lógica duplicada y costo variable; no introduce una familia de objetos, una estrategia intercambiable ni una nueva abstracción de dominio.

## Cambios al plan

- Se corrige el punto `[REPETIDO]`: el primer comando registrado por `verificar.sh` debe ser `cd app && npm ci`, antes de cualquier sonda o test.
- Se corrige la prueba roja: no usar `npm run test:reglas -- <archivo>`, porque el script ya fija el comando de Firebase y produce `Too many arguments`. Usar directamente `firebase-tools emulators:exec`.
- Se conserva la semántica de aceptación: la prueba roja debe mostrar `19 < 20`, las pruebas verdes deben terminar con código `0`, y el envoltorio `verificar.sh --rojo` debe terminar con código `0`.
- Los escáneres deben usar explícitamente la base `6f77dce9e9b35767677406454c5994b11aaf7bb9`.

## Tarea 1: Reutilizar `fechaIso` en `fechaEnUtcMenos`

### Archivos

Modificar únicamente:

- `app/firestore.rules:321-323`

Usar como test existente, sin modificar:

- `app/tests/reglas/mutacionesPresupuesto.rules.test.js:540-585`

El comando `verificar.sh` generará o actualizará:

- `.superpowers/minimax/holgura-fecha/verificacion.txt`

### Qué cambiar

Conservar la firma:

```text
function fechaEnUtcMenos(horas)
```

Conservar el contrato:

- Entrada: cantidad numérica de horas.
- Operación: `request.time - duration.value(horas, 'h')`.
- Salida: cadena con regex exacta `^[0-9]{4}-[0-9]{2}-[0-9]{2}$`.
- Debe mantener los desplazamientos existentes de 3 y 4 horas usados por `esDiaDelServidor`.

Reemplazar exactamente el cuerpo de la base:

```rules
function fechaEnUtcMenos(horas) {
  let t = request.time - duration.value(horas, 'h');
  return string(t.year()) + '-' + (t.month() < 10 ? '0' : '') + string(t.month())
    + '-' + (t.day() < 10 ? '0' : '') + string(t.day());
}
```

por:

```rules
function fechaEnUtcMenos(horas) {
  return fechaIso(request.time - duration.value(horas, 'h'));
}
```

No modificar `dosDigitos`, `fechaIso`, `esDiaDelServidor`, los pisos S44 ni otras reglas. No mover funciones: el compilador de reglas resuelve `fechaIso` dentro del mismo ámbito y el código inspeccionado ya valida ese orden.

### Test TDD completo

El test existente que debe ejecutarse, sin cambios, es:

```js
describe("S44 (§2): la holgura del presupuesto de expresiones", () => {
  it("mide los caminos de escritura y dice cuál es el peor", async () => {
    const mediciones = [];
    for (const camino of CAMINOS) {
      mediciones.push(await medirHolguraDe(camino));
    }

    const peor = mediciones.reduce((a, b) => (a.holgura <= b.holgura ? a : b));
    const bajoPiso = mediciones.filter((m) => m.holgura < pisoDe(m));

    const reporte = [
      "=== HOLGURA DEL PRESUPUESTO DE 1000 EXPRESIONES (S44, §2) ===",
      "Relleno: `&& (1 == 1)` en el camino, cada vez más grande, hasta que la operación",
      "se cae por el tope. La venta medida es la del esquema entero (26 campos) y, en la",
      "venta nueva, la del esquema entero sin gestión (11 campos: sin las claves de",
      "PII, que es lo que escribe la app desde S38).",
      "",
      "La holgura se mide en el estado MÁS CARO de cada camino, no en el más barato:",
      "el día con 40 ventas, la reserva propia vigente, el techo de tarifa puesto y el",
      "interruptor de minimización encendido (con una venta sin las claves de PII, que",
      "es la única que pasa con el interruptor encendido) y la reventa de un anulado.",
      "S49 (H6): más el lote de 10 puestos con tarifa. Los estados más cargados del lote",
      "no están aquí: los corta el límite de accesos y tienen su propio registro.",
      "",
      "| camino | repeticiones que caben | piso |",
      ...mediciones.map((m) => `| ${m.nombre} | ${m.holgura} | ${pisoDe(m)} |`),
      "",
      `PEOR CAMINO: ${peor.nombre} — ${peor.holgura} repeticiones.`,
      `CRITERIO DEL ARQUITECTO: ${PISO_CRITERIO} repeticiones o más (front viejo legado: ${PISO_FRONT_VIEJO}).`,
      `CUMPLE: ${bajoPiso.length === 0 ? "sí" : `NO (${bajoPiso.map((m) => `${m.nombre}: ${m.holgura} < ${pisoDe(m)}`).join("; ")})`}.`,
      "",
      "ERROR DEL CORTE (texto exacto del emulador):",
      `${peor.corte?.error ?? ""}`,
      "",
      "=== FIN DE LA HOLGURA ===",
      "",
    ].join("\n");

    process.stdout.write(`\n${reporte}`);
    mkdirSync(CARPETA, { recursive: true });
    writeFileSync(INFORME, reporte, "utf8");

    expect(peor.corte?.error ?? "").toMatch(/1000 expressions/);
    expect(
      bajoPiso.map((m) => `${m.nombre}: ${m.holgura} < ${pisoDe(m)}`),
      "caminos bajo su piso de holgura",
    ).toEqual([]);
  }, 1800000);
});
```

### Verificación exacta

El primer comando registrado debe ser este; no ejecutar antes otra verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 'cd app && npm ci'
```

Salida esperada:

```text
### VERIFICAR inicio tarea=1 rojo=0 cmd=cd app && npm ci
...
### VERIFICAR fin tarea=1 rojo=0 exit=0
```

Si la librería no existe, comprobar primero:

```bash
test -r /tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1
```

Solo si falla, instalarla sin root:

```bash
mkdir -p /tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib
cd /tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib
apt-get download libfaketime
dpkg -x ./libfaketime_*.deb .
```

Comprobar después que la fecha falsa llega a Node:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 'cd app && env TZ=UTC LD_PRELOAD="/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1" FAKETIME="@2026-11-10 19:30:00" FAKETIME_DONT_RESET=1 node -e '\''const s=new Date().toISOString(); if (!s.startsWith("2026-11-10T19:30")) { console.error("fecha falsa no aplicada:", s); process.exit(1); } console.log(s);'\'''
```

Salida esperada: una línea que empiece por `2026-11-10T19:30`.

Antes del cambio, ejecutar la prueba roja usando directamente Firebase, no `npm run test:reglas -- archivo`:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 --rojo 'cd app && env TZ=UTC LD_PRELOAD="/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1" FAKETIME="@2026-11-10 19:30:00" FAKETIME_DONT_RESET=1 npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/mutacionesPresupuesto.rules.test.js --no-file-parallelism"'
```

Salida esperada:

```text
| venta nueva en modo tolerante (PII en la venta, con reserva, tarifa y minimización apagada) | 19 | 20 |
CUMPLE: NO (... 19 < 20 ...)
Test Files  1 failed
```

El comando interno debe terminar distinto de `0`; por eso el proceso completo de `verificar.sh --rojo` debe terminar `0`.

Después del cambio, comprobar el diff:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 'git diff --check && git diff -- app/firestore.rules'
```

Salida esperada: código `0`; el único diff debe ser el reemplazo del cuerpo de `fechaEnUtcMenos`.

Ejecutar S44 en verde con fecha de día de dos cifras:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 'cd app && env TZ=UTC LD_PRELOAD="/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1" FAKETIME="@2026-11-10 19:30:00" FAKETIME_DONT_RESET=1 npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/mutacionesPresupuesto.rules.test.js --no-file-parallelism"'
```

Salida esperada:

```text
| venta nueva en modo tolerante (PII en la venta, con reserva, tarifa y minimización apagada) | 20 | 20 |
CUMPLE: sí.
Test Files  1 passed
```

Ejecutar la misma prueba con día de una cifra:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 'cd app && env TZ=UTC LD_PRELOAD="/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1" FAKETIME="@2026-12-05 19:30:00" FAKETIME_DONT_RESET=1 npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/mutacionesPresupuesto.rules.test.js --no-file-parallelism"'
```

Salida esperada: código `0`, S44 con `CUMPLE: sí.` y la holgura del modo tolerante igual o superior a `20`.

Ejecutar las pruebas relacionadas con la fecha y el cupo:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 'cd app && env TZ=UTC LD_PRELOAD="/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1" FAKETIME="@2026-11-10 19:30:00" FAKETIME_DONT_RESET=1 npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/sondaDiaServidor.rules.test.js tests/reglas/cupoLegado.rules.test.js tests/reglas/cupoNoPierdeClaves.rules.test.js tests/reglas/cuposCodigos.rules.test.js --no-file-parallelism"'
```

Salida esperada: código `0` y todos los archivos listados en verde.

Ejecutar la suite completa de reglas:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha 1 'cd app && env TZ=UTC LD_PRELOAD="/tmp/claude-1000/-home-cesar-Dev/d9007b5f-9323-439f-946a-f80028602530/scratchpad/ftlib/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1" FAKETIME="@2026-11-10 19:30:00" FAKETIME_DONT_RESET=1 npm run test:reglas'
```

Salida esperada: código `0`, todos los tests de reglas en verde y S44 con `CUMPLE: sí.`.

### Verificación final

Ejecutar cada comando por separado mediante `verificar.sh`:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha final 'cd app && npm run test:unit'
```

Esperado: código `0`, todos los tests unitarios pasan.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha final 'cd app && npm run build'
```

Esperado: código `0`, build completado.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha final 'red-team-fuzzer . --base 6f77dce9e9b35767677406454c5994b11aaf7bb9'
```

Esperado: código `0`, `0 ALTO`, `0 MEDIO`, alcance contra la base `6f77dce9e9b35767677406454c5994b11aaf7bb9`.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh holgura-fecha final 'universal-pattern-detector --with-semgrep . --base 6f77dce9e9b35767677406454c5994b11aaf7bb9'
```

Esperado: código `0`, `0 ALTO`, `0 MEDIO`, alcance contra la misma base sellada.

### Criterios de aceptación

- La primera marca de `.superpowers/minimax/holgura-fecha/verificacion.txt` corresponde a `cd app && npm ci` y termina con `exit=0`.
- La prueba roja usa `firebase-tools emulators:exec` directamente y muestra `19 < 20`.
- La prueba roja hace que el envoltorio `verificar.sh --rojo` termine `0`.
- El cuerpo final de `fechaEnUtcMenos` coincide exactamente con el fragmento indicado.
- S44 pasa con `2026-11-10` y `2026-12-05`.
- La suite completa de reglas, los tests unitarios y el build terminan con código `0`.
- Solo cambia `app/firestore.rules`; `git diff --check` no reporta errores.
- Ambos escáneres terminan con código `0` y comparan contra la base sellada.
- El diff queda por debajo de 20 KB.

## Fuera de alcance

- Modificar `app/tests/reglas/mutacionesPresupuesto.rules.test.js`, pisos, fixtures o mensajes S44.
- Cambiar otras reglas de Firestore, expresiones, límites, zonas horarias o formatos de fecha.
- Modificar `app/firebase.test.json`, `package.json`, lockfiles, funciones, frontend o documentación funcional.
- Leer, imprimir, resumir o restaurar secretos, `.env`, certificados, llaves o archivos SOPS.
- Cambiar ramas no relacionadas, hacer push, abrir PR, fusionar, desplegar o enviar notificaciones externas.
- Usar `npm run test:reglas -- <archivo>` para pruebas selectivas.

PLAN_LISTO

## Nota de sellado (2026-12-11): por qué este plan se sella con `ARQ_CRITICA_PLAN=0`

Este plan se sella sin la crítica automática de la cadena, con el porqué escrito aquí, porque
ninguna casa disponible hoy pudo criticarlo:

1. **La cadena de críticos (`copilot → deepseek → opus`) no respondió.** `copilot` y `deepseek`
   quedaron omitidos por la compuerta de datos de cliente: este plan no trae el marcador exacto
   `## Datos de cliente: no`, así que los críticos externos no se habilitan (falla cerrada) y solo
   queda `opus`; y `opus` se omitió porque esta sesión es MiniMax (`ANTHROPIC_BASE_URL` apunta a
   MiniMax y el crítico de Claude no se invoca desde una sesión MiniMax). Registro en
   `<estado>/holgura-fecha/consultas.log`: `criticar copilot datos-cliente`,
   `criticar deepseek datos-cliente`, `criticar opus sesion-minimax`; `critico-plan.txt: ninguno`.
2. **Antigravity directo (la otra casa que corresponde en muni: cuentas 1 y 2, bajo
   `flock ~/.cache/agy1.turno`, con `--model gemini-4-neon-high` explícito) tampoco pudo
   responder**: las dos cuentas devolvieron `RESOURCE_EXHAUSTED (code 429): Individual quota
   reached` (reinicio en ~57 h). Queda el registro literal de los dos intentos, con su causa, en
   `.superpowers/minimax/holgura-fecha/critica-otra-casa.md`.
3. **La crítica de la ronda anterior de este mismo carril** (`.superpowers/minimax/holgura-fecha/
   critica-plan.md`) no tenía objeciones bloqueantes: `CRITICA: OK`.

Sellar con `ARQ_CRITICA_PLAN=0` no saltea la revisión del cambio: `revisar` sigue corriendo contra
la base sellada `6f77dce9e9b35767677406454c5994b11aaf7bb9` y es la que juzga el diff y la
evidencia de las verificaciones.
