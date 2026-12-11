---
paths:
  - 'app/Filament/Widgets/**'
  - 'resources/js/**'
  - 'resources/css/**'
  - 'vite.config.js'
  - 'package.json'
---

# Widgets, assets y animación

## `$isLazy = false` es a propósito

Filament carga los widgets en diferido con un marcador **más bajo** que el contenido real:
al llenarse, el bloque crece (~42 px con un `StatsOverviewWidget` de cuatro tarjetas) y
empuja toda la página. Era el CLS de `/admin/mapa` y durante días pasó por intermitencia del
runner: pasa siempre, y en máquina rápida queda justo bajo el umbral. Con consultas baratas
sale más barato traerlo con la página.

Al medirlo no mires solo `CLS < 0,1` —un umbral agregado esconde este defecto—: afirma que la
`y` del contenido en el primer fotograma pintado es la misma que al final, y frena la CPU.

## El permiso del widget se resuelve por `static::class`

Con `HasWidgetShield` en una clase base, `$widgetPermissionKey` es **una sola estática para
todas las subclases**: el primer widget evaluado la fija y desde ahí los demás piden ESE
permiso. Quien tiene el permiso del primero los ve todos. No da ningún error.

## Una clase de Tailwind nueva no existe hasta `npm run build`

Y después hay que **reiniciar Octane** o el manifest sigue cacheado. Falla en silencio: la
página se ve sin ese estilo y parece un error de CSS. Antes de concluir que el fallo es del
código recién escrito: `npm run build` y `octane:reload`.

## `w-full` anula el `overflow-x-auto`

La tabla se comprime a 390 px en vez de desplazarse. Hace falta un `min-w-[Nrem]` para que el
contenedor tenga algo que desplazar.

## Motion One no está en `window`

El entrypoint que lo exponía no lo cargaba ninguna vista y se quitó del build. Quien anime
lo importa en **su** entrypoint (`import { animate } from 'motion'`) y no da por hecho que
`window.animate` existe. Nada de GSAP, anime.js ni AOS.

## Blade + Livewire + Alpine + Filament, sin excepciones

No Vue, no React, no jQuery, no Inertia. Alpine viene dentro de Livewire: nunca se instala
aparte en el bundle del panel. Componentes de **clase**, no single-file → `@placeholder` no
aplica; el estado de carga va con `placeholder()` en la clase o `wire:loading`.

Nada de CDN de terceros para fuentes ni iconos: `->font('X')` sin `provider:` cae a
`fonts.bunny.net` y manda la IP de cada funcionario a un tercero.
