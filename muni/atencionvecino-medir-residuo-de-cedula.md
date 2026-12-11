# Atencionvecino — medición del residuo de cédulas en la bitácora

**Fecha:** 2026-12-05
**Repo:** `muni-graneros/atencionvecino` (isla `app-atencion`, uid 1005, VPS municipal AncondaWeb)
**Rama:** `feature/medir-residuo-de-cedula` — commit `7331b7b` (worktree `~/ai-worktrees/atencion-medir-residuo`)
**Alcance:** solo lectura en producción. No se deployed nada, no se push, no se abrió PR.

---

## 1. El número medido

**Residuo histórico de cédulas en `atencionvecino` = 0 entradas.**

Medido el 5 de diciembre de 2026 sobre la base de producción del sistema
(`atencionvecino`, isla `app-atencion`, contenedor `atencionvecino-app-mariadb`), con el
criterio exacto que usa el comando portado:

| Medición | Resultado |
|---|---|
| `privacidad_bitacora`, filas totales | **0** |
| `privacidad_bitacora` con `evento = 'vecino.edad_acreditada'` (sistema configurado o vacío) | **0** |
| …de las cuales, con `datos->documento` no vacío | **0** |
| Filas de la bitácora de cualquier evento con la clave `documento` | **0** |
| `privacidad_solicitudes`, filas totales | **0** |
| `privacidad_solicitudes` con evidencia de cédula | **0** |

**Por qué cero.** No es que la fuga se hubiera limpiado: es que **el flujo que la producía
nunca se usó en producción**. Tres cruces independientes:

- `vecinos` con `fecha_nacimiento` informado: **0 de 117**. La acreditación de edad en el mesón
  es lo único que escribía en la bitácora con ese evento, y no se acreditó ninguna edad.
- `auditoria_eventos` con rastro de acreditación: **0** (1.495 eventos de auditoría en total,
  del 1-sep al 5-dic).
- La base está vigente, no es un respaldo viejo: migraciones aplicadas hasta el lote 9
  (1-oct), `requerimientos` con datos hasta el 4-dic, auditoría hasta el 5-dic.

**Criterio de la medición** (el de la app, no uno inventado): el guardián de RUN del paquete
compartido `laravel-muni-shared` 1.27.3 (`DetectorDeRun`), que es el que decide qué es un
número de documento en esta bitácora. El comando distingue la forma del texto que el
formulario libre dejó —RUN con puntos (`12.345.678-5`), RUN sin puntos (`12345678-5`), número
suelto (`12345678`, que el guardián no ve pero que igual es el número tecleado) y texto libre
(`Pasaporte`)— y da dos cifras: la del guardián (estricta) y la amplia. En este caso ambas
son 0.

## 2. Hallazgo lateral: `PRIVACIDAD_SISTEMA` NO está definido en producción

`env('PRIVACIDAD_SISTEMA')` y `config('privacidad.sistema')` devuelven **null** en el contenedor
de producción. Ninguna variable `PRIVACIDAD_*` está en el entorno. La clave está en
`.env.example` (`PRIVACIDAD_SISTEMA=atencionvecino`), pero **no llegó al archivo que el
despliegue regenera desde el secretos cifrado** (`secretos-graneros`, `atencion/produccion.enc.env`).

Consecuencias:

1. El módulo escribe sus filas con `sistema` **vacío** (`(string) config('privacidad.sistema')`).
   Por eso la medición portada cubre el alcance `sistema ∈ {'', 'atencionvecino'}`: filtrar
   solo por el nombre daría un **cero falso** en el momento en que el municipio defina la
   variable.
2. El comando avisa por pantalla cuando `PRIVACIDAD_SISTEMA` no está definida, en vez de medir
   en silencio.

**Dueño:** el municipio (definir la variable en el entorno de producción) y el equipo de
despliegue (que la tiene que subir al secretos cifrado, porque el `.env` del servidor se
reescribe en cada despliegue).

## 3. Qué se portó y qué se adaptó

Portado de `seguridad-graneros` (PR #396), que tiene el comando y `discapacidad-graneros`:

| Archivo | Qué es | Adaptación en `atencionvecino` |
|---|---|---|
| `app/Console/Commands/ComprobarEvidenciaDeCedula.php` | el comando | Evento `vecino.edad_acreditada` (no `persona.edad_acreditada`); **no hay fase `limpiar`**: existe y se niega con la explicación. |
| `app/Privacidad/ContieneDatoDeCedula.php` | detección de cédula en la evidencia | sin cambios |
| `app/Privacidad/MedicionDeEvidenciaDeCedula.php` | foto numérica de `privacidad_solicitudes` | sin cambios + `conteos()` para la constancia |
| `app/Privacidad/ComprobacionDeEvidenciaDeCedula.php` | mide `privacidad_solicitudes` | el alcance cubre también las filas con `sistema` vacío (§2) |
| `app/Privacidad/AlcanceDelSistema.php` | **nuevo** | el alcance de las tablas compartidas para este sistema |
| `app/Privacidad/FormaDeDocumentoAcreditado.php` | **nuevo** | clasifica la forma del texto (4 formas) y consulta al guardián del paquete |
| `app/Privacidad/MedicionDeResiduoDeCedula.php` | **nuevo** | conteos del residuo en la bitácora |
| `app/Privacidad/ComprobacionDeResiduoDeCedula.php` | **nuevo** | lee la bitácora y cuenta, sin escribir |

**Fases del comando**

- `historicas` — entradas de `privacidad_bitacora` del evento de este sistema que conservan un
  número de documento, con el breakdown por forma. Es la fase que faltaba.
- `previa` / `posterior` — solicitudes que guardan evidencia de cédula (la `posterior` con el
  rango congelado, como en seguridad).
- `limpiar` — **se niega** (código 1) con el motivo: la bitácora es append-only y borrarle una
  entrada es un acto con Asesoría Jurídica. El comando no borra nada en ninguna fase.

**Constancia.** Por omisión el comando no escribe nada (una medición tiene que poder repetirse
sin dejar rastro). Con `--registrar` deja una entrada en la bitácora con los conteos, sin ningún
valor y sin usuario — el patrón que el paquete compartido ya usa para `retencion.constancia`.

## 4. Evidencia de las pruebas

```
$ php ./vendor/bin/phpunit --filter="ComprobarEvidenciaDeCedulaTest|FormaDeDocumentoAcreditadoTest"
PHPUnit 13.4.8 by Sebastian Bergmann and contributors.
....................                                              20 / 20 (100%)
OK (20 tests, 60 assertions)

$ php ./vendor/bin/phpunit                      # suite completa del repo
OK, but there were issues!
Tests: 1481, Assertions: 6348, PHPUnit Notices: 5     (los 5 avisos son preexistentes)

$ php ./vendor/bin/pint --test
{"tool":"pint","result":"passed"}
```

Los tests siembran una fila de bitácora CON número y otra SIN número, y comprueban que la fase
`historicas` cuenta una y la otra no; que `previa` cuenta la solicitud sin evidencia de cédula
y detecta la que sí la tiene; que la fase `limpiar` no borra nada (compara las filas antes y
después); que el comando avisa si `PRIVACIDAD_SISTEMA` no está definida; y que la constancia, si
se pide, va con conteos y sin valores.

## 5. La vía de remediación

**Este sistema no tiene vía de remediación automática, y no la necesita para lo que hay hoy.**

- En `seguridad-graneros` la fase `limpiar` reescribe `privacidad_solicitudes` para quitarle el
  RUN a la evidencia. En `atencionvecino` **no hace falta**: el verificador del mesón
  (`App\Privacidad\VerificadorDeMeson`) compara el RUT tipeado contra la ficha y deja en la
  evidencia solo **quién verificó y cuándo** (`funcionario_id`, `verificado_en`); el número nunca
  se guarda. Por eso `con_run_hash=0` es el estado normal y esperado, no una casualidad.
- El residuo posible —el que habría dejado el formulario libre— está en la **bitácora**, que es
  append-only por diseño: `datos` no se corrige, el trigger congela `sistema`, `evento`, `datos` y
  `ocurrido_en`, y quien tiene `DELETE` sobre la tabla puede reescribir una fila con un
  `REPLACE INTO` de la misma `id`. Quitarle un número de documento a una entrada de bitácora es,
  por lo tanto, un **borrado de evidencia**: un acto con Asesoría Jurídica, con su autorización y
  su acta. El comando lo dice y se niega.

**Si el número llegara a ser distinto de cero**, el camino es: (1) correr el comando y llevar la
salida al informe; (2) con esa evidencia, Asesoría Jurídica decide si procede el borrado de las
filas concretas y con qué autorización; (3) el borrado se hace con los permisos del motor
(`DELETE` sobre `privacidad_bitacora`), no con este código. **No se implementó ninguna vía de
remediación**, porque el sistema no tiene una y el módulo compartido tampoco ofrece una para la
bitácora.

## 6. Qué queda pendiente y de quién es

| # | Pendiente | Dueño |
|---|---|---|
| 1 | Definir `PRIVACIDAD_SISTEMA=atencionvecino` en el entorno de producción (subirlo al secretos cifrado `secretos-graneros/atencion/produccion.enc.env`, porque el `.env` del servidor se regenera en cada despliegue). | municipio + equipo de despliegue |
| 2 | Mergear la rama, desplegar y correr el comando en el servidor: `php artisan privacidad:comprobar-evidencia-cedula historicas` (y `--registrar` si se quiere la constancia en la bitácora). | despliegue |
| 3 | Anotar el número en el acta con la salida del comando. | municipio |
| 4 | Si el número fuera ≠ 0, decidir la remediación con Jurídica (§5). | Asesoría Jurídica + municipio |
| 5 | Barrer los otros sistemas sin el comando: el de `discapacidad-graneros` existe; el resto de los sistemas con el módulo de privacidad (`inventario-graneros`) no lo tiene. | municipio (prioridad del barrido del 5-dic) |
| 6 | La fase `previa`/`posterior` sobre `privacidad_solicitudes` solo tendrá algo que medir cuando el mesón registre solicitudes; hoy no hay ninguna. | — (informativo) |

## 7. Lo que NO se hizo (a propósito)

- No se borró ni se corrigió ninguna fila de la bitácora, en ningún ambiente.
- No se implantó la fase `limpiar` de `seguridad-graneros`: aquí no aplica y su equivalente en la
  bitácora no existe.
- No se push ni PR: la rama queda local en el worktree, para que la revise quien corresponda.
- No se tocó el entorno de producción (ni `.env`, ni secretos, ni base): la lectura fue de solo
  consulta.
