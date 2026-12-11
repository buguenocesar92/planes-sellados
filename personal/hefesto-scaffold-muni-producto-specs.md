# hefesto-scaffold · muni-producto-specs — parada para César (1-dic)

Sesión dev-5b [82c998]. Solo specs; sin código, sin push, sin CI. Nada se publica ni se ofrece: titularidad
(Ley 17.336) y probidad siguen abiertas y no las resuelve este frente.

## Qué hay

Worktree `~/ai-worktrees/hefesto-scaffold-muni-producto-specs`, rama `feature/docs-muni-producto-specs`
(commit local `8642224f`, sobre `origin/develop a62d497a`), en `docs/superpowers/specs/`:

| Spec | Propuesta central | Tamaño |
|---|---|---|
| `2026-12-01-muni-producto-paso0-aislamiento-design.md` | Isla por municipio + código con tenant; identidad como perfil de institución, sin entidad nueva en el scaffold | previo a todo |
| `2026-12-01-muni-producto-credenciales-qr-design.md` | Tipos de credencial configurables, credencial inmutable y firmada, verificación pública mínima | S–M |
| `2026-12-01-muni-producto-atencion-vecino-design.md` | Gestión de casos con compromiso de respuesta: plazos, semáforo, escalamiento, conversación con el vecino | M–L |
| `2026-12-01-muni-producto-inventario-bienes-design.md` | Ciclo de vida documental de bienes: cargo personal, traslados, baja formal, campañas con conciliación y acta | M (L con contabilidad) |

Control de acceso quedó fuera por el inventario `muni-a-hefesto-inventario-20261201.md` (depende del hardware).

## Cómo se hizo la sala limpia

- Lectores (subagentes) leyeron cada sistema municipal en `origin/develop` y entregaron solo una descripción
  funcional sin implementación ni identidad: `~/Dev/reports/personal/muni-producto/funcional-*.md`.
- El redactor no abrió ningún repo municipal. Cada spec declara en su sección «Sala limpia» qué es diseño nuevo.
- Inventario: no se leyó la especificación de la bóveda ni las planillas; un segundo lector depuró del catálogo
  lo heredado de la planilla municipal antes de redactar (`funcional-inventario-depurado.md`).
- `venta-puestos`, `SIGDOM` y `network_discovery` no se abrieron.
- Comprobado: cero menciones de la comuna, dominios o correos en las cuatro specs (grep).

## Decisiones que necesitan a César (las de fondo)

1. Paso 0: ¿isla por municipio + código con tenant (propuesta), o una base compartida?
2. Motor: ¿PostgreSQL para esta línea? `develop` trae MariaDB por omisión y las specs nuevas asumen PostgreSQL.
3. Dónde viven los datos de un municipio (VPS actual, proveedor con región en Chile, instalación propia).
4. Marca blanca total o «Hecho con Hefesto».
5. Inventario: quién redactó la especificación y el «prompt maestro» que están en la bóveda (define qué más queda
   vetado como fuente).
6. Pantallas públicas nuevas: 3 en credenciales, 5 en atención al vecino, y la PWA de terreno de bienes. No se
   diseña ninguna sin su visto bueno.
7. Revisión normativa externa antes de construir (Contraloría y contabilidad municipal para bienes; bases de
   licitud y plazos para atención al vecino).

Cada spec trae además su lista propia de preguntas (6 a 8 por documento).

## Actualización (1-dic, noche)

- **César aprobó** (vía dev-8a): isla por municipio, PostgreSQL, revisión normativa externa antes de construir;
  diseño de las 9 pantallas públicas y de las 4 de discapacidad (solo diseño); línea Hefesto, marca del municipio
  solo por tokens, solo `var(--hf-*)`. Registrado en las specs (`51ded773`).
- **Siguen abiertas:** marca blanca o «Hecho con Hefesto», dónde viven los datos, titularidad, autoría de la
  especificación y del «prompt maestro» del inventario.
- **Quinta spec:** `2026-12-01-muni-producto-apoyo-discapacidad-design.md` (`0d1ee366`): gestión de apoyos con
  canal accesible; no se construye sin revisión jurídica externa. RR.HH. no se toma.
- **Ley 21.719:** «entra en vigencia el 15 de octubre de 2027 (Ley 21.855)», sin decir que ya rige (`1b8b671c`).
- **Lienzo de diseño** «Hefesto para municipios — pantallas públicas» (cuenta personal de claude.ai, privado):
  publicadas 6 (credenciales T1–T3, atención T1–T3). El resto está escrito en local y sin publicar, porque
  claude.ai pasó a la cuenta municipal a las 22:00: atención T4–T5, terreno de bienes, discapacidad T1–T4.
  Fuente local: `/tmp/claude-1000/-home-cesar-Dev/6815b467-5b07-419c-a38b-d2fad7d90360/scratchpad/muni-canvas/project/`
  (se pierde al reiniciar). Copia durable: `~/Dev/reports/personal/muni-producto/lienzo-local/` (13 pantallas +
  `canvas.json`). Sin capturas de revisión todavía. **Decisión de César:** los artifacts de Hefesto viven en la
  cuenta anterior; las 7 pantallas pendientes se suben ahí el 3-dic, cuando vuelva su límite, y nunca a la cuenta
  actual. Al subir: releer `project/canvas.json` del artifact (última versión conocida `1796166544-7317`), que ya
  incluye las filas de atención y bienes; agregar `AtVerificar`, `AtEncuesta`, `BienesTerreno` y `Disc*`, más la
  fila de discapacidad del `canvas.json` local.
- **Crítica externa** (Codex): CON_OBJECIONES en las 5 specs; enmiendas en `9b534af3`; crítica en
  `muni-producto/critica-codex-specs-20261201.md`.

## Lo que no está hecho

- Sin crítica externa de las specs (Antigravity) ni revisión de Codex.
- Sin planes sellados ni carriles: esperan la aprobación de cada spec.
- Las normas citadas no se verificaron contra la Biblioteca del Congreso; van marcadas como «verificar».
- El paso 0 depende de piezas que no están en `develop` (`nucleo-piezas-comunes`, `plataforma-unificada`,
  `hefesto-desplegar`, sonda de aislamiento entre islas): no puede cerrarse antes que ellas.
- La ficha de bóveda de `inventario-graneros` está mal compilada (aviso para `obsidian:sync`).

## Actualización (2-dic, madrugada)

- **Paso 0 construido:** PR #192 a develop (`feature/muni-p0-perfil-institucion`). Trae `Contraste`, `PerfilInstitucion` por tenant, la página del panel, `IdentidadVisible` en pie/cabecera/JSON-LD/brandName y el candado de identidad con HMAC (la sal no llega a las PR). Se re-planificó (slug `-gh`) por la regla del 2-dic: en el Xeon solo sintaxis y escáneres, y los tests en el CI de GitHub. MiniMax construyó las 5 tareas; registro de verificación limpio (11/11).
- **Candado de dependabot:** PR #187 (encargo de dev-8a). La cláusula no existía en develop; el test impide que vuelva.
- **Bloqueo ajeno:** los dos PR esperan a #184 (Filament 5.12.4 + gitleaks por rango, absorbe #178), que integra dev-8a. Después: traer develop, registrar la evidencia de CI, revisar con Codex.
- **Pendiente para la parada con César:** capturas del pie y de la página nueva sobre el código real. Necesitan la app levantada, que no puede correr en el Xeon. Hay que hacerlas en un job de CI (Playwright con artefactos) o en otra máquina; por ahora siguen valiendo las 52 capturas del lienzo local.

## Actualización (3-dic)

- **Lienzo subido:** las 13 pantallas (6 que estaban, actualizadas, y 7 nuevas: AtVerificar, AtEncuesta, BienesTerreno, DiscResumen, DiscCita, DiscAyudas, DiscDatos) con `marca-municipio.css` y `tema.js`, en el lienzo «Hefesto para municipios — pantallas públicas» (privado, versión 1796314164-012c): https://claude.ai/artifact/JKhAYJRVr8xCzbYQSedMwz . Sin nombres reales (grep de Graneros y RUT vacío). Discapacidad sigue siendo solo diseño.
- **Crítica de Codex a las 4 specs** (solo lectura, sobre `ef3c2b7f`): las 4 con OBJECIONES, unas 36 altas, 37 medias y 4 bajas. Texto limpio en `muni-producto/critica-codex-specs-20261203-final.md`. Lo que se repite:
  - Ley 21.719: bases de licitud «pendientes», plazos de conservación sin valores (incluidos respaldos y copias offline), derechos del titular delegados sin criterio verificable.
  - Contradicciones de fondo: «nada se borra» / «caso cerrado inmutable» frente a supresión y seudonimización (atención e inventario).
  - Seguridad: enlace del caso como credencial sin expiración ni revocación; QR sin defensa contra copia y verificación offline sin raíz de confianza; subidas sin límites concretos ni protección contra bombas de descompresión; almacenamiento offline de la PWA sin tenant ni revocación.
  - Paso 0: la sonda de aislamiento entre islas sigue pendiente; el acceso de soporte no tiene expiración ni revocación definidas.
  - Requisitos no medibles: tiempos sin dispositivo ni percentil, «cada recurso» sin inventario cerrado, días hábiles sin zona horaria ni feriados.
  - Corregible sin César: criterios medibles, matrices de recursos, límites de archivos, protocolo de sincronización. Necesita a César o a un abogado: bases de licitud, plazos de conservación, la regla «nada se borra» y la transferencia internacional.
- **Auditoría de procesos del carril MiniMax `muni-p0-perfil-institucion-gh` (PR #192, zona sensible; regla de César 3-dic).** Script: `scratchpad/auditar-carril.sh`.
  - a) Sin push del constructor: ninguna mención de push ni de PR en sus logs, y el HEAD remoto (`582a58ae`) es el que empujó el arquitecto.
  - b) Sin Docker en la evidencia ni en los logs.
  - c) Sin CARGA_MAX, SKIP_PREPUSH, --no-verify ni HUMAN_OVERRIDE; 12 inicios y 12 fines.
  - d) Solo se tocó la rama del carril: el reflog no muestra checkouts.
  - e) La skill tiene archivos modificados el 3-dic a las 13:56, más de un día después de que el constructor terminara (2-dic, madrugada): es el despliegue de tooling, no el constructor. `~/.config-claude/hooks` sin cambios.
  - Construido por MiniMax ANTES de la regla (3-dic); no queda nada por construir. Cualquier rN de este carril va con sonnet.

## PAUSA (3-dic, ~17:30, orden de César vía dev-8e): Hefesto detenido, la cuota de Claude va a seguridad e inventario. Se retoma solo cuando Brain avise.

Estado al pausar (sesión dev-5b [82c998]):
- **PR #187** `fix/ci-dependabot-sin-xeon` (candado de dependabot, no sensible, construido por haiku), HEAD `393e941a` empujado.
  - Pint ya pasa. El CI queda rojo por composer audit (avisos de Filament) y gitleaks de la historia: los dos los resuelve #184, que integra el coordinador. Además Actions de la cuenta personal está sin billing.
  - `revision-1.md` pidió CAMBIOS solo porque faltaba el final remoto. Hay un `bloqueo.md` de la ronda 2 (2-dic 04:04) con 3 puntos: (1) empujar 393e941 → hecho; (2) regla de Pint truncada → resuelta, Pint pasa en el CI siguiente; (3) gitleaks ajeno → #184. Al retomar: con el CI de vuelta y #184 integrado, traer develop, registrar el final con `scratchpad/esperar-pr.sh` (literal nuevo, falla cerrado) y cerrar el bloqueo (que lo borre el constructor en una rN o declararlo resuelto) antes de `revisar`.
  - Crítica post hoc pendiente: 3 intentos dentro del flock (16:17, 16:53, 17:26), siempre con Gemini y Copilot en enfriamiento. La copia de trabajo del plan quedó restaurada desde la sellada (sin el marcador «Datos de cliente: no», que solo se agregó para criticar).
- **PR #192** `feature/muni-p0-perfil-institucion` (paso 0, zona sensible, construido por MiniMax antes de la regla del 3-dic), HEAD `582a58ae`.
  - Pint y PHPStan pasan; mismo rojo ajeno de composer audit y gitleaks. Auditoría de procesos limpia.
  - Pendientes: crítica post hoc con Gemini (en el flock), final remoto, revisión con Codex y confirmación de otra casa (Opus desde el 6-dic). Toda rN va con sonnet. Antes de main, la parada con César con capturas.
- **Specs**: crítica de Codex hecha (4 specs con OBJECIONES). Ronda de correcciones sin empezar; las decisiones legales son de César.
- Reglas vigentes de la flota: `muni-producto/evidencia-ci-pr.md`.
- Sin procesos en segundo plano.
