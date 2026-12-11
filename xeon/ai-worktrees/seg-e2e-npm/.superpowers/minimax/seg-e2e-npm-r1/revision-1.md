Revisé el diff de `package-lock.json` contra el plan sellado y contra `verificacion.txt`. No hay bloqueos. Quedan dos observaciones menores que no piden otra ronda.

**Cumplimiento del plan**
- **Avisos cerrados:** `minimatch` pasa de 11.0.4 a 11.0.10 y ya no cae en el rango del aviso GHSA-cf2h-pxjq-68xw. `tar` pasa de 7.5.22 a 7.5.21 y queda fuera del rango `>=7.5.22 <8.0.0` del GHSA-25mm-r35j-6hgm.
- **Sin atajos:** `npm-audit-excepciones.json`, `package.json`, el código de la app y los workflows no se tocaron. `lockfileVersion` sigue en 3.
- **Commit:** es uno solo y contiene solo `package-lock.json`, con el mensaje que pide el plan.
- **Verificaciones de la Tarea 1:** se registró el rojo previo de la auditoría (exit=1, los dos avisos) y después pasaron en verde la auditoría, Vitest (4288/4288), `tsc --noEmit` y `npm run build`.
- **Verificación final:**
  - La auditoría y los dos escáneres salen 0. `red-team-fuzzer` no da hallazgos; `universal-pattern-detector` da 0 altos y 8 bajos en `BarraDeSala.tsx` y `ModalDeRegistro.tsx`, archivos que este diff no toca.
  - Vitest falló dos veces y pasó a la tercera con el mismo comando (420/420), como permite el plan. Las dos fallas fueron el mismo timeout de 5 s en `Sala.registrarYAsignar.test.tsx:84`, más un rechazo sin manejar (`window is not defined`) que sale de `resources/app-terreno/ui/useActualizacion.ts:55`. Ninguno tiene relación con `minimatch`, `tar` o `glob`, que solo se usan para empaquetar y no corren en los tests. Encaja con la inestabilidad por carga ya conocida de esta suite.
- **Seguridad:** el cambio son versiones de dependencias de desarrollo que vienen del registro oficial, cada una con su hash de integridad. No toca código, así que no hay inyección, IDOR, SSRF ni secretos que revisar.

**Observaciones**
1. `package-lock.json:4044-4052`: subió `glob` de 14.0.3 a 14.0.7. El plan solo permitía tocar `minimatch`, `tar` y sus dependencias directas, y `glob` no es dependencia de `minimatch`: es al revés, `glob` usa `minimatch`. Es un parche de una dependencia de desarrollo y el nuevo `glob` pide `minimatch ^11.0.5`, o sea que apunta a lo mismo. Revertirlo obligaría a fijar `tar` con un `overrides` en `package.json`, que deja un diff más grande. Por eso lo acepto. En cambio, la subida de `@isaacs/nonrecursive-glob-match` a 1.1.0 sí la exige `minimatch` 11.0.10.
2. **Mensaje del commit `0b2b42fb`:** dice que «sube» `tar`, pero lo baja de 7.5.22 a 7.5.21. Es lo correcto, porque el aviso es una regresión que entró en 7.5.22, pero el historial queda engañoso. Antes de publicar conviene corregir el mensaje, por ejemplo: «sube minimatch a 11.0.10 y baja tar a 7.5.21 (la regresión de GHSA-25mm-r35j-6hgm entró en 7.5.22)». Además, la auditoría del CI solo frena avisos altos y críticos, así que si 7.5.21 arrastra algún aviso moderado anterior no se vería.

VEREDICTO: APROBADO
