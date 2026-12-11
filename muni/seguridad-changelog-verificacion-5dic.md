# Verificación del CHANGELOG de `seguridad-graneros` — entrada `## [1.3.13] - 2026-12-05`

- Repo: `/home/cesar/Dev/muni/seguridad-graneros`
- Entrada verificada: `origin/develop:CHANGELOG.md`, líneas 920–1021 (`git show origin/develop:CHANGELOG.md`)
- Release desplegado: `f88b40ba` (etiqueta `v1.3.13`); árbol anterior: `b433ff78` (etiqueta `v1.3.12`)
- Diff real del release: `git diff b433ff78...f88b40ba` → 60 archivos, +4405/−103
- Verificador: solo lectura. Fecha: 2026-12-05.

---

## 0. Resumen del veredicto

| Aspecto | Veredicto |
|---|---|
| Hechos afirmados que son ciertos | 9 de 11 entradas (2 con matices: una cita mal el candado, una describe un incidente que no ocurrió) |
| Rutas de test citadas que existen | 6 de 6 existen en `f88b40ba`; **1 cita el archivo equivocado** |
| Omisiones (cambios del release ausentes en la entrada) | **11**, dos de ellas visibles para quien opera (`app:doctor` y el seed del RAT en cada despliegue) |
| «Al desplegar» | Coincide con lo que pasó **solo en la entrada de Seguridad de la cédula**. La entrada del paquete compartido describe pasos que **no se ejecutaron** en el despliegue y no los marca como pendientes |
| Formato exigido por `tests/Unit/ChangelogTest.php` | Cumple |
| Orden descendente / duplicados | Descendente y sin duplicados de versión; **hay un hueco de 6 versiones publicadas** (preexistente) |
| Serious defect | La sección `1.3.13` se escribió **después** de cortar la etiqueta: el artefacto desplegado `v1.3.13` no lleva su propia entrada de registro |

---

## 1. Tabla entrada por entrada

### Agregado

| # | Entrada | Afirmación | ¿Cierta? | Evidencia | Corrección |
|---|---|---|---|---|---|
| 1 | Un comando comprueba y cierra la minimización de la evidencia de cédula | `privacidad:comprobar-evidencia-cedula` existe con **cuatro** fases (`previa`, `posterior --hasta-id= --total=`, `limpiar`, `historicas`); la salida son sólo números; una fila que no descifra se cuenta y no se informa | **Sí** | `app/Console/Commands/ComprobarEvidenciaDeCedula.php:24` (firma), `:30-35` (match de fases), `:39` (`historicas`), `:63` (`previa`), `:83` (`posterior`), `:110` (`limpiar`); `app/Privacidad/MedicionDeEvidenciaDeCedula.php:30-47` (solo conteos); candado `tests/Feature/Privacidad/ComprobacionDeCedulaTest.php:72-424` (c1…k7) | Ninguna. La entrada no tiene línea «Al desplegar» (no la exige el test); falta decir que la fase `historicas` deja un número que hay que **anotar en el acta** (lo dice la entrada del paquete) |
| | | Candado `tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php` | **Sí** | El archivo existe en `f88b40ba` y fija las cuatro fases | — |

### Cambiado

| # | Entrada | Afirmación | ¿Cierta? | Evidencia | Corrección |
|---|---|---|---|---|---|
| 2 | Acreditar la edad en el mesón ya no pide el número del documento | El campo pasó de texto libre a una lista; se registra **qué tipo** de documento y nunca su número | **Sí** | `app/Filament/Pages/AcreditarEdadArcop.php:114-125` (`Select::make('tipo_documento_acreditacion')`, `->options(TipoDeDocumentoDeAcreditacion::opciones())`, helper «nunca su número»), `:189` (a la bitácora va `'tipo_documento'`, no el número); `app/Privacidad/TipoDeDocumentoDeAcreditacion.php:13-28` (los 4 tipos que la entrada lista: cédula de identidad, pasaporte, certificado de nacimiento, otro documento oficial); candado `tests/Feature/AcreditarEdadArcopTest.php:70` («deja bitácora sin la fecha ni el RUN») | Ninguna |
| 3 | El tipo de documento lo valida el enum, no el widget | La lista admitida está en el código; el servidor repite la comprobación y corta con **422** sin escribir nada | **Sí** | `app/Filament/Pages/AcreditarEdadArcop.php:122` (`->in(array_keys(...))`), `:143-150` (`TipoDeDocumentoDeAcreditacion::tryFrom(...)` + `abort(422, …)`); candado `tests/Feature/AcreditarEdadArcopTest.php:96` y `:125` («no llega a la bitácora aunque el widget no lo acote», `HttpException`) | Ninguna |
| 4 | Los textos legales ya no dan la Ley 21.719 por vigente | El pie, el marco de la denuncia (Blade y React), la pantalla de acreditar edad y el aviso del panel de grabación de voz dicen 19.628 + 15-oct-2027 | **Sí**, pero **incompleta** | Pie: `resources/views/components/sitio/pie.blade.php:23`; marco Blade: `resources/views/components/denuncia/marco.blade.php:170-172`; marco React: `resources/js/publico/components/denuncia/Marco.tsx:253-255`; acreditar edad: `resources/views/filament/pages/acreditar-edad-arcop.blade.php:4`; aviso de grabación de voz: `app/Support/Interruptores/InterruptoresAdministrables.php:30`; candado `tests/Feature/Privacidad/TextosDeLaLey21719Test.php:134-178` | La entrada enumera 4 lugares, pero el release cambió **8** textos visibles: además `resources/views/filament/pages/mapa-operativo.blade.php:370`, `app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php:389`, `app/Filament/Resources/TipoIncidentes/Schemas/TipoIncidenteForm.php:80`, `app/Support/Demo/Guiones/PanelYRoles.php:78`, `docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md:208-230` y `README.md:29`. El primero y los dos últimos son visibles para quien opera el panel. Agregarlos o decir «todos los textos visibles del sistema» |

### Corregido

| # | Entrada | Afirmación | ¿Cierta? | Evidencia | Corrección |
|---|---|---|---|---|---|
| 5 | La limpieza de imágenes viejas ya no se agenda sola | Se quita el `schedule`; queda sólo `workflow_dispatch`, con simulación por omisión | **Sí** | `.github/workflows/limpieza-ghcr.yml:25-31` (sólo `workflow_dispatch`, `simular` con `default: true`), `:22-23` (comentario «Sin agenda (4-dic-2026)»), `:56` (`SIMULAR`); el arreglo está en `cf82e40a` | La cifra «unas 513 versiones entre el 11-oct y el 29-nov» **no es verificable desde el repo**: viene del mensaje del commit `cf82e40a` («entre el 11-oct y el 29-nov borró unas 513 versiones»). Marcar la cifra como dato del incidente, o择优arla |
| 6 | La migración de la evidencia de cédula ya no se corta si entra una solicitud mientras corre | La foto del «después» se mide sobre el rango congelado (`id <= max_id` de la previa) | **El arreglo, sí. El relato del incidente, no** | `database/migrations/2026_11_30_120000_minimizar_evidencia_de_cedula_presencial.php:34-45` (`medir()` y `medir($antes->maxId)`); `app/Privacidad/MinimizadorDeEvidenciaDeCedula.php:101-113` (`exigirResultado` con el rango) | **Candado mal citado**: la entrada apunta a `tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php`, y ese archivo **no tiene ninguna aserción sobre el rango** (sus casos son m1…m6). El que lo fija es `tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php:197` («c4c: una solicitud que entra durante la ventana no aborta la minimización») y `:226` («c4d»). Corregir la ruta (el duplicado en «Sin publicar» la acierta). **Redacción**: la entrada cuenta en pasado un despliegue cortado («la comparación fallaba, la transacción revertía y `php artisan migrate` salía distinto de 0 (despliegue cortado)», «el mensaje […] además mentía»). Ese estado del código existió sólo en la rama (versión intermedia `ee7f166e`, con el mensaje `Minimización de cédula revertida`); la migración es **nueva en este mismo release** y salió ya con el arreglo, así que **no hubo despliegue cortado por este defecto**. Enunciarlo en condicional («podía fallar si entraba un alta durante la ventana») |
| 7 | La evidencia ya no dice «se comprobó» lo que nadie comprobó | Se conserva el `false` original | **Sí** | `app/Privacidad/MinimizadorDeEvidenciaDeCedula.php:40-57` (`:53` `($original === false ? false : true)`; `:46` «nunca `true`»); candado real `tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php:152` («m1h: una cédula presencial que ya decía false no se convierte en true») y `:139` («m1g: un valor que no es booleano queda en null») | La entrada **no cita candado**, a diferencia de las demás. Agregar `tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php` |
| 8 | El temporizador del desplazamiento de la denuncia se cancela al desmontar el formulario | Todas las cancelaciones en vuelo se sueltan al desmontar | **Sí** | `resources/js/publico/components/denuncia/Formulario.tsx:83-96` (el helper devuelve la función de cancelar), `:233-247` (`comprobacionesEnVuelo` + `useEffect` de limpieza); candado `resources/js/publico/components/denuncia/Formulario.desmontaje.test.tsx:78` y `:101` | Ninguna. (El «4325 pruebas en verde con un único error» viene del CI del 5-dic; no es verificable desde el repo) |

### Seguridad

| # | Entrada | Afirmación | ¿Cierta? | Evidencia | Corrección |
|---|---|---|---|---|---|
| 9 | La evidencia de la acreditación presencial ya no guarda el RUN ni un hash reversible de él | La evidencia queda en «coincide con el documento registrado» + funcionario; la migración limpia lo ya registrado y deja `privacidad.evidencia_minimizada`; `down()` no hace nada | **Sí** | `app/Privacidad/VerificacionPresencialCedula.php:46-53` (ni RUN ni hash, con el comentario del sha256 sin sal); `app/Privacidad/MinimizadorDeEvidenciaDeCedula.php:68` (`privacidad.evidencia_minimizada`); migración `:49-52` (`down()` vacío); `:35` + `MinimizadorDeEvidenciaDeCedula.php:81-89` (aborta antes de tocar filas si algo no descifra); candados `tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php:218` (m4) y `:266` (m6) y `tests/Feature/Privacidad/VerificacionPresencialCedulaTest.php` | Ninguna |
| 10 | `laravel-muni-shared` 1.26.0 → 1.27.3 | Corrección de la fuga de correlación, truncado al día de marcas y guardián `RegistroDeEvidencia::registrar` que lanza `RunEnLaBitacora`; 1.27.3 exige subir **después** de #396 | **Sí** (el paquete) | `composer.json:31` (`^1.27.3`); `composer.lock` `muni-graneros/laravel-muni-shared` v1.27.3 (antes v1.26.0); los tres comportamientos están en el CHANGELOG del paquete (`laravel-muni-shared` v1.27.3 → secciones 1.27.1 / 1.27.2 y «Sin publicar» de 1.27.3) | **«En producción hay 0 filas afectadas» NO es verificable desde el repo**: no hayacta, informe ni dato en el repo que lo respalde. Dejarlo como dato del acta o marcarlo explícito. Además, el paso a la 1.27.3 se hizo en la release **antes** de esta entrada (§1.3.13 la describe como parte del release), pero el texto dice «ya está en esta release» referring a #396: correcto |
| 11 | `web-token/jwt-library` 4.2.8 → 4.2.10 | Se fijan tres avisos publicados el 4-dic; el paquete llega por `minishlink/web-push` | **Sí** (la versión) | `composer.lock` `web-token/jwt-library` 4.2.10 (antes 4.2.8) y `minishlink/web-push` v11.0.0; el bump está en `de8712e1` | Los tres identificadores PKSA-y3xw-khw2-xjb1 / PKSA-b2k6-xbsy-xh97 / PKSA-jdx3-g8fs-b4gf **no son verificables desde el repo** (salen de la base de avisos, no del árbol). Marcarlo como dato externo |

---

## 2. Verificación de las líneas «**Al desplegar:**»

**Lo que realmente pasó** (hecho entregado): una migración (`2026_11_30_120000_minimizar_evidencia_de_cedula_presencial`), `APLICAR_MIGRACIONES=true` durante ese despliegue y nada más.

| Entrada | Lo que dice la línea «Al desplegar» | ¿Coincide? | Corrección |
|---|---|---|---|
| 4 (textos legales) | «nada (sin migraciones ni variables)» | **Sí** | — |
| 5 (limpieza GHCR) | «nada» | **Sí** | — |
| 6 (rango congelado) | «nada (es el arreglo de la migración, sin migración nueva)» | **Sí, sobre el arreglo** | Aclarar que la release **sí** trae una migración nueva (la de la entrada 9) para que nadie lea «Al desplegar: nada» y piense que la release no trae migraciones. Está cubierta por la entrada 9, pero la línea, leída sola, es ambigua |
| 7 (false original) | «nada» | **Sí** | — |
| 8 (temporizador) | «nada (es sólo la app pública)» | **Sí** | — |
| 9 (evidencia de cédula) | «hay una migración (…), el orden previa → migración → posterior está en `docs/DESPLIEGUE.md` «Paso puntual: minimización de la evidencia de cédula (#396)», hay que encender `APLICAR_MIGRACIONES=true` sólo para ese despliegue» | **Sí, exacto** | Verificado: `docs/DESPLIEGUE.md:826` («Paso puntual: minimización de la evidencia de cédula (#396)»), `:831-860` (previa → migración → posterior, `APLICAR_MIGRACIONES=true` en `:846` y apagado en `:860`), `:863` («No hay variable nueva: se usa `APLICAR_MIGRACIONES`») |
| 10 (paquete 1.27.3) | «sin migraciones ni variables, **pero** el CHANGELOG del paquete deja dos pasos obligatorios … correr `privacidad:reparar-anonimizaciones` … y truncar al día el `updated_at` de las personas ya anonimizadas … Después, `privacidad:comprobar-evidencia-cedula historicas` …» | **No del todo** | Esos tres pasos (reparar-anonimizaciones, truncar `personas.updated_at`, medir `historicas`) **no se ejecutaron en el despliegue del 5-dic**. La entrada los presenta dentro de «Al desplegar» de una versión ya cerrada, sin marcar que siguen pendientes. Corregir: «**Al desplegar:** nada. **Pendiente (no ejecutado en este despliegue):** …». Además el `historicas` deja un número que hay que anotar en el acta |
| 11 (jwt-library) | «nada (sin migraciones ni variables)» | **Sí** | — |
| 1 (comando), 2 y 3 | Sin línea «Al desplegar» | **Sí** (no hay migraciones ni variables) | Opcional: en 1, decir que la fase `historicas` hay que correrla y anotar su número |

**Tipografía en la entrada 10:** el título citado va con paréntesis sin cerrar — «Paso puntual: reparación de anonimizaciones y residuo histórico (1.27.1 → 1.27.3». El título real es `docs/DESPLIEGUE.md:865` «Paso puntual: reparación de anonimizaciones y residuo histórico (1.27.1 → 1.27.3)». Corregir la llave.

---

## 3. Formato exigido por `tests/Unit/ChangelogTest.php` y orden de secciones

`tests/Unit/ChangelogTest.php` (leído en `f88b40ba`) comprueba **forma**, no contenido:

| Requisito del test | Estado | Nota |
|---|---|---|
| La primera sección es `## [Sin publicar]` | **Cumple** | `CHANGELOG.md:6` |
| Hay al menos una versión cerrada debajo | **Cumple** | 4 versiones cerradas |
| Cada versión cerrada: `## [X.Y.Z] - AAAA-MM-DD` con fecha real | **Cumple** | `## [1.3.13] - 2026-12-05` (regex `\d{4}-\d{2}-\d{2}` ✓, `checkdate` ✓) |
| Cada versión cerrada lleva subsecciones `###` | **Cumple** | Agregado (922), Cambiado (933), Corregido (957), Seguridad (984) |
| Versiones cerradas de la más nueva a la más antigua | **Cumple** | 1.3.13 > 1.3.4 > 1.3.3 > 1.3.2 |
| No repetir versión cerrada | **Cumple** | No hay versiones repetidas |

**Huecos (el test no los detecta):** faltan las secciones cerradas de **1.3.5, 1.3.6, 1.3.7, 1.3.10, 1.3.11 y 1.3.12**, seis versiones que sí se publicaron (etiquetas `v1.3.5`, `v1.3.6`, `v1.3.7`, `v1.3.10`, `v1.3.11`, `v1.3.12`; `v1.3.12` = `b433ff78`, el árbol anterior). No hay etiquetas `v1.3.8` ni `v1.3.9`. El hueco es **preexistente**: el CHANGELOG en `b433ff78` ya cortaba en 1.3.4. No lo introduce la entrada 1.3.13, pero quien lea el registro ve un salto de 1.3.4 a 1.3.13 con las ocho versiones intermedias sin registrar.

**Duplicados de contenido (no los detecta el test):** 6 de las 11 entradas de 1.3.13 siguen **duplicadas dentro de «Sin publicar»** (líneas 6-919):

| Entrada en 1.3.13 | Duplicado en «Sin publicar» | Nota |
|---|---|---|
| 1 (comando, 4 fases) | Seguridad (línea ~728) | El duplicado dice «**tres** fases» (`previa`, `posterior`, `limpiar`); el comando tiene **cuatro** (añade `historicas`). Texto obsoleto |
| 3 (enum) | Corregido (~línea 58) | Casi idéntico |
| 4 (textos) | Corregido (~línea 60) | Casi idéntico, con candado distinto |
| 6 (rango congelado) | Corregido (~línea 42) | El duplicado cita el candado **correcto** (`ComprobacionDeEvidenciaDeCedulaTest.php`) |
| 7 (false original) | Corregido (~línea 46) | El duplicado sí cita candado; 1.3.13 no |
| 10 (paquete 1.27.3) | Cambiado (~línea 9) | Casi idéntico |

Al cerrar una versión, sus entradas deberían **salir** de «Sin publicar», no quedar copiadas. Tal como está, un operador lee el mismo cambio dos veces en la misma página.

**Defecto de forma relevante:** la sección `## [1.3.13] - 2026-12-05` se escribió **después** de cortar la etiqueta. `git merge-base --is-ancestor 502f006f f88b40ba` → **NO** es ancestro; `git show f88b40ba:CHANGELOG.md` no tiene ninguna sección `1.3.13` (sólo `[Sin publicar]`, 1.3.4, 1.3.3, 1.3.2). O sea: **el artefacto desplegado `v1.3.13` no lleva su propio registro de cambios**, que es justo lo que el docblock de `ChangelogTest` dice que no debe pasar («si la versión cerrada no queda escrita con su fecha, la release sale sin registro de cambios y no hay forma de saber qué se le instaló»). El test no lo detecta porque sólo mira la forma, no que la versión cerrada coincida con la etiqueta.

---

## 4. Cambios del release que faltan en la entrada `1.3.13`

Ordenados por visibilidad para quien opera.

| # | Cambio ausente | Archivos | Visibilidad |
|---|---|---|---|
| 1 | **El RAT (Registro de Actividades de Tratamiento) y el delegado de protección de datos.** Borrador nuevo del RAT; clase nueva `ResponsableDelTratamiento`; excepción nueva `DelegadoNoDesignado`; interruptor nuevo `privacidad.rat_aprobado` (`PRIVACIDAD_RAT_APROBADO`); **el seeder deja de sembrar finalidades** mientras el municipio no apruebe el RAT; `app:doctor` avisa cuando no hay delegado designado; test nuevo del delegado | `docs/privacidad/borrador-rat-seguridad.md` (nuevo, 123 líneas), `app/Privacidad/ResponsableDelTratamiento.php` (nuevo, 83), `app/Exceptions/DelegadoNoDesignado.php` (nuevo, 39), `config/privacidad.php:160-161`, `database/seeders/FinalidadesPrivacidadSeeder.php:58-75`, `app/Console/Commands/Doctor.php` (nuevo chequeo «Delegado de protección de datos»), `tests/Feature/DelegadoDeProteccionDeDatosTest.php` (nuevo, 181) | **Alta.** `app:doctor` ahora avisa en producción; el RAT sigue vacío a propósito y eso hay que explicarle al municipio |
| 2 | **El despliegue ahora siembra el RAT en cada corrida** (`db:seed --class=FinalidadesPrivacidadSeeder --force`) y el hecho de que `privacidad_finalidades` estaba **VACÍA en producción** (medido el 2026-12-05), con el RAT saliendo vacío ante una fiscalización y la retención sin con qué decidir | `.github/workflows/imagen.yml:1091-1099`; candado `tests/Unit/WorkflowDeDespliegueTest.php:296-313` | **Alta.** Cambia el procedimiento de despliegue y explica un hallazgo de producción que nadie recoge en el registro |
| 3 | **La CI cambió de reglas.** El push a `develop` ahora corre la suite completa; en un PR hacia `develop` los jobs pesados se saltan según el filtro de rutas; nuevo check «CI listo»; nueva entrada manual `rastro_matar_gms_en_s` para reproducir #416 | `.github/workflows/ci.yml` (+93), `tools/ci/cambios-por-ruta.sh` (nuevo, 102), `tools/ci/ci-listo.sh` (nuevo, 113), `tests/Unit/FiltrosPorRutaDelCiTest.php` (nuevo, 532) | **Media-alta.** Cambia qué se prueba en cada PR y qué check mira quien merges |
| 4 | **E2E del rastro nativo con pantalla apagada, Doze y corte de red** | `e2e/android/rastro-pantalla-apagada.spec.ts` (+64), `e2e/android/medicion-del-rastro.ts` (nuevo, 112), `e2e/android/dispositivo.ts` (+70), `e2e/tests/medicion-del-rastro.vitest.ts` (+193) | Media. Está en «Sin publicar», no en la sección cerrada |
| 5 | **Clases internas de medición de la evidencia de cédula** | `app/Privacidad/ContieneDatoDeCedula.php` (nuevo, 49), `app/Privacidad/MedicionDeEvidenciaDeCedula.php` (nuevo, 49), `app/Privacidad/MinimizacionDeCedulaAbortada.php` (nuevo, 14), `tests/Unit/Privacidad/ContieneDatoDeCedulaTest.php` (nuevo, 25) | Baja (internas), pero explican por qué la medición cuenta un RUN anidado y no sólo la clave `run_hash` |
| 6 | **Textos legales en 4 superficies más** (panel: ficha de incidente, tipos de incidente, guion de demo, mapa operativo) | ver fila 4 de la tabla de la §1 | Media |
| 7 | **README**: la Ley 19.628 como régimen vigente y el conteo de pruebas (7258+ → 7366+) | `README.md:29`, `README.md:54` | Baja |
| 8 | **Planes del arquitecto versionados en el repo** | `.superpowers/minimax/seg-rastro-doze-gms/plan.md` (285), `.superpowers/minimax/seg-run-hash/plan.md` (90) | Baja |
| 9 | Ajustes de tests existentes | `tests/Feature/CeseDeTratamientoTest.php`, `tests/Feature/InterruptoresDelSistemaPaginaTest.php`, `tests/Feature/JobsLivianosEnGitHubTest.php`, `tests/Feature/PuertaDelEmuladorAndroidCiTest.php`, `tests/Feature/FinalidadesPrivacidadSeederTest.php` | Baja |
| 10 | `docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md` (+6) y `docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md` (+29) | — | Baja |
| 11 | **Las tres cifras no verificables desde el repo**: «513 versiones» de GHCR, «0 filas afectadas» en producción y los tres avisos PKSA | — | Dejar marcadas como dato externo o sacarlas |

---

## 5. Texto corregido sugerido para las líneas que hay que cambiar

1. **Entrada 6, candado** — reemplazar `tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php` por `tests/Feature/Privacidad/ComprobacionDeEvidenciaDeCedulaTest.php`.
2. **Entrada 6, redacción** — «Comparaba el total global… un alta durante la ventana **podía** cambiar ese total, **y la comparación fallaba**, la transacción revertía y `php artisan migrate` salía distinto de 0. El mensaje («Minimización de cédula revertida») **era engañoso**: no se revertía nada, se comparaba mal. La migración es nueva en esta release y salió ya con el arreglo, así que **no hubo ningún despliegue cortado por esto**.»
3. **Entrada 7** — añadir «Candado: `tests/Feature/Privacidad/MinimizarEvidenciaDeCedulaTest.php`».
4. **Entrada 10, «Al desplegar»** — «**Al desplegar:** sin migraciones ni variables. **Pendientes, NO ejecutados en el despliegue del 5-dic:** (1) `php artisan privacidad:reparar-anonimizaciones` en simulación y con `--ejecutar` si cuenta algo; (2) truncar al día `personas.updated_at` de las personas ya anonimizadas si el comando informa `Anonimizaciones registradas` > 0; (3) `php artisan privacidad:comprobar-evidencia-cedula historicas` y anotar su número en el acta (es una cota inferior).» Y cerrar el paréntesis del título: «…residuo histórico (1.27.1 → 1.27.3)».
5. **Entradas nuevas** para el RAT/delgado y para el cambio de la CI (filas 1, 2 y 3 de la §4).
6. **Hueco de versiones** — abrir las secciones cerradas de 1.3.5, 1.3.6, 1.3.7, 1.3.10, 1.3.11 y 1.3.12, aunque sea con una línea que apunte al cambio principal de cada una.
7. **Duplicados** — sacar de «Sin publicar» las 6 entradas ya cerradas en 1.3.13 y corregir el «tres fases» por «cuatro fases».

---

## 6. Qué NO se verificó

- **Estado de producción**: no se consultó la base ni el servidor. «0 filas afectadas» (paquete 1.27.x), «513 versiones borradas» (GHCR), el número del residuo histórico (`historicas`) y el estado de `privacidad_finalidades` vacío se toma de los comentarios del código y de los mensajes de commit, no de una medición.
- **Base de avisos PKSA**: los tres identificadores y su descripción no son verificables desde el árbol; sólo la versión instalada (4.2.10).
- **CHANGELOG del paquete `laravel-muni-shared`**: se leyó la etiqueta `v1.27.3` del checkout local `/home/cesar/Dev/muni/laravel-muni-shared` (que además tiene 1.27.3 aún en «Sin publicar», sin cerrar la sección); no se comparó con el paquete instalado en `vendor/` (ruta bloqueada por el hook de la sesión).
- **Suites de tests**: no se ejecutó Pest ni Vitest; se verificó la **existencia** de los archivos citados y la presencia de las aserciones que fijan cada comportamiento.
- **El resultado del despliegue**: no se revisaron los logs del despliegue del 5-dic ni el acta; la línea «Al desplegar» se contrastó contra el hecho entregado y contra `docs/DESPLIEGUE.md`.
