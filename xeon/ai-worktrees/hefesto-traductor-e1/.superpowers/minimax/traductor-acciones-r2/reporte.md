# Reporte r2 — traductor-acciones (carril 4c)

El r2 rehizo la evidencia de las seis tareas, en serie, sobre el código ya commiteado en el r1.

- **Variante:** A (`variante-A-lector`). El IR de observar ya trae programas del lector.
- **Medición** (`medicion-acciones.json`): operaciones 170 de 170 demostradas y consultas 20 de 20. Las 190 coinciden y las demás clases son 0. Supera el piso (26 y 10). Contenido completo en «Medición completa» más abajo.
- **Commits del carril:** 7b7793b5, e4de3f3a, f8edcfa1, 4d360deb, 388b5955, 1c06c277. El r2 añade 3799064c, un cambio solo de documentación.

## Medición completa

Salida de `cat traducciones/pos/observar/salida/medicion-acciones.json` (verificación `final` en `verificacion.txt`, exit 0):

```json
{
    "variante": "lector",
    "operaciones": {
        "total": 170,
        "demostrado": 170,
        "no_demostrado": 0
    },
    "consultas": {
        "total": 20,
        "demostrado": 20,
        "no_demostrado": 0
    },
    "por_clase": {
        "coincide": 190,
        "difiere": 0,
        "sin_programa": 0,
        "error_de_tipo": 0,
        "consulta": 0,
        "ids_agotados": 0,
        "error_de_programa": 0,
        "error_de_estado": 0,
        "sin_operacion": 0
    },
    "por_nodo": {
        "consultas/balance": {
            "coincide": 3
        },
        "consultas/expected": {
            "coincide": 9
        },
        "consultas/line_refund": {
            "coincide": 2
        },
        "consultas/net_sale": {
            "coincide": 1
        },
        "consultas/refunded": {
            "coincide": 1
        },
        "consultas/supplier_balance": {
            "coincide": 3
        },
        "consultas/tenders": {
            "coincide": 1
        },
        "operaciones/cancel_purchase": {
            "coincide": 2
        },
        "operaciones/cash": {
            "coincide": 6
        },
        "operaciones/close": {
            "coincide": 7
        },
        "operaciones/customer": {
            "coincide": 3
        },
        "operaciones/hold": {
            "coincide": 10
        },
        "operaciones/open": {
            "coincide": 11
        },
        "operaciones/payment": {
            "coincide": 9
        },
        "operaciones/product": {
            "coincide": 7
        },
        "operaciones/purchase": {
            "coincide": 12
        },
        "operaciones/receive_purchase": {
            "coincide": 6
        },
        "operaciones/remove_hold": {
            "coincide": 2
        },
        "operaciones/return": {
            "coincide": 22
        },
        "operaciones/sale": {
            "coincide": 37
        },
        "operaciones/settings": {
            "coincide": 2
        },
        "operaciones/stock": {
            "coincide": 7
        },
        "operaciones/stocktake": {
            "coincide": 6
        },
        "operaciones/supplier": {
            "coincide": 4
        },
        "operaciones/supplier_payment": {
            "coincide": 7
        },
        "operaciones/void": {
            "coincide": 10
        }
    },
    "no_coinciden": [],
    "coinciden_en_memoria_y_no_por_accion": []
}
```

### Piso frente a obtenido

El piso es `ACC_POS_PISO` (`tests/Generador/Traductor/Acciones/apoyo-pos.php`). Las seis claves son las únicas que exige el test por nodo; el resto de nodos no tiene piso fijado.

| Nodo | Piso esperado | Obtenido (`coincide`) | Resultado |
|---|---|---|---|
| `operaciones/cash` | 6 | 6 | cumple |
| `operaciones/close` | 7 | 7 | cumple |
| `operaciones/open` | 11 | 11 | cumple |
| `operaciones/settings` | 2 | 2 | cumple |
| `consultas/expected` | 9 | 9 | cumple |
| `consultas/tenders` | 1 | 1 | cumple |
| **Operaciones (total)** | **26** | **170 demostradas de 170** | cumple |
| **Consultas (total)** | **10** | **20 demostradas de 20** | cumple |

Paridad: `no_coinciden` vacío y `coinciden_en_memoria_y_no_por_accion` vacío; no hay dorados que difieran ni cuya acción no coincida.

## Fixtures y constantes `ACC_POS_SHA256`

sha256 de los tres fixtures copiados a `tests/Generador/fixtures/traductor/acciones/pos/` (verificación `final`, exit 0):

| Fixture | sha256 (fixture) | sha256 (`ACC_POS_SHA256`) | Coincide |
|---|---|---|---|
| `sistema.ir.json` | `bc684f83bb772a4f6de6e3b000d2f216c588f625bf6dffb02146703dfb419687` | `bc684f83bb772a4f6de6e3b000d2f216c588f625bf6dffb02146703dfb419687` | sí |
| `modulo.ir.json` | `1f00579aa2ce280fd8a26031aa484b02b5efe596577e4103c4cb60d3dfc9436b` | `1f00579aa2ce280fd8a26031aa484b02b5efe596577e4103c4cb60d3dfc9436b` | sí |
| `informe-observar.json` | `ad4af7fb5fbec93f0204078a427f74d95e663632736476d854c088e6bbdf3f50` | `ad4af7fb5fbec93f0204078a427f74d95e663632736476d854c088e6bbdf3f50` | sí |

Los mismos tres hashes salen de `traducciones/pos/observar/salida/` (los archivos fuente), así que la copia es exacta.

**Constantes modificadas: sí, dos.** El plan traía `sistema.ir.json` = `a0076ec237d4f42615d7cac13e887893e7f0366d9f8da82f1b42359a8d02c309` e `informe-observar.json` = `e69c0ec60b853267b4838538b2c25fec2c4d9190d6717f448fb42ea793367b43`. Observar se regeneró con los programas del lector (variante A), así que ambos cambiaron; se sustituyó **solo esos dos valores** por el sha real, como autoriza el plan. `modulo.ir.json` no cambió y conserva su valor original `1f00579a…9436b`. El cambio entró en el commit 7b7793b5 (el primero del carril); ningún commit del r2 toca `apoyo-pos.php`.

## Rojos
Cada rojo se hizo con el código de producción de la tarea apartado solo mientras corría el comando. Después se restauró y el árbol quedó igual a HEAD.

| Tarea | Qué se apartó | Resultado del rojo |
|---|---|---|
| 1 | `tests/Generador/fixtures/traductor/acciones/pos` | 5 fallidos |
| 2 | `Ejecutor.php` vuelto a `e4de3f3a^` | 4 fallidos |
| 3 | `Acciones/Runtime` y `AccionesEmitter.php` | 34 fallidos |
| 4 | `Acciones/Pruebas`, `Acciones/Puertos` y `AccionesEmitter.php` vuelto a `4d360deb^` | 17 fallidos |

La Tarea 5 no tiene rojo (verde a la primera), como pide el plan: las Tareas 3 y 4 ya dejan el código.

## Verdes y cierre (todos con exit 0)
- Tarea 1: Pest de `ProgramaPosTest` y `EstadoTest`, y el de fixtures.
- Tarea 2: `IdsDelEjecutorTest` y la carpeta `Programas`.
- Tarea 3: `AccionesEmitterTest` y `MotorTest`, y PHPStan con `phpstan-carril.neon`, `[OK] No errors`.
- Tarea 4: carpeta `Acciones` (67 casos) y PHPStan `[OK]`.
- Tarea 5: `AccionesPosTest` con `TRADUCTOR_EXIGIR_POS=1`, y los tres `grep`.
- Tarea 6:
  - Pest de las siete pruebas del carril, PHPStan y Pint (`passed`).
  - `red-team-fuzzer`: 0 ALTO y 0 MEDIO.
  - `universal-pattern-detector`: salió 0. Propone Command en un método de 60 líneas (nivel BAJO). El plan ya decidió el patrón y no se sigue.
  - Sin `CARGA_*`, sin atribución, dentro del alcance, origen del POS con solo sus tres cambios ajenos, árbol del carril limpio y skill intacta.

## Desviación
El comando `grep -c "traductor-acciones-r2" docs/traductor/README.md` (Tarea 5) salió 1 con 0 coincidencias. El README nombraba el slug del r1 (`traductor-acciones`), así que el comando no podía salir 0 sin editarlo. Lo corregí en dos líneas (la fila 4 de la tabla y la línea de «Sin verificar»), que están dentro del alcance del plan, y repetí el comando: salió 0 con 2 coincidencias. Es un cambio de documentación; el código no cambió. Quedó en el commit 3799064c.

## Marcas de rojo en verificacion.txt
Las salidas ≠0 de `verificacion.txt` son los cuatro rojos esperados (exit=2, `rojo=1`) y la salida 1 del `grep` de la Tarea 5 antes de la corrección, que luego se repitió en verde. Los 33 bloques tienen su inicio y su fin.

## No verificado
El test emitido dentro de un proyecto generado, MariaDB y PostgreSQL. La suite completa y el CI no se corrieron en local, como pide el plan.
