# Licencias para abrir los paquetes de Hefesto: MIT, Apache-2.0 y AGPL-3.0 (6-dic-2026)

Documento para que César decida. **Nada aquí es una decisión ni asesoría jurídica**: la recomendación (§5) es una
propuesta. No se publicó nada, no se hizo commit ni push, no se tocó `~/Dev/muni` ni se leyó ningún `.env`.

Fuentes internas: `hefesto-plan-open-source-20261201.md` y `open-source-candidatos-20261129.md`. Fuentes oficiales
(las marcadas «leída» se consultaron hoy; las demás se citan por su URL canónica y no se abrieron):

- choosealicense.com: [MIT](https://choosealicense.com/licenses/mit/) (leída), [Apache-2.0](https://choosealicense.com/licenses/apache-2.0/) (leída), [AGPL-3.0](https://choosealicense.com/licenses/agpl-3.0/) (leída).
- opensource.org: [MIT](https://opensource.org/license/mit), [Apache-2.0](https://opensource.org/license/apache-2-0), [AGPL-3.0](https://opensource.org/license/agpl-v3) (no abiertas).
- gnu.org: [texto AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) (leída, §13), [lista de licencias y compatibilidad](https://www.gnu.org/licenses/license-list.html) (leída).
- apache.org: [texto Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0.txt) (leída, §3 y §4).

## 1. Resumen por paquete

Alcance: candidatos de los dos informes con checkout en `~/Dev/personal`. Sin checkout (no verificados):
`ai-quota-monitor`, `ci-xeon`, `hefesto-probanza`, `vigilancia-ia`, `strix-guard`, `red-team-fuzzer`,
`universal-pattern-detector`, el crate `hefesto-chile` y el pack de skills.

Método: `license` de `composer.json`/`pyproject.toml`; dependencias de producción con
`jq '.packages[].license' composer.lock` (en `composer.lock`, `.packages` es producción incluyendo transitivas;
`.packages-dev` no se cuenta). Para Python se leyeron los `pyproject.toml`, los `.lock` y el README; **no se
ejecutó `pip-licenses` ni se instaló nada**, así que esas licencias son las que declaran los propios repos.

Leyenda: «prop.» = `proprietary`. «nette» = `nette/utils`, `schema`, `php-generator`, con licencia dual
BSD-3-Clause / GPL-2.0 / GPL-3.0: se elige BSD-3-Clause, **no restringe** (ver §4.4).

| Paquete | Licencia actual | Licencias de dependencias de producción | Restricciones | Sugerida (propuesta) y porqué |
|---|---|---|---|---|
| **hefesto-laravel-mfa** (rama `plan/hefesto-laravel-mfa`, 0.2) | `proprietary` (LICENSE «todos los derechos reservados») | 100 MIT, 5 BSD-3, 1 MIT/Apache, 1 Apache, 3 nette (dual BSD/GPL), **2 prop.: `hefesto/laravel-shared` y `hefesto/laravel-ui`** | Dependencia directa propietaria (shared, ui): quien lo instale no puede resolverlas. Procedencia: ver §3.2 | **Apache-2.0**: librería de seguridad que se mete en apps privativas de clientes; patente explícita. Solo tras resolver titularidad y las dos dependencias |
| hefesto-laravel-mfa, rama `feature/mfa-0-3-0` (portada de muni el 2-dic) | `proprietary` | Sin `composer.lock` en esa rama. Nuevas directas: `pragmarx/google2fa`, `spatie/laravel-passkeys`, `web-auth/webauthn-lib` (**no verificado**; correr `composer licenses` antes de decidir) | Además shared y ui propietarias; código portado de `laravel-muni-mfa` @ 4bc09b0 | Igual (Apache-2.0), **bloqueado** hasta confirmar titularidad del código portado |
| hefesto-laravel-shared | `proprietary` | 69 MIT, 4 BSD-3, 1 Apache, 2 nette | Ninguna de dependencias. Procedencia: reescritura limpia 1.0.0 (PR #7) pero con historia vieja | Apache-2.0, publicando árbol 1.0.0 en repo nuevo. Debe salir **antes** que mfa, arcop-panel y ui |
| hefesto-laravel-ui | `proprietary` | 69 MIT, 4 BSD-3, 1 Apache, 2 nette, **1 prop. (shared)** | Procedencia «derivada de código ajeno» (commit `e4d2882`, según el plan) | Excluido (X) hasta terminar reescritura limpia; luego MIT o Apache-2.0 |
| hefesto-laravel-candados | `proprietary` | 88 MIT, 27 BSD-3, 1 Apache, 2 nette | Ninguna de dependencias. Origen por verificar | **MIT** (reglas-como-tests que se heredan; barrera mínima) o Apache-2.0 si se quiere patente |
| hefesto-laravel-arcop-panel | `proprietary` | 69 MIT, 4 BSD-3, 1 Apache, 2 nette, 1 prop. (shared) | Depende de shared; historia con código derivado de muni | Apache-2.0, solo el árbol 1.0.0 en repo nuevo |
| hefesto-laravel-acceso | `proprietary` | 100 MIT, 5 BSD-3, 1 MIT/Apache, 1 Apache, 3 nette | Ninguna de dependencias; origen probable muni (plan: excluido) | Apache-2.0 tras titularidad |
| hefesto-laravel-centinela | `proprietary` | 67 MIT, 4 BSD-3, 1 Apache, 2 nette | Ninguna de dependencias; origen no nombrado | Apache-2.0 tras verificar con `similitud.sh` |
| hefesto-laravel-onboarding | `proprietary` | 67 MIT, 4 BSD-3, 1 Apache, 2 nette | Ninguna de dependencias; origen probable muni | Apache-2.0 tras titularidad |
| hefesto-laravel-panel-base | `proprietary` | 103 MIT, 5 BSD-3, 1 MIT/Apache, 1 Apache, 3 nette | Ninguna de dependencias; origen probable muni | Apache-2.0 tras titularidad |
| hefesto-scaffold | `proprietary` | 124 MIT, 7 BSD-3, 3 Apache, 2 BSD-2, 3 nette, 2 prop. (shared, ui), **3 LGPL (dompdf 2.1, php-font-lib, php-svg-lib 3.0)** | LGPL obliga a poder reemplazar la librería si se distribuye; es la base del negocio | **No abrir** (plan: se mantiene privado) |
| cumplimiento-abierto | Apache-2.0 (`composer.json` y LICENSE) | 67 MIT, 4 BSD-3, 1 Apache, 2 nette | Ninguna. Pendientes del plan: PAT en historia, hallazgos CA-1..4 | **Apache-2.0** (ya) |
| patron-oportuno | Apache-2.0 (`pyproject.toml`, LICENSE, NOTICE) | tree-sitter y gramáticas (MIT según el plan); `mcp` opcional | **El catálogo cita Refactoring Guru con derechos de sus autores; el NOTICE dice que no se publica sin su permiso**. Corpus de terceros con licencias propias | **Apache-2.0** (ya), publicando sin `catalogo/` ni corpus de terceros |
| xeon-rc-orchestrator | sin campo `license` | `python-telegram-bot` (LGPL-3.0 según el plan; presente en `uv.lock`), `pydantic-settings`, `structlog` | LGPL-3.0 como dependencia sin modificarla no obliga a copyleft sobre el proyecto | **MIT** (o Apache-2.0); no hay obligación de GPL |
| hefesto-anonimizador | sin campo `license` | Presidio, spaCy, FastAPI, pydantic MIT; torch, transformers, sentence-transformers, phonenumbers Apache-2.0; regex Apache-2.0 AND CNRI; bge-m3 MIT; **modelo spaCy `es_core_news_md`: GPL-3.0** (según su propio README) | El modelo GPL-3.0 es un componente descargable, no del código. Si se empaqueta en una imagen que se entrega, puede arrastrar GPL (el README lo marca como decisión D2 para un abogado) | **Apache-2.0** para el código, con el modelo **descargado en tiempo de ejecución, nunca empaquetado**. Si se decide empaquetarlo, la imagen quedaría bajo GPL-3.0 |
| arcop-open-gen-auditor-sistema-completo / hefesto-arcop-open-gen-auditor | no revisadas (no se abrieron composer/package) | no verificado | Copia PHP `Muni\Arcop` idéntica al 43/45 a la municipal (plan, 1-dic) | No abrir PHP; el JS de César solo con NOTICE de procedencia |

## 2. Las tres licencias

### 2.1 MIT
- **Qué es:** permisiva, condición única: conservar aviso de copyright y licencia (choosealicense). No trae cláusula de patentes.
- **Pros para Hefesto:** mínima fricción; ningún equipo legal la rechaza; ideal para skills, hooks y utilidades pequeñas.
- **Contras:** no protege nada. Un competidor puede tomar el código, meterlo en un SaaS o producto cerrado y no devolver
  nada, sin siquiera tener que decirlo (solo conservar el aviso). Sin concesión explícita de patentes: si un contribuyente
  externo tuviera patentes, no hay licencia expresa (la ley la podría suplir por «licencia implícita», no es lo mismo).
- **Efecto en clientes:** pueden usarlo, modificarlo y meterlo en software privativo, sin publicar nada ni cambios. Solo
  conservan el aviso.
- **Patentes:** no las menciona.
- **Compatibilidad:** gnu.org la lista como compatible con la GPL (Expat). Puede incluirse en un proyecto GPL/AGPL; lo
  inverso (código GPL/AGPL dentro de un proyecto MIT) obliga a que el combinado sea GPL/AGPL.

### 2.2 Apache-2.0
- **Qué es:** permisiva; exige conservar licencia, avisos y NOTICE y marcar los archivos modificados (§4 del texto).
  Aporta concesión expresa de patentes (§3) y no concede uso de marcas (choosealicense).
- **Pros:** patente y marca explícitas, lo que importa en seguridad y cumplimiento; las empresas la tratan como estándar;
  los contribuyentes conceden patente automáticamente.
- **Contras:** texto largo; incompatible con GPL-2.0 (ver §2.2 abajo), lo que no afecta a Laravel (MIT) pero sí si alguien quisiera combinarlo con proyectos GPL-2.0-only. Igual que MIT, no frena a un
  competidor que lo use como SaaS o producto cerrado.
- **Efecto en clientes:** igual que MIT: pueden usarlo en software privativo, no tienen obligación de publicar ni al
  modificar ni al ofrecerlo por red. Deben conservar LICENSE/NOTICE e indicar sus cambios si redistribuyen el código.
- **Patente (§3, texto leído):** cada contribuyente otorga una licencia de patentes «perpetual, worldwide,
  non-exclusive, no-charge, royalty-free, irrevocable (except as stated in this section)» sobre las reivindicaciones que su
  contribución infringe. **Si quien la recibe demanda por patentes alegando que la obra infringe, sus licencias de patente
  para esa obra terminan el día de la demanda.** Para Hefesto: protege a clientes y a César frente a patentes de
  contribuyentes, y desincentiva al competidor-litigante. No cubre patentes de terceros ajenos al código.
- **Compatibilidad:** gnu.org: compatible con GPLv3 (y por tanto AGPLv3, que permite combinar con GPLv3 en su §13);
  **no** compatible con GPLv2 («patent termination and indemnification provisions»). Código Apache puede entrar a un
  proyecto AGPL; el combinado queda bajo AGPL. Lo contrario no.

### 2.3 AGPL-3.0
- **Qué es:** copyleft fuerte, el más fuerte según choosealicense: el código fuente completo y las modificaciones, incluso
  de obras mayores que lo usan, deben ofrecerse bajo la misma licencia, y «uso por red es distribución».
- **§13 (leído, extracto):** si modificas el programa y permite interacción remota por red, la versión modificada debe
  ofrecer a esos usuarios su código fuente sin costo. §13 también permite combinar con obras GPLv3.
- **Pros para Hefesto:** es la mejor defensa contra el competidor que monta un SaaS sobre el código y no aporta: si lo
  modifica y lo ofrece por red, tiene que publicar sus cambios. César, como único titular, además puede vender licencia
  comercial a quien no quiera AGPL (doble licencia, §4.3).
- **Contras:** muchas empresas prohíben AGPL por política; baja la adopción y la reputación que busca el plan. Con una
  **librería** que se incrusta en la app del cliente, el cliente teme que su app privativa se vuelva AGPL (es el
  efecto buscado del copyleft). Exige gobernanza: sin CLA/DCO no se puede relicenciar con contribuciones externas.
- **Efecto en clientes:** pueden usarlo internamente sin obligaciones. Si lo incorporan a software que distribuyen, ese
  software completo debe ser AGPL. Si lo modifican y lo ofrecen por red a terceros, deben ofrecer el código fuente a
  esos usuarios. **No pueden usarlo en software privativo** que se entregue o se sirva por red a otros, salvo licencia comercial.
- **Patente:** la AGPL tiene su cláusula de patentes en §11 (el contribuyente otorga licencia de las patentes de su
  versión); no se verificó el resto del texto. Es comparable en intención a la de Apache, pero no idéntica.
- **Compatibilidad:** puede incluir código MIT, BSD, Apache-2.0 y GPLv3. **No** puede incluir código bajo licencia
  propietaria ni GPLv2-only. Se puede usar un componente AGPL dentro de otro proyecto solo si ese otro queda bajo AGPL/GPLv3.

## 3. Riesgos que César debe conocer

### 3.1 Ley 17.336 y titularidad
- César consta como único autor y titular en los `LICENSE` («Copyright (c) 2026 César Bugueño»). Eso **no prueba
  titularidad**: solo la declara. Los commits de `hefesto-laravel-mfa` los firman `buguenocesar92`, `Cesar Bugueño` y
  `Claude` (commit `ffb7557`, 8-oct): el autor técnico distinto no cambia la autoría legal, pero conviene dejarlo claro
  en el NOTICE.
- Código de terceros sin licencia compatible: **no se encontró GPL/AGPL ni propietaria ajena en las dependencias de
  producción** de los paquetes con `composer.lock`. Hay tres cosas a cerrar:
  1. `nette/*` es dual BSD-3 / GPL-2 / GPL-3: se puede usar bajo BSD-3 (permisiva). Hay que declararlo en el NOTICE.
  2. `dompdf` y compañía (LGPL) solo en `hefesto-scaffold`; no afectan a los paquetes que se abrirían primero.
  3. En las ramas con dependencias nuevas (`feature/mfa-0-3-0`) y en los proyectos Python no se verificó con herramienta.
- Los dos informes recomiendan `composer licenses`, `pip-licenses` y `cargo deny check licenses` en CI, además de
  `SPDX-License-Identifier` en cabeceras.

### 3.2 Código portado desde los paquetes municipales de Graneros (el riesgo principal)
- `hefesto-laravel-mfa` nace de «Importación inicial desde la base propia» (5-oct, commit `d2510f8`), que el plan
  de 1-dic describe como código municipal con namespaces cambiados.
- **El 2-dic hay una serie de commits** (por ejemplo `01f837f` «TOTP con alta…», `9682992` «passkeys…», `a30ef73`, `7e6268e`)
  en la rama `feature/mfa-0-3-0`. Su CHANGELOG dice «TOTP y passkeys (portados de `laravel-muni-mfa` 4bc09b0)»
  y «Se porta el núcleo de `laravel-muni-mfa` con los nombres de Hefesto»; el README habla de `Muni\Mfa` → `Hefesto\Mfa`
  y el spec `2026-12-01-mfa-todos-los-canales-design.md` fija la fuente en `laravel-muni-mfa` @ 4bc09b0.
  (Lo vi en la rama, no abrí el repo municipal.)
- La excepción de César del 23-nov autoriza **portar** funcionalidad del scaffold municipal a Hefesto, **no publicarla**
  (así lo recoge `open-source-candidatos-20261129.md` para el scaffold). Publicar bajo MIT/Apache es otra cosa: es
  sublicenciar al mundo algo que puede ser de la Municipalidad.
- **Titularidad de lo creado para la Municipalidad:** si fue hecho en el cargo o por encargo, los derechos
  patrimoniales pueden ser de la Municipalidad (o estar sujetos al contrato/estatuto aplicable) y no de César. Esto
  **no se puede resolver leyendo el código**; hay que confirmarlo con el contrato y con asesoría legal.
  Además, el plan alerta de probidad: publicar con marca Hefesto productos parecidos a sistemas municipales puede leerse
  como aprovechamiento del cargo.
- Consecuencia: antes de abrir mfa hay que (a) confirmar titularidad o conseguir autorización escrita de la
  Municipalidad (ideal: licenciamiento explícito), o (b) reescribir en sala limpia lo portado (como se hizo con
  shared y arcop-panel 1.0.0) y publicar sin historia. Hasta entonces, **no abrir**.

### 3.3 Otros bloqueos que no son de licencia
- `hefesto/laravel-shared` y `hefesto/laravel-ui` son `proprietary` y mfa las exige: un paquete abierto no puede
  depender de dos cerrados sin que sean instalables. O se abren primero, o se elimina la dependencia.
- `patron-oportuno`: el catálogo no se puede publicar sin permiso de Refactoring Guru (NOTICE y README).
- `cumplimiento-abierto`: PAT con forma real en la historia; revocar y purgar.
- Anonimizador: el modelo GPL-3.0 y su posible solapamiento con `laravel-anonimizacion` municipal.

### 3.4 Doble licencia (AGPL + comercial)
- Es posible solo si César (o Hefesto SpA) es titular de **todo** el código incluido el de terceros contribuyentes: sin
  CLA o cesión, no puede relicenciar lo que escriban otros. El plan ya propone CLA o DCO desde el primer PR.
- No sirve para mfa si su origen municipal no se aclara: no se puede ofrecer licencia comercial sobre algo cuya
  titularidad es dudosa.
- Encaja mejor en servicios autoalojables (el plan propone probanza) que en librerías incrustables. Costo: gestionar
  contribuciones y contratos. Alternativa más simple: Apache-2.0 abierto y cobrar por el portal, la operación y la
  integración (lo que ya propone el plan).

## 4. Dependencias GPL/AGPL: compatibilidad práctica

1. Ningún paquete de producción revisado depende de GPL o AGPL pura. Con MIT o Apache-2.0 como licencia propia no hay conflicto.
2. `nette/*` (dual): se usa bajo BSD-3. No contagia GPL.
3. LGPL (`dompdf`, `python-telegram-bot`): se puede usar como dependencia sin modificarla desde un proyecto MIT/Apache;
   si se redistribuyera modificada o empaquetada en un binario, cambian las obligaciones.
4. Modelo spaCy GPL-3.0 (anonimizador): evitar empaquetarlo. Un proyecto Apache-2.0 es compatible con GPLv3, pero el
   combinado distribuido pasaría a GPLv3.
5. `vigilancia-ia` usa `ultralytics` (AGPL-3.0, según los informes): obliga a AGPL si se abre; el plan lo descarta.

## 5. Recomendación (propuesta, no decisión)

1. **Regla general:** Apache-2.0 para paquetes Laravel y librerías (mfa, shared, arcop-panel, candados si se quiere
   patente), MIT para skills, hooks y utilidades pequeñas, **AGPL-3.0 (con CLA/DCO)** solo para un servicio autoalojable
   completo si César quiere frenar el SaaS parasitario o vender licencia comercial.
2. **hefesto-laravel-mfa → Apache-2.0**, pero **no abrir todavía**. Orden: (1) confirmar con la Municipalidad y asesoría
   legal quién es titular del código portado el 2-dic (o reescribirlo limpio en repo nuevo sin historia); (2) abrir o
   eliminar la dependencia de `laravel-shared` y `laravel-ui`; (3) correr `composer licenses` sobre `feature/mfa-0-3-0`
   (google2fa, passkeys, webauthn no verificadas); (4) cambiar `license` y `LICENSE`, añadir NOTICE y SPDX; (5) aprobación
   final de César.
3. Razón de Apache sobre MIT en mfa: es seguridad de autenticación; la patente explícita y la cláusula de marcas valen más
   que la brevedad. Razón contra AGPL: el cliente típico lo incrusta en su aplicación privativa y se espantaría.
4. El riesgo del competidor-SaaS en una librería de MFA es bajo (no tiene valor sin una app encima); el valor de Hefesto
   está en el portal y la integración, que siguen privados.

## 6. Límites de este informe
- No asesoría legal; los puntos de Ley 17.336 y de la Municipalidad requieren abogado y el contrato.
- No se abrió `~/Dev/muni`; lo de «portado de laravel-muni-mfa» sale de los CHANGELOG, README y spec del propio repo mfa.
- Licencias de Python tomadas de los metadatos y READMEs de los repos, sin ejecutar herramientas ni instalar.
- Licencias del texto AGPL §11 y de compatibilidad AGPL/GPLv2 no se leyeron completas; no se afirma más de lo citado.
