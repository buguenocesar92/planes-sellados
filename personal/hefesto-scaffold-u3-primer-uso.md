# hefesto-scaffold · U3 `nucleo-primer-uso` — APROBADO (30-nov-2026, 03:19)

- Worktree `~/ai-worktrees/hefesto-u3-primer-uso`, rama local `feature/u3-primer-uso` (desde `origin/develop` @ `a62d497`),
  HEAD `c1813496`. **Sin push ni PR: la integración queda parada hasta que César vea el diseño.**
- Spec: `docs/superpowers/specs/2026-11-29-u3-primer-uso-design.md` (incluye «Superficies (decisión 29-nov)»).
- Plan sellado: `.superpowers/minimax/u3-primer-uso/plan.md` (respaldo en `hefesto-scaffold/planes-respaldo-20261129/`).

## Qué quedó construido

- **Dominio común a las tres superficies:** `app/Actions/Negocio/{Leer,Guardar}DatosDelNegocio`, `CalcularPasosDeConfiguracion`,
  `app/DTOs/{DatosDelNegocioData,PasoDeConfiguracion}`, `DatosDelNegocioPolicy`, modelo y migración `datos_del_negocio`.
  Las Actions reciben al actor y autorizan por Policy; no dependen del guard en curso.
- **Datos del negocio:** validación estricta, logo recodificado a WebP (sin SVG, sin polyglots), auditoría con autor,
  caché invalidada al guardar. Portada, cabecera, pie, JSON-LD y los tres correos de cuenta leen de ahí; sin nada
  guardado todo sigue saliendo de `config/sitio.php`.
- **«Configura tu sistema»:** tres pasos calculados del estado real (negocio, equipo, correo), filtrados por permiso,
  dentro de «Requiere tu atención»; los cumplidos salen tachados con la palabra «Listo». El escritorio ya no dice
  «Todo al día» con pasos pendientes.
- **Staff (Filament):** página delgada «Datos del negocio» con `HasPageShield` (permiso `page_datos_del_negocio`, lo
  recibe `administrator`).
- **Tours:** uno por rol del panel (`super_admin`, `administrator`, `user`) y jerarquía cuando hay varios roles.

## Cómo se construyó y quién revisó

- Constructor: **Sonnet headless** las cuatro rondas (MiniMax sin saldo en ambas cuentas, rc=6).
- Crítica del plan: DeepSeek sin saldo; se selló sin crítica externa.
- Revisión: ronda 1 compuerta mecánica; ronda 2 **Codex** (4 cambios: tipos de entrada, registro único, `Storage::put`
  fallido, constante `PERMISO`); rondas 3 y 4 **Claude Fable 5.2**, que dio el APROBADO final. Copilot y Gemini no
  llegaron a revisar. No hay segunda casa confirmando el aprobado final en zona sensible (migración y policy).
- Verificación registrada (`verificacion.txt`, todo `exit=0`): suite completa MariaDB 1528 pasan / 0 fallan; `tests/Feature/Negocio`
  en Postgres 78 pasan; PHPStan nivel 8 limpio; Pint limpio; `red-team-fuzzer` sin altos; `universal-pattern-detector` 0.
  Comprobado por el arquitecto: `diff -r aceptacion tests/Feature/Negocio` sin salida, sin `CARGA_MAX*` en logs, commits sin
  atribución a IA.

## Comprobado en navegador (arquitecto, 30-nov)

Sistema levantado con la imagen `hefesto-scaffold-app:release-20261122` y base propia. Capturas en
`~/Dev/reports/personal/hefesto-scaffold/u3-capturas/` (19 archivos: escritorio y móvil, claro y oscuro).

- Login, tour de `super_admin`, checklist en el escritorio, formulario, **subida real del logo por la UI** (queda
  `.webp` en `/storage/negocio/`), notificación «Datos guardados», portada con logo, nombre, horario y JSON-LD correctos.
- **Límite de las capturas:** los estilos son los del build de la imagen del 22-nov, no un `npm run build` de esta rama.
  Clases nuevas de Tailwind pueden no estar compiladas.

## Observaciones de diseño para la parada con César

1. Bloque «Configuración inicial»: el check queda en una línea aparte del paso tachado y el bloque va muy pegado a la
   lista. Puede ser solo el build viejo; hay que mirarlo con el build real.
2. Página «Datos del negocio»: el botón «Guardar» queda pegado al campo del logo (mismo posible motivo).
3. El correo mal escrito lo frena primero la validación nativa del navegador (globo del navegador, en su idioma), no
   el mensaje en texto del sistema.
4. El paso «Suma a tu equipo» sale cumplido en local porque el seeder crea dos cuentas de demostración.

## Pendientes

- Parada de diseño con César; después PR a `develop`.
- `npm run build` real de la rama y repetir capturas; revisión `revisor-a11y` (contraste por píxel, teclado, foco).
- Segunda casa sobre el aprobado final (Codex o Antigravity) antes de integrar.
- U3b: páginas Inertia + React del cliente y API sobre estas Actions, cuando U7 defina cuenta de cliente y tenant.
- No probado: carrera real entre dos primeras escrituras simultáneas (simulada en test); recorrido de los tours de
  `administrator` y `user` en navegador; los correos enviados de verdad.

## Preguntas para César

1. ¿El logo también va en los correos, o basta el nombre?
2. ¿Horario estructurado por día (habilita `openingHours` en el JSON-LD) o el texto libre alcanza?
3. ¿«Datos del negocio» es de `administrator` (como quedó) o solo de `super_admin` mientras el cliente no tenga su app?
4. ¿Se suman a la checklist pasos que hoy dependen de despliegue (dominio propio, textos de la portada)?
5. ¿La checklist del cliente (U3b) lleva pasos distintos a los del staff («verifica tu correo», «carga tu primer producto»)?
