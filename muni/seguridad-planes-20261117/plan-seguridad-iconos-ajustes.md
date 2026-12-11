# Plan

Cerrar los dos hallazgos bajos de la auditoría de `feature/claude-iconos-de-vehiculos-20261119`: el rumbo en el nombre accesible y la elección del ícono sin heredar del prototipo.

## Diagnóstico

Auditoría del 20-nov (diff contra `feature/claude-rendimiento-consola-20261119`). Confirma rutas y líneas leyendo el código antes de tocar.

1. **A-1.** `resources/js/consola/sala/marcadores.ts:523` arma el nombre accesible del botón del marcador sin el rumbo; el rumbo solo sale en la ficha (`:698-704`). En el panel, `resources/js/mapa.js:941` usa solo `title` y el rumbo va en el popup (`:955`). Quien usa lector de pantalla no sabe hacia dónde avanza el móvil (WCAG 1.1.1 / 1.3.1).
2. **A-2.** `resources/js/consola/sala/iconos.ts:94` (`ICONO_CENITAL_DE_VEHICULO[tipo] ?? auto`) y `resources/js/mapa.js:940` (`iconos[patrulla.tipo] ?? iconos.auto`) eligen el ícono con el tipo como clave sin `Object.hasOwn`: `tipo = 'constructor'` devolvería una función del prototipo. Hoy no es explotable (el tipo viene de un enum) pero es defensa en profundidad.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son un texto accesible y una búsqueda segura.

## Tarea 1

- `aplicarRumbo` actualiza también el nombre accesible del marcador (o un `aria-describedby` hacia un nodo `sr-only`) con el texto de `haciaDonde()`, o «sin rumbo todavía»; en `mapa.js`, el `title` y el `aria-label` del marcador del panel incluyen el mismo texto.
- La elección del ícono usa `Object.hasOwn(tabla, tipo) ? tabla[tipo] : tabla.auto` en los dos sitios.

Tests de aceptación (Vitest, junto a los tests existentes de `marcadores` e `iconos`):

```ts
it('el rumbo forma parte del nombre accesible del marcador', () => {
  const el = elementoDePatrulla(patrulla, false, false, true);
  aplicarRumbo(el, 90, false);
  expect(el.getAttribute('aria-label')).toMatch(/hacia el este/);
});

it('un tipo que existe en el prototipo cae al ícono de auto', () => {
  expect(iconoCenitalDeVehiculo('constructor')).toBe(ICONO_CENITAL_DE_VEHICULO.auto.svg);
});
```

Ajusta los nombres de funciones y fixtures (`elementoDePatrulla`, `patrulla`, `iconoCenitalDeVehiculo`) a los reales del código y de los tests vecinos. Si el nombre accesible queda en `aria-describedby`, afirma sobre el texto del nodo descrito en vez del `aria-label`. Agrega un caso equivalente para `mapa.js` si tiene tests (`node --test` o Vitest).

Verificación:

```bash
bash "$S/verificar.sh" iconos-ajustes 1 --rojo 'npx vitest run resources/js/consola/sala'
bash "$S/verificar.sh" iconos-ajustes 1 'npx vitest run resources/js/consola'
```

Commit: `fix(mapa): el rumbo del móvil está en su nombre accesible y el ícono no hereda del prototipo`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" iconos-ajustes final '<comando>'`:

```bash
npm run test:js
node --test tests/js/*.test.js
npx tsc --noEmit
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Una línea al CHANGELOG.

## Fuera de alcance

- Cualquier otro cambio de los íconos o del mapa.

PLAN_LISTO
