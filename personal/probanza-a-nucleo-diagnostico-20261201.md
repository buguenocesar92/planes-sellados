# Probanza → núcleo: diagnóstico (1-dic-2026)

Entidad: **Hefesto**. Tarea de solo lectura: no se corrió ninguna suite, build ni Docker, no se cambió de rama y no se leyó ningún `.env`.
Fuentes: inventario `mvp-a-nucleo-inventario-20261201.md`, orden `orden-hefesto-expansion-20261201.md`, repo
`~/Dev/personal/mvp/hefesto-probanza`, `hefesto-scaffold` (`origin/develop` = `a62d497a`, 28-nov, **sin `git fetch`**),
ramas `feature/cumplimiento-spec` (worktree `~/ai-worktrees/hefesto-cumplimiento-spec`, `d14f2514`) y `feature/registro-21719`
(worktree `~/ai-worktrees/hefesto-registro-21719`, `77f99a40`), `cumplimiento-abierto` (`feature/cumplimiento-c1`, `184d6f5`),
`hefesto-laravel-shared` (rama `plan/hefesto-laravel-shared`, `828b9c7`, tags `v0.1.0` y `v0.2.0`), la spec de piezas comunes §6.1 y las auditorías del 29-nov y el 1-dic.

---

## 0. Tres hallazgos que cambian el encargo

1. **Merkle, BuscadorDePersonas y registro-21719 no son piezas de probanza.** Son la columna «qué reutiliza del
   núcleo» de la fila de probanza en el inventario (`mvp-a-nucleo-inventario-20261201.md:57`). Probanza no tiene
   árbol de Merkle: tiene una cadena lineal de hashes (`git grep -i merkle` en probanza da 0 resultados; `nucleo/cadena.mjs`).
   Tampoco busca personas: el sujeto solo existe como HMAC (`nucleo/salida-auditada.mjs:207-209`). Las tres piezas
   viven en el scaffold: `core-rs/crates/hefesto-crypto/src/merkle.rs`, `app/Privacidad/BuscadorDePersonas.php` y la rama
   `feature/registro-21719`, que no tiene PR (`gh pr list --head feature/registro-21719` devuelve `[]`).
2. **El módulo Cumplimiento ya tiene una spec, y esa spec decide no portar el código de probanza.** La spec
   (`feature/cumplimiento-spec`, `docs/superpowers/specs/2026-11-29-modulo-cumplimiento-design.md`, 711 líneas, sin PR)
   pide reescribir en sala limpia (§3, :56-60). De probanza solo toma **ideas** (:69): forma canónica, punto de rotura,
   ancla, recibo Ed25519 y veto por categoría sensible. Además lista sus defectos para no heredarlos (:79-82) y la
   archiva en C16 (:585-588). La construcción ya empezó en `cumplimiento-abierto` (C0 y C1 en curso). La orden del
   1-dic dice que los repos A «se portan COMPLETOS», y eso **choca con la decisión de sala limpia**. Recomiendo que
   mande la spec (pregunta 1).
3. **No hay datos que migrar.** Probanza no persiste nada: la cadena vive en memoria, el escenario es inventado y
   los dos informes reales que menciona están en `.gitignore` y no existen en el checkout (§D).

---

## A. Qué es probanza hoy

**Propósito.** Es el «eje de evidencia»: cruza los consentimientos de ARCOP con las salidas del anonimizador y
responde, envío por envío, si había autorización (`README.md:3-4`, `package.json:4`). A eso le suma una «puerta» que
convierte los reportes de Strix en eventos encadenados y una «mesa» que cruza Strix, spaudit y probanza por área/CWE
(`README.md:244-449`).

**Stack.** Node ≥20, ESM, **cero dependencias** (`package.json:9-23`: `dependencies: {}`). Usa `node:test`, `node:http` y `node:crypto`.
No tiene build, CI, linter ni tipos.

**Tamaño** (`git ls-files`, 52 archivos, un solo commit `f23a341` del 18-oct, «Importa el código desde hefesto-probanza.zip»):

| Parte | Líneas | Qué es |
|---|---|---|
| `nucleo/` | 1 031 | canónica, cadena, recibo, verificador, ancla, salida auditada |
| `mesa/` (sin fixtures) | 1 149 | cruce spaudit/Strix/probanza |
| `puerta/` (sin fixtures) | 709 | gate de Strix |
| `config/` | 516 | precedencia de configuración por entidad |
| `server/` + `panel/` + `cli/` | 1 096 | API sin autenticación, panel estático, informe por terminal |
| `demo/` + `tools/` | 433 | escenario inventado, probador, vendorizador |
| **Código propio** | **≈4 930** | |
| `tests/` | 2 469 | 155 `test(` contados con grep. El README declara 101 (`README.md:480`) |
| `vendor/hefesto-anonimizador` | 1 180 | copia del anonimizador (§E) |
| docs (`README`, `ARQUITECTURA`, `LIMITES`, `config/README`) | ≈1 630 | |

El inventario habla de «unas 7 000 líneas» (`:57`). La cifra cuadra si se suman tests y vendor.

**Estado.** Es un piloto y no está en producción:
- La ficha de la bóveda dice `estado: piloto` (`~/ObsidianVaultEcosistema/01-Hefesto-Studio/hefesto-probanza.md:4`).
- No tiene base de datos: «No hay PostgreSQL, ni Supabase, ni Redis» (`docs/LIMITES.md:62-63`).
- El ancla usa `publicadorDePrueba`, en memoria (`nucleo/ancla.mjs:83-94`; `docs/LIMITES.md:82-87`).
- Nunca se llamó a un modelo real (`docs/LIMITES.md:66-67`).
- Escucha en 127.0.0.1 y avisa si se cambia (`server/index.mjs:303-310`).
- El repo en GitHub es **PRIVATE**, no archivado y con último push el 27-oct (`gh repo view`). Tiene dos ramas remotas:
  `main` y `feature/publicacion-cambios-locales-20261026`, que solo cambia el salto de línea final de `.gitignore`.
- El checkout local está en `main` con `.gitignore` modificado (el mismo cambio). La ficha de la bóveda apunta a
  `~/Dev/personal/hefesto-probanza`, que **no existe**: el repo está en `~/Dev/personal/mvp/hefesto-probanza`.

**Datos reales.** No contiene datos personales reales. Contiene en cambio **el nombre y el dominio de un cliente de
auditoría** (un colegio) y una descripción de sus hallazgos en archivos versionados: `README.md:399-410`,
`docs/LIMITES.md:308-320`, `tests/mesa.test.mjs:290`, `config/cargar.mjs:5` y `docs/ARQUITECTURA.md:284`. Los informes
crudos (`mesa/fixtures/spaudit-*.json`, `puerta/fixtures/vulnerabilidades-strix*.json`) están ignorados (`.gitignore:1-5`)
y no están en el disco.

**Licencias.**
- Probanza es `UNLICENSED` y `private` (`package.json:7-8`).
- Sin dependencias de terceros, así que no hay AGPL ni GPL que contamine.
- Strix (Apache-2.0) y spaudit son externos y no están vendorizados (`README.md:246`).
- **El problema está en `vendor/`.** El anonimizador no declara licencia en su `manifest.json`. Sus comentarios dicen
  que equivale a `muni-graneros/laravel-anonimizacion` («mismo algoritmo», `vendor/.../core/anonimizador.mjs:8`, `valores.mjs:4`).
  El escenario usa además `TENANT_POR_DEFECTO = 'municipalidad'` (`demo/escenario.mjs:25`).
- Por D6, César decidió reescribir ese redactor en sala limpia sin código municipal (spec Cumplimiento :660-663).
  **La copia de `vendor/` no puede entrar al núcleo de ninguna forma.**

**Suite.** No la corrí. Por lectura, un clon limpio no puede pasarla: `tests/mesa.test.mjs:29-30` y `tests/puerta.test.mjs:27`
abren fixtures ignorados por git, y `tests/config.test.mjs:31,547` usan `config/entidad.ejemplo.json`, también ignorado
(`.gitignore:7`). La auditoría del 29-nov ya lo había visto (`cumplimiento-fuentes-laravel-probanza-20261129.md:57`).

---

## B. Inventario funcional, pieza por pieza

### B.1 Piezas de probanza

| Pieza | Qué hace | Dónde | Calidad y defectos | Veredicto |
|---|---|---|---|---|
| Forma canónica | JSON con claves ordenadas, sin espacios, sin decimales ni NaN; `-0→0`; hash = `sha256(previo‖\0‖canónico)`; `datos` solo admite conteos y listas `^[a-z0-9_]{1,32}$` o huellas de 64 hex | `nucleo/canonica.mjs:24-52`, `:80-84`, `:94-163` | Buena y bien razonada. No normaliza Unicode (NFC), cosa que la spec exige (§6.2, :322). Génesis con `previo: null`, mientras C1 usa 64 ceros (spec :318) | **Ya existe en el núcleo**: `cumplimiento-abierto/src/Canonico/FormaCanonica.php` con vectores dorados (commit `e075dd2`). Rescatar solo la **lista blanca de `datos`** como casos de prueba para C1 |
| Cadena | Append-only en memoria. Rechaza `seq/previo/hash` del llamador. `verificar()` informa el primer punto de rotura y su motivo (forma, hueco, enlace, contenido) | `nucleo/cadena.mjs:54-87`, `:97-123` | Correcta para un solo escritor. La concurrencia no está resuelta y el doc lo admite (`docs/LIMITES.md:125-131`) | **Ya existe**: C1 (`src/Bitacora/Bitacora.php`, `Eslabon.php`, triggers en ambos motores, `1e27293`). Descartar el código |
| Ancla | Solo ancla una cabeza que existe (`head_not_in_chain`). Huella del propio anclaje. `comprobarAnclaje` | `nucleo/ancla.mjs:28-71`, `:101-125` | Buena guarda. **Defecto**: `verificarTodo` valida contra `anclas[0]`, la primera y no la última (`nucleo/verificador.mjs:159`) | **Reescribir en C2** (contrato `Ancla`, spec §4.2 y §6.2). Llevar la guarda `head_not_in_chain` y el defecto de :159 como **tests de aceptación** |
| Recibo Ed25519 | Manifiesto separado de la firma. Firma `texto_sha256`, tipos y conteos, nunca el texto. `kid` obligatorio. Verificación con motivo | `nucleo/recibo.mjs:40-80`, `:95-99`, `:108-146` | Buena. El registro de llaves es un `Map` global del proceso (`:151`) y `generarParDeLLAves` deja la privada en el proceso. C2 prohíbe ambas cosas (spec §8.1, «el proceso web nunca lee la clave») | **Reescribir en C2** sobre el firmante separado. La idea «hash del texto, nunca el texto» entra como criterio |
| Verificador de cobertura | Cuatro veredictos con motivo (`cubierto`, `sin_cobertura`, `vencido`, `revocado`). Estado derivado de `consent_actions`, sin columna de estado. `scope` = lo que sigue permitido | `nucleo/verificador.mjs:44-88`, `:96-148`, `:157-191` | **Tres defectos**: (1) `:56`, el comparador `new Date(a)-new Date(a)` no ordena y una revocación puede no aplicarse; (2) `:127`, si falta `sujeto_ref` en un lado, el consentimiento de una persona cubre a otra; (3) `:159`, primera ancla. Además, un `scope` que no es lista ni `'todo'` queda vigente (`:74-86`) | **Reescribir** como Action de C4 («consentimiento vigente de esta persona para esta finalidad», spec §6.1 y criterio 16). Los 4 veredictos con su motivo sí vale conservarlos, como contrato de salida |
| `SalidaAuditada` / `ProveedorAuditado` | Exige que se declare un consentimiento, tapa el texto, emite recibo y evento, y llama al proveedor | `nucleo/salida-auditada.mjs:46-200` | Exige consentimiento **declarado, no vigente**: la verificación ocurre después del envío (`:86-92`). Depende del vendor municipal (`:32-34`) | **Reescribir** sobre el redactor de C10 y la Action de C4: la comprobación va **antes** de la llamada |
| `referenciaDeSujeto` | HMAC(sal, tenant‖\0‖titular) | `nucleo/salida-auditada.mjs:207-209` | Correcta. La sal va por entorno (`config/README.md:139`). Su rotación no está decidida (`docs/LIMITES.md:105-110`) | **Reescribir** sobre `BlindIndex` (claves versionadas y rotables, `KeyRing`), con contexto `cumpl.sujeto`. Así cumple §6.1 punto 2 y no nace un tercer HMAC propio |
| `puerta/` (gate de Strix) | Convierte hallazgos en eventos por huella. Bloquea los nuevos, los que siguen abiertos y las gravedades desconocidas. Códigos de salida iguales a `strix --fail-on` | `puerta/traductor.mjs`, `puerta/verificador.mjs`, `puerta/ruta.mjs` | Buenas ideas (huella sin gravedad, lo ilegible bloquea). Fixture construido leyendo Strix 1.7.0 | **Reescribir en C5** (fuente «strix y gitleaks», spec :363). Llevar las reglas «sigue abierto bloquea» y «gravedad desconocida bloquea» como tests |
| `mesa/` (cruce por CWE) | Cruza tres fuentes por área, con «contradicciones» y cobertura que se puede mover | `mesa/*.mjs`, `mesa/correspondencias.mjs` | Está atada al manual del colegio y la mayoría de sus tests usan su informe real. El mapa área↔CWE sale de ese manual | **Descartar** (lo mismo dice la auditoría del 29-nov, `cumplimiento-fuentes-laravel-probanza-20261129.md:87`). C8 redacta su catálogo de cero (spec :398) |
| `config/` | Precedencia argumento > entorno > archivo > valor por defecto. Rechaza una ruta inexistente en vez de caer al ejemplo | `config/cargar.mjs` | Útil en una CLI, sin equivalente en Laravel (ahí el tenant sale de la petición) | **Descartar** el código. La idea «un ejemplo nunca se presenta como dato real» pasa al README de C0 |
| `server/` + `panel/` | API sin autenticación. `/api/informe` devuelve `texto` original y `texto_seguro` | `server/index.mjs:205-222`, `:251-301` | Demo local. `panel/app.js` usa `innerHTML` con un `esc()` que no escapa `'` (`:4`) | **Descartar**. C11 y C12 lo cubren |
| `tools/comprobar-guarda.mjs` | Debilita una guarda, comprueba que la suite se ponga roja y restaura el archivo | `tools/comprobar-guarda.mjs` | Es una prueba de mutación casera | **Descartar** el código: el núcleo ya tiene mutación en el plan («pruebas faltantes: mutación en el núcleo», orden §3b). La convención `GUARDA` sí vale para los planes |

### B.2 Piezas del núcleo que nombra el encargo

| Pieza | Estado | Dónde | Calidad | Veredicto |
|---|---|---|---|---|
| `hefesto-crypto::merkle` | En `origin/develop`. RFC 6962: hoja `0x00`, nodo `0x01`, `root`, `proof` y `verify` en tiempo constante. **Sin prueba de consistencia** (`grep -c consisten` = 0) | `core-rs/crates/hefesto-crypto/src/merkle.rs:16-22,43,63,102`; KAT RFC 6962 en `tests/merkle.rs:31-56` | Buena, con vectores conocidos. **Solo existe en Rust**: `packages/hefesto-php/README.md:299` dice «Merkle, AEAD, contraseñas: sin consumidor en Laravel todavía», y el crate viaja solo con el preset `rust-wasm` | **Ya existe**. Cumplimiento no lo puede consumir sin binding PHP, y la spec prohíbe depender de paquetes privados (spec :148-151). Ver pregunta 3 |
| `BuscadorDePersonas` | En `origin/develop`. Enlazado a `BuscaTitulares` (`AppServiceProvider.php:63`) y al plugin ARCOP (`AdminPanelProvider.php:204`) | `app/Privacidad/BuscadorDePersonas.php:34,52-54,68` | **Choca con §6.1**: hace `LIKE '%término%'` sobre `nombres` y `apellidos` en claro (:53-54), y el resultado muestra el número de documento completo (:60). No registra las búsquedas. `Persona` guarda 10 columnas personales **sin cifrar** (`app/Models/Persona.php:61-68`, sin casts de cifrado) y `nro_documento_norm` es una columna generada en claro con índice único (migración `2026_08_18_120000`, `:76`, `:104`) | **Reescribir sobre `comun`**: la piezas comunes ya prevé `BuscaTitularesCompuesto` con búsqueda exacta por hash (spec piezas comunes §5, «ARCOP compuesto»). Falta que alguien **migre `Persona`** al patrón §6.1: la spec de piezas comunes solo delega en ella (carril K3) |
| `registro-21719` (`registro:tratamiento`) | Rama sin PR, 3 228 líneas añadidas. Atributo `#[Tratamiento]`, generador, salida JSON/MD, `--estricto` | `app/Console/Commands/RegistroTratamiento.php`, `app/Privacidad/Registro/GeneradorDeRegistro.php` | Bien probado (5 tests de Feature). **Detecta solo `EncryptedSeguro`** (`GeneradorDeRegistro.php:8,39,264`), y §6.1 prohíbe ese cast y manda `CifradoCast`. Además se pisa con `privacidad:rat` de shared (`src/Privacidad/Console/ExportarRatCommand.php:18`) | **Portar tal cual, con ajuste**: que reconozca `CifradoCast` y quede **un** solo RAT (carril K4) |
| Auditoría (`activity_log`) | En `origin/develop`: `spatie/laravel-activitylog` + `ActivityResource` | migración `2026_06_02_124830_create_activity_log_table.php` | Auditoría operativa: sin hash y borrable | **Ya existe**. Es dueña del registro operativo, no de la evidencia (§C) |

---

## C. Solapes y conflictos: quién es dueño de cada concepto

Hoy hay **cinco** registros con aspecto de bitácora y **dos** contratos de búsqueda de titulares:

| Concepto | Dónde aparece | Dueño canónico propuesto | Qué hacen los demás |
|---|---|---|---|
| Bitácora de **evidencia** (inmutable, encadenada, anclada) | probanza (memoria); shared `privacidad_bitacora` (inmutable sin hash, H4: `titular_type` y `created_at` reescribibles); `cumplimiento-abierto` C1 (`bitacora_asientos`, hash y triggers) | **`cumplimiento-abierto` C1** | shared implementa su contrato `RegistroDeEvidencia::registrar()` (`src/Privacidad/Contratos/RegistroDeEvidencia.php`) como adaptador que asienta en la bitácora de cumplimiento cuando está instalada. `privacidad_bitacora` queda solo para sistemas sin el módulo y se corrige H4. Probanza se archiva |
| Bitácora **operativa** (quién hizo qué en el panel) | `activity_log` (spatie); `com_transiciones` (piezas comunes §5) | `activity_log` para lo operativo y `com_transiciones` para el historial de estados | Ninguno de los dos guarda PII (§6.1 punto 4). Si una transición tiene valor probatorio, `comun` emite un evento y cumplimiento lo sella, sin una tercera cadena |
| Referencia opaca de sujeto | probanza (HMAC con su propia sal); C1 `REFERENCIA_OPACA` (regex que acepta RUT, **CA-4**); shared `titular_ref`; §6.1 (`cliente:<ulid>`) | **§6.1 punto 4** (ULID opaco en la bitácora) + `BlindIndex` cuando haga falta correlacionar | Cerrar CA-4 endureciendo la regex de C1 (`src/Bitacora/AsientoNuevo.php:16`). Ningún HMAC propio fuera de `BlindIndex` |
| Búsqueda de titulares | `BuscaTitulares` de shared (v0.1: `buscar` y `encontrar`; **v0.2 agrega `comoSeBusca()`**, `Contratos/BuscaTitulares.php:65`); `BuscadorDePersonas`; `BuscaTitularesCompuesto` (piezas comunes); `FuenteDeDatosPersonales` (spec Cumplimiento §4.2) | **Contrato**: `FuenteDeDatosPersonales` de cumplimiento cuando el módulo esté, y `BuscaTitulares` hasta entonces. **Implementación**: `BuscaTitularesCompuesto` de `comun` | `BuscadorDePersonas` pasa a ser una fuente más (la de `Persona`). Trampa: el scaffold pide `^0.1` y al subir a shared 0.2 `BuscadorDePersonas` deja de compilar si no implementa `comoSeBusca()` |
| Cifrado e índice ciego | shared `CifradoCast` (exigido por §6.1); `Hefesto\Crypto\BlindIndex` (`packages/hefesto-php`); la spec Cumplimiento define «cifrado de campos desde cero o por contrato, **no se importa** de shared» (:150-151) | **Conflicto abierto.** §6.1 manda `CifradoCast` de shared y Cumplimiento prohíbe depender de shared | Pregunta 5 |
| Registro de tratamiento (RAT) | `registro:tratamiento` (rama scaffold); `privacidad:rat` (shared) | **Uno solo**. Recomiendo `registro:tratamiento` en el scaffold, por su contrato estable con `graduar`, y que `privacidad:rat` lo invoque o se retire | K4 |
| Consentimientos | probanza (los deriva de `consent_actions`); shared `Consentimientos.php` (H5: `ip_hash` sha256 sin sal); Cumplimiento C4 (asientos en la cadena) | **Cumplimiento C4** | shared corrige H5 (§6.1 punto 6). La Action de consentimiento vigente vive en C4 y las salidas a terceros la consultan |
| Merkle | crate Rust; probanza no tiene | Crate (fuente de vectores) | Pregunta 3 |

Nota: `hefesto-registro`, cuya auditoría (R1-R4) se pidió leer, **no tiene relación** con `registro-21719`: es el registro de
clientes con portal y Postgres. Lo único que comparte con este tema es R2 (RUT, correo y teléfono en claro), que se cierra con §6.1.

---

## D. Datos migrables

**Probanza no tiene datos que migrar.** Evidencia:
- No tiene persistencia. Las únicas escrituras a disco son las salidas de CLI que pide el usuario (`mesa/ruta.mjs:197`,
  `puerta/ruta.mjs:157`). No hay cliente de base de datos (`git grep` de `sqlite|createConnection|writeFile` fuera de
  tests y vendor da solo esas dos líneas).
- La cadena, los consentimientos y los recibos se construyen en memoria con cada petición
  (`server/index.mjs:262-273`, `construirEscenario(escenarioDemo(config))`).
- El escenario es inventado y está declarado así (`README.md:6-8`, `demo/escenario.mjs:4`). Los sujetos son HMAC de
  nombres ficticios con una sal fija de demostración (`demo/escenario.mjs:25-26`).
- Los fixtures versionados son ejemplos inventados (`mesa/fixtures/entidad-ejemplo/*`, `puerta/fixtures/*-ejemplo.json`).

**Lo que no se migra nunca.** Los informes reales del colegio (`spaudit-informe-real.json`, `spaudit-con-evidencia.json`)
y los reportes reales de Strix. Hoy están ignorados y ausentes del disco, pero si aparecieran en otra máquina siguen
siendo datos de un cliente que no es de Hefesto (spec Cumplimiento §3.4, :110-113).

**Esquema origen → destino.** Solo vale como guía de diseño, porque no hay filas que copiar:

| Origen (probanza, memoria) | Destino (cumplimiento-abierto) | Regla §6.1 |
|---|---|---|
| evento `{v, seq, ts, sistema, tipo, proposito, consentimiento, sujeto_ref, previo, hash, datos}` | `bitacora_asientos` (C1): `inquilino_id`, `secuencia`, `instante`, `tipo`, actor y objeto como referencias opacas, `metadatos` ≤4 KB | punto 4. `sujeto_ref` → `persona:<ulid>`, nunca un HMAC de RUT en una tabla imborrable. La correlación queda en una tabla de correspondencia que **sí** se borra (spec §6.2, supresión) |
| `consents` + `consent_actions` | asientos `consentimiento.otorgado`, `.revocado` y `.restringido` (C4) | el estado vigente se deriva del **orden de la cadena** |
| sobre `{manifiesto, kid, alg, firma}` | `recibos` + `claves_firma` (C2) | el texto entra solo como hash |
| ancla `{seq, head_hash, recibo, store_ref, key_id, huella}` | `anclas` (C2) + contrato `Ancla` | — |

Si algún día hay una cadena real de probanza (hoy no existe ninguna), **no se puede reencadenar** en C1: el génesis y
la forma canónica son distintos (`previo: null` frente a 64 ceros, y C1 normaliza Unicode). Se archivaría como evidencia
histórica junto a su verificador y no se importaría.

---

## E. Riesgos de seguridad y legales del porte

### E.1 BuscadorDePersonas (en el núcleo, `origin/develop`)

1. **Minimización (Ley 21.719).** El ejercicio ARCOP solo necesita ubicar a la persona que se presenta, y eso se hace
   por documento o canal (exacto). La búsqueda parcial por nombre (`:53-54`) permite **recorrer el padrón**: «a» devuelve 15
   personas con nombre completo **y número de documento** (`:60`). La base de licitud de esa consulta (cumplir el
   derecho del titular) no cubre exponer a terceros.
2. **Comodines sin escapar.** El término va con bindings, así que no hay SQL injection, pero `%` o `_` no se escapan:
   escribir `%` lista a cualquiera, ordenado por apellido (`:51-57`). Es enumeración, no inyección.
3. **No queda registro de la búsqueda.** `buscar()` no escribe ni en `activity_log` ni en la bitácora. No se puede
   responder «quién buscó a esta persona y cuándo». El registro de cada búsqueda debe guardar actor, instante, cantidad
   de resultados y la referencia opaca del titular elegido, **sin el término** (que es PII).
4. **Quién puede buscar.** El buscador solo se alcanza desde el panel Filament tras `EnsureVpnOrTunnelAccess:admin` y
   Shield (`AdminPanelProvider.php:210-213`). No verifiqué qué permiso de Shield protege la página ARCOP del plugin
   (está en el paquete). Sin un permiso explícito, cualquier usuario del panel puede buscar.
5. **Cifrado.** Con `Persona` en claro, un respaldo filtrado expone el padrón. Al migrar a `CifradoCast` el `LIKE` deja
   de funcionar de todas formas, así que la búsqueda tiene que ser exacta por `BlindIndex` (§6.1 punto 3).
6. **SSRF.** No aplica a `LocalPersonaResolver`. **Sí puede aplicar a `ApiPersonaResolver`**
   (`app/Services/PersonaResolver/ApiPersonaResolver.php`, no lo leí): si su URL sale de configuración está bien; si
   alguna vez sale de la petición, no. Queda pendiente revisarlo en K3.
7. **Throttle y enumeración.** La búsqueda del panel no tiene throttle. Detrás de VPN el riesgo es bajo, pero la
   recepción pública ARCOP (C4) debe responder igual exista o no el titular (spec criterio 17).

### E.2 Lo que trae probanza

1. **Consentimiento declarado ≠ consentimiento vigente** (`salida-auditada.mjs:86-92`). Portado tal cual, enviaría
   datos a un proveedor con un consentimiento revocado y solo lo marcaría después. En el núcleo, la Action de C4 va
   **antes** de la llamada HTTP.
2. **El redactor no ve nombres.** El anonimizador del que es copia tiene un recall de persona de 0,65 y deja nombres y
   direcciones en claro hacia Anthropic (`auditoria-hefesto-hefesto-anonimizador-20261201.md`, AN-01). Un recibo de
   probanza «prueba» lo tapado, no lo que se escapó. El informe y la UI deben decir que el recibo **no prueba ausencia de PII**.
3. **Defectos de :56 y :127.** Uno hace que una revocación no se aplique y el otro hace que el consentimiento de una
   persona cubra a otra. Ambos están en la lista de «no se heredan» (spec :79-80) y en el criterio 16. Hay que
   reproducirlos como tests rojos antes de escribir la Action.
4. **Clave privada en el proceso** (`recibo.mjs:162-168`) frente a firmante separado (spec §8.1, criterio 9).
5. **Datos de cliente y procedencia municipal.** El dominio del colegio y el detalle de su auditoría están en archivos
   versionados del repo (privado). El vendor es de origen municipal. Nada de eso puede cruzar al núcleo ni al repo
   público. La comparación de similitud de C0 (`jscpd`, spec :125-126) debe incluir `hefesto-probanza` como fuente.
6. **Valor probatorio** (spec §13.4): Ed25519 propio no es firma electrónica avanzada. El recibo no acredita al emisor.
7. **Supresión frente a cadena** (spec §13.5): si una huella o un HMAC se considerara dato personal, la cadena no
   podría «olvidar». Hasta que la asesoría lo resuelva, en la cadena van solo ULID opacos (CA-4) y la correspondencia
   ULID↔persona vive fuera, en tabla borrable. **[LEGAL]**

---

## F. Alcance propuesto del módulo Cumplimiento y carriles

**Principio.** No nace un módulo `presets/modulos/cumplimiento` nuevo dentro del scaffold que duplique lo que ya está
en construcción. El «módulo Cumplimiento del núcleo» es `cumplimiento-abierto`, consumido por Composer más el preset
C13 (spec §5.1: «el scaffold **consume** el núcleo, no lo copia»). Lo que probanza aporta son **pruebas y criterios**,
no código. Los carriles de abajo son lo que falta para cerrar el encargo de probanza. No reemplazan C0-C16: K1 y K2
se integran en C4 y C2/C10, mientras que K3 y K4 son trabajo del scaffold.

| # | Carril | Repo | Depende de | Criterio de aceptación verificable |
|---|---|---|---|---|
| **K1** | **Regresiones de probanza como tests de C1/C2/C4.** Pasar a Pest los invariantes de probanza: lista blanca de `datos` (frase con mayúscula o espacio → rechazo; decimal → rechazo), `head_not_in_chain`, validar contra la **última** ancla, los cuatro veredictos con motivo y los tres defectos (:56, :127, :159) como casos rojos | `cumplimiento-abierto` | C1 en verde | `vendor/bin/pest --filter=Probanza` en verde. Cada caso de defecto falla al revertir la guarda (`verificar.sh <slug> N --rojo`). `jscpd` contra `hefesto-probanza` bajo el umbral de C0 |
| **K2** | **Salida auditada en PHP** (Action `ComprobarConsentimientoVigente` de C4 + `SalidaATerceros` que la llama **antes** de enviar y emite el recibo de C2 con el hash del texto pseudonimizado por el redactor de C10) | `cumplimiento-abierto` | C2, C4 (consentimientos), C10 (redactor) | Con `Http::fake()`, sin consentimiento vigente se cumple `Http::assertNothingSent()` y queda un asiento `salida.rechazada`. Una revocación cargada **después** en la tabla pero **anterior** en la cadena deja «no cubre». El texto en claro no aparece en ninguna tabla ni log (grep de un RUT sintético). El recibo verifica sin conexión. PHPStan 8 en verde |
| **K3** | **`Persona` y `BuscadorDePersonas` al patrón §6.1** (`CifradoCast` en las 10 columnas, `nro_documento_hash`, `correo_hash`, `telefono_hash` con `IndiceDeBusqueda`; sin `LIKE`; documento enmascarado en el selector; `comoSeBusca()`; registro de cada búsqueda sin el término; permiso Shield explícito; comando de migración para sistemas ya generados) | `hefesto-scaffold` | `comun` (`IndiceDeBusqueda`, piezas comunes) | Tests §6.1 (a)-(d) sobre `personas`. `buscar('%')` y `buscar('a')` devuelven `[]`. Buscar «12.345.678-5» y «123456785» da la misma persona. Cada `buscar()` deja una línea en `activity_log` sin el término (aserción de que el término no está en `properties`). Un usuario sin el permiso recibe 403. `ArcopListoTest` sigue verde |
| **K4** | **`registro-21719` alineado y fusionado**: reconoce `CifradoCast` (y `EncryptedSeguro` como legado con aviso). Medida = «cifrado en reposo (CifradoCast)». `privacidad:rat` delega en él o se marca obsoleto. PR a develop | `hefesto-scaffold` + `hefesto-laravel-shared` | K3 (para que `Persona` declare bien sus campos) | `php artisan registro:tratamiento --estricto` sale 1 con un modelo de prueba que usa `CifradoCast` sin `finalidad`, y sale 0 al declararla. `privacidad:rat --json` y `registro:tratamiento --formato=json` producen las mismas actividades (test de paridad). `gh pr checks` en verde, con todos los buckets en pass o skipping |
| **K5** (opcional) | **Prueba de inclusión Merkle para el verificador sin conexión** (criterio 12): lote de asientos por periodo → raíz RFC 6962 firmada con su `tree_size`. Implementación PHP propia dentro de cumplimiento, contrastada con los **vectores KAT del crate** (se reutilizan los vectores, no el código) | `cumplimiento-abierto` | C2 | Los 9 vectores de raíz y los caminos de `core-rs/crates/hefesto-crypto/tests/merkle.rs` se reproducen byte a byte en PHP. El verificador sin conexión valida la pertenencia de un recibo con su prueba sin leer la cadena entera. Una prueba con `tree_size` alterado falla |

**Orden:** K1 (ya, en paralelo a C1) → K3 → K4 → K2 (cuando C2, C4 y C10 existan) → K5 si César lo aprueba.
**Cierre:** C16 archiva `hefesto-probanza` (ya privado; se archiva, no se borra) y se corrige la ruta de su ficha en la bóveda.

### Preguntas para César (con recomendación)

1. **¿Probanza se porta como código o solo como ideas y tests?** La orden del 1-dic dice «portar COMPLETO». La spec
   Cumplimiento (sala limpia, D6) dice ideas sí, código no. *Recomendación:* que mande la spec. Lo que vale de probanza
   entra como tests (K1) y criterios (K2). Su código trae defectos conocidos, vendor de origen municipal y menciones a un cliente.
2. **¿`mesa/` (cruce manual↔CWE) se descarta?** *Recomendación:* sí, en v1. Está construida sobre el manual del colegio,
   y C8 (controles con catálogo propio) cubre la necesidad sin heredar ese sesgo. La «puerta» de Strix se absorbe en C5.
3. **Merkle en Cumplimiento:** ¿solo cadena con cabeza firmada (lo que dice la spec) o además prueba de inclusión (K5)?
   *Recomendación:* cadena en v1 y K5 recién cuando un cliente necesite verificar un recibo suelto sin recibir la cadena
   completa. Si se hace, se escribe en PHP dentro del módulo con los vectores del crate, sin depender de `rust-wasm`.
4. **`Persona` cifrada (K3):** ¿se aplica a los sistemas ya generados (con comando de migración) o solo a los nuevos?
   *Recomendación:* a todos, con comando idempotente y respaldo previo. Un padrón en claro con búsqueda por nombre es
   justo el transversal «datos personales en claro» del tablero.
5. **Cifrado en `cumplimiento-abierto`:** §6.1 exige `CifradoCast` de `hefesto/laravel-shared` (privado) y la spec
   Cumplimiento prohíbe que el núcleo abierto dependa de paquetes privados. ¿Cómo se resuelve? *Recomendación:* un
   contrato `CifradorDeCampos` en el núcleo abierto con implementación por omisión sobre `Crypt` de Laravel que **lance**
   ante un payload manipulado (mismo comportamiento que `CifradoCast`). Hefesto lo enlaza a `CifradoCast` por el preset
   C13. Así hay un solo comportamiento y ninguna dependencia privada.

---

## Qué no verifiqué

- No corrí ninguna suite: ni la de probanza (155 `test(` por grep frente a 101 del README), ni la de C1, ni la de `registro-21719`.
- No hice `git fetch`: `origin/develop` y las ramas pueden estar atrasadas respecto de GitHub.
- No leí `ApiPersonaResolver` ni el permiso de Shield que protege la página ARCOP del plugin.
- No confirmé si `packages/hefesto-php` (dueño de `BlindIndex`) viaja al proyecto generado. La spec de registro-21719
  menciona `PaqueteDelNucleoNoViajaTest`, y la de piezas comunes asume que `BlindIndex` está disponible en la app. Hay que
  aclararlo antes de sellar K3.
- Las afirmaciones **[LEGAL]** (supresión frente a cadena, valor probatorio, plazos) no son asesoría y requieren revisión legal.
