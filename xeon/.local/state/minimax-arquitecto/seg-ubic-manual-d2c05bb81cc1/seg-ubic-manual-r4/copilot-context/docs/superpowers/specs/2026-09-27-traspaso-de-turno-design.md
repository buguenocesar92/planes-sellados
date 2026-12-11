# Traspaso de turno: nota de novedades fija entre operadores

Fecha: 2026-09-27 · Estado: **implementado**. Origen: backlog
`docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md` (ítem 17, línea 69), listado en
`docs/superpowers/funcionalidades-faltantes-2026-09-27.md` como P2, «sin necesidad de decisión de
César».

## 1. Qué y por qué

Cuando un turno de la central termina y entra el siguiente operador, hoy no queda ningún rastro
escrito de «qué dejar dicho»: incidentes a medio resolver, una patrulla con un problema mecánico,
un aviso de que tal calle está cortada. Se pierde en el relevo verbal o en un post-it. La nota de
novedades es un texto libre, corto, que cualquier operador/supervisor/jefatura puede leer al entrar
a la sala y reemplazar por una nueva al salir o cuando corresponda. No es un chat ni un hilo: cada
publicación reemplaza «la nota vigente» que ve todo el mundo (aunque el histórico completo queda en
la base y en la bitácora, por si hace falta reconstruir qué pasó).

No es una bitácora del incidente ni reemplaza `nota_cierre` de un incidente puntual: es del TURNO,
transversal a todos los incidentes en curso.

## 2. Datos y modelo

Tabla nueva `notas_de_novedades` (migración con su SQL de revisión en
`docs/migraciones/2026-09-27-notas-de-novedades.sql.txt`, aplicada sólo en la base local de
desarrollo, nunca en producción):

- `id`
- `user_id` — quien la escribió. `foreignId` a `users`, **nullable con `nullOnDelete()`**
  (corregido 2026-09-28): la primera versión usaba `restrictOnDelete()`, que bloqueaba una solicitud
  de supresión (ARCOP, Ley 21.719) mientras la nota estuviera vigente, hasta 90 días. La nota
  sobrevive al borrado de la cuenta con `user_id` null; la autoría consta en la bitácora
  `sala-novedades`.
- `contenido` — `text`, tope de `config('consola.novedades.largo_maximo')` (2000 caracteres,
  mismo tope que `RegistrarDenunciaRequest::descripcion`) validado en el `FormRequest`, nunca sólo
  en el modelo.
- `created_at` — el modelo desactiva `updated_at` (`const UPDATED_AT = null`): es un registro que
  se publica y no se edita; una corrección se hace publicando una nota nueva, para que el
  histórico diga siempre qué se dijo y cuándo, sin reescribir el pasado.

Modelo `App\Models\NotaDeNovedades`, con un scope `vigente()` que devuelve la fila más reciente
(`latest('created_at')->first()`). Es un log de sólo insertar: no hay `update` ni `delete` de la
nota desde la aplicación.

## 3. Endpoint

`routes/consola/novedades.php` (archivo nuevo, cargado por un `require` agregado al final del
grupo de `routes/consola.php`; hereda su middleware — sesión, MFA, `throttle:consola`, CSP —, igual
que el resto de las rutas de la sala):

- `GET /consola/sala/novedades` → `consola.sala.novedades`. Devuelve la nota vigente (o `null` si
  nunca se publicó ninguna) como `NotaDeNovedadesData` (sólo `contenido` y `publicada_en`; **sin
  autor**, mismo criterio que `NotaDeFichaData` — es una nota de equipo, no la constancia de quién
  la escribió lo que el operador siguiente necesita leer, y minimiza qué dato personal viaja al
  navegador. Quién la escribió sí queda en la bitácora, para trazabilidad, nunca en la respuesta
  JSON).
- `POST /consola/sala/novedades` → `consola.sala.novedades.publicar`. Body `{ contenido: string }`.
  Crea una fila nueva (no reemplaza la anterior: la deja atrás como historia) y devuelve la nota
  recién publicada con el mismo `NotaDeNovedadesData`.

Autorización: permiso Shield propio `Permisos::GESTIONAR_NOVEDADES_DE_TURNO` (ver
`App\Support\Permisos`), asignado en `RolesSeeder` a `operador`, `supervisor` y `jefatura` (el
mismo trío que puede entrar a la sala con `view_any_incidente`); el `administrador` lo recibe por
el `Gate::before` de Shield. Se optó por un permiso de Gate en vez de una `Policy` porque el modelo
no tiene autorización por instancia (cualquiera con el permiso puede leer y publicar; no hay
propietario ni ficha que ver), exactamente el mismo criterio que ya usan
`Permisos::DESPACHAR_INCIDENTE` y `Permisos::DESCARTAR_AVISO` en `AccionesDeSalaController`, y no
uno nuevo para este endpoint.

CSRF: cookie `XSRF-TOKEN` + cabecera `X-XSRF-TOKEN`, igual que el resto de las acciones JSON de la
sala (`sala/api.ts`, función `pedir()`), sin tocarla: se reutiliza tal cual.

Bitácora: `activity('sala-novedades')->causedBy($usuario)->performedOn($nota)->event('publicada')`
al publicar. Sin `contenido` en `properties` (evita duplicar en dos tablas el mismo texto libre de
un funcionario y, si algún día la nota mencionara algo sensible por error, no queda una segunda
copia fuera del alcance de la purga por retención); el `subject` de la actividad ya apunta a la fila
con el texto, y esa fila purga junto con todo lo demás.

## 4. Ley 21.719: minimización, retención y purga

- **Texto libre de un funcionario, no del vecino**: nunca contiene RUT, folio de denuncia ni datos
  de un reportante — el endpoint no acepta ni expone nada del dominio de incidentes, sólo el texto
  suelto que el operador escribe. Queda como responsabilidad de quien redacta no escribir datos de
  terceros ahí (igual que cualquier bitácora de traspaso en papel); el `FormRequest` no puede
  impedir eso por contenido, pero sí acota qué SE MUESTRA (sin autor) y cuánto se puede escribir
  (tope de largo).
- **Tope de largo**: `config('consola.novedades.largo_maximo')`, 2000 caracteres por defecto
  (`CONSOLA_NOVEDADES_LARGO_MAXIMO`). Evita que la nota se use como bitácora completa de un
  incidente (eso ya tiene su lugar) y acota el tamaño del dato a conservar.
- **Retención y purga**: `config('consola.novedades.conservar_dias')`, 90 días por defecto
  (`CONSOLA_NOVEDADES_CONSERVAR_DIAS`) — mismo plazo y mismo razonamiento que
  `avisos.conservar_dias` (`PurgarAvisos`): es información operativa de corta vida útil, no un
  expediente. Comando nuevo `novedades:purgar` (`app/Console/Commands/PurgarNovedades.php`, mismo
  patrón por lotes de `PurgarAvisos`), agendado en `routes/console.php` de madrugada, antes del
  respaldo (mismo motivo que `avisos:purgar` y `vehiculos:purgar-rastro`: que el respaldo no
  vuelva a llevarse lo que se acaba de borrar). Purga TODAS las notas más viejas que el plazo,
  incluida la vigente si nadie publicó una más reciente en 90 días — una nota de novedades sin
  actualizar en tres meses ya no es una novedad de nada.

## 5. Accesibilidad (WCAG 2.2 AA)

- `NotaDeNovedades.tsx` (nuevo, `resources/js/consola/components/sala/`): un `<textarea>` con
  `<label>` asociado (`htmlFor`/`id`, patrón de `Campo`), no un `placeholder` como única etiqueta.
- El error de validación (422, texto vacío o por sobre el tope) se muestra en TEXTO junto al campo,
  asociado con `aria-describedby`, no sólo con color de borde.
- Al publicar con éxito: foco se mantiene utilizable (no se mueve a un sitio inesperado) y una
  región `aria-live="polite"` anuncia «Nota publicada» para quien usa lector de pantalla, sin
  interrumpir lo que esté leyendo (no `role="alert"`, que es para lo urgente).
- Contador de caracteres restantes, en texto (no sólo color), visible antes de llegar al tope.
- Botón de publicar ocupa ≥ 24×24 px (44×44 en el layout de sala, igual que el resto de los
  controles) y queda deshabilitado mientras envía, con `aria-busy`.
- La nota vigente se muestra como texto normal (no sólo un tooltip o un ícono): quien no puede ver
  bien un ícono igual lee la novedad completa.

## 6. Lo que NO se hizo (fuera de alcance de este ítem)

- No hay notificación push ni evento de Reverb al publicar una novedad: se lee al entrar a la sala
  (`GET` en el montaje del componente) y con un botón «Actualizar» manual, igual que otras piezas de
  sólo lectura de la sala que no están en el store en vivo (por ejemplo `AntecedentesDeLaCuadra`).
  Añadir tiempo real es una ampliación futura, no pedida por el backlog.
- No hay historial visible en la UI (aunque la base lo conserva por 90 días): el backlog pide «nota
  fija», no un timeline. Si hiciera falta ver notas anteriores, es una pantalla aparte.
- No se tocó `atajos.ts`, `AyudaDeAtajos.tsx`, `LeyendaDelMapa.tsx` ni `app/Services/Despacho/*`
  (fuera del alcance del encargo).
