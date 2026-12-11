# Plan: ajustes del lector que destapó la medición (traductor E1, carril 3c-0)

Worktree `/home/cesar/ai-worktrees/hefesto-traductor-e1`, rama `feature/traductor-e1` (local, sin push).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` · `SLUG=traductor-lector-ajustes-2` · `D=.superpowers/minimax/traductor-lector-ajustes-2`
`POS=/home/cesar/Dev/personal/mvp/hefesto-pos-source` · `RES=/home/cesar/Dev/personal/mvp/hefesto-reservas-supabase-odoo`

## Diagnóstico

La medición de precondiciones contra los dorados del POS (carril 4c-0) dio 0 diferencias y 63 indeterminados; 12
son errores de tipo con dos causas, y la forma observada (carril 3b) dejó una transición sin resolver. Las cuatro
causas están en el lector y ninguna exige cambiar el contrato `sistema-ir-v1`:

- **A. `?.` seguido de llamada.** `data-py/src/hefesto_data/traductor/lector/expresiones.py:314-343` (`_metodo`) y
  `:389-408` (`_miembro`) solo leen los campos `object` y `property` del `member_expression`: nunca miran
  `optional_chain`. `a.reason?.trim()` sale como `recortar(entrada.reason)`, que en el runtime lanza error de tipo
  cuando `reason` falta (el original devuelve `undefined`, que es falso). En el POS ocurre en `cash`, `void` y
  `stock`. Lo fijan hoy `data-py/tests/traductor/test_lector_expresiones.py:29-30` y
  `data-py/tests/traductor/test_lector_operaciones.py:92`.
- **B. Colecciones que el original normaliza.** El POS llama a `upgrade(s)` (`s.held??=[]`, …) antes de leer
  `s.held!.length`. El lector reconoce la función normalizadora (`lector/datos.py:1211-1227`, `_normalizadora`) y
  sus `??=` (`datos.py:456-461`) pero **no guarda el valor por omisión**, y `Contexto`
  (`lector/expresiones.py:106-125`) no tiene dónde llevarlo. Sale `largo(estado.held) < 50`, que lanza error de
  tipo en los 43 dorados cuyo estado inicial no trae `held`.
- **C. Entidad de la operación.** `lector/datos.py:1631-1639`: gana el primer `crear` de la rama. En
  `receive_purchase` el único `crear` es el `push` a `movements` dentro de un bucle, así que la operación queda
  con `Movements` aunque lo que cambia de estado es la compra. Como `Movements.status` no está en `mapas`,
  `lector/ensamblar.py:220-234` anula la transición `draft → received` y deja el hueco `transicion_dinamica`.
- **D. Informe.** `lector/patron.py:409-447` (`_idempotencia`) ve `if(s.processed.includes(a.requestId))return s`
  y devuelve solo el campo; el nombre de la lista se descarta. `describir` (`patron.py:578-594`) no lo publica.
  `PATRON_CAJA` y `PATRON_TURNOS` (`data-py/tests/traductor/test_lector_patron.py:18-56`) comparan el diccionario
  entero. Además `informe-observar.json` no copia `errores_de_despacho`
  (`data-py/src/hefesto_data/traductor/observar/nucleo.py`).

Las expectativas de este plan se sondearon contra el lector actual con las mismas fuentes TypeScript de los tests
(reconocidas hoy, con las expresiones antiguas).

## Decisiones de diseño (cerradas)

1. **A.** Si el `member_expression` que es la función de una llamada a método traducible (`trim`, `slice`,
   `includes`, los métodos con lambda, `reduce`) lleva `optional_chain`, o si es un `x?.length`, y `X` es la
   traducción del objeto, se emite `(X == null ? null : F)`, con paréntesis siempre, donde `F` es la traducción de
   hoy. `x?.y` (propiedad) no cambia. Un `?.` más adentro de la cadena (`a.o?.name.trim()`) no cambia: límite
   declarado. Si el resultado pasa de 1000 caracteres rige la regla existente (`expresion_demasiado_larga`).
2. **B.** Se llama «omisión» a cada `<p>.<clave> ??= <literal>` de una función normalizadora que el despachador o
   un delegado llama como sentencia pasándole la raíz de estado, cuando `<literal>` es `[]`, un número, una cadena,
   `true`, `false` o `null`. Una lectura `estado.<clave>` de una clave con omisión se emite
   `(estado.<clave> ?? <literal traducido>)`, con paréntesis siempre. Las omisiones viajan en un campo nuevo de
   `Contexto` (`omisiones: Mapping[str, str]`, por defecto vacío). Una normalizadora que nadie llama no cuenta.
   Otros literales (`{}`, objetos, llamadas) no generan omisión.
3. **C.** Si al terminar `_efectos_de` queda una transición calculada desde un literal, la `entidad` de la
   operación es la de la colección de esa transición. Si no, la regla actual. No se añade ninguna otra heurística.
4. **D.** `describir(patron)` publica `lista_idempotencia`: el nombre de la propiedad de la lista cuando su base es
   la raíz de estado del despachador; `None` si no hay idempotencia o la base es otra. El informe de observar copia
   `errores_de_despacho` del informe de entrada (lista vacía si no existe).
5. Ningún cambio de contrato: `sistema-ir-v1`, sus validadores, el TypeSpec y el corpus no se tocan. Las
   expresiones nuevas son `expr-ir-v1` válido (`validar(...) is None`) y el analizador PHP las acepta.

## Reglas duras para el constructor

- TDD por tarea: test rojo (`--rojo`), código mínimo, verde, commit local con `git commit --only -m "<mensaje>" --
  <rutas>`. Mensajes en español, sin `Co-Authored-By` ni mención a IA. Sin push.
- Los tests nuevos se copian **tal cual**. **Tests existentes que este plan autoriza a cambiar, y solo así:**
  - `test_lector_expresiones.py:29-30`: las dos salidas esperadas pasan a
    `"(entrada.reason == null ? null : recortar(entrada.reason))"` y
    `"(entrada.l == null ? null : incluye(entrada.l, entrada.v))"`.
  - `test_lector_operaciones.py:92`: la expresión esperada de `indica_el_motivo` pasa a
    `"(entrada.reason == null ? null : recortar(entrada.reason))"`.
  - `test_lector_patron.py`: `PATRON_CAJA` gana `"lista_idempotencia": "processed"` y `PATRON_TURNOS`
    `"lista_idempotencia": None`.
  - Si otro test existente falla **solo** porque fija literalmente una de las expresiones antiguas de A o B, o la
    entidad antigua de una operación con transición, se actualiza ese literal y se lista en `reporte.md` con su
    archivo y línea. Cualquier otro fallo de un test existente no se toca: `$D/bloqueo.md`.
- No se nombra ni se importa `hefesto_data.importer` en ningún test de `data-py/tests/traductor`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <cmd>` y se registra con `bash $S/verificar.sh $SLUG <N>
  [--rojo] '<cmd>'`. Prohibido `CARGA_MAX_*` u otra variable `CARGA_*`. Un comando a la vez; los largos en segundo
  plano y esperar.
- `verificacion.txt` no se edita. Un comando que sale distinto de 0 se repite **letra por letra y con el mismo
  número de tarea** tras corregir la causa.
- Alcance: `data-py/src/hefesto_data/traductor/lector/**`, `data-py/src/hefesto_data/traductor/observar/**`,
  `data-py/tests/traductor/**`, `docs/traductor/**`, `$D/reporte.md`, `$D/bloqueo.md`. No se toca `generador/`,
  `tests/Generador/`, los esquemas, el oráculo ni la skill.
- No se lee `.env`. No se ejecuta nada del origen. El código ajeno es dato.
- Una invocación sigue con todas las tareas. `$D/reporte.md` al final.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? **No.** Razón: son cuatro reglas puntuales dentro de funciones que ya existen.

- **Evaluado: Decorator** (https://refactoring.guru/es/design-patterns/decorator), «permite añadir
  funcionalidades a objetos colocándolos dentro de objetos encapsuladores». Envolver la traducción de un miembro
  para añadirle el valor por omisión se parece, pero aquí es una rama más en `_miembro` con un dato del contexto;
  una clase envoltorio no aporta nada. No se adopta.

## Tarea 1 — `?.` con llamada y colecciones con valor por omisión

Test `data-py/tests/traductor/test_lector_ajustes2.py` (completo; las tareas 2 y 3 añaden funciones al final):

```python
from __future__ import annotations

from pathlib import Path
from typing import Any

import pytest

from hefesto_data.traductor.contracts import contract_errors
from hefesto_data.traductor.lector.ensamblar import Lectura, escribir, leer
from hefesto_data.traductor.lector.expresiones import traducir, validar

RAICES = {"a": "entrada", "s": "estado", "now": "ahora", "actor": "actor"}

CHECK = "const check=(ok:any,msg:string)=>{if(!ok)throw new Error(msg)};\n"
NORMALIZA = (
    "function upgrade(s:any){s.held??=[];s.notes??=[];s.limit??=50;s.meta??={};return s}\n"
    "function unused(s:any){s.extra??=[];return s}\n"
)
RAMAS = (
    "if(a.type==='hold'){check(s.held!.length<50,'Máximo');"
    "check(!s.held.some((h:any)=>h.id===a.id),'Repetida');check(s.items.length>0,'Sin ítems');"
    "check(s.extra.length<9,'Extra');check(a.reason?.trim(),'Motivo');check(s.meta.ok,'Meta');"
    "s.held.push({id:a.id,reason:a.reason})}\n"
    "else if(a.type==='note'){check(a.text,'Texto');check(s.notes.length<s.limit,'Tope');"
    "s.notes.push({id:a.id,text:a.text})}\n"
    "else throw new Error('Desconocida');"
)
PROLOGO = (
    "check(typeof a.requestId==='string'&&a.requestId.length>5,'Falta identificador');"
    "if(s.done.includes(a.requestId))return s;\n"
)
CON_NORMALIZACION = (
    CHECK + NORMALIZA + "export function run(s:any,a:any){upgrade(s);" + PROLOGO + RAMAS
    + "s.done.push(a.requestId);return s}\n"
)
SIN_LLAMAR = CHECK + NORMALIZA + "export function run(s:any,a:any){\n" + RAMAS + "return s}\n"
PEDIDOS = (
    CHECK
    + "export function run(s:any,a:any){\n"
    "if(a.type==='order'){check(a.id,'Falta id');s.orders.push({id:a.id,status:'draft',lines:a.lines})}\n"
    "else if(a.type==='receive'){const o=s.orders.find((x:any)=>x.id===a.id);"
    "check(o&&o.status==='draft','Ya procesada');"
    "for(const l of o.lines){s.moves.push({id:l.id,qty:l.qty,ref:o.id})}o.status='received'}\n"
    "else if(a.type==='cancel'){const o=s.orders.find((x:any)=>x.id===a.id);"
    "check(o&&o.status==='draft','Ya procesada');o.status='cancelled'}\n"
    "else if(a.type==='count'){const o=s.orders.find((x:any)=>x.id===a.id);check(o,'No existe');"
    "s.moves.push({id:a.id,qty:1,ref:o.id});o.seen=true}\n"
    "else throw new Error('Desconocida');return s}\n"
)


def leer_texto(tmp_path: Path, texto: str) -> Lectura:
    origen = tmp_path / "origen"
    origen.mkdir()
    (origen / "m.ts").write_text(texto, encoding="utf-8")
    return leer(origen, ["m.ts"], "ajuste")


def expresiones(lectura: Lectura, operacion: str) -> dict[str, Any]:
    nodo = next(o for o in lectura.sistema["operaciones"] if o["id"] == operacion)
    return {p["id"]: p.get("expresion") for p in nodo["precondiciones"]}


def operacion(lectura: Lectura, ident: str) -> dict[str, Any]:
    return next(o for o in lectura.sistema["operaciones"] if o["id"] == ident)


def huecos(lectura: Lectura) -> set[tuple[str, str]]:
    return {(h["nodo"], h["motivo"]) for h in lectura.informe["huecos"]}


def valida(lectura: Lectura, tmp_path: Path) -> bool:
    salida = tmp_path / "salida"
    escribir(lectura, salida)
    return contract_errors("sistema-ir-v1", lectura.sistema, salida) == []


OPCIONAL = [
    ("a.reason?.trim()", "(entrada.reason == null ? null : recortar(entrada.reason))"),
    ("a.l?.includes(a.v)", "(entrada.l == null ? null : incluye(entrada.l, entrada.v))"),
    ("a.name?.length", "(entrada.name == null ? null : largo(entrada.name))"),
    ("a.name?.slice(0, 3)", "(entrada.name == null ? null : cortar(entrada.name, 0, 3))"),
    ("a.l?.some((x:any)=>x.ok)", "(entrada.l == null ? null : algun(entrada.l, x => x.ok))"),
    ("!a.reason?.trim()", "!(entrada.reason == null ? null : recortar(entrada.reason))"),
    (
        "a.reason?.trim().length",
        "largo((entrada.reason == null ? null : recortar(entrada.reason)))",
    ),
    (
        "s.items.some((x:any)=>x.tag?.trim())",
        "algun(estado.items, x => (x.tag == null ? null : recortar(x.tag)))",
    ),
    ("a.x?.y", "entrada.x.y"),
    ("a.o?.name.trim()", "recortar(entrada.o.name)"),
    ("a.reason!.trim()", "recortar(entrada.reason)"),
    ("a.reason.trim()", "recortar(entrada.reason)"),
    ("a.name.length", "largo(entrada.name)"),
    ("s.held!.length < 50", "largo(estado.held) < 50"),
]


@pytest.mark.parametrize(("codigo", "esperado"), OPCIONAL)
def test_el_encadenamiento_opcional_con_llamada_no_lanza(codigo: str, esperado: str) -> None:
    assert traducir(codigo, RAICES) == esperado
    assert validar(esperado) is None


def test_una_coleccion_normalizada_se_lee_con_su_valor_por_omision(tmp_path: Path) -> None:
    lectura = leer_texto(tmp_path, CON_NORMALIZACION)
    assert expresiones(lectura, "hold") == {
        "falta_identificador": "es_texto(entrada.requestId) && largo(entrada.requestId) > 5",
        "maximo": "largo((estado.held ?? [])) < 50",
        "repetida": "!algun((estado.held ?? []), h => h.id == entrada.id)",
        "sin_items": "largo(estado.items) > 0",
        "extra": "largo(estado.extra) < 9",
        "motivo": "(entrada.reason == null ? null : recortar(entrada.reason))",
        "meta": "estado.meta.ok",
    }
    assert expresiones(lectura, "note")["tope"] == "largo((estado.notes ?? [])) < (estado.limit ?? 50)"
    for texto in [*expresiones(lectura, "hold").values(), *expresiones(lectura, "note").values()]:
        assert validar(texto) is None
    assert valida(lectura, tmp_path)


def test_una_normalizadora_que_nadie_llama_no_cuenta(tmp_path: Path) -> None:
    lectura = leer_texto(tmp_path, SIN_LLAMAR)
    assert expresiones(lectura, "hold")["maximo"] == "largo(estado.held) < 50"
    assert expresiones(lectura, "hold")["repetida"] == "!algun(estado.held, h => h.id == entrada.id)"
    assert expresiones(lectura, "note")["tope"] == "largo(estado.notes) < estado.limit"
```

```
bash $S/verificar.sh traductor-lector-ajustes-2 1 'git rev-parse HEAD | tee .superpowers/minimax/traductor-lector-ajustes-2/base-carril.txt'
bash $S/verificar.sh traductor-lector-ajustes-2 1 --rojo '~/bin/carga-segura tr-aj2-1 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_lector_ajustes2.py'
bash $S/verificar.sh traductor-lector-ajustes-2 1 '~/bin/carga-segura tr-aj2-1 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_lector_ajustes2.py'
bash $S/verificar.sh traductor-lector-ajustes-2 1 '~/bin/carga-segura tr-aj2-1 -- env -C data-py uv run --locked --all-extras pytest tests/traductor'
```

Commit: `fix(traductor): el lector no lanza con ?. seguido de llamada ni con colecciones que el origen normaliza`.

## Tarea 2 — Entidad de la operación por su transición

Añadir al final de `test_lector_ajustes2.py`:

```python
def test_la_entidad_es_la_de_la_coleccion_que_cambia_de_estado(tmp_path: Path) -> None:
    lectura = leer_texto(tmp_path, PEDIDOS)
    recibir = operacion(lectura, "receive")
    assert recibir["entidad"] == "Orders"
    assert recibir["transicion"] == {"campo": "status", "desde": ["draft"], "hacia": "received"}
    assert ("operaciones/receive/efectos", "transicion_dinamica") not in huecos(lectura)
    assert [(e["tipo"], e["entidad"]) for e in recibir["efectos"]] == [
        ("crear", "Moves"),
        ("actualizar", "Orders"),
    ]
    cancelar = operacion(lectura, "cancel")
    assert cancelar["entidad"] == "Orders"
    assert cancelar["transicion"] == {"campo": "status", "desde": ["draft"], "hacia": "cancelled"}
    assert valida(lectura, tmp_path)


def test_sin_transicion_la_entidad_sigue_la_regla_anterior(tmp_path: Path) -> None:
    lectura = leer_texto(tmp_path, PEDIDOS)
    assert operacion(lectura, "order")["entidad"] == "Orders"
    assert operacion(lectura, "count")["entidad"] == "Moves"
    assert operacion(lectura, "count")["transicion"] is None
```

```
bash $S/verificar.sh traductor-lector-ajustes-2 2 --rojo '~/bin/carga-segura tr-aj2-2 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_lector_ajustes2.py'
bash $S/verificar.sh traductor-lector-ajustes-2 2 '~/bin/carga-segura tr-aj2-2 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_lector_ajustes2.py'
bash $S/verificar.sh traductor-lector-ajustes-2 2 '~/bin/carga-segura tr-aj2-2 -- env -C data-py uv run --locked --all-extras pytest tests/traductor'
```

Commit: `fix(traductor): la entidad de una operación es la de la colección que cambia de estado`.

## Tarea 3 — Lista de idempotencia y errores de despacho en los informes

Añadir al final de `test_lector_ajustes2.py`:

```python
def test_el_patron_publica_la_lista_de_idempotencia(tmp_path: Path) -> None:
    con_lista = leer_texto(tmp_path, CON_NORMALIZACION).informe["patron"]
    assert (con_lista["campo_idempotencia"], con_lista["lista_idempotencia"]) == ("requestId", "done")


def test_sin_idempotencia_la_lista_es_nula(tmp_path: Path) -> None:
    sin_lista = leer_texto(tmp_path, PEDIDOS).informe["patron"]
    assert (sin_lista["campo_idempotencia"], sin_lista["lista_idempotencia"]) == (None, None)


def test_el_informe_de_observar_copia_los_errores_de_despacho() -> None:
    from apoyo_observar import dorados, lectura

    from hefesto_data.traductor.observar import observar

    sistema, modulo, informe = lectura()
    assert informe["errores_de_despacho"] == ["Operación desconocida"]
    salida = observar(sistema, modulo, informe, dorados()).informe
    assert salida["errores_de_despacho"] == ["Operación desconocida"]
    del informe["errores_de_despacho"]
    assert observar(sistema, modulo, informe, dorados()).informe["errores_de_despacho"] == []
```

```
bash $S/verificar.sh traductor-lector-ajustes-2 3 --rojo '~/bin/carga-segura tr-aj2-3 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_lector_ajustes2.py'
bash $S/verificar.sh traductor-lector-ajustes-2 3 '~/bin/carga-segura tr-aj2-3 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_lector_ajustes2.py'
bash $S/verificar.sh traductor-lector-ajustes-2 3 '~/bin/carga-segura tr-aj2-3 -- env -C data-py uv run --locked --all-extras pytest tests/traductor'
```

Commit: `feat(traductor): los informes publican la lista de idempotencia y los errores de despacho`.

## Tarea 4 — POS y reservas reales, nueva medición, documentación y cierre

1. Test `data-py/tests/traductor/test_lector_ajustes2_reales.py` (completo):

```python
from __future__ import annotations

import os
from pathlib import Path

import pytest

from hefesto_data.traductor.lector.ensamblar import Lectura, leer

MOTIVO = "(entrada.reason == null ? null : recortar(entrada.reason))"


@pytest.fixture(scope="module")
def pos() -> Lectura:
    ruta = os.environ.get("TRADUCTOR_ORIGEN_POS", "")
    origen = Path(ruta)
    if not ruta or not (origen / "lib" / "pos.ts").is_file():
        if os.environ.get("TRADUCTOR_EXIGIR_POS") == "1":
            pytest.fail("TRADUCTOR_EXIGIR_POS=1 y TRADUCTOR_ORIGEN_POS no apunta al origen del POS")
        pytest.skip("sin TRADUCTOR_ORIGEN_POS: la lectura del MVP real es verificación local")
    return leer(origen, ["lib/pos.ts"], "pos")


def expresion(lectura: Lectura, operacion: str, precondicion: str) -> str | None:
    nodo = next(o for o in lectura.sistema["operaciones"] if o["id"] == operacion)
    return next(p for p in nodo["precondiciones"] if p["id"] == precondicion).get("expresion")


def test_pos_recibir_una_compra_es_de_la_compra_y_tiene_transicion(pos: Lectura) -> None:
    recibir = next(o for o in pos.sistema["operaciones"] if o["id"] == "receive_purchase")
    assert recibir["entidad"] == "Purchases"
    assert recibir["transicion"] == {"campo": "status", "desde": ["draft"], "hacia": "received"}
    motivos = {h["motivo"] for h in pos.informe["huecos"] if h["nodo"] == "operaciones/receive_purchase/efectos"}
    assert "transicion_dinamica" not in motivos
    cancelar = next(o for o in pos.sistema["operaciones"] if o["id"] == "cancel_purchase")
    assert (cancelar["entidad"], cancelar["transicion"]["hacia"]) == ("Purchases", "cancelled")


def test_pos_el_motivo_opcional_no_lanza(pos: Lectura) -> None:
    assert expresion(pos, "cash", "indica_un_motivo") == MOTIVO
    assert expresion(pos, "void", "indica_el_motivo") == MOTIVO
    assert expresion(pos, "stock", "indica_un_motivo") == MOTIVO


def test_pos_las_colecciones_normalizadas_llevan_su_omision(pos: Lectura) -> None:
    assert expresion(pos, "hold", "maximo_50_ventas_en_espera") == "largo((estado.held ?? [])) < 50"
    assert expresion(pos, "remove_hold", "la_venta_en_espera_ya_fue_retirada") == (
        "algun((estado.held ?? []), x => x.id == entrada.id)"
    )
    assert expresion(pos, "purchase", "selecciona_un_proveedor") == (
        "algun((estado.suppliers ?? []), x => x.id == entrada.supplier)"
    )
    textos = [
        p["expresion"]
        for o in pos.sistema["operaciones"]
        for p in o["precondiciones"]
        if "expresion" in p
    ]
    for clave in ("held", "suppliers", "purchases", "returns"):
        assert not [t for t in textos if f"estado.{clave}" in t and f"(estado.{clave} ?? [])" not in t]


def test_pos_el_patron_trae_la_lista_de_idempotencia(pos: Lectura) -> None:
    assert pos.informe["patron"]["lista_idempotencia"] == "processed"
    assert pos.informe["patron"]["campo_idempotencia"] == "requestId"
```

   ```
   bash $S/verificar.sh traductor-lector-ajustes-2 4 --rojo '~/bin/carga-segura tr-aj2-4 -- env -C data-py TRADUCTOR_EXIGIR_POS=1 TRADUCTOR_ORIGEN_POS=/home/cesar/Dev/personal/mvp/hefesto-pos-source uv run --locked --all-extras pytest tests/traductor/test_lector_ajustes2_reales.py'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- env -C data-py TRADUCTOR_EXIGIR_POS=1 TRADUCTOR_ORIGEN_POS=/home/cesar/Dev/personal/mvp/hefesto-pos-source uv run --locked --all-extras pytest tests/traductor/test_lector_ajustes2_reales.py'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- env -C data-py TRADUCTOR_EXIGIR_POS=1 TRADUCTOR_ORIGEN_POS=/home/cesar/Dev/personal/mvp/hefesto-pos-source TRADUCTOR_EXIGIR_RESERVAS=1 TRADUCTOR_ORIGEN_RESERVAS=/home/cesar/Dev/personal/mvp/hefesto-reservas-supabase-odoo uv run --locked --all-extras pytest tests/traductor/test_lector_reales.py tests/traductor/test_observar_reales.py'
   ```
   El rojo vale aunque el archivo se escriba después de las tareas 1 a 3 (entonces puede salir ya en verde: se
   registra igual y se anota). Si una aserción del POS falla, primero se mira el origen: si la regla está bien
   aplicada y es el test el que supone mal, es un defecto de este plan → `bloqueo.md` con la expresión obtenida.
2. Regenerar las salidas reales (no se versionan), en este orden:
   ```
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- env -C data-py uv run --locked --all-extras hefesto-data traducir-leer --origen /home/cesar/Dev/personal/mvp/hefesto-pos-source --modulo lib/pos.ts --slug pos --salida ../traducciones/pos/lector/salida'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- env -C data-py uv run --locked --all-extras hefesto-data traducir-leer --origen /home/cesar/Dev/personal/mvp/hefesto-reservas-supabase-odoo --modulo lib/domain.ts --slug reservas --salida ../traducciones/reservas/lector/salida'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- env -C data-py uv run --locked --all-extras hefesto-data traducir-observar --lectura ../traducciones/pos/lector/salida --dorados ../traducciones/pos/oraculo/salida/dorados.jsonl --salida ../traducciones/pos/observar/salida'
   ```
3. Volver a medir con los tests de PHP que ya existen (no se modifican):
   ```
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- env TRADUCTOR_EXIGIR_POS=1 php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/Operaciones/PrecondicionesPosTest.php tests/Generador/Traductor/Estado/EstadoPosTest.php'
   ```
4. `reporte.md`: tabla **antes → después** de la medición de precondiciones del POS (antes: coincide 74, parcial
   31, indeterminada 63, idempotente 2, difiere 0; después: lo que diga
   `traducciones/pos/observar/salida/medicion-precondiciones.json`), los `difieren` si aparece alguno (con su
   dorado y su expresión: no se corrigen aquí), los errores de tipo que queden y su causa, los huecos de oráculo
   del POS tras observar, la medición de estado, y las cifras del lector (`porcentaje_sin_ia`, precondiciones con
   expresión) de POS y reservas. Si alguna meta del lector baja de su umbral, `bloqueo.md`.
5. Documentación: en `docs/traductor/expresiones.md`, la fila de `x?.y` se separa (propiedad igual; llamada o
   `length` con `?.` → `(x == null ? null : f(x))`), una fila nueva para la lectura de una clave con omisión, y se
   ajusta «Pérdidas conocidas». En `docs/traductor/README.md`, las cifras nuevas del POS.
6. Cierre (todo con tarea 4):
   ```
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- env -C data-py uv run --locked --all-extras pytest'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- env -C data-py uv run --locked --all-extras ruff check .'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- env -C data-py uv run --locked --all-extras ruff format --check .'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- env -C data-py uv run --locked --all-extras mypy'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- env -C data-py uv run --locked --all-extras bandit -q -r src'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- php -d memory_limit=1G vendor/bin/pest --testsuite=Generador'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- red-team-fuzzer .'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- universal-pattern-detector --with-semgrep .'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 '! grep -nE "CARGA_(MAX|MIN)_[A-Z_]*=[0-9]" .superpowers/minimax/traductor-lector-ajustes-2/verificacion.txt'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 'git log --format=%B "$(cat .superpowers/minimax/traductor-lector-ajustes-2/base-carril.txt)"..HEAD | grep -ciE "co-authored|claude|generated with" | grep -qx 0 && echo sin-atribucion'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 'git diff --name-only "$(cat .superpowers/minimax/traductor-lector-ajustes-2/base-carril.txt)"..HEAD | grep -vE "^(data-py/src/hefesto_data/traductor/lector/|data-py/src/hefesto_data/traductor/observar/|data-py/tests/traductor/|docs/traductor/|\.superpowers/)" | grep -c . | grep -qx 0 && echo dentro-del-alcance'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 'git -C /home/cesar/Dev/personal/mvp/hefesto-pos-source status --porcelain; git -C /home/cesar/Dev/personal/mvp/hefesto-reservas-supabase-odoo status --porcelain'
   bash $S/verificar.sh traductor-lector-ajustes-2 4 'git status --porcelain -- data-py docs generador tests traducciones'
   ```
   El último debe salir sin salida. El penúltimo debe mostrar lo mismo que antes del carril (los orígenes no se
   tocan; el de reservas ya tenía cambios ajenos sin commitear).

Commit: `feat(traductor): ajustes del lector verificados sobre POS y reservas y nueva medición`.

## Tarea 4 (ampliación, ronda 2) — Un conteo fijado por el carril 3b

Diagnóstico (`bloqueo-resuelto-ronda1.md`): defecto de este plan. `data-py/tests/traductor/test_observar_reales.py:63`
fija `antes == 38` (huecos de oráculo que el lector deja en el POS). La tarea 2 elimina a propósito uno de ellos
(`transicion_dinamica` de `receive_purchase`), así que ahora son 37. Se autoriza este cambio y solo este:

- En ese test, `assert antes == 38` pasa a `assert antes == 37`.

Después, letra por letra y con tarea 4, los comandos del cierre ya registrados: `pytest` completo de data-py (debe
salir 0), `ruff check .`, `ruff format --check .`, el grep de `CARGA_`, el de atribución, el de alcance, el estado
de los dos orígenes y `git status --porcelain -- data-py docs generador tests traducciones`.

El arquitecto revisó la marca `VERIFICAR-RETIRADO` de la tarea 1 que puso el constructor: es un inicio sin cuerpo
de un proceso que murió en la cola de `carga-segura`, y el mismo comando está repetido justo después con su
resultado real. Se acepta. **No se vuelve a editar `verificacion.txt`**: una marca huérfana se deja como está y se
anota en `reporte.md`; la retira el arquitecto.

Las demás desviaciones del constructor quedan aceptadas (dos literales más de `test_lector_operaciones.py`, una
línea partida).

Commit: `test(traductor): el POS deja 37 huecos de oráculo tras corregir la entidad de recibir una compra`.
Sección «Ronda 2» en `reporte.md`. Prohibido `CARGA_MAX_*`.

## Tarea 1 (ampliación, ronda 3) — El corte opcional alcanza a toda la cadena (ítem 1 de la revisión 1)

La revisión 1 (Copilot) pide, con razón, que `a.reason?.trim().length` no acabe en `largo(null)`. En JavaScript un
`?.` corta **toda** la cadena que sigue, no solo la llamada inmediata. La decisión 1 lo dejaba como límite
declarado y dos casos del test lo fijaban así: el arquitecto acepta el ítem y cambia la decisión y esos dos casos.

- **Decisión 1, nueva redacción.** En una cadena de accesos y llamadas traducibles (`.prop`, `.length`, métodos
  traducibles) que contiene un `?.` sobre el objeto `X`, se emite `(X == null ? null : F)`, donde `F` es la
  traducción de **toda la cadena desde `X`** como hoy. Si hay más de un `?.` en la misma cadena, se anidan del más
  externo al más interno. `x?.y` a secas (sin nada más) no cambia, ni cuando la cadena sigue solo con propiedades
  (`a.x?.y.z` → `entrada.x.y.z`): leer una propiedad de un valor nulo ya da indefinido sin lanzar.
- En `data-py/tests/traductor/test_lector_ajustes2.py`, en la lista `OPCIONAL`, estos dos casos pasan a ser:
  ```python
      (
          "a.reason?.trim().length",
          "(entrada.reason == null ? null : largo(recortar(entrada.reason)))",
      ),
      ("a.o?.name.trim()", "(entrada.o == null ? null : recortar(entrada.o.name))"),
  ```
  y se añaden al final de la lista:
  ```python
      ("a.x?.y.z", "entrada.x.y.z"),
      ("a.o?.tags.includes(a.t)", "(entrada.o == null ? null : incluye(entrada.o.tags, entrada.t))"),
      (
          "a.o?.name?.trim()",
          "(entrada.o == null ? null : (entrada.o.name == null ? null : recortar(entrada.o.name)))",
      ),
      ("a.o?.list.length > 0", "(entrada.o == null ? null : largo(entrada.o.list)) > 0"),
  ```
- Test nuevo al final del mismo archivo, que **evalúa** la expresión con el campo ausente (lo que pide el revisor),
  sin ejecutar nada del origen:
  ```python
  def test_el_corte_opcional_no_deja_un_error_de_tipo_pendiente() -> None:
      for codigo in ("a.reason?.trim().length", "a.o?.name.trim()", "a.o?.name?.trim()"):
          texto = traducir(codigo, RAICES)
          assert texto.startswith("(") and " == null ? null : " in texto
          assert "largo((" not in texto and "recortar((" not in texto
          assert validar(texto) is None
  ```
  Además, en `docs/traductor/expresiones.md` se actualiza la fila correspondiente y se quita ese caso de «Pérdidas
  conocidas».
- **Ítem 2 de la revisión (falta `reporte.md`).** El archivo existe en disco pero está en `.gitignore`, por eso el
  revisor no lo vio. Se comprueba que contiene todo lo que pide el paso 4 de la tarea 4 y se le añade «Ronda 3»
  con la medición nueva. Además se copia su contenido a `docs/traductor/medicion-pos.md` (versionado), para que la
  medición quede a la vista de quien revise.

Después, letra por letra: con tarea 1, `pytest tests/traductor/test_lector_ajustes2.py` y `pytest tests/traductor`;
con tarea 4, el test de reales con `TRADUCTOR_EXIGIR_POS=1`, las tres regeneraciones (`traducir-leer` de POS y
reservas, `traducir-observar`), la medición de PHP (`PrecondicionesPosTest` y `EstadoPosTest`), y todo el cierre
(`pytest` completo, ruff ×2, mypy, bandit, `pest --testsuite=Generador`, los dos escáneres, y los cinco chequeos
de texto y de git). Si una expresión del POS cambia por esta regla y un test existente fijaba el literal antiguo,
rige la autorización de la ronda 1.

Commit: `fix(traductor): el corte opcional alcanza a toda la cadena`. `verificacion.txt` no se edita. Prohibido
`CARGA_MAX_*`.

## Tarea 1 (ampliación, ronda 4) — El corte opcional se evalúa de verdad (ítem de la revisión 2, Codex)

La revisión 2 (Codex) señala, con razón, que `test_el_corte_opcional_no_deja_un_error_de_tipo_pendiente` solo mira
el texto y llama a `validar`, que es léxico: no demuestra que la expresión evalúe sin `ErrorDeTipoJs` cuando falta
el campo. El texto de la ronda 3 decía «evalúa» y el test no evaluaba: error del arquitecto. El evaluador real es
PHP (`generador/Traductor/Expresiones/CompiladorPhp.php`, apoyo en `tests/Generador/Traductor/Expresiones/apoyo.php`),
así que la prueba se parte en dos mitades unidas por un fixture: Python fija que el lector emite cada expresión y
PHP evalúa esas mismas expresiones. **No se cambia código de producción**: los valores esperados se sondearon
contra el runtime actual.

**Alcance ampliado, solo para esta tarea:** se crean `tests/Generador/fixtures/traductor/expresiones/corte-opcional.json`
y `tests/Generador/Traductor/Expresiones/CorteOpcionalTest.php`. Nada más bajo `tests/Generador/` ni `generador/`.

1. Fixture `tests/Generador/fixtures/traductor/expresiones/corte-opcional.json` (tal cual):
   ```json
   {
     "casos": [
       {"ts": "a.reason?.trim().length", "expr": "(entrada.reason == null ? null : largo(recortar(entrada.reason)))", "entrada": {}, "esperado": {"v": null}},
       {"ts": "a.reason?.trim().length", "expr": "(entrada.reason == null ? null : largo(recortar(entrada.reason)))", "entrada": {"reason": null}, "esperado": {"v": null}},
       {"ts": "a.reason?.trim().length", "expr": "(entrada.reason == null ? null : largo(recortar(entrada.reason)))", "entrada": {"reason": "  hola "}, "esperado": {"v": 4}},
       {"ts": "a.reason?.trim()", "expr": "(entrada.reason == null ? null : recortar(entrada.reason))", "entrada": {}, "esperado": {"v": null}},
       {"ts": "a.o?.name.trim()", "expr": "(entrada.o == null ? null : recortar(entrada.o.name))", "entrada": {}, "esperado": {"v": null}},
       {"ts": "a.o?.name.trim()", "expr": "(entrada.o == null ? null : recortar(entrada.o.name))", "entrada": {"o": {"name": " x "}}, "esperado": {"v": "x"}},
       {"ts": "a.o?.name?.trim()", "expr": "(entrada.o == null ? null : (entrada.o.name == null ? null : recortar(entrada.o.name)))", "entrada": {}, "esperado": {"v": null}},
       {"ts": "a.o?.name?.trim()", "expr": "(entrada.o == null ? null : (entrada.o.name == null ? null : recortar(entrada.o.name)))", "entrada": {"o": {}}, "esperado": {"v": null}},
       {"ts": "a.o?.name?.trim()", "expr": "(entrada.o == null ? null : (entrada.o.name == null ? null : recortar(entrada.o.name)))", "entrada": {"o": {"name": " y "}}, "esperado": {"v": "y"}},
       {"ts": "a.o?.list.length > 0", "expr": "(entrada.o == null ? null : largo(entrada.o.list)) > 0", "entrada": {}, "esperado": {"v": false}},
       {"ts": "a.o?.list.length > 0", "expr": "(entrada.o == null ? null : largo(entrada.o.list)) > 0", "entrada": {"o": {"list": [1]}}, "esperado": {"v": true}},
       {"ts": "a.o?.tags.includes(a.t)", "expr": "(entrada.o == null ? null : incluye(entrada.o.tags, entrada.t))", "entrada": {"t": "a"}, "esperado": {"v": null}},
       {"ts": "a.o?.tags.includes(a.t)", "expr": "(entrada.o == null ? null : incluye(entrada.o.tags, entrada.t))", "entrada": {"t": "a", "o": {"tags": ["a"]}}, "esperado": {"v": true}},
       {"ts": "a.x?.y.z", "expr": "entrada.x.y.z", "entrada": {}, "esperado": {"t": "indefinido"}},
       {"ts": "a.x?.y.z", "expr": "entrada.x.y.z", "entrada": {"x": {"y": {"z": 3}}}, "esperado": {"v": 3}}
     ]
   }
   ```
2. En `data-py/tests/traductor/test_lector_ajustes2.py` se añade `import json` a los imports y la función
   `test_el_corte_opcional_no_deja_un_error_de_tipo_pendiente` se **sustituye entera** por:
   ```python
   CORTE = Path(__file__).parents[3] / "tests/Generador/fixtures/traductor/expresiones/corte-opcional.json"


   def test_el_lector_emite_las_expresiones_que_php_evalua_en_el_corte_opcional() -> None:
       casos = json.loads(CORTE.read_text(encoding="utf-8"))["casos"]
       assert len(casos) == 15
       for caso in casos:
           assert traducir(caso["ts"], RAICES) == caso["expr"]
           assert validar(caso["expr"]) is None
   ```
3. Test `tests/Generador/Traductor/Expresiones/CorteOpcionalTest.php` (tal cual; solo se admiten retoques de
   forma que pidan Pint o PHPStan, sin cambiar aserciones ni datos):
   ```php
   <?php

   declare(strict_types=1);

   use Generador\Traductor\Expresiones\Runtime\ErrorDeTipoJs;

   require_once __DIR__.'/apoyo.php';

   function corteRaices(stdClass $entrada): stdClass
   {
       return (object) ['entrada' => $entrada, 'estado' => new stdClass, 'ahora' => null, 'actor' => null];
   }

   dataset('corte opcional', function (): array {
       $casos = [];
       foreach (exprJson('corte-opcional.json')->casos as $i => $caso) {
           $casos["{$i}: {$caso->ts} con ".exprCanon($caso->entrada)] = [$caso->expr, $caso->entrada, exprCanon($caso->esperado)];
       }

       return $casos;
   });

   it('evalúa sin error de tipo lo que el lector emite para un corte opcional', function (string $expresion, stdClass $entrada, string $esperado): void {
       expect(exprCanon(exprNormal(exprEvaluar($expresion, corteRaices($entrada)))))->toBe($esperado);
   })->with('corte opcional');

   it('sin el corte, la misma cadena lanza error de tipo', function (string $expresion): void {
       expect(fn (): mixed => exprEvaluar($expresion, corteRaices(new stdClass)))->toThrow(ErrorDeTipoJs::class);
   })->with(['largo(recortar(entrada.reason))', 'recortar(entrada.o.name)']);

   it('el fixture trae los quince casos', function (): void {
       expect(exprJson('corte-opcional.json')->casos)->toHaveCount(15);
   });
   ```
4. En `docs/traductor/expresiones.md`, una línea: el corte opcional da `null` donde JavaScript da `undefined`
   (los dos son falsos y `== null`), y `tests/Generador/Traductor/Expresiones/CorteOpcionalTest.php` lo evalúa.
   En `$D/reporte.md`, sección «Ronda 4» con lo hecho; se vuelve a copiar entero a `docs/traductor/medicion-pos.md`
   **después** de escribir la última línea del reporte.

Orden y comandos (rojo primero; todo por `verificar.sh`, con tarea 1 salvo el cierre, que va con tarea 4):

- Rojo: `~/bin/carga-segura tr-aj2-php -- php vendor/bin/pest tests/Generador/Traductor/Expresiones/CorteOpcionalTest.php`
  antes de crear el fixture (falla porque no existe).
- Verde: el mismo comando; `~/bin/carga-segura tr-aj2-1 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_lector_ajustes2.py`.
- Cierre, letra por letra como en la ronda 3: `pytest` completo, ruff ×2, mypy, bandit,
  `pest --testsuite=Generador`, los dos escáneres y los cinco chequeos de texto y de git; y además
  `~/bin/carga-segura tr-aj2-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` y
  `~/bin/carga-segura tr-aj2-pint -- ./vendor/bin/pint --test`. El chequeo de `git status --porcelain` incluye `tests`.
- Si un caso del fixture no sale como está escrito (el lector emite otra expresión o PHP da otro valor), **no se
  cambia el fixture ni el código de producción**: `$D/bloqueo.md` con la salida literal.

Commit: `test(traductor): el corte opcional se evalúa con el runtime de expresiones`. `verificacion.txt` no se
edita. Prohibido `CARGA_MAX_*`. Un trabajo pesado a la vez. Sin push.

## Tarea 4 (ampliación, ronda 5) — El chequeo de alcance admite los dos archivos de la ronda 4

Defecto del plan (del arquitecto), señalado por el constructor en `bloqueo.md` (archivado como
`bloqueo-resuelto-ronda4.md`): la ronda 4 autorizó dos archivos bajo `tests/Generador/` y pidió repetir letra por
letra un chequeo de alcance cuya expresión regular no los admite. No hay cambio de código. Lo hace el arquitecto:

- El chequeo de alcance del cierre pasa a ser, con tarea 4:
  `git diff --name-only "$(cat .superpowers/minimax/traductor-lector-ajustes-2/base-carril.txt)"..HEAD | grep -vE "^(data-py/src/hefesto_data/traductor/lector/|data-py/src/hefesto_data/traductor/observar/|data-py/tests/traductor/|docs/traductor/|\.superpowers/|tests/Generador/Traductor/Expresiones/CorteOpcionalTest\.php$|tests/Generador/fixtures/traductor/expresiones/corte-opcional\.json$)" | grep -c . | grep -qx 0 && echo dentro-del-alcance`
- En `verificacion.txt`, la última ejecución del chequeo antiguo (salida 1, ronda 4) se marca
  `VERIFICAR-RETIRADO` con el motivo; su salida no se borra. Es la segunda marca retirada del carril; la primera
  (tarea 1, proceso muerto en cola) ya estaba aceptada.

## Fuera de alcance

- El «programa de efectos» (valores de cada asignación, bucles, id nuevo): cambia el contrato y espera decisión.
- Encadenamiento opcional en mitad de una cadena (`a.o?.name.trim()`), omisiones con objetos o llamadas.
- Otras heurísticas de entidad (`void`, `stock` y `stocktake` siguen con `Movements`).
- Cambiar `generador/`, los tests de PHP, los esquemas, el oráculo o el runtime `Js`.
- Implementar consultas del IR.
- Push, PR y merge.

PLAN_LISTO
