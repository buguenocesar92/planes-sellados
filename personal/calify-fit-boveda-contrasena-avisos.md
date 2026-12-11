# Calify & Fit — bóveda: contraseña con política, avisos de no revocación y datos de salud inferidos

**Fecha:** 2026-11-21 · **Entidad:** Hefesto (`buguenocesar92`) · **Repo:** `calify-fit` · **Rama:** `bugfix/minimax-boveda-contrasena-avisos`
· **Estado:** implementado y verificado en local; **sin push, sin PR y sin despliegue** (el plan los deja fuera de alcance).

**Plan sellado:** `.superpowers/minimax/boveda-contrasena-avisos/plan.md` (ref base `4ae668a`), con la Enmienda del
2026-11-17 y la Enmienda 2 del 2026-11-21 (auditoría de seguridad). **Revisión del arquitecto:** APROBADO
(`revision-1.md`). La evidencia de cada comando, con su código de salida, está en `verificacion.txt`.

---

## Qué se hizo

1. **Política de contraseñas del espacio** (`src/services/vault/passphrasePolicy.ts`, `commonPassphrases.ts`): reglas
   fijas y lista local escrita a mano (sin dependencias nuevas, sin red). Rechaza contraseñas comunes o
   predecibles, repeticiones, secuencias de teclado y las que son casi solo números o símbolos. Se aplica al crear
   el espacio, al cambiarla y al recuperarla con la frase; **desbloquear un espacio existente y migrar el formato
   anterior solo exigen longitud** (decisión del plan: endurecer la migración dejaría a la persona fuera de sus datos).
2. **Indicador de fortaleza accesible** (`src/components/PassphraseStrength.tsx`): región `aria-live="polite"` con el
   nivel **en palabras** (no solo color) y el campo ligado por `aria-describedby`.
3. **Aviso de que cambiar la contraseña no revoca** (`PASSWORD_CHANGE_LIMIT`): quien guardó el sobre cifrado de la
   clave de datos sigue pudiendo abrir los datos; cortarlo exige rotar la clave, que la app todavía no hace.
4. **Aviso de privacidad con los datos de salud inferidos** (`LIVE_NOTICE`, `LIVE_RECORD_NOTICE`, README y
   `docs/FUNCIONALIDADES.md`): el patrón de escritura (un registro de actividad por día y uno de pausas que cambia al
   empezar y al terminar) deja deducir días con actividad, episodios de ansiedad o antojo, su hora y su duración. Bajo
   la Ley 21.719, el dato de salud inferido también es dato sensible.
5. **Enmienda 2 (textos veraces):** `RECOVERY_INTRO` y `PASSWORD_CHANGED_NOTICE` ya no prometen una revocación que no
   existe. El test lo comprueba **contra el motor, no contra el texto**: con la frase F1 y su sobre guardados, tras
   `changePassphrase` el sobre viejo **sigue abriendo** los registros de la copia vieja (el sobre envuelve la misma
   clave de datos). Solo rotar la clave de datos lo revocaría.
6. **Enmienda 2 (migración con contraseña débil):** la migración no puede endurecer la contraseña, pero deja constancia
   (`weakPassphrase` en los metadatos) y la interfaz avisa en texto en el paso de la frase de recuperación. El aviso
   desaparece al cambiar la contraseña.
7. **Enmienda 2 (tests de UI):** `tests/boveda-contrasena-ui.test.ts` ya no compara el código como texto: renderiza el
   componente real con `renderToStaticMarkup` y prueba el envío del formulario sobre la función pura que el formulario
   llama (`lockPassphraseProblem`, `changePassphraseProblem`). El E2E cubre el envío real en el navegador.

## Verificación (códigos de salida reales en `verificacion.txt`)

| Comando | Resultado |
|---|---|
| `npm test` | 58 archivos, **435 tests** en verde |
| `npm run check` (`astro check` + `tsc --noEmit`) | 0 errores, 0 advertencias (1 aviso preexistente en `tests/secure-store.test.ts`) |
| `npm run lint` | Prettier sin diferencias |
| `npm run build` | compilación estática + precaché + cabeceras |
| `npx playwright test` (suite completa) | **54 tests E2E** en verde |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 7 BAJO (todos preexistentes) |

Cada tarea tuvo su fase **roja** antes del código (tests que fallan por la razón esperada) y su fase verde.

## Límites y pendientes (no implementados a propósito)

- **Rotación de la clave de datos** al cambiar la contraseña, **generación de los sobres de recuperación** mientras la
  frase no se confirma, **parámetros de Argon2id** y **reducción de los metadatos del patrón de escritura**: quedan
  documentados en `docs/VALIDACION-Y-PENDIENTES.md` y en el spec, **para revisión criptográfica humana**. No se
  cambió ningún parámetro criptográfico, ni el motor Wasm, ni el formato de sobres o del encabezado de sincronización.
- El E2E usa el puerto 4517, que es compartido: en esta corrida otro preview de otra sesión lo ocupaba y servía un
  build ajeno (el E2E falló contra ese build, no contra este). Con el puerto libre, la suite pasa entera.
- Los 7 hallazgos BAJO del escáner de patrones son preexistentes (`syncClient.ts`, `httpTransport.ts`, el tamaño de
  `vaultStore.ts` y el método largo de `LockScreen`). Con el cambio, los casos de migración pasaron a su propio
  archivo (`e2e/migracion.e2e.ts`) para no dejar `e2e/boveda.e2e.ts` por encima del umbral de 350 líneas.
- La Enmienda 2 habilita la revisión final con `claude-arquitecto.sh revisar`: **APROBADO** (cadena: deepseek sin
  cuota → gemini).
