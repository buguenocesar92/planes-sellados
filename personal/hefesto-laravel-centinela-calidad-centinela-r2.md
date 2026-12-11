# hefesto-laravel-centinela — calidad-centinela-r2 (2-dic-2026)

**Estado:** APROBADO por Codex (definitivo). PR #7 abierto contra `main`, con head `3ae56b5` y CI verde en PHP 8.3, 8.4 y 8.5. Espera que el coordinador lo fusione.

## Qué entra
- **C-1:** `sinRomper()` evita que un captador rompa la respuesta (también si falla el logger) y deja constancia sin datos personales. `rol`, `ruta` y `metodo` se recortan al largo de su columna.
- **C-2:** el captador de Livewire solo actúa dentro de `CaptarFriccion`. Hay un tope de señales por minuto según tipo y sujeto, y la clave la decide el servidor.
- **C-5 (parte barata):** la evaluación y la purga usan `onOneServer()`.

## Por qué hubo r2
La evidencia del slug original quedó inservible porque el plan traía un `composer show` con varios paquetes, que siempre sale 1. Por decisión del coordinador se rehízo desde cero en un slug nuevo. Hubo tres rondas de revisión:
- **Ronda 1:** faltaban dos tests (recorte de `metodo` y fallo del logger).
- **Rondas 2 y 3:** el plan decía que el rojo debía salir 1 (Pest sale 2 si el test termina en excepción) y que la Tarea 4 tenía 17 tests (son 18). Codex pidió además registrar las versiones del CI. Corregí el plan y lo volví a sellar.

## Versiones resueltas en el CI (run 46827469891)
laravel/framework v13.45.0 · livewire/livewire v4.4.10 · filament/filament v5.12.4 · orchestra/testbench v11.3.0 · pestphp/pest v4.7.8

## Riesgos pendientes
- `composer validate --strict` no lo corre el CI.
- Los dos tests de la ronda 1 no tienen rojo propio, porque el código que prueban ya existía.
