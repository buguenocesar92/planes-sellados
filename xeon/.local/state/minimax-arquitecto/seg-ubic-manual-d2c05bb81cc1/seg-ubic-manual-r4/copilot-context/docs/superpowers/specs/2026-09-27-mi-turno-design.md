# «Mi turno»: resumen personal del turno en la consola

Fecha: 2026-09-27 · Estado: **en implementación**. Origen: backlog
`docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md` (línea 110: «Pantalla "Mi turno"
del operador: lo que tomé, lo que cerré y lo que dejé pendiente al salir»), listado como P3 en
`.superpowers/sdd/funcionalidades-faltantes-2026-09-27.md`.

## 1. Qué y por qué

El operador o supervisor de la central no tiene hoy dónde ver **su** turno: la sala muestra lo que
está vivo para todos, y la bitácora muestra todo el sistema. Al salir (o a mitad de turno, para
saber cómo va) necesita cuatro cifras propias:

1. incidentes que **despachó** (asignó a una patrulla);
2. incidentes que **cerró** (resolvió o canceló);
3. **tiempo medio de asignación** de los que despachó;
4. **avisos pendientes a su cargo** (avisos del CAD sin leer).

Es de sólo lectura: no mueve incidentes ni marca avisos como leídos.

## 2. Dónde vive — decisión

**Pantalla nueva de la consola: `GET /consola/mi-turno`, nombre `consola.mi_turno`.**

Se descartó el panel lateral de la sala porque exigiría tocar `Sala.tsx`, `store.ts`,
`useSalaEnVivo.ts`, `tipos.ts`, `ArmadorDeSala.php` o `SalaData.php` —los archivos más
concurridos del repo, con una veintena de agentes en paralelo— y porque sumaría consultas a la
reconciliación de la sala, que corre cada pocos segundos para todos. La pantalla nueva:

- vive en archivos propios: `routes/consola/mi-turno.php`, `MiTurnoController`,
  `App\Support\Consola\MiTurno\ArmadorDeMiTurno`, `App\Data\Consola\MiTurno\*`,
  `resources/js/consola/pages/MiTurno.tsx`;
- toca los compartidos lo mínimo: un `require` en `routes/consola.php`, una línea (con su motivo)
  en la lista blanca de `config/ziggy.php`, una entrada en la navegación de `Marco.tsx` y el
  `generated.d.ts` regenerado por `npm run types:generate`;
- hereda del grupo de la consola `auth`, `mfa`, `throttle:consola`, `can:access_panel_admin`, CSP
  y sin-caché, sin declararlos de nuevo.

## 3. Qué es «el turno en curso»

La central no tiene un modelo de turno de operador (el `Turno` del sistema es de la patrulla).
Se define como **las últimas 12 horas** hasta ahora (`ArmadorDeMiTurno::VENTANA_HORAS`), que cubre
un turno de 12 h completo sin depender de horarios que hoy no están en el sistema. La pantalla
muestra el rango exacto («desde las 08:14 del 27-09»). Si la Dirección fija horarios de turno, se
cambia sólo el cálculo de `desde`.

## 4. Datos

Todo sale de `activity_log` (constancias que ya escribe `Despachador::transicionar()`,
`log_name = 'despacho'`, `description = 'transicion'`, con `properties.de` / `properties.a`) y de
`incidentes`, **siempre filtrado por `causer_id = usuario autenticado`**:

| Cifra | Cálculo |
|---|---|
| Despachados | incidentes distintos con una transición `pendiente → asignado` causada por el usuario en la ventana (una reasignación es desasignar + asignar, así que también cuenta) |
| Cerrados | incidentes distintos con transición `→ resuelto` o `→ cancelado` causada por el usuario; se desglosan resueltos y cancelados |
| Tiempo medio de asignación | promedio de `(primera asignación del incidente − incidentes.created_at)` sólo para los incidentes cuya **primera** asignación fue de este usuario; una reasignación no infla la cifra con el tiempo de otro. `null` si no hay ninguno medible |
| Avisos pendientes | notificaciones sin leer del usuario cuyo tipo es `App\Notifications\Avisos\*` |

Consultas acotadas (sin N+1): 1) transiciones del usuario en la ventana; 2) los incidentes
correspondientes con `tipo` precargado; 3) la primera asignación de esos incidentes; 4) los avisos
sin leer. El resultado se cachea **60 s por usuario** (`mi-turno:{user_id}`): la clave sale del
usuario autenticado, nunca de la petición.

Listas: hasta 50 despachados y 50 cerrados (con el total real aparte) y hasta 10 avisos.

## 5. Permisos e IDOR

- Permiso: `view_any_incidente` (el mismo que la sala; lo tienen operador, supervisor y jefatura).
  Sin permiso nuevo, así que no se toca `RolesSeeder.php`.
- **La ruta no recibe ningún identificador.** El usuario sale siempre de `$request->user()`; un
  `?user_id=` o `?causer_id=` se ignora. Test: con dos operadores, cada uno ve sólo lo suyo, y un
  parámetro con el id del otro no cambia nada.

## 6. Privacidad (Ley 21.719)

- Nada del reportante: ni nombre, teléfono, correo, RUT ni descripción. Por incidente viajan sólo
  `id`, `folio`, `tipo` (nombre del tipo), `estado` y la hora de la acción.
- Tampoco la dirección del incidente (puede ser el domicilio de quien llamó) ni la dirección que
  guarda el aviso: por aviso viajan sólo una descripción genérica («Aviso del incidente F-…»,
  «Patrulla M-3 sin señal», «Checklist de salida incompleta») y la hora.
- Los datos son del propio usuario sobre su propio trabajo: base de licitud = la función pública de
  la central; no se muestra el trabajo de otros operadores.

## 7. Accesibilidad (WCAG 2.2 AA)

- Cada cifra va con su texto («7 incidentes despachados», «4 min 30 s»), nunca sólo número ni sólo
  color; el tiempo medio lleva además `<time dateTime="PT4M30S">`.
- Tarjetas en `<ul>`, con `<h2>`; las listas de incidentes son listas reales con el estado en texto.
- Estado vacío en texto («Todavía no despachaste incidentes en este turno.»). Alturas mínimas
  fijadas para no provocar CLS.
- Tokens de la consola (sin hex), contraste de los mismos tokens que el escritorio en claro y oscuro.

## 8. Pruebas

- Pest `tests/Feature/Consola/MiTurnoTest.php`: sin permiso 403; con permiso 200 y componente
  `MiTurno`; props como Data class (`Inertia::spy()`); cifras correctas; ventana de 12 h; IDOR
  (dos usuarios, parámetro ajeno ignorado); sin datos del reportante en la respuesta; conteo de
  consultas acotado (sin N+1 con muchos incidentes); avisos sólo del usuario y sólo sin leer.
- Contratos existentes: `FronteraDeLaConsolaTest`, `InertiaVaSoloDondeCorrespondeTest`,
  `TiposGeneradosAlDiaTest`, `ZiggyListaBlancaTest`, `PropsDeLaConsolaSonDataTest`.
- Vitest `resources/js/consola/pages/MiTurno.test.tsx`: cifras con texto, estado vacío, tiempo
  medio nulo, formato de duración. `npx tsc --noEmit`.
