# patron-oportuno: balance del modo sombra (corte 2026-11-23 01:00)

**Fuente:** `~/.claude/plugins/data/patron-oportuno-hefesto-local/` (diagnostico/*.jsonl y estado/v1/*.json), solo
lectura. Cifras de `patron-oportuno diagnostico --por-modo --json` más un recuento propio con Python sobre los mismos
jsonl. Este informe no contiene rutas, nombres de archivo, símbolos ni código.

**Aviso de alcance:** no es una semana. Los eventos van de 2026-11-22 00:50 a 2026-11-23 01:00, unas **24 h** de uso
real (22-nov completo y la primera hora del 23). La muestra es chica y viene de un solo día de trabajo intenso.
Los datos siguen creciendo mientras se escribe esto (781 → 782 ediciones medidas entre dos lecturas).

## 1. Totales

| Métrica | Valor |
|---|---|
| Eventos registrados | 1 511 (142 sesiones, todas en modo `sombra`) |
| Ediciones medidas (`medido`) | **782** |
| Avisos en sombra mostrados / totales | **14 / 14** (14 eventos con `n=1`, repartidos en 11 sesiones) |
| Recortados (más de 3 avisos por edición) | 0 |
| Silenciados / resueltos silenciados | 0 / 0 |
| Resueltos tras aviso | **0**, tasa 0,0 |
| Avisos por 100 ediciones medidas | **1,8** |
| `error_interno` | **0** |
| `git_timeout` | 1 |
| `bloqueo_ocupado` | 0 |
| `medicion_vieja` | 0 |
| `sin_presupuesto` | 0 |
| `estado_corrupto`, `esquema_distinto`, `catalogo_distinto`, `silencio_corrupto`, `modo_invalido`, `git_error` | 0 |
| `base_cero` (archivo sin versión en HEAD: se mide contra cero) | 99 |
| `sin_git` (edición fuera de un repo git) | 46 |
| Omitidos | 569, **todos por `excluido`** (554 de ellos son tests; el resto son vistas o directorios de terceros) |
| Omitidos por `enlace`, `fuera_de_raiz`, `no_es_archivo`, `tamano` o `minificado` | 0 |

El 0 de resueltos tras aviso no dice nada en sombra: el modelo nunca vio los avisos, así que no podía actuar sobre ellos.
Lo único que mide es si el código "se arregló solo" en ediciones posteriores, y no pasó ninguna vez.

## 2. Por regla

El evento `aviso_sombra` no trae la regla. El desglose sale de las firmas `avisadas` guardadas en el estado
(83 archivos de estado). Es una cota inferior, porque el estado poda símbolos desaparecidos y guarda como máximo
8 firmas por regla. En este corte suma justo 14, lo que cuadra con el total de eventos.

| Regla | Avisos | Python | PHP | TypeScript |
|---|---|---|---|---|
| `extract_method` | 8 | 7 | 1 | 0 |
| `objeto_parametro` | 6 | 5 | 0 | 1 |

## 3. Por lenguaje (extensión de la ruta)

| Lenguaje | Medidos | Avisos | Avisos/100 | Omitidos | base_cero |
|---|---|---|---|---|---|
| Python (`.py`) | 423 | 12 | **2,8** | 282 | 74 |
| PHP (`.php`) | 261 | 1 | 0,4 | 206 | 17 |
| TypeScript (`.ts`) | 71 | 1 | 1,4 | 73 | 6 |
| TSX (`.tsx`) | 27 | 0 | 0 | 4 | 2 |
| (sin ruta: `sin_git`, `git_timeout`) | — | — | — | — | — |

## 4. Por día

| Día | Medidos | Avisos | Omitidos | base_cero | sin_git | git_timeout |
|---|---|---|---|---|---|---|
| 2026-11-22 | 752 | 14 | 533 | 98 | 46 | 1 |
| 2026-11-23 (hasta 01:00) | 30 | 0 | 36 | 1 | 0 | 0 |

## 5. Por entidad (solo conteos)

Cada repo se clasificó por la raíz de su checkout principal: los worktrees se atribuyen al repo del que salen.
Los archivos de estado se emparejaron recalculando su clave `sha256(raíz, rama, sesión)` con las sesiones y raíces
conocidas. Cuadraron 71 de 83; los otros 12 quedan "sin mapear" y sus eventos van como "indeterminado"
(seguramente worktrees ya borrados).

| Entidad | Repos con estado | Sesiones | Medidos | Avisos | Avisos/100 | Omitidos | base_cero | sin_git | git_timeout |
|---|---|---|---|---|---|---|---|---|---|
| Hefesto/personal | 28 | 67 | 524 | 9 | 1,7 | 325 | 95 | 2 | 1 |
| Municipal | 13 | 25 | 169 | 1 | 0,6 | 113 | 3 | 16 | 0 |
| Otros | 6 | 7 | 66 | 0 | 0 | 23 | 0 | 5 | 0 |
| Indeterminado | — | 43 | 23 | 4 | — | 108 | 1 | 23 | 0 |

Por regla y entidad: en Hefesto/personal 3 `extract_method` y 3 `objeto_parametro`; en Municipal 1 `extract_method`;
sin mapear 4 `extract_method` y 3 `objeto_parametro`. Los avisos en Hefesto/personal son casi todos de Python (8 de 9);
el único municipal es de PHP.

## 6. Tiempos del hook (`duracion_ms`)

El tope del hook es **5 s** (`timeout: 5` en `hooks.json`).

| Conjunto | n | Mediana | p95 | p99 | Máximo | ≥1 s | ≥2,5 s | ≥4 s |
|---|---|---|---|---|---|---|---|---|
| Todos los eventos | 1 511 | 25 ms | 319 ms | 2,4 s | **4,44 s** | 45 | 14 | 1 |
| Solo `medido` | 782 | 51 ms | 1,22 s | 2,66 s | **4,44 s** | 43 | 13 | 1 |
| `omitido` | 569 | 3 ms | 9 ms | 43 ms | 131 ms | 0 | 0 | 0 |
| `base_cero` | 99 | 25 ms | 116 ms | 297 ms | 1,30 s | 1 | 0 | 0 |
| `git_timeout` | 1 | 646 ms | — | — | 646 ms | 0 | 0 | 0 |

- Por lenguaje (`medido`): Python mediana 53 ms, p95 1,32 s, máximo 4,44 s. PHP 44 ms, 1,22 s y 3,25 s.
  TypeScript 56 ms, 233 ms y 1,60 s. TSX 50 ms, 129 ms y 191 ms.
- Una ejecución llegó a 4,44 s, al **89 % del tope**, y 13 más pasaron de 2,5 s.
- La lentitud no viene de la primera medición de un archivo: en las ediciones repetidas el p95 es 1,20 s y en las
  primeras 1,02 s. Lo que sí la explica es la hora: 39 de los 43 casos ≥1 s cayeron entre las 05:00 y las 06:59, en
  18 sesiones distintas. Apunta a carga del host (carriles paralelos y CI en el Xeon; al cerrar este informe la carga
  media era ~28) más que al análisis en sí.
- **Punto ciego:** si el hook pasa de 5 s, Claude Code lo mata y no queda ningún evento. Un timeout real no se vería en
  estos datos. Con un máximo de 4,4 s es plausible que alguno ya haya ocurrido sin registro.

## 7. Conclusiones

1. **Errores internos:** no hay ninguno, y tampoco estados corruptos, bloqueos ocupados ni mediciones viejas. El único
   `git_timeout` (646 ms) es un caso aislado y salió en Hefesto/personal. Nada que investigar con urgencia.
2. **Tasa de avisos:** 1,8 por 100 ediciones, nunca más de uno por edición y sin recortes. Para un modo `avisar` es una
   tasa baja y razonable: alrededor de un aviso cada 55 ediciones, menos de uno por sesión de media.
3. **Ruido:** Python concentra 12 de los 14 avisos (2,8 por 100, frente a 0,4 en PHP). En Python reparten
   `extract_method` 7 y `objeto_parametro` 5, así que ninguna regla destaca como ruidosa. La muestra no alcanza para
   saber si los avisos de Python son acertados, porque en sombra nadie los evaluó.
4. **Lo que no se puede concluir:** la utilidad. Con 0 resueltos y 0 silenciados no hay ninguna señal de aceptación ni de
   rechazo. Las 24 h de datos vienen de un solo día y, en Municipal, solo hay 169 ediciones y 1 aviso.

## 8. Recomendación (sugerencia para César)

- **Seguir en sombra al menos 5 a 7 días hábiles más** antes de pasar a `avisar`, para llegar a ~3 000 ediciones medidas
  y ver varios días con cargas distintas. Si la tasa sigue por debajo de ~3 por 100 y no aparecen `error_interno`,
  pasar a `avisar` **primero solo en repos de Hefesto/personal** y medir allí la tasa de resueltos tras aviso
  (por ejemplo, revisar a la semana si supera ~20 %).
- **Antes de ese paso, mirar los tiempos:** un máximo de 4,4 s contra un tope de 5 s es poco margen. Conviene
  (a) registrar la duración *antes* de las fases caras, o un evento de inicio, para que un timeout deje rastro, o
  (b) bajar `PRESUPUESTO_FRIO` o cortar el análisis en ~3 s con carga alta. En modo `avisar`, un hook lento retrasa
  cada edición visible.
- Revisar a mano, sin publicarlos, los 12 avisos de Python antes de activar `avisar`. Si la mayoría no merece
  refactor, subir el umbral de `objeto_parametro` u `extract_method` solo para Python.
- La exclusión de tests funciona: es el 98 % de los omitidos y tarda 3 ms. No hace falta tocarla.
