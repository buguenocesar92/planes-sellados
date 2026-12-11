# seguridad-graneros: runbook de la release grande (25-nov-2026)

Solo lectura. No se hizo push, merge, checkout ni escritura en ningún repo. Las fusiones se simularon con
`git merge-tree --write-tree` escribiendo los objetos en un directorio de scratch
(`/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/runbook/`: `pair.sh`, `seq.sh`).
Lo que el simulador no ve (semántica, tests, CI, estado de producción) está marcado como NO VERIFICADO.

## 0. Estado de partida (verificado 25-nov 19:05 -03)

El brief decía `develop = f7ae812d`. **Ya no es así.**

| Ref | SHA | Qué es |
|---|---|---|
| `main` | `0f9b5412` | PR #342 «el rastro ya no falla…» (15:15 -03). Run «Imagen y despliegue» sobre ese SHA: `completed/success` (`gh run list`). Contiene #325, #331, #340 |
| `origin/develop` | `f5a2886b` | `main` + **#327** (merge `1e6c87cd`) + **#338 huella** (merge `f5a2886b`), ambos fusionados a las 22:01Z |
| `develop` local del checkout | `8d410b63` | Viejo (detrás 723). No usar; todo lo de abajo parte de `origin/develop` |

Siguen abiertos: #341 (`905a43e9`), #343 (`bace83fb`), #328 (`08614ce9`), #333 (`65b0f2e1`, base = rama de #327), #336 (`16e680f6`,
base = rama de #314), #316, #312, #313, #332, #334, #337, #339. `gh pr list` no muestra PR para las ramas de integración 10 ni 11.

Ramas sin PR: integración 10 `release/claude-integracion-10-20261124` (`f1bd6640`), integración 11
`release/claude-integracion-11-20261125` (`f96bb995`), geo `feature/claude-geolocalizar-panel-20261125` (`0840fa70`), demo-carga
`bugfix/claude-demo-carga-auditoria-20261125` (`5730ef69`), conductor `bugfix/claude-rastro-conductor-fuera-20261125` (`d89bc3e5`),
F4 calor `feature/claude-mapa-calor-20261124` (`6d873dbf`). Además vi `feature/claude-tope-recuperacion-20261125` (`035e528a`, auth, sin PR),
que no estaba en la lista.

Parentescos que fijan el orden (comprobados con `git rev-list`/`merge-base`):

- **Integración 10 contiene #341.** `f19708a3` integra `905a43e9`. Fusionar #341 antes no estorba (merge-tree limpio), pero no hace falta un despliegue propio.
- **Integración 11 contiene integración 10 solo hasta `30deea10`** (su commit `f96bb995`), y su arreglo del 1213 es una versión anterior de la de #341.
  - i11 sola sobre develop: limpia. i11 después de #341 sin i10: **conflicto** en `FeaturesServiceProvider`, `DriverSinEscrituraAlLeer` y 2 tests.
  - i11 después de i10 (`f1bd6640`): limpia. **Regla: i10 antes que i11, nunca al revés.**
- geo y demo-carga nacen de i10 (`30deea10` y `f1bd6640`). Conductor nace de #341. F4 calor nace de `d09f331b` (antes de i10).
- #336 trae dentro los commits de #314, que ya están en i10. Solo se puede fusionar después de i10 (si no, vuelve a meter #314).

## 1. Agrupación recomendada (4 releases + 1 opcional)

Marca: **AUTH** = autenticación, **PERM** = permisos/RolesSeeder, **DATOS** = datos personales o ubicación.

| Release | Contenido | Migraciones | Toca | Por qué junto |
|---|---|---|---|---|
| **R1** | Lo que ya está en develop: #338 huella + #327 búsqueda global | 3 (`APLICAR_MIGRACIONES=true`) | **AUTH, DATOS, PERM** | Ya fusionado; aislar el ingreso por huella y el índice del RUT en su propio despliegue |
| **R2** | #341 + integración 10 (+#343, solo tests) | 7 | **AUTH** (driver de interruptores), **PERM**, **DATOS** | Base de todo lo demás; 100 % flags apagados |
| **R3** | #328 odómetro + conductor + demo-carga | 1 (`APLICAR_MIGRACIONES=true`) | **PERM**, **DATOS** (rastro), interruptores | Los tres tocan `Turno`/`Vehiculo`/`PatrulleroController`: se resuelven juntos |
| **R4** | integración 11 (F1/F3/F2/F5) + #333 + #336 | 0 | **PERM** (agrupar, destinatarios), **DATOS** | Sin migraciones; mismo ámbito (sala/consola) |
| R5 (opcional) | geo + F4 calor | 0 | **DATOS** (calor, ubicación) | Panel y mapas. Sin PR ni verificación vista. Puede sumarse a R4 si llega verificado |

APK: ver §6. Si César prefiere menos despliegues, R1+R2 se pueden fundir (i10 tiene que absorber `develop` igual; ver §4); no recomiendo
fundir R3 con R2 porque suma otra migración con «esquema antes que código» sobre el flujo de turnos.

## 2. Orden de fusión y quién resuelve qué

El orden pedido por el brief (#341, i10, #338, #327, #328, #343, i11, #333/#336, F4, geo, demo, conductor) cambió porque el coordinador ya fusionó #338 y #327.
Recomendado, con los conflictos simulados contra `origin/develop` (`merge-tree`, solo texto):

| # | Fusionar | Estado simulado | Archivos en conflicto | Quién |
|---|---|---|---|---|
| 0 | #338, #327 | **hecho** | — | coordinador |
| 1 | #343 | limpio | — (solo `tests/…TopeDeRecuperacion…`, `tests/Support/CpuDelProceso.php`) | cualquiera |
| 2 | i10 (trae #341) | **8 archivos** | `.env.example`, `CHANGELOG.md`, `app/Models/Incidente.php`, `app/Support/Interruptores/InterruptoresAdministrables.php`, `app/Support/Terreno/CapacidadDeLaApp.php`, `config/features.php`, `resources/app-terreno/ui/Terreno.tsx`, `tests/Feature/CambiadorDeInterruptoresTest.php` | carril de i10: `merge origin/develop` en la rama, resolver y **volver a correr toda la suite** (hoy su verificación figura PENDIENTE en `seguridad-integracion-10.md`) |
| 3 | #328 | **5 archivos** (contra develop+i10) | `TurnosTable.php` (import), `PatrulleroController.php` (imports y constructor: hay que conservar `SelectorDeFuente` y `ReglaDeOdometro`), `Turno.php` (imports), `config/despacho.php` (ambos bloques), `tests/Feature/ShieldConservaLaNomenclaturaV3Test.php` | carril de #328 |
| 4 | conductor | **3 archivos, con semántica** | `PatrulleroController.php`, `Vehiculo.php`, `tests/Feature/CandadoDelMovilAntesDeLeerTest.php` | carril del conductor (opus) |
| 5 | demo-carga | 1 archivo | `app/Models/Turno.php` (params de `abrir…`: `$odometroInicial/$motivoDeSalto` de #328 y `$simulacionDeCarga` de demo; hay que conservar ambos) | carril de demo-carga |
| 6 | i11 | 1 archivo | `tests/Feature/CambiadorDeInterruptoresTest.php` | carril de i11 |
| 7 | #333 | limpio (retargetear el PR a `develop`: su base es la rama de #327) | — | coordinador |
| 8 | #336 | limpio **después de i10** (sola contra develop: `.env.example`) | — | coordinador |
| 9 | geo | 2 archivos (solo si ya está #328) | `vite.config.js`, `app/Providers/Filament/AdminPanelProvider.php` (dos entradas de Vite: `foco-en-error.js` y `punto-en-el-mapa.ts`; aditivo) | carril de geo |
| 10 | F4 calor | limpio contra todo lo anterior | — | — |

Conflictos que el texto no avisa (revisar a mano al resolver):

1. **Cuenta de permisos de Shield.** `ShieldConservaLaNomenclaturaV3Test.php`: en i10 dice «232 claves…»; en #328, «221 claves…» (+1 `corregir_odometro`).
   El valor correcto después de fusionar ambas debe ser 232 + 1 = 233 si ninguna otra rama suma permisos. Es inferencia mía: el test lo dirá.
2. **Anonimización en `Incidente.php`.** i10 limpia `calle_id` (`5b987ccd`); #327 borra `reportante_rut_indice` en las dos anonimizaciones. Tienen que quedar las dos.
3. **Conductor × i10 (rastro).** i10 reparte la lectura con `SelectorDeFuente` y le agrega `precision_m` a `Vehiculo::registrarPosicion`; el conductor agrega
   `conductorId` leído antes de la transacción (`92670b29`) con otra firma. La resolución tiene que dejar `precision_m` y `conductorId` en la firma y
   leer el conductor fuera de la transacción. Es el mismo punto frágil que causó el 1020/1213; pide su test de concurrencia (`RastroPorLotesConcurrenteTest`,
   `RastroDuranteRelevosTest`).
4. **`CapacidadDeLaApp`.** Huella (ya en develop) y la geocerca de i10 declaran **ambas 10309 / 1.3.9** (`CapacidadDeLaApp.php`). Es válido como enum, pero ver §6.
5. **`PatrulleroController`**: #328, i10 y conductor tocan el mismo constructor y el mismo flujo; resolver en el orden 3, 4 y volver a correr los tests del rastro y del odómetro.

## 3. Migraciones por release, en orden y con compatibilidad

Todas aditivas (candado: `tests/Unit/MigracionesAditivasTest.php`, mencionado en `CHANGELOG.md`; `docs/DESPLIEGUE.md:755-776`: el deploy solo migra con
`APLICAR_MIGRACIONES=true` y corre `migrate --force` justo antes de recrear la app). El código anterior ignora las columnas nuevas, así que volver a la imagen
anterior no exige revertir el esquema (`docs/DESPLIEGUE.md:1260-1269`, sección «Volver atrás» de una release anterior; el mecanismo `.ultimo-sha-desplegado` es el mismo).

### R1 (ya en develop)

| Orden | Migración | Qué hace | Requiere antes | Código nuevo sin ella |
|---|---|---|---|---|
| 1 | `2026_11_24_120000_agregar_reportante_rut_indice_a_incidentes` (#327) | `incidentes.reportante_rut_indice` char(64) nullable, índice, `after reportante_rut_norm` | nada | guardar una denuncia con RUT escribe esa columna: falla |
| 2 | `2026_11_24_120100_indice_de_patente_confirmada_en_procedimiento_fotos` (#327) | índice sobre `procedimiento_fotos.patente_confirmada` | nada | solo más lenta la búsqueda |
| 3 | `2026_11_25_100000_crear_credenciales_de_huella` (#338) | tabla `credenciales_de_huella` (FK a `users` y `dispositivos_de_terreno`, ambas existen en develop) + `personal_access_tokens.credencial_de_huella_id` (sin FK a propósito) | `2026_11_23_120000_agregar_segundo_factor_en_…` (ya está) | **falla el ingreso de la app, el cambio de contraseña y la revocación de teléfonos aunque el interruptor esté apagado** (`docs/migraciones/2026-11-25-credenciales-de-huella.sql.txt`, `DESPLIEGUE.md`) |

Orden de ejecución real: por nombre de archivo (1, 2, 3). Rollback de la huella: SQL al pie de su `.sql.txt` (pierde todas las huellas inscritas).

### R2 (integración 10; todas `2026_11_24_*`)

| Orden | Migración | Qué hace | Dependencia | Compat. con código anterior |
|---|---|---|---|---|
| 1 | `100000_add_origen_a_calles` | `calles.origen` default `osm` + `editado_en` | tabla `calles` | sí |
| 2 | `110000_add_calle_id_a_incidentes` | `incidentes.calle_id` FK nullable a `calles`, `after direccion` | **1 antes de 2** no es obligatorio (FK a `calles`, que ya existe), pero el código nuevo lee `origen` | sí |
| 3 | `120000_crear_avisos_de_proximidad` | tabla nueva, FK a `turnos` e `incidentes` en cascada | — | sí |
| 4 | `150000_agregar_fuera_de_comuna_a_incidentes` | `incidentes.fuera_de_comuna` boolean default false | — | sí |
| 5 | `170000_agregar_estado_de_zona_a_turnos` | 4 columnas en `turnos` | — | sí; el código no las toca con la geocerca apagada |
| 6 | `170100_agregar_precision_a_posiciones_vehiculo` | `posiciones_vehiculo.precision_m` al final (para `ALGORITHM=INSTANT`) | — | sí; es la tabla grande del rastro: `docs/migraciones/2026-11-24-geocerca.sql.txt` pide **probar en copia y medir** si el motor no acepta INSTANT |
| 7 | `180000_crear_codigos_de_consulta` | tabla nueva (HMAC de códigos de emergencia ciudadana) | — | sí |

Observación: 5 y 6 también se pueden aplicar a mano con el `.sql.txt`. **No hacer las dos cosas**: si se aplica a mano, hay que registrar con los `INSERT INTO migrations`
del propio archivo; si el deploy migra (`APLICAR_MIGRACIONES=true`), no correr el SQL (el archivo lo dice: de lo contrario «Duplicate column»).
`incidentes` recibe tres ALTER (2, 4 y, desde R1, el índice del RUT): no vi el tamaño de la tabla; medir en una copia.

### R3

| Orden | Migración | Qué hace | Código nuevo sin ella |
|---|---|---|---|
| 1 | `2026_11_24_120000_agregar_validacion_de_odometro` (#328) | 2 columnas nullable en `turno_vehiculos` (`after odometro_inicial/final`) + tabla `correcciones_de_odometro` | **toda apertura, cierre o cambio de móvil falla** (`docs/migraciones/2026-11-24-validacion-de-odometro.sql.txt`) |

Rollback: `down()` borra las correcciones y los motivos registrados. El propio `.sql.txt` recomienda volver a la imagen anterior **sin tocar la base**.

### R4 y R5

Sin migraciones (`git diff … -- database/migrations` vacío para i11 sobre i10, #333, #336, geo, demo, conductor y F4).

### Prefijos repetidos (pedido explícito)

| Prefijo | Migraciones |
|---|---|
| `2026_11_24_120000` | `agregar_reportante_rut_indice_a_incidentes` (#327, en develop) · `agregar_validacion_de_odometro` (#328) · `crear_avisos_de_proximidad` (i10) |
| `2026_11_24_100000` | `add_origen_a_calles` (i10) · `agregar_consentimiento_correo_a_incidentes` (#316, excluida de i10) |

Efecto real: Laravel identifica la migración por el nombre completo, así que las tres corren, en orden alfabético
(`agregar_reportante…` < `agregar_validacion…` < `crear_avisos…`); no tienen dependencias entre sí (columna de `incidentes`, tablas de `turno_vehiculos`, tabla nueva).
No encontré un candado que exija prefijos únicos (busqué en `tests/Unit/MigracionesAditivasTest.php` y `tests/Feature/MigracionesNoAutomaticasEnProduccionTest.php`).
Aun así i10 ya renombró una por esto (`100000` → `180000`). **Recomiendo renombrar la de #328 antes de fusionarla** (p. ej. a un prefijo del 25-nov) mientras no se haya desplegado en ningún lado;
la de #327 está en develop pero no en `main`, así que también se puede renombrar sin riesgo si César quiere prefijos únicos. Si se desplegara con un nombre y se renombrara después, se aplicaría dos veces.

## 4. Seeders y RolesSeeder

El job de despliegue re-siembra `RolesSeeder`, `TiposIncidenteSeeder`, `ProcedimientosSeeder` y `OnboardingToursSeeder` y corre `calles:importar` en cada deploy
(`.github/workflows/imagen.yml:1077-1085`; `shield:generate --all --option=permissions` justo antes).

| Release | Cambio en `database/seeders/RolesSeeder.php` | Dónde |
|---|---|---|
| R1 | ninguno | — |
| R2 (i10) | `view_any_calle`, `view_calle` (todo el que entra al panel), `widget_resumen_de_hoy`, `create_calle`, `update_calle` (sin `delete_calle`) | `git diff f7ae812d f1bd6640 -- database/seeders/RolesSeeder.php` |
| R3 (#328) | `Permisos::CORREGIR_ODOMETRO` (`corregir_odometro`) para supervisor y jefatura; además `config/filament-shield.php` | `git diff f7ae812d 08614ce9 -- …` |
| R4 | ninguno nuevo. `agrupar_incidente` **ya existe** en develop (`Permisos.php`, `RolesSeeder.php:51,122`); F3 cambia su uso (ver §8) | — |

Sin el seeder en el mismo despliegue, nadie puede autorizar un salto de odómetro (lo dice el `.sql.txt` de #328). Comprobar tras desplegar, ver §7.

## 5. Variables nuevas, interruptores y quién decide

### 5.1 Variables (`.env.example` / `config/*.php`)

| Release | Variable | Por defecto (código) | Obligatoria | Decide / provee |
|---|---|---|---|---|
| R1 | `INDICE_RUT_CLAVE` | **sin valor**; menos de 32 bytes cuenta como ausente (`config/indices.php`, `IndiceDeRut.php:20-46`) | Para buscar por RUT; sin ella la búsqueda por RUT queda «no disponible» y lo demás funciona | dev-b4 la carga en sops (`seguridad-graneros-busqueda-global.md`), clave dedicada, **nunca `APP_KEY`**. Rotarla exige `incidentes:indexar-ruts --todos` |
| R1 | `TERRENO_VERSION_VIGENTE` (existente) | 0 | Solo para encender la huella: el interruptor se rechaza si no es ≥ 10309 (`DESPLIEGUE.md`, sección huella) | quien publica el APK |
| R2 | `REPORTE_DIARIO_DESTINATARIOS` | `[]` (no envía) | No; con valor, a las 07:00 sale un PDF con datos del servicio | Jefatura/César. El traspaso del 24-nov dice que ya está en `secretos-graneros` #41 **con 3 correos provisionales** (`traspaso-dev-f4-20261124.md`): confirmarlos antes de desplegar |
| R2 | `DESPACHO_PROXIMIDAD_*` (9), `DESPACHO_ATRASADO_HORAS`=24, `DESPACHO_DOTACION_*` (11), `DESPACHO_GEOCERCA_*` (6), `GEOCODIFICACION_PUBLICA_POR_MINUTO`=20 | los de `config/despacho.php`/`config/sitio.php` (comentados en `.env.example`) | No | — |
| R2 | `DESPACHO_BBOX_TERRENO_{LAT,LNG}_{MIN,MAX}` | -35.10/-33.30/-72.10/-69.90 (igual que `.env.example`, `config/despacho.php:605-608`) | No | — |
| R3 | `DESPACHO_ODOMETRO_SALTO_MAXIMO_KM` | 1000 | No | Dirección de Seguridad (umbral); no hay decisión documentada |
| R4 | `OSRM_CACHE_S`=30, `OSRM_PAUSA_TRAS_FALLO_S`=15, `DESPACHO_AVISOS_REPETIDOS_{RADIO_M,VENTANA_MIN,MAXIMO}`=200/30/5, `AVISOS_PRIORIDAD_*` (6; 5/10, 15/30, 60/120 min) | `config/despacho.php:74-80`, `config/avisos.php` | No | Los plazos: **la Dirección de Seguridad Pública los confirma antes de encender `escalar-por-prioridad`** (`DESPLIEGUE.md`, i11) |
| R5 | `CALOR_MINIMO_POR_CELDA` | 5 (un valor menor vale 5) | No | Ley 21.719 |
| R4 | (#336) `REPORTE_DIARIO_DESTINATARIOS` pasa a ser solo valor por defecto; los destinatarios se editan en el panel (tabla `ajustes`) | — | — | admin con método fuerte |

Cambiar una variable exige `config:cache` y reiniciar app y worker: un cambio solo de `.env` no recrea los contenedores (`DESPLIEGUE.md`, i11, F3).

### 5.2 Interruptores nuevos (Pennant, `config/features.php`)

Todos nacen en `false`. Se encienden con `php artisan feature <nombre> encendida` o desde el panel «Interruptores del sistema» (solo administrador, con motivo, queda en `activity_log`).
Nunca editando `config/features.php` (`DESPLIEGUE.md`, i10: «Encender un interruptor de seguridad»).

| Release | Interruptor | Defecto | En el panel | Guarda técnica de encendido | Qué hay que tener antes | Decide |
|---|---|---|---|---|---|---|
| R1 | `ingreso-con-huella` | false | sí | **sí**: versión publicada ≥ 10309 (`GuardasDeEncendido.php:31`) | Tabla creada (R1), APK 1.3.9 publicada | **César** (no hay decisión escrita; hay un límite aceptado a confirmar: «cualquier huella guardada en el teléfono entra con la cuenta que la activó»; la atestación no consulta la lista de revocación de Google; `DESPLIEGUE.md`) |
| R2 | `aviso-por-proximidad` | false | sí | **no** | APK nueva en la flota; migración 3; Horizon con supervisor `proximidad` sano | César; ejecuta el arquitecto |
| R2 | `geocerca-de-terreno` | false | sí | **no** (solo el orden del runbook) | **Migraciones 5 y 6 aplicadas + APK 1.3.9 en toda la flota.** Encender antes de las columnas rompe el rastro; antes de la APK deja sin entrar a toda la flota (426) (`DESPLIEGUE.md`, i10) | César. El quién no está escrito |
| R2 | `dotacion-en-el-mapa` | false | **no** (solo por comando; el estado no se ve en el panel) | no | Excluye a `un-reportero-por-turno`: con ambos manda la dotación (`config/features.php`). Mirar en `features` cómo está ese en producción | César |
| R4 | `escalar-por-prioridad` | false | sí | no | Plazos confirmados por la Dirección de Seguridad Pública; al encender, los pendientes de las últimas 24 h ya vencidos avisan en los minutos siguientes | **Dirección de Seguridad Pública** (documentado) |

Los demás interruptores del runbook del 20-nov (`seguridad-graneros-runbook-de-encendidos.md`) no cambian en estas ramas. El estado real de producción **no se leyó** (solo lectura de repos).

### 5.3 Programados, colas y comandos nuevos

- R2: `avisos:fuera-de-comuna` cada 5 min (`routes/console.php`, monitor `aviso-de-patrulla-fuera-de-comuna`; no hace nada con la geocerca apagada) y
  `reportes:diario-jefatura` 07:00 America/Santiago (monitor `reporte-diario-jefatura`, idempotente por fecha).
- R2: supervisor Horizon `proximidad` (1 proceso, `tries 1`, `timeout 15`) en el contenedor `worker`: peor caso ~880 MiB de 1 GiB (`config/horizon.php`, medición del 24-nov). **Vigilar memoria del worker.**
- R1: `incidentes:indexar-ruts [--todos]` (backfill del índice del RUT; **escribe**, es paso del despliegue, no verificación).
- R2: **PROHIBIDO `incidentes:reconocer-calles`** en producción, ni `--dry-run` como paso previo (`seguridad-integracion-10.md`): devolvería la calle a incidentes anonimizados a pedido.
  **PROHIBIDO `carga:tiempo-real`** sin autorización explícita de César (`CHANGELOG.md`; el comando está oculto).

## 6. APK

| Rama | Necesita APK | Evidencia |
|---|---|---|
| #338 huella (R1) | **sí, 1.3.9 (10309)** | `CapacidadDeLaApp::IngresoConHuella`, plugin `HuellaPlugin.java`, `androidx.biometric:1.1.0` en `android/variables.gradle` |
| i10 (R2) | **sí** | Geocerca = 10309 (`CapacidadDeLaApp.php`); aviso por proximidad: UI en `resources/app-terreno`; cambios Java en `android/…/terreno/ServicioDeRastro.java`, `ReglasDeCaptura.java`, `RastroNativoPlugin.java`. `seguridad-integracion-10.md`: «requiere APK nueva» |
| #328 (R3) | **sí, o riesgo** | Toca `resources/app-terreno/{odometro.js,turno.ts,api.js}`. El servidor responde 422 al salto de odómetro (`PatrulleroController`, `OdometroRechazado`) y `resources/app-terreno/cola.ts:23` documenta que la cola del APK «descarta cualquier otro 4xx». Con un APK anterior, un cierre o apertura rechazado por odómetro **se descarta de la cola**. Inferencia mía, no la probé |
| i11 (R4) | F5 sí (plantillas de cierre en `IncidenteAsignado.tsx`); el servidor sigue aceptando `desenlace` nulo, así que un APK viejo no pierde cierres (`plan-seguridad-cierre-guiado.md:12`) | |
| geo, F4, #333, #336, conductor, demo | no (panel/servidor) | — |

**Problema de numeración.** Huella y geocerca exigen ambas 10309. Si se construye «1.3.9» **antes** de que i10 entre, esa APK no trae `acepta_geocerca` y el 426 de la geocerca
apuntaría a una versión que no lo cumple. Hay que decidir (César / quien publica el APK):

- (a) construir 1.3.9 **después de R4** (todo `resources/app-terreno` y Android adentro); huella, geocerca y proximidad se encienden recién entonces. Una sola APK; es lo que recomiendo.
- (b) publicar 1.3.9 solo con huella tras R1 y **subir `Geocerca` a 10310** en `CapacidadDeLaApp.php` (el propio comentario dice «si la release es otra, se corrige ACÁ»). Dos APK.

No subir `TERRENO_VERSION_MINIMA` hasta que toda la flota tenga la nueva: la pérdida de colas con APK viejo está documentada en `DESPLIEGUE.md` («Versión mínima de la app de terreno (426)»).
`terreno:verificar-apk <version>` comprueba el APK servido y la coherencia mínima/vigente (solo lee).

## 7. Verificación en vivo por release (solo lectura)

Base, sobre el contenedor de producción (`ssh graneros`, VPN; `PC="docker compose --env-file .env -f docker-compose.yml -f docker-compose.prod.yml"`), de `docs/DESPLIEGUE.md:447-465`:

```bash
$PC exec -T app ps -o user,args | grep octane          # www-data, no root
$PC exec -T --user www-data app php artisan migrate:status --pending=3   # solo consulta
curl -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8050/login        # 200 (no solo /up)
```

Estado de interruptores (SQL, solo lectura; sin fila rige el archivo): `SELECT name, value, updated_at FROM features ORDER BY name;`
Permisos: `SELECT name FROM permissions WHERE name IN (...)` y `role_has_permissions` de los roles afectados.

| Release | Comprobar | Cómo (lectura) | Resultado esperado |
|---|---|---|---|
| **R1** | Tabla de huella y columna del token | `SHOW CREATE TABLE credenciales_de_huella`; `SELECT COUNT(*) FROM credenciales_de_huella` | existe; 0 |
| | Control del `.sql.txt` | `SELECT COUNT(*) FROM personal_access_tokens WHERE credencial_de_huella_id IS NOT NULL` | 0 |
| | Índices de la búsqueda | `SHOW INDEX FROM incidentes WHERE Key_name LIKE '%rut_indice%'`; `SHOW INDEX FROM procedimiento_fotos` | presentes |
| | Interruptor apagado | fila de `ingreso-con-huella` en `features` | ausente o apagado |
| | Ingreso normal de la app no se rompe | `POST /api/terreno/token` es escritura de sesión: **no es solo lectura**; verlo en logs de la app (sin 5xx) y que `/login` dé 200 | sin 500 de SQL |
| | `INDICE_RUT_CLAVE` visible a la app | `php artisan tinker --execute='echo App\Support\Indices\IndiceDeRut::disponible() ? "si":"no";'` (no imprime la clave) | `si` solo cuando dev-b4 la cargó |
| | Caddy no registra el RUT | tras una búsqueda de prueba por un humano autorizado, mirar el log de acceso: la URL debe salir `REDACTADO` (`docker/Caddyfile`, regex `/consola/buscar…`) | `REDACTADO`. **La búsqueda deja registro en `activity_log` (canal `busquedas`)**: no es estrictamente solo lectura |
| | Proxy de la isla | el comentario de la regla dice que falta confirmar que el proxy delante de Caddy no duplique/pise cabeceras (`seguridad-graneros-busqueda-global.md`: «proxy delante de Caddy sin verificar») | revisar `/etc/caddy/Caddyfile` del VPS |
| **R2** | 7 migraciones aplicadas | `migrate:status` (las `2026_11_24_{100000,110000,120000,150000,170000,170100,180000}`) | todas `Ran` |
| | Permisos sembrados | `permissions` con `view_any_calle`, `widget_resumen_de_hoy`, `create_calle`, `update_calle` | existen |
| | Programados | `php artisan schedule:list`; `schedule-monitor:list` | `avisos:fuera-de-comuna` (5 min), `reportes:diario-jefatura` (07:00), monitores sin «missed» |
| | Horizon | `docker exec seguridad-graneros-app-worker php artisan horizon:status` → running; `docker stats --no-stream` del contenedor `worker` | running; memoria bajo el techo de 1 GiB (estimado 880 MiB) |
| | Flags apagados | SQL `features` para `aviso-por-proximidad`, `geocerca-de-terreno`, `dotacion-en-el-mapa` | ausentes o apagados |
| | Interruptores de seguridad no se encendieron solos (#341: el driver ya no escribe al leer) | `features` sin filas nuevas con valor 1 que no tengan cambio en `activity_log` canal `interruptores` (`properties->clave`) | coherente |
| | Reporte diario | `REPORTE_DIARIO_DESTINATARIOS` en `secretos-graneros` y, a las 07:00, el monitor | un envío, los destinatarios correctos |
| | Calles | `SELECT origen, COUNT(*) FROM calles GROUP BY origen` | todas `osm` al inicio |
| **R3** | Esquema | `SHOW CREATE TABLE correcciones_de_odometro`; columnas `odometro_*_motivo` | existen; control del `.sql.txt`: 0 filas |
| | Permiso | `corregir_odometro` en supervisor y jefatura (`role_has_permissions`) | presente |
| | Turnos abren y cierran | revisar logs 5xx de apertura/cierre/cambio de móvil | sin 500 |
| | Rastro | `RastroPorLotesConcurrenteTest` es de CI; en vivo mirar 5xx del endpoint de posición y que `horizon:status` siga running | sin 1020/1213 |
| **R4** | Rutas | `php artisan route:list --path=consola` (agrupar, cercanas) | presentes |
| | OSRM | `curl` interno a `OSRM_URL` (`DESPLIEGUE.md:2910-2925`, ejemplo de respuesta) | `Ok`; si no, F1 cae a línea recta tras `OSRM_PAUSA_TRAS_FALLO_S` |
| | `escalar-por-prioridad` | SQL `features` | apagado; `avisos_emitidos` sin claves `incidente_sin_atender:%` nuevas |
| | #336 | página «Interruptores del sistema» solo para administrador con método fuerte | un no-admin ve 403 (probar con una cuenta de prueba, no con datos reales) |
| **R5** | Mapa de calor | panel `/admin/mapa` y sala con celdas, no coordenadas individuales; mínimo 5 casos/celda | sin puntos sueltos |

Qué NO es solo lectura (para no confundirse): `indexar-ruts`, `feature … encendida`, cualquier POST de la app, la búsqueda (bitácora).

## 8. Qué enciende cada release y qué se deja apagado

Nada de lo nuevo se enciende al desplegar. Orden sugerido de encendido (de menor a mayor riesgo, como en el runbook del 20-nov), **cada paso con su decisión**:

1. `INDICE_RUT_CLAVE` cargada y `incidentes:indexar-ruts` corrido (R1). Decide dev-b4 (clave) y César (ya aprobó el diseño el 24-nov, `seguridad-f6-busqueda-global-decisiones-20261124.md`).
2. `REPORTE_DIARIO_DESTINATARIOS` confirmado, o editado desde el panel tras R4 (#336).
3. `aviso-por-proximidad` y `geocerca-de-terreno`, **solo con la APK en la flota y, para la geocerca, las migraciones 5 y 6** (R2 + APK).
4. `ingreso-con-huella` (R1 + APK ≥ 10309; la guarda técnica lo exige).
5. `escalar-por-prioridad` (R4) con plazos de la Dirección.
6. `dotacion-en-el-mapa`, después de mirar `un-reportero-por-turno`.

Cambios de comportamiento que **no** pasan por interruptor (se activan al desplegar; avisar a operación):

- R3: validación del odómetro en apertura, cierre y cambio de móvil (rechaza saltos > 1000 km sin permiso).
- R4: **Resolver un incidente en la consola exige «Cómo terminó»** (F5); agrupar avisos exige además permiso de cancelar al que ya tiene patrulla (F3, `CHANGELOG`); «Cercanas» por tiempo de viaje (F1).
- R2: calles y sector por incidente, el reporte diario y los avisos de pánico fuera de comuna (marca `fuera_de_comuna`), código de consulta de emergencias (credencial en `codigos_de_consulta`).
- R1: la búsqueda global Ctrl+K existe y el `Caddyfile` redacta la URL de `/consola/buscar`.

## 9. Reversa

Regla general (`DESPLIEGUE.md:1260-1269`): el esquema no vuelve con la imagen; las migraciones son aditivas y el código anterior las ignora. Si `/up` no responde, el job vuelve solo a la imagen
anterior; si el corte fue del healthcheck, vuelta manual: `APP_IMAGE=…:$(cat .ultimo-sha-desplegado) $COMPOSE up -d --wait`, `permission:cache-reset`, `octane:reload`.
Los permisos sembrados quedan (sin pantalla no dan acceso).

| Release | Reversa de código | Reversa de datos / esquema | Trampas |
|---|---|---|---|
| R1 | imagen anterior; apagar `ingreso-con-huella` | SQL de rollback al pie del `.sql.txt` (**pierde las huellas**); `terreno:revocar-tokens` borra huellas y cierra sesiones | **Apagar la huella no cierra sesiones abiertas.** Con el índice del RUT: `down()` borra la columna; la clave rotada exige `--todos` |
| R2 | imagen anterior; apagar `aviso-por-proximidad` / `geocerca-de-terreno` (`feature … apagada`) | no revertir: `down()` borra `calle_id`, `codigos_de_consulta` (los comprobantes de emergencia dejan de poder consultarse) | Pennant no vacía su memoria tras un job fallido: `php artisan queue:restart` si un cambio debe regir ya en la cola |
| R3 | imagen anterior **sin tocar la base** (lo dice el `.sql.txt`) | `down()` borra `correcciones_de_odometro` y los motivos | Con APK anterior y #328 desplegado, se pueden perder encolados (ver §6) |
| R4 | imagen anterior; `feature escalar-por-prioridad apagada` | — | Una sala abierta refleja el cambio en su siguiente actualización |
| R5 | imagen anterior | — | — |

## 10. Pendientes y decisiones que no son mías

- **Verificación de i10 e i11 sobre el árbol resultante**: i10 figura «PENDIENTE» en `seguridad-integracion-10.md`; i11 dice 6320 pruebas (`README.md`) y el CI sobre `f96bb995` no lo comprobé. Ambas deben absorber `origin/develop` (con #338 y #327) y volver a verificarse.
- **Legal** (no bloquea): la anonimización no borra `direccion`, de la que se deduce la calle (`seguridad-integracion-10.md`). Decide César.
- **PR propio antes de habilitar `incidentes:reconocer-calles`**: excluir del relleno los incidentes cerrados sin contacto.
- **Excluidos de estas releases, para no perderlos de vista**: #316 (aviso al denunciante, 3 migraciones `2026_11_24_100000/100100/100200`, texto de licitud pendiente de Jurídica; su `100000` choca con `add_origen_a_calles`), #312 y #313 (correcciones de CVE de `web-auth/webauthn-lib` 5.3.17 y `web-token/jwt-library` 4.2.8; **relevantes para huella y MFA**, sin PR fusionado), #295, y `035e528a` tope de recuperación de contraseña (auth; trae `SEGURIDAD_RECUPERACION_*`; #343 son los tests de su piso en CPU).
- `CLAUDE.md` dice 18 entradas de Vite y son 19; geo y #328 suman otra cada uno (`vite.config.js`).
- Decisiones de César pendientes: APK (§6 a/b), aceptar el límite de la huella, destinatarios del reporte diario, quién enciende la geocerca.

## 11. Cómo reproducir lo simulado

```bash
S=/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/runbook
$S/pair.sh f5a2886b f1bd6640        # conflictos de i10 contra develop
$S/seq.sh p341=905a43e9 i10=f1bd6640 p343=bace83fb p328=08614ce9 i11=f96bb995 p336=16e680f6 p333=65b0f2e1 cond=d89bc3e5 demo=5730ef69 geo=0840fa70 calor=6d873dbf
```

`seq.sh` resuelve cada conflicto «en unión» solo para seguir midiendo; los objetos van a un directorio propio, no al repo. Es una aproximación textual: no sustituye a resolver y correr tests.
