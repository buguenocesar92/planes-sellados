# Reporte del constructor — seg-consulta-codigo

Seis tareas y la verificación final, un commit por tarea (más dos commits de ajuste de tests). Sin push.

## Desviaciones y decisiones (todas por conflicto o hueco del plan)

1. **Texto del enlace del canje.** El plan pide «Recupéralo con tu folio y tu RUT» en `formulario.blade.php`, pero su
   propio test `TextosDeLaConsultaTest` prohíbe `folio y (tu )?RUT` en ese archivo. Quedó «Recupéralo con tu RUT y el
   folio de tu aviso».
2. **`resources/views/vecino.blade.php:73`** (el `<noscript>` de la PWA del vecino) decía «con el folio y tu RUT» y
   enlaza a `/consultar`, que ya no lo acepta: cambié solo esa frase a «con tu código de seguimiento». No toqué
   `routes/vecino`, `Controllers/Vecino` ni `resources/js/vecino`. También la baja de correo y las preguntas frecuentes.
3. **`red-team-fuzzer` dio ALTO** en `CanjeDeCodigoTest` (`shell_exec` del plan). Lo reemplacé por un recorrido PHP
   con la misma aserción (ningún archivo fuera de `CanjeDeCodigoTest` conserva la marca).
4. **Tests ajustados por efectos no listados en el plan** (misma intención, otra credencial): `RutDeEjemploValidoTest`
   (los RUT de ejemplo ahora viven en `recuperar.blade.php`), `TopeDeLaDenunciaPorRutTest`, `EmergenciaCiudadanaTest`
   (claves nuevas `enlace` y `qr` del JSON). El test de plan `ComprobanteConCodigoTest` tenía un
   `request()->setLaravelSession(...)` que devuelve `void`: lo separé en dos líneas.
5. **Correo:** el enlace con código se arma en `additionalMessageData()` con memoización en una propiedad PRIVADA, no en
   `Content::with`: `with` lo guarda en `viewData` (pública) y el test exige que `json_encode($correo)` no contenga el
   código. Se emite una vez por correo (Laravel construye los datos de la vista varias veces).
6. **«Copiar enlace»** solo existe en React; las vistas Blade (sin JavaScript / emergencia) muestran el enlace como
   texto, vía el componente `x-denuncia.codigo`.
7. **Vitest de la Tarea 4:** el repo no tiene `jest-dom`; las aserciones del plan `toBeInTheDocument` /
   `toHaveAttribute` van como `toBeTruthy` / `getAttribute`. Sin rojo registrado para Vitest (el plan solo pide `--rojo`
   en Pest).
8. **Pre-commit (PHPStan)** obligó a reescribir `BuscadorDeAviso::buscarPorCodigo` sin `?->` sobre un tipo no nulo; mismo
   comportamiento.

## Riesgo anotado (aviso del hook de seguridad, no cambiado: es el diseño decidido en el spec)

`/consultar/recuperar` entrega el código en la respuesta a quien conozca folio y RUT (el RUT no es secreto) y cada
canje **rota** el código anterior del canal `canje`: un tercero con folio y RUT podría invalidar el código canjeado del
dueño (que puede canjear de nuevo) y, además, obtener uno válido. Es la misma exposición que tenía la consulta con
folio + RUT, limitada al canal `canje` (no toca los códigos de comprobante ni del correo) y a la ventana del canje.
Los códigos del canal `canje` no caducan solos al cerrar la ventana (el plan no lo pide). Sugerencias para el
arquitecto: caducarlos al vencer el canje, o enviarlos al correo consentido en vez de mostrarlos.

## Fuera de lo verificado

- No probé el script del fragmento (`#c=`) en navegador real ni la revisión WCAG en vivo (el plan los reserva para la
  parada de diseño).
- Los specs E2E (`e2e/tests/publico-*.spec.ts`, `vecino-*.spec.ts`) que tocan `/consultar` no se corrieron ni
  adaptaron: quedan fuera de las verificaciones del plan.
- `git diff --stat origin/develop -- routes/vecino app/Http/Controllers/Vecino resources/js/vecino`: vacío.

## Resultado de las verificaciones finales (todas con `verificar.sh`)

Pest (área completa): exit 0, 5200 aserciones · PHPStan nivel 8: sin errores · tsc: 0 · Vitest `publico`: 237/237 ·
red-team-fuzzer: 0 ALTO/0 MEDIO (tras la corrección 3) · universal-pattern-detector: exit 0 (solo BAJO preexistentes).
