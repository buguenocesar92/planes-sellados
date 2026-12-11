# Reporte — e2e-reproduccion-medianoche

**Rama:** `bugfix/claude-e2e-reproduccion-medianoche-20261128` · **Commit:** `d8acd891` · **Base:** `c298f3ab` (develop)

## Qué se hizo

Tarea 1 del plan, completa: un único cambio en `e2e/tests/consola-reproduccion.spec.ts`
(línea 197, la lectura visible del reproductor).

La búsqueda suelta `page.getByText(alInicio, { exact: true })` resolvía a **dos** elementos
cuando el historial del incidente mostraba la misma hora que el inicio del recorrido: el
lector del reproductor (`<span class="text-sm font-bold tabular-nums text-texto">`) y la
hora del hito en el historial (`<span class="tabular-nums text-atenuado">`). El modo
estricto de Playwright tumba la prueba con «strict mode violation». No es un bug de la app.

El localizador ahora excluye el historial **por su `aria-label`** (no por clases CSS):

```ts
page.getByText(alInicio, { exact: true }).filter({ visible: true })
  .and(page.locator(':not([aria-label="Historial del incidente"] *)'))
```

## Evidencia

| Verificación | Resultado |
|---|---|
| Rojo: localizador viejo contra el DOM real de `ReproduccionDeIncidente.tsx` | **exit 1** — «strict mode violation: … resolved to 2 elements», idéntico al del CI |
| Verde: localizador nuevo, caso con colisión | **exit 0** — la búsqueda suelta sigue dando 2; el localizador usado da **1** |
| Verde: localizador nuevo, caso sin colisión (el normal) | **exit 0** — la lectura se sigue localizando |
| Verde: `npx tsc --noEmit -p e2e` | **exit 0** |
| Verde: `npx playwright test --list tests/consola-reproduccion.spec.ts` | **exit 0** — 24 pruebas listadas |
| Verde: `red-team-fuzzer .` | **exit 0** — 0 ALTO, 0 MEDIO |
| Verde: `universal-pattern-detector --with-semgrep .` | **exit 0** — 0 ALTO, 0 MEDIO, 0 BAJO |
| `comprobar-entrega.sh` (compuerta de entrega) | **exit 0**, sin motivos |

La comprobación del localizador se hizo con un fixture que reproduce el DOM del componente
real (el lector con la hora visible y el historial con la hora del hito). Se usó para el
rojo y el verde; **no se commiteó** (el plan deja los demás archivos fuera de alcance) y se
borró al terminar: el árbol quedó limpio.

## Lo que NO se corrió (y por qué)

- **La spec completa contra el stack local.** El stack de desarrollo escucha en
  `127.0.0.1:8071` y las cuentas de demostración existen, pero la credencial de las cuentas
  `@seguridad.test` es la del `.env` local: la sintética del CI (`solo-ci-no-es-creto`)
  no entra. No se leyó el `.env` para obtenerla (ni se resignó a cambiar la clave de una
  cuenta compartida). El intento falló sólo en `auth.setup.ts`, antes de la prueba.
- **El caso de medianoche sobre la app real.** Sólo se reproduce cuando el reloj pasa por
  la medianoche; no es forzable sin tocar la app. La colisión se reprodujo a nivel de DOM,
  que es donde se produce.

## Nota

`e2e/package.json` declara `@playwright/test: ^1.50.0`, pero `filter({ visible: true })`
se agregó en la 1.51. El lockfile fija **1.61.0** (`e2e/package-lock.json`) y ahí la API
existe, así que la versión resuelta no es un problema. No se tocó el `package.json` porque
queda fuera del alcance del plan; si algún día se regenera el lockfile con una versión
menor, el localizador dejaría de compilar.
