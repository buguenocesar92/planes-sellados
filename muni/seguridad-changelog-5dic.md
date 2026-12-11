# CHANGELOG del release `seguridad-graneros` (5-dic-2026)

Repo: `/home/cesar/Dev/muni/seguridad-graneros` · PR de release: **#415** (`develop` → `main`, abierto, sin merge al momento de redactar este informe).
Base del diff: `origin/main` (`b433ff78`, que es exactamente la etiqueta `v1.3.12`) → `origin/develop` (`b398cc00`, merge de #396).

---

## 1. Versión propuesta: **v1.3.13** (cierre `## [1.3.13] - 2026-12-05`)

**Evidencia (no es una suposición):**

- La última release publicada es **v1.3.12**, el 2026-12-04 (`gh release list -R Graneros-Municipalidad/seguridad-graneros`, marcado `Latest`).
- La etiqueta `v1.3.12` apunta a `b433ff78`, que **es el HEAD de `origin/main`**: `git rev-list --count v1.3.12..origin/main` → `0`. O sea, `main` está limpio: todo lo que hay en `develop` es nuevo.
- **El repo no declara la versión en ninguna parte**: `composer.json` no tiene campo `version`, `config/app.php` no tiene clave `version`, `README.md` tampoco. No hay archivo `VERSION`. (`git grep "1\.3\.12" origin/develop` sólo encuentra `composer.lock`, y es la versión de una dependencia, no la del sistema.)
- La versión sale **de la etiqueta**: `tools/version-apk.mjs` deriva `VERSION_NAME` y `VERSION_CODE` del tag (`vX.Y.Z` → `mayor*10000 + menor*100 + parche`), y `.github/workflows/apk.yml` se dispara con `tags: ['v*']`. La imagen de producción se etiqueta por SHA (`imagen.yml`), así que el número de release es exclusivamente el del tag.
- Por lo tanto el número siguiente en la cadena es **v1.3.13** (`versionCode` 10312 → 10313).

**¿Hay dos candidatos?** Sí, en el papel, y conviene dejar escrito por qué se descarta el segundo:

| Candidato | Argumento | Veredicto |
|---|---|---|
| **v1.3.13** (parche) | Es el siguiente de la cadena de tags. El repo sube **siempre** de parche: v1.3.12 llevó «Registrar incidente en la sala de operaciones», «Restablecer segundo factor» y el rol «Gestión de riesgo» —todo eso es funcionalidad nueva— y aun así salió como parche. | **Propuesto** |
| v1.4.0 (menor) | El release cambia un campo de un formulario y agrega un comando de artisan. | **Descartado**: contradice la práctica del repo (v1.3.12 ya pidió features sin subir el menor). Además, `versionCode` sube igual (10312 → 10313), así que el teléfono sí detecta la actualización. |

> Si César quiere otra cosa (p. ej. reservar la 1.4.0 para una ventana concreta), que lo diga antes de etiquetar: el número va en el tag, no en un archivo.

---

## 2. Convención del CHANGELOG del repo

**Archivo único: `CHANGELOG.md` en la raíz** (2688 líneas). No hay changelog en `docs/`; `docs/` tiene runbooks, manuales y planes, no registro de versiones.

Encabezado literal del archivo (primeras 5 líneas):

```markdown
# Registro de cambios

Los cambios que le importan a alguien que opera o despliega este sistema.
Formato: [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).
```

**Estructura** (verificada con `grep -n '^##\|^### '` sobre `origin/main`):

```markdown
## [Sin publicar]

### <tipo>
- **Entrada en negrita.** Explicación en prosa de qué cambia para quien usa el sistema,
  qué pasaba antes y qué pasa ahora, con números concretos y los casos de borde.
  **Al desplegar:** qué migración, variable o interruptor hay que tocar (o "nada").
  Candado: `tests/...` (ruta del test que lo fija).

## [X.Y.Z] - AAAA-MM-DD
### Agregado
### Cambiado
### Corregido
### Seguridad
```

Reglas que fija el propio repo (`tests/Unit/ChangelogTest.php`, candado de forma):

1. La **primera** sección es `## [Sin publicar]`.
2. Cada versión cerrada se titula **`## [X.Y.Z] - AAAA-MM-DD`** con fecha real (`checkdate`).
3. Cada versión cerrada lleva al menos una subsección `### ` con el contenido.
4. Las versiones cerradas van **de la más nueva a la más antigua**, sin repetir.
5. El test **no** controla el contenido (a propósito: un candado de contenido pondría `develop` en rojo con la primera PR).

**Orden de las subsecciones** — el de la última versión cerrada (1.3.4) y el canónico de Keep a Changelog: **Agregado → Cambiado → Corregido → Seguridad**. La versión 1.3.2 us además `### Eliminado`, `### Sin cambios a propósito` y `### Lo que NO se hizo`.

**Estilo de cada línea:** viñeta `- `, **negrita en la primera frase con el cambio**, cuerpo en prosa (2ª persona del operador o impersonal), cifras concretas, y cierre con `**Al desplegar:**` y `Candado:` cuando aplica. Sin tablas, sin emojis, sin viñetas anidadas, sin referencias a nombres de ramas.

---

## 3. La entrada, lista para pegar

> Pega **debajo** de `## [Sin publicar]` y **encima** de `## [1.3.4] - 2026-10-29`, para no romper el orden descendente que exige `ChangelogTest`.

```markdown
## [1.3.13] - 2026-12-05

### Agregado

- **Un comando comprueba y cierra la minimización de la evidencia de cédula.** `privacidad:comprobar-evidencia-cedula`
  tiene tres fases para el runbook: `previa` (cuántas solicitudes hay, cuántas conservan el hash del RUN y cuántas no
  descifran, sin tocar nada), `posterior --hasta-id= --total=` (comprueba el resultado contra lo anotado antes) y
  `limpiar` (completa lo que la versión anterior haya escrito durante el corte). La salida son sólo números, así que
  se puede pegar en el acta sin datos personales; una fila que no descifra se cuenta y no se informa, para que ningún
  registro arrastre fragmentos del dato cifrado. Candado:
  `tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php`.

### Cambiado

- **Acreditar la edad en el mesón ya no pide el número del documento.** La pantalla «Acreditar edad» tenía un campo de
  texto libre, «Documento con que se acreditó», y lo que se escribía ahí quedaba en la bitácora: un registro que se
  conserva años y que después no puede editar nadie. El número de la cédula quedaba así como dato personal que ya no
  se puede borrar. Ahora el campo es una lista y se registra **qué tipo de documento** se tuvo a la vista (cédula de
  identidad, pasaporte, certificado de nacimiento u otro documento oficial) y **nunca su número**. Candado:
  `tests/Feature/AcreditarEdadArcopTest.php`.

### Corregido

- **La limpieza de imágenes viejas ya no se agenda sola.** El workflow de limpieza de GHCR se disparaba cada semana y,
  en esa corrida no hay entradas y la simulación valía «no», así que borraba de verdad: unas 513 versiones de la
  organización entre el 11-oct y el 29-nov. Ahora queda sólo la corrida a mano. **Al desplegar:** nada.

### Seguridad

- **La evidencia de la acreditación presencial ya no guarda el RUN ni un hash reversible de él.** Antes guardaba un
  sha256 sin sal del RUN, que se revierte por fuerza bruta en minutos (hay unos 30 millones de RUN posibles): era el
  RUN con otro nombre. Ahora la evidencia de la solicitud queda en «coincide con el documento registrado» y en qué
  funcionario lo acreditó. Una migración limpia las solicitudes ya registradas y deja constancia en la bitácora
  (`privacidad.evidencia_minimizada`); es irreversible a propósito, y su vuelta atrás no hace nada, para no bloquear
  un rollback de despliegue.
  **Al desplegar:** hay una migración (`2026_11_30_120000_minimizar_evidencia_de_cedula_presencial`) y el orden
  previa → migración → posterior está en `docs/DESPLIEGUE.md`, «Paso puntual: minimización de la evidencia de cédula
  (#396)». La migración mide antes y después y aborta sin tocar filas si alguna no descifra; revierte si cambia el
  total o queda algún `run_hash`. Candados:
  `tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php`,
  `tests/Feature/Privacidad/VerificacionPresencialCedulaTest.php`.

- **`laravel-muni-shared` 1.26.0 → 1.27.1: se tapa una fuga de correlación en la anonimización.** La ventana de
  `Bitacora::desvincular()` se calculaba después de anonimizar y de registrar la evidencia: si la transacción cruzaba
  un segundo, la evidencia recibía el `titular_ref` y permitía correlacionar a la persona anonimizada con todas sus
  filas huérfanas. 1.27.1 fija el instante al empezar y trunca al día las marcas de tiempo de la persona anonimizada y
  de lo agrupado. **En producción hay 0 filas afectadas.** **Al desplegar:** sin migraciones ni variables; después
  del despliegue se puede correr `php artisan privacidad:reparar-anonimizaciones` en simulación, como constancia.

- **`web-token/jwt-library` 4.2.8 → 4.2.10: cierran tres avisos de seguridad publicados el 4-dic.** PKSA-y3xw-khw2-xjb1
  (negado de servicio con un JWE de varios destinatarios), PKSA-b2k6-xbsy-xh97 (ECDH-SS lee una llave RSA como escalar
  de curva: permite falsificar tokens) y PKSA-jdx3-g8fs-b4gf (consumo de CPU sin GMP). El paquete llega por
  `minishlink/web-push` y, mientras estuvo en 4.2.8, `composer audit --no-dev` salía rojo en todos los PR. Se fija en
  4.2.10 y no en 4.3.1 para no arrastrar los subpaquetes nuevos de la 4.3.
```

### Variante con bloque `### Legal` (sólo si César lo pide)

El repo **nunca ha usado** una sección `### Legal` (no está en Keep a Changelog 1.1.0, que define Agregado/Cambiado/Eliminado/Corregido/Seguridad). La entrada anterior respeta el formato del repo y deja la privacidad bajo `### Seguridad`, que es donde el repo ya coloca todo lo de la Ley 21.719. Si se quiere el bloque `### Legal` de todos modos, el ajuste es mover **los dos primeros puntos de `### Seguridad`** (la evidencia del RUN y el parche de anonimización) a una `### Legal` nueva, y dejar en `### Seguridad` sólo el `web-token/jwt-library`. `ChangelogTest.php` no lo prohíbe (sólo exige que exista al menos una subsección `### `), pero se aparta de la convención del repo.

---

## 4. Qué se descartó, y por qué

El diff real `origin/main..origin/develop` son **56 commits**, no 27 (la copia local estaba atrasada: `origin/develop` tenía la cabeza `de8712e1`; con `git fetch origin '+refs/heads/*:refs/remotes/origin/*'` aparecieron los merges de #396, #413, #414, #417, #418, #419 y #420). Del diff **neto** (31 archivos) sólo 12 tocan código de aplicación o dependencias; el resto es CI, E2E, planes y tests.

### Descartado por ser plan o documentación interna

| Commits | Qué son |
|---|---|
| `acb9b97b`, `8cf11cb1`, `dd89ef51` | Plan del arquitecto de #396 (`.superpowers/minimax/seg-run-hash/plan.md`, `seg-396-cedula-r2/plan.md`). El propio repo no versiona los planes sellados: `dd89ef51` lo saca del PR a propósito. |
| `51a51d45`, `ed70e593`, `b38dc02e`, `3da1e2b3`, `041c7892`, `3cd5fc11`, `7a0cba36`, `1ab5fd2d`, `97de9771` | Las nueve rondas del plan #416 (`.superpowers/minimax/seg-rastro-doze-gms/plan.md`). |

### Descartado por ser interno del CI / E2E (no lo ve quien usa el sistema)

| Commits | Qué son | Por qué no entra |
|---|---|---|
| `5d2ace91`, `4a5c7ebc`, `f4714ee5`, `30148014`, `b0923650`, `4ab12fe2` (PR #413, #418) | Filtro del CI por rutas + veredicto «CI listo» + margen de Pest + `find` en vez de `ls`. | Es la herramienta del equipo de desarrollo (PR típico de ~31 min → menos). Quien opera el sistema no lo ve. |
| `cf82e40a` (PR #419) | Quita el `schedule:` de `limpieza-ghcr.yml`. | **Excepción: se incluyó en la entrada** (sección «Corregido»), porque cambia lo que hace el pipeline que publica las imágenes de producción y porque explica por qué faltan ≈513 versiones. Si César prefiere un changelog estrictamente funcional, se quita esa viñeta sin romper nada. |
| `b8d91324`, `3d6cf1bf`, `b17627fe`, `dbe04fac`, `45fac2d6`, `5a8c037b` (PR #417, cierra #416) | Arreglo del E2E del APK (calentamiento de Play Services, guarda de PID, medición desde la apertura efectiva). | Arregla el arnés de medición, no el sistema: la app y el servidor no perdían nada (recibidos = entregados = filas, 0 rechazos). |
| `7fd3ccf9`, `6c604f43`, `bbf6bccf`, `c6e183d0` | Higiene de los propios tests de privacidad: que una aserción fallida no vuelque el RUN, el hash ni la fila cifrada en el log del CI. | No cambian el comportamiento del sistema. **Ojo de seguridad**: es la razón por la que el paquete `laravel-muni-shared` y `web-token` no imprimen datos de nadie en los logs del runner. |

### Descartado por ser documentación interna

| Commits | Qué son |
|---|---|
| `5c267042` | `README.md`: actualiza el número de pruebas (7049+ → 7177+). |
| `47394222` | `docs/DESPLIEGUE.md`: el runbook de la minimización. **No se descarta**: su contenido se resumió dentro de la entrada de `### Seguridad` («Al desplegar»), que es como el repo documenta los pasos puntuales. |

### Merges sin contenido propio

`62e35877`, `ba2c0f42`, `c29ed701`, `4d389915`, `f48a6343`, `584f160a`, `e2b5bb50`, `dd8ea0b5`, `5fc0c352`, `80ef7e9f` — son merges de `develop` dentro de las ramas de trabajo. No aportan nada por sí mismos.

### Fuera del release

- **PR #421** («CI en todo PR aunque solo cambie documentación»): está **abierto**, no mergeado. No entra en v1.3.13.

---

## 5. Avisos para la revisión

1. **El «Sin publicar» es un backlog, no una cola de este release.** La última versión cerrada en el `CHANGELOG.md` es **1.3.4 (2026-10-29)**; desde ahí el archivo acumula ~880 líneas que describen **ocho releases ya publicados** (v1.3.5, v1.3.6, v1.3.7, v1.3.10, v1.3.11, v1.3.12). O sea: el `CHANGELOG.md` está atrasado en el changelog, aunque el test de forma pasa.

   Consecuencia práctica: **no se puede cerrar el «Sin publicar» tal cual como si fuera sólo este release** —eso le atribuiría a v1.3.13 ocho releases de contenido. Y **tampoco se puede volcar la entrada de arriba encima** sin perder el backlog. Dos salidas, a elegir por César:

   - **A (recomendada, y la que sigue el texto de arriba):** se inserta `## [1.3.13] - 2026-12-05` con la entrada de este informe, y **el backlog se queda como está** —es decir, el «Sin publicar» actual se conserva arriba como bloque acumulado sin cerrar, y la 1.3.13 va debajo. El archivo queda con dos bloques de pendientes y una versión cerrada en el medio; el test de forma **pasa igual** (la primera sección sigue siendo `## [Sin publicar]`, la 1.3.13 > 1.3.4, no hay versión repetida).
   - **B (la del repo, si se prefiere un archivo limpio):** cerrar el acumulado como una versión única. Requiere decidir de antemano qué etiqueta lleva ese bloque (p. ej. `## [1.3.5 - 1.3.12] - 2026-12-04`), cosa que **el test no acepta** (exige `X.Y.Z`), así que habría que partir el backlog en ocho versiones cerradas con sus fechas reales. Es un trabajo aparte; no se hizo acá.

2. **El `CHANGELOG.md` de `develop` ya trae las dos líneas de la entrada de #396** (`383b8b72` y `47394222`), redactadas así: «La acreditación presencial ya no guarda un hash reversible del RUN…». La entrada de este informe **reemplaza esa redacción** por la que pide el encargo («la evidencia ya no guarda el RUN ni un hash reversible de él») y agrega lo que faltaba: el campo de tipo de documento, el comando, el paquete compartido y `jwt-library`. Si se pega la entrada de arriba, hay que **borrar las dos líneas de #396 que ya están en `develop`** (líneas 697-698 de `CHANGELOG.md`) para no duplicar.

3. **Prerrequisitos de despliegue** de esta entrada (ya documentados en `docs/DESPLIEGUE.md`, pero conviene revisarlos antes de aplicar migraciones):
   - La migración `2026_11_30_120000_minimizar_evidencia_de_cedula_presencial` **no se revierte**: su `down()` es un no-op deliberado. Un rollback de despliegue la deja aplicada.
   - El orden es **previa → migración → posterior**, y la previa se corre sobre la imagen nueva **sin levantarla**. Con salida 1 (filas que no descifran) el proceso se detiene: hay que resolverlo antes de migrar.
   - `APLICAR_MIGRACIONES=true` para que corra; después se apaga.
   - El respaldo lo hace `imagen.yml`; conviene confirmar que está verificado antes de encender migraciones.
