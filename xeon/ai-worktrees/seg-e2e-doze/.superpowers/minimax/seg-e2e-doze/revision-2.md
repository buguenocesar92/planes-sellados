1. [e2e/android/dispositivo.ts](file:///home/cesar/ai-worktrees/seg-e2e-doze/e2e/android/dispositivo.ts#L128-L137) (`estadoDeDoze`): se aparta del contrato del plan (`plan.md:253`) y falla en Android. Ejecuta `dumpsys deviceidle get state` buscando `/mState=(\S+)/`, pero en `DeviceIdleController` de Android el subcomando `get` solo acepta `light|deep|force|screen|charging|network` (`get state` devuelve `Unknown get option: state` y lanza excepción; `get deep` es el que imprime directamente el estado profundo como `IDLE` o `IDLE_MAINTENANCE`).
   **Corrección esperada:** implementar `estadoDeDoze()` exactamente como exige el plan:
   ```ts
   export function estadoDeDoze(): string {
     return adb(['shell', 'dumpsys', 'deviceidle', 'get', 'deep']).trim();
   }
   ```

VEREDICTO: CAMBIOS
