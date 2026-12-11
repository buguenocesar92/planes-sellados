# Diseño: ayuda en pantalla (guía rápida)

Fecha: 2026-11-18. Repo: seguridad-graneros. Slug: `ayuda-en-pantalla`.

## 1. Qué se pide

En la prueba en terreno del 18-nov varias cosas no eran evidentes: el menú «Más» de la sala, dónde aparece la patrulla al abrir turno y cómo se ve una denuncia nueva. Se quiere una guía rápida dentro del sistema: breve, por pantalla, en español claro, accesible, que no aparezca sola, mantenible (el texto en un solo lugar versionado) y sin dependencias nuevas de «tours». Primera etapa: la sala y la app de terreno.

## 2. Qué ayuda existe hoy (leído en el código)

- **Sala (`/consola/sala`).** El botón «?» de la barra (`resources/js/consola/components/sala/BarraDeSala.tsx:313`, nombre accesible «Ayuda de atajos de teclado») y la tecla `?` abren `AyudaDeAtajos` (`components/sala/AyudaDeAtajos.tsx`): un `<Modal>` titulado «Atajos de teclado» con el interruptor de atajos y la leyenda (`sala/atajos.ts`). **Sólo atajos**: nada explica las zonas, la cola ni «Más». En el teléfono el botón «?» vive dentro de «Más» (`BarraDeSala.tsx:398`), o sea que la ayuda estaba escondida justo detrás de lo que no se entendía.
- **App de terreno (`resources/app-terreno/`).** Ya hay una hoja «Ayuda» (`ui/Ayuda.tsx`): diálogo con foco atrapado, `Esc`, fondo inerte y el pánico siempre alcanzable. Muestra tres tarjetas fijas (`TARJETAS_DE_AYUDA` en `ui/PrimeraVez.tsx:12`: pánico, ronda y procedimiento, sin señal), el número de la central y la versión. El botón «Ayuda» está en las dos pantallas donde el patrullero se queda (`PantallaSinTurno.tsx:102`, `PantallaDeTurno.tsx:258`). Las mismas tarjetas se muestran una vez en el primer turno («Para empezar», `PrimeraVez`). **No dice nada de la pantalla en que se abre.**
- **Panel Filament.** Tiene su propio sistema de recorridos (`OnboardingTour*`, `resources/js/tour.js`, `driver.js` ya instalado). No se toca en esta etapa y no se usa en la sala ni en terreno.
- **Manuales** en `docs/manual/roles/*.md`: completos, pero fuera del sistema.

## 3. Propuesta (lo mínimo útil)

### Sala

- El mismo diálogo, ahora «Ayuda de la sala y atajos de teclado», con dos secciones: **Guía rápida** y **Atajos de teclado** (lo de hoy, intacto).
- La guía son cinco temas, cada uno un `<details>` nativo plegado (teclado y lector de pantalla sin JS extra; el diálogo abre corto): cómo llega una denuncia nueva; dónde aparece la patrulla cuando se abre su turno; el menú «Más» del teléfono; asignar una patrulla; qué hacer si dice «Sin conexión en vivo».
- El botón deja de decir «?» y dice **«Ayuda»**. Conserva su nombre accesible («Ayuda de atajos de teclado», que contiene el texto visible) y el atajo `?`: ninguna prueba ni spec existente cambia de selector.
- El texto vive en un archivo: `resources/js/consola/sala/ayuda.ts`.

### App de terreno

- La hoja «Ayuda» suma, arriba de las tres tarjetas, la guía **de la pantalla desde la que se abrió**: «Mientras esperas el turno» (sin turno) y «Qué hay en esta pantalla» (turno).
- El texto de toda la ayuda del terreno (las tres tarjetas incluidas) pasa a un archivo: `resources/app-terreno/ayuda.ts`.
- «Para empezar» (las tarjetas del primer turno) queda como está.

### Reglas comunes

- **Nada aparece solo.** La ayuda se abre con su botón (o `?` en la sala). No hay globos ni recorridos que tapen controles. En terreno, el pánico sigue alcanzable con la ayuda abierta (lo garantiza el diálogo que ya existe).
- **Accesible.** Diálogos existentes: foco adentro, `Esc`, foco de vuelta al botón. En la sala, cada `summary` mide 44 px y muestra foco; en terreno, lista simple con el contraste de la hoja.
- **Mantenible.** Un archivo de texto por superficie. Cada nombre de botón o zona va entre «» escrito igual que en la pantalla, y una prueba falla si esa etiqueta deja de existir en el código: renombrar un botón sin corregir la ayuda rompe la suite.
- **Sin dependencias nuevas.** Sólo React y los componentes que ya hay.

## 4. Decisiones tomadas y sus riesgos

| Decisión | Riesgo |
|---|---|
| Un archivo de texto por superficie (sala y terreno), no uno compartido | Dos archivos que mantener. La app de terreno se compila aparte (`vite.app-terreno.config.js`, raíz propia) y hoy no importa nada de fuera de su carpeta; un archivo común rompería ese aislamiento. |
| El nombre accesible del botón de la sala no cambia | Dice «atajos» aunque ahora abre también la guía. A cambio, ningún test ni spec E2E cambia de selector. Renombrarlo es un cambio aparte y chico. |
| Temas plegados de entrada | Un toque más para leer. A cambio el diálogo no crece y los atajos siguen a la vista. |
| El texto del terreno viaja dentro del APK | Corregir una frase del terreno exige publicar un APK nuevo. |
| El texto lo redacté desde el código, no desde la operación real | Puede haber términos que la central no usa. Está pensado para que César lo corrija en esos dos archivos. |

## 5. Decisiones que necesita César

1. **Revisar el texto** de `resources/js/consola/sala/ayuda.ts` y `resources/app-terreno/ayuda.ts` (están completos en el plan).
2. **¿Renombrar el botón de la sala** a «Ayuda de la sala» para el lector de pantalla? Obliga a cambiar cuatro selectores (dos de Vitest, dos de Playwright).
3. **¿Ayuda también en el panel Filament** (segunda etapa)? El panel ya tiene su sistema de recorridos; habría que decidir si se usa ese o el mismo diálogo simple.
4. **¿Sumar la ayuda a otras pantallas de la consola** («Mi turno», «Eventos», el muro)?
