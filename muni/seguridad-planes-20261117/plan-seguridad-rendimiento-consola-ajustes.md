# Plan

Cerrar el hallazgo de la auditoría de la rama `feature/claude-rendimiento-consola-20261119`: la hora con que se dibujan los plazos no puede quedar atrasada tras una actualización de incidente.

## Diagnóstico

Auditoría del 19-nov. `resources/js/consola/sala/selectoresEstables.ts` (~37-40): la hora de los plazos solo se vuelve a leer cuando cambia la firma `id:nivel:texto` calculada con la hora actual. Si llega una actualización que cambia el plazo de un incidente (otra prioridad u otra situación) y la firma resultante coincide con la anterior, el componente evalúa el incidente nuevo con la hora vieja: puede mostrar «por vencer» cuando ya está «vencido», hasta unos 60 s. Las alertas de pánico y de plazo (`AvisosDeSla.tsx`) no pasan por esto. Confirma rutas y líneas leyendo el código antes de tocar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es completar las dependencias de una memoización.

## Tarea 1

La memoria de la hora de los plazos depende también de los incidentes y de los umbrales.

- La memoización que entrega la hora de los plazos se invalida cuando cambia la firma, la lista de incidentes o los umbrales (no solo la firma). Sin cambiar lo que se ve en régimen: con el reloj avanzando y sin cambios de datos, las listas siguen sin redibujarse cada segundo (los tests de esta rama que lo fijan deben seguir en verde).

Test de aceptación (Vitest, en el test de `selectoresEstables` o del componente que lo usa): cargar el incidente A, avanzar el reloj a t1, despachar `incidente/actualizado` con un umbral menor elegido para que en t1 la firma sea idéntica y en t0 el nivel sea distinto; afirmar que la evaluación que usa el componente coincide con `evaluarSla(A_nuevo, umbrales, leerEstado().ahora)`.

Verificación:

```bash
bash "$S/verificar.sh" rendimiento-consola-ajustes 1 --rojo 'npx vitest run resources/js/consola/sala'
bash "$S/verificar.sh" rendimiento-consola-ajustes 1 'npx vitest run resources/js/consola'
```

Commit: `fix(consola): la hora de los plazos se relee cuando cambian los incidentes o los umbrales`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" rendimiento-consola-ajustes final '<comando>'`:

```bash
npm run test:js
npx tsc --noEmit
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Una línea al CHANGELOG.

## Fuera de alcance

- Cualquier otro cambio de la rama.

PLAN_LISTO
