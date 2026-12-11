# Video demo de las funcionalidades nuevas · venta de puestos de ferias (Graneros)

Estado (2026-11-06): **preparado, sin corte final.** Hay guion, seed sintético, scripts de grabación y una prueba de 2 escenas.
El corte final se graba cuando César avise que el código está aprobado.

## Regrabar todo con un comando

```bash
cd /home/cesar/Dev/muni/.worktrees/vp-demo-20261106/demo
./regrabar.sh prueba      # 2 escenas (bienvenida + ferias activas/inactivas) -> prueba.mp4 + 3 fotogramas  (~6 min)
./regrabar.sh completo    # las 12 escenas -> funcionalidades.mp4 + .vtt + guion-funcionalidades.md       (~25-35 min)
```

Lo que hace el script, en orden: enlaza dependencias ya instaladas (sin `npm install`), levanta el entorno propio,
siembra los datos ficticios, graba con demo-engine (voz Kokoro `ef_dora`, subtítulos quemados, 1920x1080), copia el
resultado a esta carpeta, regenera `guion-funcionalidades.md` y **baja todo lo que levantó** (también si falla).

Requisitos: Docker, Node >= 20, ffmpeg, voces de demo-engine en `~/.cache/demo-engine` (ya instaladas).

## Entorno (propio, no toca nada ajeno)

| Pieza | Dónde |
|---|---|
| Emuladores Firestore + Auth | contenedor `vp-demo-firebase` (imagen `ferias-demo-firebase:local`), puertos 8761 / 8762 (hub 8763, log 8765) |
| Front compilado (Astro, rama de integración) | `http://127.0.0.1:8766`, servido por `demo/entorno/servir.mjs` |
| Candado | `/tmp/claude-1000/emulador-vp-demo.lock` |
| Worktree / rama | `/home/cesar/Dev/muni/.worktrees/vp-demo-20261106` · `demo/claude-video-funcionalidades-20261106` (solo para grabar, no se publica) |

El emulador 8380 y el contenedor `ferias-demo-firebase` son de otro entorno: no se usan ni se detienen (solo se reutiliza su imagen de Docker).
El proyecto de emulador es `venta-puestos-rescate` porque `app/src/lib/firebase.js` lo fija en modo emuladores (el seed valida que sea local).

## Archivos (en el worktree)

- `demo/regrabar.sh` · el comando único. `demo/entorno/arrancar.sh` / `detener.sh` / `servir.mjs` · entorno.
- `demo/demo.config.mjs` · config de demo-engine (actores, marca, voz, acabado).
- `demo/guiones/e01…e12-*.mjs` · una escena por archivo; `curso-funcionalidades.mjs` (maestro, 12 capítulos) y `curso-prueba.mjs` (2 capítulos).
- `demo/generar-guion.mjs` · genera `guion-funcionalidades.md` desde la locución de los guiones (una sola fuente: se edita el guion, no el .md).
- `demo/entorno/humo.mjs` · ensayo rápido sin grabar ni voz: `node entorno/humo.mjs e04-matriz` (con el entorno arriba).
- `seed/lib/demoFuncionalidades.mjs` + `seed/seed-demo.mjs` · seed ficticio determinista (test: `cd seed && npx vitest run tests/demoFuncionalidades.test.mjs`).
  Datos 100 % sintéticos (RUT 99.xxx.xxx con dígito válido, correos `@ejemplo.invalid`). Solo escribe en emuladores locales.
  Las contraseñas de las cuentas ficticias se generan en cada corrida (`seed/.demo-credenciales.local`, ignorado por git).

## Antes del corte final (pendientes que afectan la grabación)

1. **Escena 6 (forasteros):** hoy son láminas. Cuando se integre `feature/claude-form-forasteros-20261106` el guion detecta el
   campo «comuna donde vives» y graba la UI real (el submit y el correo requieren la API: no se levanta aquí).
2. **Escena 7 (formularios sin feria):** lámina; la pantalla «Formularios» del panel aún no existe.
3. **Escena 8:** el correo con voucher lo envía la API; hoy lámina. Se puede levantar la API + Mailpit y grabarlo.
4. **Fotos del elenco:** hoy iniciales. Poner las fotos IA en `demo/assets/` y pasarlas en `CAST` (`guiones/_comun.mjs`).
5. **Hallazgos de la UI actual** (ver informe de la sesión): modal «Editar Feria» con la columna «Información general» aplastada y la matriz
   recortada a la derecha; el voucher recién emitido no muestra «Pago programado» (sí al reabrirlo); «Lista de precios» del vendedor repite
   filas sin decir la procedencia. Si se corrigen antes del corte, la grabación los recoge sola.
6. Si cambia un texto o un selector: `node entorno/humo.mjs <escena>` antes de regrabar.

## Contenido de esta carpeta

`guion-funcionalidades.md` (guion, ~11-12 min) · `prueba.mp4` + `prueba.vtt` + `prueba-fotograma-*.png` (prueba de 2 escenas) · este README.
