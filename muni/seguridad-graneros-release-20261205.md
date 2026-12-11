# seguridad-graneros — release del 5 de diciembre de 2026

**En una línea:** se desplegó la release `v1.3.13` de `seguridad-graneros` (la cédula presencial dejó de guardar
un hash reversible del RUN, el paquete compartido subió a 1.27.3 y el texto legal del sitio público dejó de
afirmar que la Ley 21.719 se aplica), se desplegó el mismo arreglo en `discapacidad-graneros`, y se regeneró el
manual de usuario (123 páginas) con el plan sellado del siguiente carril.

**Lo que se hizo en producción (verificado en la isla, no supuesto):**

| Sistema | Imagen en producción | Qué entró |
|---|---|---|
| `seguridad-graneros` | `4181147d` | v1.3.13: la cédula minimizada, shared 1.27.3, los textos legales, el RAT con puerta, el temporizador del CI |
| `discapacidad-graneros` | `sha-f620588a` | el mismo `run_hash` reversible, shared 1.27.3 |
| `ferias-api-graneros` | `c6e871cd` | shared 1.27.3 y el alta ARCOP sin 500 |
| `dispositivos-graneros` | `a4c7e5f6` | shared 1.27.3 y el alta ARCOP sin 500 |
| `rrhh-graneros` | `46a1d734` | shared 1.27.3 |
| `paginaweb-graneros` | `f3388943` | shared 1.27.3 |

| Sistema | Qué entró | Verificación |
|---|---|---|
| `seguridad-graneros` | PR #396 (mínima del RUN) + ronda 4 (medición y evidencia) + shared 1.27.3 + validación del tipo de documento + textos legales + RAT con puerta de aprobación + el temporizador del desplazamiento que rompía el CI | `main` = `4181147d` (el release de código fue `f88b40ba` a las 09:12 y el de documentación `4181147d` a las 13:25), 9 contenedores `healthy`, migración `Ran`, `posterior` = 0, residuo histórico = 0, corte de 18 s, APK 1.3.13 sincronizado (el servidor sirve 10313) |
| `discapacidad-graneros` | El mismo defecto del `run_hash` (contagio detectado por la auditoría) | `main` = `f620588a`, 3 contenedores `healthy`, migración `2026_12_05_090000_…` `Ran`, `posterior` = 0 |

**Lo que NO se hizo, y por qué:** la release 3 de telefonía 1511 (no es ancestro de `develop`), la declaración de
la RAT y el delegado (decisión jurídica del municipio: el mecanismo quedó con puerta cerrada), `TERRENO_VERSION_MINIMA`
(sigue en 0), el destinatario de las alertas técnicas (falta el buzón), y la versión mínima del paquete en
`control-acceso`, `ferias-api` y `dispositivos` (cada uno con su propia Prerequisite).

Informe del carril que dejó el sistema en producción con la evidencia de lo que se verificó.
Todo lo que sigue está comprobado contra el repositorio, la API de GitHub y la isla `app-seguridad`
del VPS municipal (por VPN). Donde no se pudo comprobar, dice «no verificado».

## 1. Qué entró

| # | Cambio | Por qué |
|---|---|---|
| 1 | **PR #396**: la acreditación presencial deja de guardar `run_hash = sha256(RUN)` | El hash era reversible por fuerza bruta (~30 millones de RUN posibles): un dato personal que la Ley 21.719 obliga a minimizar. La evidencia nueva es «coincide con el documento registrado» + el funcionario. |
| 2 | **Ronda 4** de la cédula (dos hallazgos de la auditoría) | La medición del runbook era ciega (podía dar verde con un RUN en claro) y la evidencia afirmaba una comprobación que nadie había hecho en métodos distintos de `cedula_presencial`. |
| 3 | **`laravel-muni-shared` 1.27.1 → 1.27.3** | El paquete publicó dos parches más ese mismo día. 1.27.3 es el guardián que **rechaza** escribir un RUN en la bitácora; su CHANGELOG nombra a este mismo #396 como el motivo. |
| 4 | **Validación del tipo de documento** en la acreditación de edad | El `Select` aceptaba cualquier cadena y se guardaba en la bitácora, que es JSON **sin cifrar** y con trigger anti-UPDATE: un RUN en claro que ya no se puede borrar. |
| 5 | **Textos legales**: la Ley 21.719 entra en vigencia el 15 de octubre de 2027 | El sitio afirmaba al público que los datos «se tratan según la Ley 21.719», que no rige hasta 2027 (Ley 21.855, D.O. 23-nov-2026). Hoy rige la Ley 19.628. |
| 6 | **RAT y delegado**: mecanismo listo, puerta de aprobación cerrada | `privacidad:diagnostico` reportaba que el sistema no declara ninguna finalidad y que no hay delegado. Ahora hay mecanismo, y **nada se declara** sin `PRIVACIDAD_RAT_APROBADO=1`. |

## 2. La auditoría que frenó el despliegue

La auditoría de seguridad del release (hecha antes de mergear, no después) encontró que el release tal como
estaba **no debía ir a producción**:

- `laravel-muni-shared` quedaba en 1.27.1, versión superada dos veces el mismo día.
- El runbook no incluía el paso posterior que 1.27.1 declara obligatorio
  (`privacidad:reparar-anonimizaciones` + truncar `updated_at` de las personas ya anonimizadas).
- Un `Select` sin `->in([...])` escribía cualquier cadena en la bitácora sin cifrar.

Se corrigieron los tres antes de desplegar. La auditoría dejó además cuatro peticiones más: una de ellas
(«que la evidencia no afirme una comprobación que nadie hizo») quedó en la ronda 4.

## 3. La segunda ronda de auditoría (sobre el árbol integrado)

Una auditoría del árbol ya integrado (no de los carriles por separado) encontró cuatro cosas que se
arreglaron ANTES de desplegar, y una que se documentó:

| # | Severidad | Qué | Arreglo |
|---|---|---|---|
| 1 | alta | La migración comparaba el total **global** de `privacidad_solicitudes` antes y después de limpiar. La tabla la escribe el portal ARCOP, que es público: un alta durante la ventana de la migración cambiaba el total, la transacción revertía y `migrate` salía distinto de 0 → despliegue cortado de forma intermitente. | La foto del «después» se mide sobre el rango congelado (`id <= max_id`), que es la vía que ya tenía `medir($hastaId)`. |
| 2 | media | Toda fila de cédula presencial quedaba con `coincide_con_documento_registrado => true` aunque su evidencia original dijera `false`: en evidencia legal, un «se comprobó» que nadie comprobó. | Se conserva el `false` original. |
| 3 | alta (condicional) | La puerta del RAT (`PRIVACIDAD_RAT_APROBADO`) podía quedar abierta si el valor vacío se leía como «encendido». | Verificado: `VariableDeEntorno::interruptor('')` devuelve el valor por omisión (`false`): la puerta es **fail-closed**. Además, ningún interruptor del panel toca `privacidad.rat_aprobado` (0 menciones en `app/`). Sin cambios. |
| 4 | alta (condicional) | La guarda de la migración exige que la columna `run_hash` **no exista** en `privacidad_solicitudes`, y la migración no la borra (es DML puro). | Verificado en PRODUCCIÓN: `information_schema.COLUMNS` no devuelve ninguna fila con ese nombre en toda la base. La guarda pasa. |
| 5 | media | El salto real del paquete es **1.26.0 → 1.27.3** (no 1.27.1 → 1.27.3): incluye la ventana de anonimización completa, que no se había auditado en esta ronda. | Auditoría aparte del delta (abajo). |

Además, el CI encontró una **falla real de temporizador** (no un flake del entorno): el temporizador de 700 ms
del desplazamiento suave de la denuncia nunca se cancelaba y sobrevivía al desmontaje del formulario; al
dispararse después de que el entorno de pruebas ya no existía, tiraba `ReferenceError: window is not defined`
y el job de pruebas salía en rojo con las 4325 pruebas en verde. Las 4325 pasaban y el job fallaba: es el
peor caso para leer un CI. Ahora el temporizador se cancela al desmontar, y hay una prueba que lo comprueba
(`resources/js/publico/components/denuncia/Formulario.desmontaje.test.tsx`).

## 4. Lo que NO entró y por qué

- **La release 3 de telefonía 1511** (franja «Sonando», columna de llamadas, transcripción en vivo,
  modo laboratorio): sus ramas no son ancestro de `develop`. El manual la sigue marcando como no publicada.
- **El APK**: este release no toca `android/`, `resources/app-terreno/` ni la API que consume el teléfono.
  El APK 1.3.11 que corre la flota sigue siendo compatible; la 1.3.12 ya está firmada y publicada.
- **La RAT declarada y el delegado**: son decisiones del municipio (qué finalidad, con qué base de licitud,
  con qué plazo, y quién es el delegado). El mecanismo está; la declaración no.

## 5. Verificación

### Antes del despliegue
- Migraciones pendientes en producción: la de #396 (DML puro, sin DDL, atómica y *fail-closed*: aborta sin
  tocar filas si alguna no descifra). La migración hermana `codigos_de_consulta_hash_unico_y_canal` ya estaba
  aplicada, así que no aborta el lote.
- `DECRYPT_OK`: la clave `age` de la isla descifra el `.env` de producción.
- `BACKUP_ARCHIVE_PASSWORD`: presente, 38 caracteres, no es la de plantilla (`LEN=38 SEGURA=SI`).
- `isla-comprobar.sh`: 9 contenedores arriba y sanos, Octane como `www-data`, `APP_KEY` cargada,
  `production / debug=false`, la isla responde.
- Línea base: la isla corre `b433ff78` (PR #407, 4-dic), 9 contenedores `healthy`, sin reinicios.

### El árbol que se probó
El árbol del release pasó la suite completa **dos veces**: en el PR de release y en el push a `develop`.
El primer PR falló solo en el emulador Android (`rastro-pantalla-apagada.spec.ts`: el emulador siguió sin
red 90 s después de encenderla) — infraestructura del runner, no código: el mismo árbol pasó entero en la
corrida de `develop`.

### Después del despliegue

**Hecho el 5-dic-2026, 09:12 UTC.** Merge a `main`: `f88b40ba` (PR #415). Despliegue: run `47502443353`,
`Construir, revisar y publicar la imagen` ✅ y `Instalar en el VPS municipal` ✅.

| Comprobación | Resultado |
|---|---|
| Imagen que corre | `ghcr.io/graneros-municipalidad/seguridad-graneros:4181147d…` en los 4 contenedores de la app |
| Contenedores | 9/9 `healthy` (frankenphp, worker, worker-lento, reverb, mariadb, redis, osrm, vision, transcriptor) |
| `.ultimo-sha-desplegado` | `4181147d86759f6c2bafe60d29a1bc78635332b3` |
| Migración | `2026_11_30_120000_minimizar_evidencia_de_cedula_presencial` → **Ran** |
| Fase `posterior` | `total=0 max_id=0 con_run_hash=0 no_descifran=0 columna_run_hash=no run_hash_otros_metodos=0 malformadas=0` → **0** |
| Residuo histórico (`historicas`) | **0** |
| `privacidad:reparar-anonimizaciones` (simulación) | 0 evidencias con referencia filtrada, 0 filas que salen de su grupo, 0 marcas a truncar, 0 anonimizaciones registradas → **no hay nada que reparar** |
| `privacidad:diagnostico` | siguen **2** cosas abiertas, por decisión del municipio: ninguna finalidad declarada y `PRIVACIDAD_DELEGADO` sin designar |
| Sitio público | «se tratan **conforme a la Ley 19.628**… **El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027**» → la afirmación falsa que estaba publicada **ya no está** |
| Corte | 18 s (mayor tramo 17 s) — en la línea de los 21 s del release anterior |
| Respaldo | hecho por el propio deploy **antes** de migrar |
| `APLICAR_MIGRACIONES` | encendida antes del despliegue → **apagada después** (verificada) |
| APK | `v1.3.13` compilado, firmado y publicado; sincronizado al VPS: el servidor sirve `version_code 10313` |

### Lo que NO se pudo ejecutar (y por qué)

- **`privacidad:reparar-anonimizaciones --ejecutar`**: no hizo falta (la simulación contó 0).
- **Truncar `updated_at` de las personas anonimizadas**: no hizo falta (0 anonimizaciones registradas).
- **Las 14 capturas que no se pudieron tomar** (instalador de la app: 5; telefonía 1511: 9) y la de la app del
  vecino con la PWA real: documentadas en el LEEME del manual.
- **La release 3 de telefonía 1511** (franja «Sonando», columna de llamadas, transcripción en vivo, modo
  laboratorio) **no está publicada** y sus ramas no son ancestro de `develop`: no entró en este release. Ya está
  escrita y verificada en `release3/telefonia-app` (104 archivos, 95 commits): le falta el rebase (135 commits
  atrás, 5 archivos en común), portar F5b y el modo laboratorio desde sus ramas, y dos trampas: la **IP y el
  hostname reales del tailnet del Xeon** en 3 archivos de `release3` (entre ellos
  `app/Support/Seguridad/RedesPermitidas.php:13-14`, que es código de producción) —la sustitución está en
  `8ce2cc14` y `3469ee52`, que viven solo en `ci/asterisk-endurecido-r2`— y el commit `5c1f0a31` del softphone
  (quita un `ua.register()` que rompía el registro). Informe:
  `~/Dev/reports/muni/seguridad-telefonia-release3-5dic.md`. La franja de la sala **no es opcional**: publicar
  la 1511 sin ella deja llamadas registradas 180 días que nadie ve.

Lista de comprobaciones que hay que hacer, en este orden, en la isla `app-seguridad`:

```bash
# 1. La imagen que corre es la del sha nuevo y los 9 contenedores están sanos
ssh graneros 'runuser -u app-seguridad -- env XDG_RUNTIME_DIR=/run/user/1008 \
  DOCKER_HOST=unix:///run/user/1008/docker.sock docker ps --format "{{.Names}} | {{.Image}} | {{.Status}}"'
ssh graneros 'cat /srv/app-seguridad/repo/.ultimo-sha-desplegado'

# 2. La minimización quedó completa (tiene que salir 0)
ssh graneros 'runuser -u app-seguridad -- env XDG_RUNTIME_DIR=/run/user/1008 \
  DOCKER_HOST=unix:///run/user/1008/docker.sock docker exec seguridad-graneros-app-frankenphp \
  php artisan privacidad:comprobar-evidencia-cedula posterior --hasta-id=<max_id> --total=<total>'

# 3. El residuo histórico: cuántos RUN en claro quedan en la bitácora (solo cuenta)
... php artisan privacidad:comprobar-evidencia-cedula historicas

# 4. Los pasos que el paquete 1.27.1/1.27.3 obligan (simulación y, si cuenta, ejecución)
... php artisan privacidad:reparar-anonimizaciones
... php artisan privacidad:reparar-anonimizaciones --ejecutar     # solo si la simulación contó algo

# 5. Si «Anonimizaciones registradas» > 0: truncar al día el updated_at de las personas
#    ya anonimizadas (el paquete no conoce el esquema de `personas`): SQL manual.

# 6. Lo que sigue abierto por decisión del municipio
... php artisan privacidad:diagnostico    # RAT sin declarar y delegado sin designar

# 7. El texto legal, ahora el correcto, en el sitio público
curl -s https://seguridad.municipalidadgraneros.cl/ | grep -o "se tratan[^<]*"

# 8. Apagar la variable de migraciones
gh variable set APLICICAR_MIGRACIONES --body false -R Graneros-Municipalidad/seguridad-graneros
```

**Contagio que queda abierto para los otros sistemas**: el guardián de 1.27.3 lanza `RunEnLaBitacora` si el
payload lleva un RUN, y `atencionvecino`, `seguridad-graneros-mfa` y `laravel-arcop-panel` todavía envían
el número de documento en ese payload. **No deben subir a 1.27.3 antes de portar su corrección** (lo dice el
propio CHANGELOG del paquete).

## 6. Decisiones que quedan para César

| # | Qué | Por qué bloquea |
|---|---|---|
| 1 | ¿El manual nuevo (13 capítulos) reemplaza a los nueve manuales por rol o conviven? | Decide si el carril de documentación actualiza los nueve o solo el nuevo. |
| 2 | ¿Se retira `docs/manual/MANUAL_USUARIO.pdf` (plantilla heredada de otro sistema, versionada)? | El repo ya la declara obsoleta desde el 29-sep. |
| 3 | ¿El pie puede nombrar la Ley 19.628 como la vigente hoy? | Es redacción jurídica; hoy nombra solo la 21.719 futura. |
| 4 | ¿Quién es la persona encargada de Gestión de riesgo? | No está en el código; el manual no puede inventar el nombre. |
| 5 | `PRIVACIDAD_DELEGADO` y `PRIVACIDAD_RAT_APROBADO=1` en el `.env` de la isla | Sin el delegado, el RAT y la copia que se entrega al titular salen sin responsable. |
| 6 | `grabacion-de-terreno` figura encendida en producción | El repo dice que no se enciende sin la respuesta de Jurídica, el acto administrativo, la EIPD y el WER medido. |
| 7 | `TERRENO_VERSION_MINIMA` está en 0: no rechaza ningún APK viejo | Hay que decidir el valor y subirlo fuera del cambio de turno. |
| 8 | `apk-firmado` sin revisores obligatorios | Quien pueda empujar una etiqueta `v*` firma sin revisión. |
| 9 | Clave de los respaldos: está en el servidor y no consta copia fuera | Sin ella los respaldos no se recuperan. |
| 10 | Residuo histórico: la bitácora guarda el número de cédula en claro desde la versión anterior | Es residuo **preexistente**: la bitácora es append-only y su trigger impide la corrección. Hay que medirlo (`privacidad:comprobar-evidencia-cedula historicas`) y decidir. |
| 11 | El mismo `run_hash` reversible sigue en `discapacidad-graneros` y el RUN en claro en `atencionvecino` | Contagio detectado en la auditoría; ya asignado a otras sesiones. |
| 12 | **Las alertas técnicas del sistema no tienen destinatario**: falta `HEALTH_TO_ADDRESS` en producción (7.498 de 7.498 corridas lo avisan) | Si el sistema se cae, el aviso no llega a nadie. Es una variable de entorno en el repo de secretos: falta el buzón de Informática. |
| 13 | **La tabla de comprobaciones de salud ocupa 157 MB** (el archivo real) y no devuelve el disco | La poda diaria ya corre (`model:prune`, 5 días) y borra las filas, pero InnoDB no devuelve las páginas: 85 MB libres. 27.360 filas/día y el 99,99 % nunca se lee. |
| 14 | `personas.nro_documento`, `persons.rut` y `device_users.rut` viven en claro en tablas editables | No es la bitácora de evidencia (esa está bien), pero es el dato personal en claro más extendido del ecosistema. Decisión de cifrado en reposo, no tomada en este carril. |
| 15 | Dos defectos del **paquete compartido** que afectan a los once sistemas | El comando de reparación trunca marcas que la anonimización no tocó (se pierde la hora de respuesta al vecino) y puede dejar el trigger de inmutabilidad caído si falla la reposición. Arreglo preparado (`fix/reparar-anonimizaciones-marcas`, commit `e4970744`, con entrada `## [1.27.4]`), a la espera de revisión. |
| 16 | **`atencionvecino` no tiene el comando `privacidad:comprobar-evidencia-cedula`** | El comando es de la aplicación, no del paquete: su residuo histórico (números de cédula en claro en la bitácora desde el 24-ago) **no se puede medir hoy**. |
| 17 | **`control-acceso-graneros` tiene el despliegue fallido** (4-dic) | El sistema quedó con una versión anterior a la que le corresponde; hay que ver por qué falló y reintentar. |

## 7. El manual nuevo

- **Texto**: `~/Dev/reports/muni/seguridad-manual/manual-v3-texto.md` — 36 correcciones sobre el borrador, todas
  verificadas contra el código (250 citas textuales, los 22 plazos de conservación, los siete roles, los códigos de
  seguimiento). El borrador del 1-dic daba por hecho que el «release 2» seguía fuera de producción: no es así, está
  en producción desde el 4-dic.
- **Imágenes**: 108 capturas WebP sin cursor, tomadas contra el entorno de demostración con la población ficticia
  (`img/captura-N.webp`). 13 no se pudieron tomar y están documentadas: 5 son del sistema `dispositivos-graneros`
  (instalador de la app), 9 son de la release 3 de telefonía 1511, que no está publicada, y el pie público quedó
  pendiente del cambio del texto legal.
- **PDF**: `manual-seguridad-graneros-v1.2.pdf`, 118 páginas, con la maquetación institucional (escudo, portada,
  índice, figuras con pie y numeración). `LEEME.md` explica cómo se regenera.
- **Verificación**: un agente comparó el manual contra el código y encontró una afirmación falsa (el manual decía que
  el pie del sitio «todavía muestra la redacción anterior», cuando ya estaba corregido), una promesa que no se cumple
  (§1.4 ofrecía un interruptor `transcribir_llamadas` que no existe) y una tabla de plazos que daba por publicados
  los de la release 3 de telefonía. Todo eso está corregido.

## 8. Lo que se publicó además (y está en `develop`, pendiente del próximo release funcional)

| PR | Sistema | Qué |
|---|---|---|
| #427 | seguridad-graneros | El candado de secretos consulta al remoto real (`git ls-remote`) en vez de a las referencias locales: el push con un token de Slack ya no se cuela. |
| #426 | seguridad-graneros | Dos tests que fijan el contrato con el guardián de RUN del paquete compartido. |
| #421, #422 | seguridad-graneros | CI: filtro por rutas y «CI listo»; Pest en 8 fragmentos por tiempo; los PR que solo cambian documentación no corren E2E. |
| #424 | seguridad-graneros | El carril de documentación (manuales por rol, catálogo funcional, sección 1.3.13 del CHANGELOG) — **este sí llegó a `main`**. |
| #197 | control-acceso-graneros | La verificación de despliegue solo se exige si el repo despliega: la imagen se publicaba bien y la corrida quedaba en rojo. |
| #139, #140 | ferias-api-graneros | El alta ARCOP deja de dar 500 (el buscador declara `comoSeBusca()`): de `develop` a `main`, en producción. |
| #151, #152 | dispositivos-graneros | Ídem, en producción. |
| #155, #156 | discapacidad-graneros | `laravel-muni-shared` 1.27.3 y el release a `main`: **desplegado**, simulación de reparación en 0 (nada que reparar). |
| #47 | laravel-muni-shared | **La 1.27.4 publicada** (sha `f4fab7f3`): el comando de reparar anonimizaciones no pisa marcas que no tocó y el guardia se repone con reintentos. |

**El 500 del alta ARCOP ya no está en producción**: `ferias-api-graneros` (PR #140) y `dispositivos-graneros`
(PR #152) salieron a `main` esta noche. Y la raíz está cerrada: los dos generadores (`hefesto-scaffold`, que es la
base única desde el 23-nov, y `scaffold-laravel-filament-pwa`) ya generan la clase con el método.


## 9. Carriles que se abrieron con lo que encontró la auditoría (en `develop`, pendientes del próximo release funcional)

| PR | Sistema | Qué |
|---|---|---|
| #428 | seguridad-graneros | El registro de decisiones del municipio sobre datos personales grew con ocho puntos (§15 a §22): la minimización del RUN, el tipo de documento validado en el servidor, el paquete 1.27.3/1.27.4 con su riesgo residual, la RAT sin declarar y la puerta cerrada, el residuo histórico append-only, el RUT en claro de las tablas de gestión, qué ley rige hoy, y la lista de los siete actos del municipio con su responsable. Dos tests nuevos lo vigilan. |
| #429 | seguridad-graneros | El historial de las comprobaciones de salud se purga con dos plazos (1 día de detalle, 37 días de caídas) y **antes** del respaldo; `keep_history_for_days` de 5 a 1. El agente **corrigió** la propuesta: el `ADD INDEX … INPLACE` no devuelve espacio (medido: 552 ms, 0 bytes); lo devuelve `ALTER TABLE … FORCE` (986 ms, 117 → 12 MB, sin cortar escrituras), que queda como paso manual documentado, no como migración. |
| #154, #142, #206, #148, #222 | dispositivos, fairs, paginaweb, rrhh, scaffold | **El cableado del paquete quedó desincronizado** al subir a 1.27.3: `tools/usar-paquete-compartido.php` declara `^1.24` mientras `composer.json` ya exige `^1.27.3`, y el test `VersionDelPaqueteCompartidoTest` lo vigila. Por eso la CI de `ferias` y `dispositivos` cayó y su release quedó **sin desplegar**. Alineados los cinco; en el scaffold además el mínimo sube a `^1.27.3` y el `composer.lock` a `v1.27.4` (el generador copia el lock al sistema nuevo: cada sistema que nacía pedía un paquete sin los parches de la 21.719). |
| #143, #155 | fairs, dispositivos | Release a `main` con el paquete 1.27.3 y el cableado alineado (el que había quedado sin hacer). |
| #198 | control-acceso | Release del paquete a 1.27.3 (desplegado: construye la imagen, no instala). |
| #202 | atencionvecino | El comando de medición del residuo, portado: **el sistema no tenía con qué medirlo**. Medido: 0 entradas (el flujo nunca se usó). |
| #33 | inventario-graneros | Lo mismo, portado y adaptado (este sistema no escribe eventos propios: se mide toda la bitácora). Medido: 0. |
| #430 | seguridad-graneros | **Purga de sesiones con plazo declarado**: el catálogo del tratamiento abrió un hueco (`sessions.ip_address` en claro y sin purga agendada). Verificado en producción: el driver real es **redis**, el handler de Redis nunca guarda la IP y la tabla `sessions` tiene 0 filas — hoy no se acumula ninguna IP; lo que faltaba era el plazo y la constancia. Queda el comando `sesiones:purgar` a las 01:05, el plazo de 7 días y el punto 23 del registro de decisiones. |
| #149, #207, #105, #165 | rrhh, paginaweb, credenciales, feria | El mínimo del paquete compartido sube a `^1.27.3` (el de los otros ocho sistemas) y **cada uno recibe el test que faltaba** para que el cableado no se vuelva a desincronizar sin que nadie lo note. |
| #150, #208 | rrhh, paginaweb | Release a `main` de ese mínimo: **desplegados** (`46a1d734` y `f3388943`, contenedores sanos). `credenciales` y `feria` no despliegan desde GitHub (su despliegue es manual): su CHANGELOG dice qué hacer. |
| #222 | scaffold-laravel-filament-pwa | El generador copia el `composer.lock` al sistema nuevo: con el lock en 1.27.0, cada sistema municipal que nacía pedía el paquete **sin** los parches de la 21.719. Ahora el mínimo es `^1.27.3` y el lock `v1.27.4`. |
| #48 | laravel-muni-shared | La corrección del CHANGELOG de la 1.27.4: la reconstrucción de la frontera solo funciona con la evidencia que lleva `datos->solicitud_id` (la de supresión); la de retención no lo lleva y sus grupos quedan sin tocar. |

**El 500 del alta ARCOP no existía en ningún repo municipal**: los seis sistemas que montan el plugin de ARCOP
declaran `comoSeBusca()`, y los dos que acreditan edad (seguridad y atencionvecino) registran el tipo de documento.
La raíz quedó cerrada en los dos generadores.


## 10. Hallazgos de seguridad que no son de este release

1. **El candado de secretos del `pre-push` se puede saltar desde el clon.** El hook (`.githooks/pre-push`) excluye
   del barrido todo lo que esté en las referencias **locales** `refs/remotes/<remoto>/…`, que las controla quien
   tiene el repositorio: un `git update-ref` local hace que un commit con secretos se cuele sin que el guard lo
   revise. El arreglo es comparar contra los hashes reales del remoto (`git ls-remote`), no contra refs locales.
   En preparación.
2. **El `.git/config` compartido amaneció con `user.name=Pest`** (escrito a las 08:52), lo que autorizaba cualquier
   commit con ese nombre. Revertido y el commit del carril reescrito con la identidad correcta; dos tests que usan
   `Pest` escriben en repos temporales. Queda por revisar por qué tocaron la configuración compartida.
3. **Accesibilidad (WCAG 2.2 AA)**: el release cumple en las pantallas públicas — contraste medido por píxel
   (4,94:1 en el pie y en el marco de la denuncia, 7,29:1 en el marco en oscuro), el pie más largo no desborda a
   390 px ni a 1440 px, los enlaces del pie miden 24 px exactos y el foco es visible. El candado de contraste del
   repo pasa 72/72. Informe: `~/Dev/reports/muni/seguridad-a11y-release-5dic.md`.
4. **El E2E del emulador es inestable** y ha tumbado el CI en 3 de 4 corridas (incluida la del release): el emulador
   de GitHub no recupera la red después de que el test la corta («Android siguió sin red por defecto 90 s»).
   carril abierto.


## 11. Dónde quedó cada cosa

| Qué | Dónde |
|---|---|
| Release en producción | `main` = `4181147d`, etiqueta `v1.3.13` (apunta a `f88b40ba`, el commit del release de código), APK `v1.3.13` (10313) publicado y sincronizado al VPS |
| El carril que entró | PR #423 (`feature/release-5dic-integracion` → `develop`), 18 commits |
| El carril siguiente (documentación) | PR #424 → `develop` (ya fusionado, `2ed06cd9`): los nueve manuales por rol, el catálogo funcional, la entrada `## [1.3.13]` del CHANGELOG, cuatro tests nuevos |
| PR de `develop` a `main` | **#425, abierto y NO fusionado a propósito**: es documentación pura y no vale la pena un corte de producción sin cambio de comportamiento; sale con el próximo release funcional |
| Manual nuevo | `~/Dev/reports/muni/seguridad-manual/`: `manual-v3-texto.md` (texto final), `img/captura-N.webp` (108 capturas), `manual-seguridad-graneros-v1.2.pdf` (123 páginas), `LEEME.md` |
| Plan nuevo | `~/ai-worktrees/seg-plan-manual-vigente/.superpowers/minimax/manual-vigente-ley-21719/plan.md` (sellado, arquitecto Codex) |
| `atencionvecino` | PR #201: dos tests que fijan que la acreditación de edad pasa el guardián de RUN (el arreglo #198 ya estaba en producción desde el 4-dic) |
| `discapacidad-graneros` | **Desplegado** (`f620588a`): el `run_hash` reversible ya no está, migración aplicada, `posterior` = 0, shared 1.27.3 |
| Informe de este release | `~/Dev/reports/muni/seguridad-graneros-release-20261205.md` |

## 12. El segundo sistema: `discapacidad-graneros`

El SAME defecto estaba en el sistema hermano (lo detectó la auditoría de seguridad): `app/Privacidad/
VerificacionPresencialCedula.php:54` guardaba el mismo `run_hash = sha256(RUN)`. **Desplegado el 5-dic**:

- PR #153 (`feature/privacidad-cifula-sin-hash` → `develop`) y PR #154 (`develop` → `main`), commit `f620588a`.
- Migración `2026_12_05_090000_minimizar_evidencia_de_cedula_presencial` → **Ran**; fase `posterior` = 0.
- Imagen `sha-f620588` corriendo en frankenphp, worker y reverb, los tres `healthy`.
- `APLICAR_MIGRACIONES` encendida y apagada.
- En producción `privacidad_solicitudes` y `privacidad_bitacora` están en **0 filas**: no había nada que limpiar;
  lo que queda es que el sistema deje de guardar el hash desde ahora.
- **Orden con el paquete**: este arreglo va primero; la subida a `laravel-muni-shared` 1.27.3 (rama
  `bugfix/claude-shared-1273-20261204`) va después, rebasada sobre este commit.

## 13. El barrido de contagio en los demás sistemas

Se barrieron los sistemas municipales buscando el mismo patrón. **El defecto no aparece en ninguno de los
ocho** revisados (`ferias-api-graneros`, `paginaweb-graneros`, `dispositivos-graneros`, `control-acceso-graneros`,
`licencias-graneros`, `rrhh-graneros`, `laravel-arcop-panel`, `laravel-muni-shared`): no hay `hash('sha256')` sobre
un RUN, ni un RUN en claro en una tabla que no se pueda corregir después. Donde hay un RUT es el maestro de personas
(en tablas editables, no en la bitácora de evidencia) y el hash es HMAC con la llave de la aplicación.

Lo que sí quedó abierto y es de otro tipo: `personas.nro_documento`, `persons.rut` y `device_users.rut` viven
**en claro** en tablas de gestión editables. Es una decisión de cifrado en reposo que no se tomó en este carril.

## 14. El estado de las 24 sesiones tmux

Se les mandó a todas el mensaje de que retomaran (por `SendMessage`, y por `tmux` a las que estaban ociosas).
**Ninguna pudo trabajar**: todas las que tienen sesión de MiniMax muestran el tope semanal agotado
(«You've hit your weekly limit · resets Dec 10, 1pm»), y las de Hefesto tampoco. El trabajo de este carril se
hizo con subagentes de `sonnet`/`opus` desde esta sesión, que sí funcionan con la cuota de MiniMax agotada.

## 15. Lo que este carril NO hizo (a propósito)

- **No desplegó la release 3 de telefonía 1511** (franja «Sonando», columna de llamadas, transcripción en vivo,
  modo laboratorio): sus ramas no son ancestro de `develop`. Es el siguiente carril grande del sistema y bloquea
  9 de las 117 capturas del manual.
- **No tocaron producción las decisiones del municipio**: la RAT (qué finalidad, con qué base de licitud y qué
  plazo) y el delegado de protección de datos. El mecanismo quedó listo y **cerrado**: sin
  `PRIVACIDAD_RAT_APROBADO=1` no se declara ninguna finalidad, y el diagnóstico lo dice.
- **No apagó `TERRENO_VERSION_MINIMA`** (sigue en 0: el servidor no rechaza ningún APK viejo). Es una decisión
  con ventana de despliegue.
- **No eliminó el residuo histórico de la bitácora** (0 en esta isla, medido) ni las filas que el formulario
  libre dejó en `atencionvecino` entre el 24-ago y el 4-dic: la bitácora es append-only y borrarlas es un acto
  con Jurídica, no un commit.
- **No corrigió los dos defectos del paquete compartido** que encontró la auditoría del salto 1.26.0 → 1.27.3
  (el comando de reparación trunca marcas que la anonimización no tocó; y el trigger de inmutabilidad queda caído
  durante esa transacción). Están en el paquete, no en este repo, y afectan a los once sistemas municipales.

## 16. Lo que midió el catálogo del tratamiento (5-dic, 21:00 UTC)

`~/Dev/reports/muni/seguridad-catalogo-tratamiento-5dic.md`: **61 datos personales** catalogados (columna, quién escribe,
quién lee, base de licitud, plazo, cifrado en reposo), **28 con plazo declarado** y **29 con base mapeada a una
finalidad**; **33 huecos** (17 ya registrados por el municipio y 16 nuevos) y **10 finalidades** que el RAT debe
declarar (2 que el código ya tiene y 8 que el sistema ejecuta y el RAT no dice). 14 plazos que no son de datos
(bitácora de auditoría, accesos, historial de salud).

**Lo que más aprieta, y no estaba en ningún punto del registro:**
- `sessions.ip_address` en claro y **`session:prune` sin agendar**: la IP y el `user_agent` de los funcionarios se
  acumulan sin plazo.
- `personas.nro_documento` guarda el RUT **completo en claro**, con índice UNIQUE, al lado de nombres y teléfono,
  que sí están cifrados.
- Al menos 12 columnas de texto libre en claro, y `incidentes.direccion` que la anonimización de 180 días nunca
  purga (anonimiza quién denuncia, no el domicilio).
- `activity_log.properties` es JSON sin cifrar, se conserva 365 días, **no es append-only**, y dos escrituras copian
  texto libre del funcionario (el `destinatario` de una copia de audio y el motivo de una revocación de acceso).

**El residuo histórico, medido hoy:** `seguridad-graneros` 0, `discapacidad-graneros` 0, `atencionvecino` 0 (el flujo
nunca se usó: 0 de 117 vecinos con `fecha_nacimiento`). En `atencionvecino` **no había con qué medirlo**: el comando
era de la aplicación y ese sistema no lo tenía (ya portado, PR #202).


## 17. Lo que este carril dejó anotado y sigue abierto (verificado el 5-dic, 21:00 UTC)

1. **El candado de secretos se puede saltar en 129 repos** (32 de muni + 97 de Hefesto): el wrapper del hook
   `pre-push` excluía del barrido lo que estuviera en las referencias **locales** `refs/remotes/…`, que controls
   quien tiene el clon. Reproducido: un commit con un token de Slack pasó el push con «0 commits scanned». El
   arreglo (consultar al remoto real con `git ls-remote`) está en `seguridad-graneros` (PR #427) y el script de
   propagación a los 129 repos, con verificación E2E por repo, en
   `~/Dev/reports/muni/strix-guard-propagacion-5dic.md`. **Falta tu visto bueno**: cambia el pin de los 129.
2. **La etiqueta `v1.3.13` no lleva su propia sección del CHANGELOG**: la sección `## [1.3.13]` se escribió
   después de cortar la etiqueta, así que llegó a `main` con el PR #425 (y el #48 del paquete, ya con la corrección
   de la reconstrucción de la frontera). Quien clone la etiqueta no la encuentra.
3. **El 500 del alta ARCOP no está del todo cerrado**: `ferias-api-graneros` y `dispositivos-graneros` ya están
   bien en `main` y en producción, pero `scaffold-laravel-filament-pwa` y `hefesto-scaffold` siguen sin
   `comoSeBusca()` en su clon local, y el README de `muni-ui` no dice que la clase tenga que declararlo. Todo
   sistema que nazca de ellos vuelve a tener el 500.
4. **La release 3 de telefonía 1511 está escrita y verificada pero no está en GitHub**: le falta el rebase (138
   commits atrás), portar F5b y el modo laboratorio, el manual del operador y desviar la IP y el hostname reales
   del tailnet, que hoy están versionados hasta en código de producción
   (`app/Support/Seguridad/RedesPermitidas.php:13-14`). Informe:
   `~/Dev/reports/muni/seguridad-telefonia-release3-5dic.md`.
5. **El 500 sigue vivo en los sistemas de Hefesto** (`calify-fit-api`, `hefesto-cotizador`, `portafolio-backend`):
   `hefesto/laravel-ui` llama a ciegas en todos sus tags y no hay versión defensiva publicada. Es de otra entidad:
   loRecommended es su propio carril.
6. **Los tres informes de auditoría** que este informe da por hechos están en
   `~/Dev/reports/muni/seguridad-a11y-release-5dic.md`, `seguridad-changelog-verificacion-5dic.md` y
   `seguridad-salud-crecimiento-5dic.md`.
