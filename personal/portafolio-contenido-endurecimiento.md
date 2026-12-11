# portafolio: contenido-endurecimiento — aprobado (30-nov-2026)

**Estado:** aprobado en la ronda 4. PR abierto contra `main`, **sin fusionar**: https://github.com/buguenocesar92/portafolio/pull/6
(rama `feature/contenido-firmado`). Fusionar despliega el sitio; lo decide César.

## Qué quedó

El lector de la instantánea firmada pasó por una auditoría de seguridad y se corrigió lo encontrado:

- **Alta:** un texto del contenido podía cerrar el bloque JSON-LD e inyectar HTML. Ahora se serializa escapado.
- **Medias:** lo verificado y lo usado son los mismos bytes; `CONTENIDO_EXIGIR` acepta solo valores conocidos y cualquier
  otro aborta el build; `CONTENIDO_NO_ANTERIOR_A` rechaza una instantánea vieja.
- **Bajas:** solo claves Ed25519, topes de tamaño y de cantidad de archivos, mensajes de error sin rutas del sistema.

## Evidencia (corrida por el arquitecto sobre `c8af3f0`)

- `npx vitest run`: 90 pruebas en verde. `npx tsc --noEmit`: sin errores.
- Build sin `CONTENIDO_DIR` y build con instantánea de demostración y `CONTENIDO_EXIGIR=true`: ambos en verde.
- `CONTENIDO_EXIGIR=quizas npm run build` aborta. Escáneres estáticos: sin hallazgos.

## Quién hizo qué

- Construyó Claude (sonnet): MiniMax sin saldo en ambas cuentas.
- Revisó Claude: rondas 1 a 3 con Fable; la ronda 4, que aprobó, con sonnet. Codex y Copilot sin cuota.
- El plan se selló sin crítica externa (DeepSeek sin saldo).

## Desvíos

- La compuerta rechazó la ronda 3 por verificaciones cortadas por el tope de 10 minutos de la herramienta. El registro
  anterior se archivó intacto (`verificacion-archivo-1.txt`) y el arquitecto volvió a correr todas las verificaciones.
- TypeScript entró como dependencia de desarrollo por decisión del arquitecto (el plan decía «sin dependencias nuevas»).
  El constructor lo instaló fuera de `carga-segura`.
- La rama publicada es una copia sin `.superpowers/` en su historia: el registro de verificación traía rutas locales y
  el repo es público. La rama de trabajo `feature/contenido-instantanea` queda solo en local.

## Pendiente

- El cambio de `CONTENIDO_EXIGIR` con `CONTENIDO_DIR` definido no tiene test propio (lo cubre el build que aborta).
- `MAX_ENTRADAS` se aplica después de enumerar y no tiene test.
- Fuera de este plan: cabecera CSP, `medios[]`, campo `destino` (contrato v2) y el flujo que baja la instantánea.
- Revisión del CI del PR y axe claro/oscuro del sitio (barrido de calidad).
