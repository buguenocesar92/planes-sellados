# Crítica post-arquitecto de tres planes sellados en zona sensible (2026-12-01)

Rol: crítico de solo lectura. Contrasté cada plan con el código real (commit base o árbol del worktree) y recalculé
a mano, con aritmética entera y redondeo mitad hacia arriba, todos los valores esperados del POS. No ejecuté docker ni
modelos. Una sonda del checker de workflows sobre fixtures temporales fue denegada por permisos, así que esos hallazgos
salen de leer el awk y el grep línea por línea (se indica en cada caso).

---

## 1. hefesto-pos `pos-paridad-nucleo` (aritmética de dinero; el constructor está corriendo)

**CRITICA: OBJECIONES**

Lo que está bien (verificado):
- El fixture: `git show a62d497a:core-rs/vectores/v1/venta.json` da sha256 `b2b84d05…08d0`, igual al del plan.
- Todos los esperados numéricos del plan son correctos:
  - `allocate(100,[452,1485,3])` da `[23,77,0]`; presupuestos `[429,1408,3]`; suma 1840.
  - Línea b por partes: 469, 939 y 1408, o sea diferencias 469/470/469.
  - `429·175/350` = 214,5, que redondea a 215.
  - Empate `[1,1]` con descuento 1 da `[1,0]`; `allocate(10,[3,3,3,3])` da `[3,3,2,2]`.
  - Costos ponderados: `801150/700` = 1144,5 → 1145; `258900/200` = 1294,5 → 1295; `700350/700` = 1000,5 → 1001;
    1550; y el caso del denominador 0 da 700.
  - Las tres afirmaciones de «el flotante daba» (1144/1294/1000) las confirmé con node.
  - El `sample` existente (`tests/advanced.test.mjs:26`) queda en `[2,5]`, presupuestos `[8,15]`, suma 23.
  - Los asserts de integración de devoluciones (`:18`, `:20`, `:23`) siguen dando 1500, 750 y 431 con el reparto nuevo.
- Los 40 casos de `prorrateo` y los 12 de `porcion` que caben en `number` coinciden con mayor resto, empate al índice
  menor y half-up. Lo comprobé con una implementación de referencia en Python.
- Los conteos dan justo el piso: `linea` 15 (piso 15), `porcion` 8 (piso 8) y `prorrateo` 32 (piso 20).

Objeciones:

1. **Referencias archivo:línea corridas en una línea.** `lineRefund` está en `lib/advanced.ts:11`, no en `:10`.
   `receivePurchase` está en `:24`, no en `:23` (`:23` es `purchase`). Arreglo: corregir a `:11` y `:24` en el
   diagnóstico, en la Tarea 2 y en la Tarea 3. Si no, el constructor puede editar la acción `purchase`.

2. **La especificación de `allocate` contradice el vector.** El plan (línea 63) dice que lanza `no_weights` «con una lista
   vacía o con pesos que suman 0». Pero el vector exige `allocate(0,[])` → `[]` y `allocate(0,[0,0])` → `[0,0]`.
   Arreglo: «`no_weights` solo si total > 0 y Σpesos = 0 (incluida la lista vacía); con total 0 devuelve ceros del mismo
   largo. Orden de validación: `negative_amount`, luego `no_weights`, luego `exceeds_weights`». El caso «peso
   negativo» (`1,[10,-1]`) exige revisar los negativos antes que la suma.

3. **La especificación de `portion` está incompleta.** Solo menciona `negative_amount` y `overflow`. El vector exige
   también:
   - `portion(100,0,0)` → 0;
   - `portion(100,1,0)` → `no_weights`;
   - parte > total → `exceeds_weights`.

   Arreglo: escribir las cinco reglas en la línea 59-61, en ese orden de precedencia.

4. **Hueco: los tests no obligan a usar BigInt.** Todos los casos del vector que caben en `number` también pasan con
   una implementación en coma flotante (`t*w/S` < 2^53). La regla «sin Math.round sobre productos» no se verifica.
   Arreglo: agregar a la Tarea 1 dos casos que encontré y verifiqué contra BigInt y Python:
   ```js
   assert.equal(portion(9007199254658815, 516, 897), 5181398902345539) // el flotante da …538
   assert.deepEqual(allocate(13552500000000, [28033000000000, 7585000000000, 45697000000000]),
     [4672166666667, 1264166666667, 7616166666666]) // el flotante desempata mal: …666, …667
   ```

5. **Hueco: la Tarea 3 se cumple sin conectar `weightedCost`.** Los cinco asserts llaman a `weightedCost` directo. Nada
   prueba que `receivePurchase` lo use. El assert existente (stock 48 a 1050 + 12 a 1550 = 1150) también pasa con el
   flotante. Arreglo: un test de integración vía `act`. Fijar el producto con stock 0,35 y costo 999 (`stocktake` a
   0.35 y `product` con cost 999), comprar 0,35 a 1290 y recibir. Asserts: `cost === 1145` y `stock === 0.7`.

6. **Falta un caso de seguridad en `weightedCost`: stock negativo con denominador positivo.** Ejemplo: stock -0,9 a
   1000 más 1,0 a 10 da `(-900000+10000)/100` = **-8900**, un costo negativo. El plan solo cubre denominador ≤ 0. La
   venta impide stock negativo (`lib/pos.ts:194`, `p.stock>=q`), pero un estado heredado o Odoo podrían traerlo.
   Arreglo: «si `stockMilli <= 0`, devolver `unitCost`», con el test `weightedCost(-900,1000,1000,10) === 10`. Definir
   además que el resultado nunca es negativo.

7. **Ambigüedad en la Tarea 2: «antes del `console.log` final».** El test tiene dos `console.log` (`:27` y `:29`).
   Arreglo: «agregar después de la línea 28 (`stocktake`) y antes del `console.log` de `:29`». No hay choque de nombres
   (`v`, `empate`, `parcial` están libres).

8. **Nota de alcance (no bloquea).** Una venta con una devolución parcial hecha con el algoritmo viejo y la siguiente con
   el nuevo puede reembolsar ±1 peso respecto del presupuesto de la línea. La causa es que
   `total = new(prev+qty) - new(prev)` mientras `old(prev)` ya se pagó. La guarda `total<=paid-already` lo acota.
   Arreglo: declararlo en «Fuera de alcance» junto a «recalcular históricas».

9. **Menor.** En `linea`, los casos con `error` usan `assert.throws(f, c.nombre)`: el segundo argumento string es solo
   el mensaje, así que no se verifica el código de error. Como `lineTotal` no cambia, alcanza con documentarlo.

---

## 2. ci-xeon `poda-6h` (podador que hace `docker stop`)

Estado: las Tareas 1–3 ya están commiteadas (`1b6ca8f`, `5be3f1e`, `1e8658b`). La Tarea 4 está en curso (bats
modificado). Las referencias de línea del plan coinciden con `d3b2772` (`:29`, `:42-43`, `:86-118`, `:140`, `:142`,
`:154`, bats `:23-24`, `:25-41`, `:45`).

**CRITICA: OBJECIONES**

1. **CRÍTICO: la lista protegida real no protege nada.** `/home/cesar/Dev/infra/stopped_test_containers.list` tiene
   formato **`nombre id`** (lo dice su cabecera: «Formato: nombre id», p. ej. `webauthn-pw-redis 1ee27c2d…`).
   `xeon-limpieza.sh:46` también la documenta así. La Tarea 3 pide que «el resto [de la línea] es un nombre exacto», y
   el código ya commiteado (`podar-contenedores.sh:61-65`) guarda la línea entera como clave. Ningún contenedor se
   llama `webauthn-pw-redis 1ee27c…`, así que las 36 bases quedan sin protección. El test T3 pasa porque su fixture
   tiene una sola columna. Arreglo:
   - tomar solo el primer campo (`read -r nombre _ <<< "$linea"`), y opcionalmente también proteger por id;
   - agregar al test T3 una línea con el formato real, `webauthn-pw-redis 1ee27c2d5c2d…`, más el assert de que no recibe
     `docker stop`.

   Esto se corrige ahora, en ronda, sobre el commit `1e8658b`.

2. **Un label o un bind puede falsificar registros y hacer detener un contenedor arbitrario.** El `inspect` concatena
   valores con `|` y separa registros por línea. Los riesgos:
   - Un valor de `working_dir`, `xeon.dueno`, `xeon.entidad` o de la fuente de un bind (un directorio puede llamarse
     con `\n`) que traiga un salto de línea crea un registro nuevo con nombre, `StartedAt`, dir y `AutoRemove=false` a
     elección. Así se puede detener cualquier contenedor de producción que no esté en `PODA_CONSERVAR_ERE`, porque el
     único filtro del nombre es la regex de caracteres (`:171`).
   - Un `|` dentro de `working_dir` corre los campos: `x|y|false` deja `autoremove=false` en un contenedor `--rm`, lo
     detiene y lo borra.

   El problema ya existía con un campo, pero el plan suma tres campos controlados por quien lanza el contenedor, y
   choca con su propia regla «Ningún valor de label llega a un comando». Arreglo:
   - emitir los campos derivados de labels y mounts con `{{printf "%q" …}}`, que escapa los saltos de línea;
   - usar el separador `{{"\x1f"}}` con `IFS=$'\x1f'`;
   - anteponer `{{.Id}}` y exigir que cada registro traiga un id de `docker ps -q` sin repetir, y que el número de
     registros sea igual al número de ids. Si no, `error` y `exit 1` sin detener nada (falla cerrado);
   - tests: un label con `\n` que inyecta `plane-db|…|false` (debe salir ≠ 0 sin ningún `docker stop`) y un
     `working_dir` con `|false` en un `--rm` (debe dar `AVISO autoremove` o conservarse).

3. **Las rutas de dueño con `/` final, con `//` o que son la raíz de los worktrees rompen la detección de sesión.**
   `sesion_viva` compara `cwd == dir` o `cwd == dir/*`. Con `D=/home/cesar/ai-worktrees/` el patrón queda `…//*`, no
   casa con ningún cwd y el contenedor se ve muerto. `raiz_worktree` además produce un prefijo vacío. La regex de
   validez de la Tarea 4 acepta `//` y el `/` final. Arreglo:
   - normalizar (quitar `/` finales y colapsar `//`) antes de validar;
   - tratar como inválido (`AVISO dueno-invalido`) un dueño igual a `…/ai-worktrees` o `…/.worktrees` sin componente
     siguiente;
   - tests para ambos casos.

4. **`raiz_worktree` y la búsqueda en binds ignoran `/.wt/`, que sí está en `PODA_WT_ERE`.** Un compose en
   `/x/.wt/foo/docker` con la sesión en `/x/.wt/foo` se ve muerto. Arreglo: los marcadores de `raiz_worktree` y de
   `dueno_de` son exactamente los de `PODA_WT_ERE` (`/.worktrees/`, `/.wt/`, `/ai-worktrees/`), más un test con `.wt`.

5. **El corte de 6 h se aplica también a dueños que no son worktree.** Un checkout principal renombrado o movido (pasó
   con KraftDo→Hefesto) bajo `~/Dev/personal/…` da entidad `hefesto` y `dueno-borrado`, y se detiene a las 6 h en vez
   de 24 h. Arreglo en 3f: aplicar `PODA_HORAS_DUENO` solo si `D` casa con `PODA_WT_ERE`; un `D` inexistente que no es
   worktree sigue con `PODA_HORAS`. Test: `$D/personal/renombrado` inexistente a 7 h se conserva y a 25 h se detiene.

6. **La señal de vida es débil y las 6 h la multiplican por cuatro.** Una sesión que maneja un worktree desde otro cwd
   no aparece en `/proc`: por ejemplo un agente en `~/Dev` que usa `docker compose -f ~/ai-worktrees/x/…`, subagentes
   con rutas absolutas o un `bwrap` que reubica el cwd. Esa sesión se ve muerta. El plan descarta
   `claude-session.lock` porque «exige `git rev-parse`», y esa premisa es falsa. En un worktree, `$R/.git` es un
   archivo `gitdir: <ruta>`; el common dir sale de leer `<gitdir>/commondir`, sin ejecutar git, así que no hay riesgo
   de `core.fsmonitor`. Arreglo mínimo:
   - en 3b, considerar vivo también el dueño cuyo `<gitdir>/index` o `<gitdir>/HEAD` tenga mtime menor que
     `PODA_HORAS_DUENO`;
   - o que exista `<commondir>/claude-session.lock`;
   - leer solo con `[[ -f ]]`, `read` y `stat`, validando las rutas con la misma regex;
   - tests de ambos casos.

7. **El problema diagnosticado de `seg-redis-*` sin dueño queda abierto.** Un `docker run --name seg-redis-x` sin label,
   sin compose y sin bind a un worktree sigue cayendo por nombre a las 24 h aunque haya sesión viva (diagnóstico líneas
   24-26). La Tarea 4 solo lo arregla cuando hay label. Arreglo: decirlo explícitamente en «Fuera de alcance»; depende
   de inyectar `xeon.dueno`.

8. **Faltan guardas de regresión.**
   - Entidad conocida (`xeon.entidad=hefesto`) con `D` = checkout principal existente bajo `$D/personal`, a 48 h:
     debe conservarse, porque 3c va antes que 3e/3f.
   - Dueño vivo con nombre en `PODA_TEST_ERE` **y sin entidad**, a 48 h: se conserva.

   Arreglo: agregar ambos tests.

9. **El test T4 de la ruta literal `/home/cesar/ai-worktrees/seg-x` no es hermético y no prueba el camino de
   producción.** Con `HOME` falso esa ruta no casa con `PODA_WT_ERE`, así que en el test es «no worktree» y en
   producción es worktree. Como 3b va primero el resultado coincide, pero si alguien reordena el test no lo detecta.
   Arreglo: agregar una variante con `HOME=$BATS_TEST_TMPDIR/home` y la misma ruta relativa bajo `$AI`, a 30 h y con
   entidad muni.

10. **Menor (rendimiento).** `sesion_viva` recorre todo `/proc` dos veces por contenedor (para D y para R). Con más de
    100 contenedores y unos 1000 procesos son unas 200 mil lecturas en bash. Arreglo opcional: una sola instantánea
    de cwd y cmdline al comienzo.

11. **Despliegue.** Ya está en «Fuera de alcance» que la primera corrida real es `--seco`. Hay que exigir que esa salida
    la revise el arquitecto, y que incluya `AVISO`, antes de habilitar el timer. La Tarea 1 empieza a detener stacks
    de `~/ai-worktrees` que hoy sobreviven, y César abre URLs del Xeon por reenvío de VS Code.

---

## 3. hefesto-scaffold `workflows-timeout` (checker de política de CI; ya construido)

Referencias verificadas sobre `a62d497a`: `supply-chain.yml:29`, `preview.yml:31`, `gateway-imagen.yml:30`,
`desplegar.yml:29-31`, `migrar.yml:28`, los presets `:32` y `:18`, y `WorkflowDeDespliegueTest.php:165`. Todas
coinciden. La revisión de Codex (`revision-1.md`) es correcta en sus tres puntos; abajo van esos puntos y otros
nuevos.

**CRITICA: OBJECIONES**

1. **(Codex 1, confirmado.)** `check-workflow-policy.sh:80` corta desde la primera `}`, así que el concurrency raíz en
   flujo `{ group: x, cancel-in-progress: ${{ github.event_name == 'pull_request' }} }` queda truncado y se rechaza.
   Además, en bloque, `cancel-in-progress: "${{ … }}"` (entre comillas, YAML válido) también se rechaza (`:84` no quita
   comillas), y `true` con espacios finales igual. Arreglo:
   - en ambas ramas del awk: `if (match(v, /^"?\$\{\{[^}]*\}\}"?/)) v = substr(v, RSTART, RLENGTH)`, luego quitar las
     comillas envolventes y los espacios finales;
   - tests positivos: flujo con expresión, bloque con expresión entre comillas y `true` con espacios finales.

2. **(Codex 2, confirmado y ampliado) El job en forma de flujo falla abierto por dos lados.**
   - `:68`: el regex sin ancla acepta `timeout-minutes: 5,` dentro de `env: {…}`, de un `run: "…"` o de
     `max-timeout-minutes`.
   - `:69` (hallazgo nuevo, leído del awk): `(^|[{,][[:space:]]*)uses:` casa con el `{ uses:` de un **step**
     (`steps: [{ uses: actions/checkout@… }]`). El job queda como reutilizable y **exento** de timeout sin tener
     ninguno.

   Arreglo más simple y que falla cerrado: rechazar todo job en forma de flujo con
   `FALLO: … tiene un job sin timeout-minutes válido (entero 1..60): <job> (forma de flujo no soportada)`. Conserva el
   texto que espera el test existente de `flujo`. El scaffold no usa jobs en flujo. Tests negativos: el flujo con step
   `uses:` y el flujo con `timeout-minutes` dentro de `env`.

3. **Falla abierto cuando la heurística no reconoce los jobs.** El awk solo entra con `/^jobs:[[:space:]]*$/` y solo ve
   ids a 2 espacios sin comillas. Según el awk, estos casos salen 0 sin revisar ningún job:
   - `jobs: # comentario`;
   - jobs indentados a 4 espacios (YAML válido);
   - ids entre comillas (`  "build":`).

   Esto importa porque el checker se propaga a repos hijos con otro estilo. Arreglo:
   - aceptar `^jobs:[[:space:]]*(#.*)?$`;
   - si el archivo tiene `jobs:` y el awk no encontró ningún id a 2 espacios, emitir
     `FALLO: … no se pudieron leer los jobs (sangría estándar requerida)`;
   - tests de los tres casos.

4. **La regla 3 es una lista negra de un solo literal.** `:102` busca solo `cancel-in-progress:[[:space:]]*true`. Un
   despliegue con `${{ true }}`, `${{ github.event_name == 'push' }}` (que cancela justo los despliegues de main) o
   `"true"` pasa. Arreglo: en workflows de despliegue, **todo** valor de `cancel-in-progress:` en cualquier nivel debe
   ser `false` o la expresión exacta de pull_request (tras quitar comillas y comentarios); cualquier otro valor es
   FALLO. Tests negativos con `${{ true }}` y con `${{ github.event_name == 'push' }}`, y el caso a nivel de job que
   pidió Codex 3.

5. **La detección del trigger `pull_request` falla abierto con `'on':`, `"on":` o `true:`.** Son las formas que se
   usan por el problema de YAML 1.1 (`on` se lee como booleano). Con una lista en flujo no hay ningún `^  pull_request:`
   que la salve. Arreglo: anclar con `^["']?on["']?:`, y un test con `'on': [pull_request]` sin concurrency que debe
   salir 1.

6. **La clasificación de despliegue no reconoce nombres en español de publicación.** Un `cd.yml` con
   `name: Publicar en producción` y `cancel-in-progress: true` pasa. Arreglo: sumar `publicar|producci[oó]n|release`
   a la regex de `name:` (`:51`); `base-images.yml` sigue fuera de alcance como dice el plan. Test con ese nombre.

7. **(Codex 3.)** Falta el positivo «job en flujo con timeout válido». Si se adopta el arreglo 2, ese caso pasa a ser
   un negativo documentado, y hay que actualizar la documentación (`docs/CI-CD-SUPPLY-CHAIN.md`, salvedad de la
   sangría) para decir que la forma de flujo no se admite en jobs.

8. **Menor.** Los comandos de aceptación de T2 y T4 comparan contra `origin/develop`; si develop avanza y toca esos
   archivos, dan rojo falso. Arreglo: comparar contra la base fija `a62d497a`.

---

## Resumen de veredictos

| Plan | Veredicto | Lo más grave |
|---|---|---|
| pos-paridad-nucleo | OBJECIONES | Números correctos. La especificación de `allocate`/`portion` contradice el vector; los tests no obligan a BigInt (agregar 2 casos que rompen el flotante); falta integrar `weightedCost` en `receivePurchase` con un test; stock negativo da costo negativo; líneas `:10`/`:23` corridas. |
| poda-6h | OBJECIONES | **La lista protegida real tiene formato `nombre id` y la Tarea 3 (ya commiteada) no protege ninguna de las 36 bases.** Un salto de línea o un `|` en labels o binds falsifica registros y permite detener cualquier contenedor o saltarse AutoRemove. Rutas con `/` final o `.wt` se ven muertas. 6 h también para checkouts principales renombrados. |
| workflows-timeout | OBJECIONES | Confirmo los 3 puntos de Codex. Además: en un job en flujo, el `uses:` de un step lo exime del timeout; los jobs que la heurística no reconoce pasan en silencio; la regla de despliegue solo bloquea el literal `true` (`${{ true }}` pasa); `'on':` evade la regla 2. |
