# hefesto-cotizaciones-supabase-odoo — transformación a Hefesto (9-dic-2026)

**Repo:** `/home/cesar/Dev/personal/mvp/hefesto-cotizaciones-supabase-odoo`
**Rama:** `feature/minimax-transformacion-grupo-b-cotizaciones-20261209` (checkout
compartido, con trabajo de otro carril encima) y
`feature/minimax-transformacion-grupo-b-cotizaciones-20261209-propia` (solo este
carril, en `~/Dev/ai-worktrees/hefesto-cotizaciones-minimax-propia`, que es la que
quedó **revisada y aprobada**).
**Base:** `43537bc46a93` · **Commits de este carril:** `2ee6a5b`, `f0d33c6`, `fe76433`,
`98e5011`, `29fc493`, `f4d5d74`, `3799b55`, `e466aa7`, `681ac54`, `3e69e4d` (los
commits `944fae4`, `368c4f5` y `1ba98c2` son de otro carril que trabajó en la misma
rama: ver bloqueos).

---

## Los cinco puntos del diagnóstico

El plan salió de cinco huecos verificados en `origin/main` (171c304). Los cinco están
cerrados, cada uno con su prueba y su commit:

### 1. La CI no corría la suite real completa — `2ee6a5b`

`tests/backup_restore.bats` existía y ningún job lo invocaba: `npm test` es
`node --test "tests/**/*.test.mjs"` y solo veía los `.mjs`. Tampoco había shellcheck.

- `package.json`: `test:bats` pasa a `bats tests/*.bats` y se agrega
  `lint:shell` → `shellcheck -S warning scripts/*.sh`.
- `.github/workflows/ci.yml`: los dos pasos entran en el pipeline de cada push.
- `tests/ci.test.mjs` ata el workflow a los scripts que el kit declara: si la CI
  invoca algo que `package.json` no declara, la prueba falla.

### 2. No existía el módulo de privacidad — `f0d33c6`

`lib/privacidad.ts` declara los sistemas con su **base legal** (art. 12 de la Ley 21.719)
y sus categorías de dato, y expone `comoSeBusca()` con el texto público de cómo se
encuentra a una persona. El buscador de la app lo muestra tal cual y lo enlaza con
`aria-describedby`, así que no es texto de adorno: es la ayuda del campo.

### 3. El buscador no cumplía las dos obligaciones de `BuscaTitulares` — `fe76433`

`lib/buscador.ts` (`buscarTitulares`, `MINIMO_CARACTERES = 3`, `MAXIMO_RESULTADOS = 20`)
aplica las dos, y normaliza acentos: «café» encuentra «Café Bosque». En vivo: con
«ca» la app dice *«Escriba al menos 3 caracteres para buscar.»* y no muestra ninguna
fila; con «café» muestra la fila. La búsqueda **no** indexa el RUT (prueba del plan
restituida: el módulo de búsqueda no menciona el RUT en ninguna forma).

### 4. La interfaz no llevaba la marca Hefesto — `98e5011`

`app/globals.css` pasa a los tokens `--hf-*` del `ds-bundle` de `hefesto-laravel-ui`
(el que gana es el de tinta azul y acento teal, no la paleta verde): fondo
`#f5f6f8`, texto `#1a1d24`, acento `#0f766e`, anillo de foco `#0f766e`, placa de la
marca `#223b59`. El contraste se midió por píxel en el navegador: **5,81:1** el
cuerpo de texto, **5,47:1** el botón principal, **5,28:1** el texto de ayuda,
**4,58:1** el eyebrow.

### 5. Teclado y foco — `98e5011` y `3799b55`

Las filas que se abren con click tienen `tabIndex={0}` y `onKeyDown`; el cajón declara
`role="dialog"` y `aria-modal="true"`, atrapa el foco (6 controles, `Tab` vuelve al
primero), se cierra con `Esc` y devuelve el foco a la fila.

**Y aquí se encontró un bug real, que las pruebas no veían.** La puerta de teclado
no funcionaba: al abrirse el cajón el foco pasa al botón de cerrar y **la misma
pulsación de Enter lo activa**, con lo que el cajón se abría y se cerraba en el mismo
gesto (además de dejar al usuario sin poder cerrar con Enter). Se comprobó en el
navegador con un observador de mutaciones: el cajón se añadía y se quitaba 4 ms
después. La causa era que el manejador de Enter no anulaba el comportamiento por
defecto de la tecla.

El arreglo es un ayudante testeable, `lib/teclado.ts` (`abrirConEnter`), que anula la
tecla antes de abrir, y las pruebas pasaron a comprobar **comportamiento** en vez de
mirar el fuente: el ayudante abre con Enter, anula la tecla, no hace nada con otra
tecla, y toda fila que se abre tiene que pasar por él (una fila con un manejador
crudo volvería a cerrar el cajón sin que nadie se enterara).

---

## Dos tareas más que el plan original

### Despliegue: la condición, con una sola fuente — `29fc493`

La condición de repositorio de la organización ya era la correcta, pero nada la
ataba al catálogo (la fuente que lee el portal): una errata futura en cualquiera de
los dos lugares dejaba el job `skipped` en silencio. Ahora una prueba falla si la
condición del workflow y el campo `repositorio` del catálogo dejan de coincidir, y
si vuelve la condición vieja de la cuenta personal. El estado real queda escrito en
`docs/DESPLIEGUE.md`.

### Guard de destino TLS, aplicado y con la puerta bloqueando — `f4d5d74`

`scripts/tls_destino.sh` es el **guard canónico byte a byte**
(sha256 `233cd373f5938fb28ddb72902d25473e84a2b1a2dfdf21e8d2b0ab770b05f219`, igual
que en `hefesto-boveda-vaultwarden-sqlite` y `hefesto-boletines-listmonk-supabase`;
la comparación queda registrada en `verificacion.txt`). No se escribió una versión
propia.

`tests/tls_destino.bats` declara `DB_DESTINO_SERVICIOS`, `PGHOST`, `PGSSLMODE` y
`PGSSLROOTCERT` **literales** (nada de leer un `.env` ni calcular valores en
ejecución: lo que se comprueba es el guard, no una instalación) y comprueba que la
puerta **BLOQUEA**: un destino remoto con `disable`, `require` o `verify-ca` se
rechazan con el código de rechazo del guard (1) y un mensaje `ERROR`; solo
`verify-full` con CA declarada, un servicio local declarado y el loopback se admiten.

> La primera versión de esa puerta era un verde falso: `[ "$status" -ne 0 ]` también
> pasa si el guard no existe (sh sale 127). Se corrigió en `e466aa7` y se comprobó
> que sin el guard las tres pruebas de BLOQUEA ahora **fallan**.

**Lo que NO aplica a este kit, y por qué:** el guard no se encadenó a
`scripts/coolify-check.sh`. Este kit no habla libpq (su base es Supabase por la API
REST sobre HTTPS, y `portable/storage.mjs` rechaza cualquier esquema que no sea
`https`), así que no hay `PGHOST` que el guard pueda leer en el compose: encadenarlo
sería otro verde falso. Queda escrito en `docs/TLS.md`, con lo que habría que
declarar el día que el kit use un PostgreSQL con DSN.

---

## La verificación visual en vivo

No se comprobó leyendo el fuente: se abrió la app en un navegador de verdad contra
el servidor portable, con datos de demostración. El script quedó en el repo
(`scripts/verificacion-visual.mjs`, 13 comprobaciones) y se puede volver a correr:

```
node scripts/verificacion-visual.mjs
```

Levanta el servidor portable con una clave efímera, abre la app, comprueba y deja las
capturas. Resultado: **13/13 en verde**.

| Qué se comprobó | Resultado |
| --- | --- |
| La marca Hefesto aplicada | fondo `#f5f6f8` (token `--hf-bg`), acción principal `#0f766e`, placa `#223b59` |
| El texto de privacidad visible en el buscador | visible, con `aria-describedby="como-se-busca"` |
| El mínimo de 3 caracteres | con «ca»: 0 filas y el aviso; con «café»: 1 fila |
| `Enter` abre la propuesta | cajón `role="dialog"`, `aria-modal="true"`, el foco dentro |
| `Esc` cierra | el cajón se cierra y el foco vuelve a la fila |
| Formulario abierto desde el cajón | al cerrarlo, el foco vuelve al botón que lo abrió (no a la fila de detrás) |
| El anillo de foco | `2px solid rgb(15, 118, 110)` |
| El foco atrapado | `Tab` desde el último control vuelve al primero |
| Contraste por píxel | 5,81 / 5,47 / 5,28 / 4,58 (todo ≥ 4,5:1) |
| Móvil 390 px | no hay desbordamiento horizontal |

**Capturas** (escritorio 1440, móvil 390, claro y oscuro) en
`~/Dev/reports/personal/capturas/`:

- `cotizaciones-01-acceso-1440.png` · `cotizaciones-02-resumen-1440.png`
- `cotizaciones-03-buscador-privacidad-1440.png` · `cotizaciones-04-minimo-caracteres-1440.png`
- `cotizaciones-05-foco-fila-1440.png` · `cotizaciones-06-cajon-abierto-1440.png`
- `cotizaciones-07-oscuro-1440.png` · `cotizaciones-08-movil-390.png`

---

## La evidencia

| Comprobación | Resultado |
| --- | --- |
| `npm test` | **94/94** en el checkout compartido (incluye las pruebas del otro carril); **76/76** en la rama sola de este carril |
| `npm run typecheck` | 0 |
| `npm run lint` | 0 errores (5 avisos, todos preexistentes) |
| `npm run build:portable` | ok |
| `npm run check:coolify` | ok |
| `npm run test:bats` | 13/13 (6 del respaldo + 7 de la puerta TLS) |
| `npm run lint:shell` | 0 |
| `node scripts/verificacion-visual.mjs` | 14/14 |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO — **rc 0** |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 1 BAJO (método largo `Document`, preexistente) — **rc 0** |
| `gitleaks detect --source . --redact` | sin filtraciones — **rc 0** |

**Revisión de arquitectura.** Hubo dos, porque la primera tenía dos problemas de forma
(más uno de fondo que no es mío):

1. **`ARQUITECTO_CADENA=minimax` se frena en zona sensible.** El diff toca
   `.github/workflows/`, y MiniMax no puede aprobar zona sensible. Con la cadena
   completa (`codex,gemini,copilot,claude,claude-api,minimax`) entra Claude. Codex,
   Gemini y Copilot no respondieron (sin cuota), así que la revisión la hizo Claude.
2. **El diff de la primera revisión no veía la tarea 1.** El plan se selló a las
   09:58, dos minutos **después** del commit de la tarea 1 (09:56), así que la base de
   la revisión quedó en mi primer commit y la tarea 1 (el workflow de la CI) nunca
   entró en el diff que el revisor miró. Es un fallo de proceso mío: implementé antes
   de que el plan quedara sellado.
3. **En la rama compartida entró trabajo de otro carril** (`944fae4`, `368c4f5` y
   después `1ba98c2`), que el revisor marcó como fuera del alcance del plan. No es
   mío y no se revierte.

Para que la revisión mirara **todo** el carril, se selló un slug nuevo
(`cotizaciones-mvp-r2`) sobre una rama con **solo los commits de este carril**
(`feature/minimax-transformacion-grupo-b-cotizaciones-20261209-propia`, en
`~/Dev/ai-worktrees/hefesto-cotizaciones-minimax-propia`), con la base en el commit
previo al trabajo (`43537bc`) y **la evidencia corrida de nuevo ahí** (76 pruebas, los
tres escáneres en 0 y la verificación visual). La rama del carril en el checkout
principal sigue teniendo el trabajo del otro carril encima, porque el checkout es
compartido.

Esa revisión (`cotizaciones-mvp-r2`) hizo cuatro rondas y terminó **APROBADA**
(`revision-4.md`: «Los cinco ítems de la ronda anterior estaban corregidos… No hay
cambios fuera de alcance en el diff incremental»). En el camino encontró cosas
reales, que están corregidas:

- **Ronda 2, cinco puntos.** (a) La evidencia no tenía las corridas **en rojo** de
  cada tarea: ahora las hay (las seis salen con código 1 al deshacer su cambio).
  (b) El foco no volvía a la capa correcta con un formulario abierto desde el cajón
  (se iba a la fila del fondo, por detrás de la capa): el cajón y el formulario
  ahora tienen efectos separados, cada uno con su elemento previo, y el cajón
  ignora las teclas mientras hay un formulario abierto. (c) `docs/PRIVACIDAD.md`
  decía que no había envío a terceros, pero la hoja de estilos importaba las
  fuentes de Google: se quitó la importación (el navegador mandaba la IP del
  administrador a un tercero). (d) El documento llamaba «datos sensibles» al RUT,
  al teléfono, al correo y a la dirección, que el vocabulario clasifica como
  identificación y contacto; y las notas libres, que sí son sensibles, no tenían
  salvedad: ahora la advertencia está en el documento, en el formulario de cliente
  y en la pantalla de privacidad de la app. (e) El script de verificación visual
  tenía una palabra en cirílico, anunciaba un modo oscuro que el kit no tiene y
  buscaba Playwright en cualquier carpeta de la caché de npx.
- **Ronda 3, un punto:** una frase del documento que daba por hecho algo que no
  estaba. Corregido.
- **Ronda 1 del slug original:** la puerta de TLS que «BLOQUEA» pasaba en falso si
  el guard no existía, el sha del guard no tenía evidencia, faltaba la prueba del
  plan sobre el RUT y faltaba la verificación visual con evidencia. Los cuatro
  quedaron cerrados en `e466aa7`.

---

## Los bloqueos

1. **El trabajo del job `coolify` en la rama compartida es de otro carril, no de
   este.** La primera revisión (la del slug original, que miraba la rama
   compartida) pidió revertir `944fae4` y `368c4f5` porque el plan dice que el job
   `coolify` no se toca. No se revirtió: es trabajo ajeno, ya commiteado en la
   misma rama, y el plan está sellado y no se modifica desde el constructor.
   **Decisión del coordinador.** La revisión del carril solo (`cotizaciones-mvp-r2`)
   no ve ese trabajo y quedó **aprobada**. (Nota: uno de esos commits menciona un
   `scripts/estado-coolify.sh` con sha `aef98d29…` que todavía no está en este repo;
   es trabajo en curso de ese carril.)
2. **El job `coolify` sigue apagado, a propósito.** Falta: que termine de
   registrarse la GitHub App `hefesto-coolify` (sin `app_id` ni `installation_id`),
   que la organización active las deploy keys, un runner propio con la etiqueta
   `coolify` que llegue a la VPN de Coolify (`10.77.0.1:8000`), y `COOLIFY_URL`,
   `COOLIFY_APP_UUID` y el secreto `COOLIFY_TOKEN` en el entorno `produccion`, más
   `COOLIFY_DESPLIEGUE=true`. **Estado real: imagen verificada, sin despliegue en
   Coolify** — el portal no anuncia ninguna URL pública.
3. **`hefesto/laravel-acceso`, `hefesto/laravel-mfa`, `hefesto/laravel-shared`,
   `hefesto/laravel-panel-base` y `hefesto/laravel-ui` no son adoptables aquí:**
   este kit no tiene PHP (es Next.js sobre Vinext con Supabase y Drizzle), los
   paquetes exigen `php ^8.4` y Filament 5, y **ninguno está publicado en Packagist**
   (404 en los cinco). Lo que sí se trasladó es su vocabulario de privacidad
   (`BaseLicitud`/`CategoriaDato`) y sus tokens de marca.
4. **Modo oscuro: no hay tema oscuro.** La app nunca lo tuvo y los tokens oscuros del
   kit no llegan a 4,5:1 en todos los pares (`--hf-ok-fg` da 2,95:1 sobre
   `#0b0f14`); adoptarlo exigiría rehacer la hoja entera. Con
   `prefers-color-scheme: dark` la app se ve igual que en claro (las mismas
   razones de contraste), y queda anotado como deuda.
5. **Las fuentes web no cargan en el despliegue portable:** la CSP del servidor
   portable (`style-src 'self' 'unsafe-inline'`) bloquea la hoja de Google Fonts.
   Es previo a este plan y no afecta a la marca (los tokens son del kit), pero la
   app cae en las fuentes del sistema. También hay un 404 de `favicon.ico`.
6. **Sin push, PR ni merge:** los hace el coordinador (fuera de alcance del plan).
