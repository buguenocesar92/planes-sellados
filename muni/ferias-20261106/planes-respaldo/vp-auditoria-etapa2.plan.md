# Plan: correcciones de la auditoría de seguridad de las funciones de etapa 2

Worktree: `/home/cesar/Dev/muni/.worktrees/vp-integracion-front-20261106` (rama `release/ferias-front-20261106`, después
de que `integracion-front` quede APROBADA). Especificación: `/home/cesar/Dev/reports/muni/ferias-20261106/auditoria-funciones-etapa2.md`
(léela completa: vector, archivo:línea y test de cada hallazgo; las rutas allí son de las ramas originales: ubícalas en
la rama integrada). Registra con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-auditoria-etapa2 <N|final> [--rojo] '<cmd>'`.
Emulador: config temporal fuera del repo, puertos propios, candado propio, `JAVA_TOOL_OPTIONS=-Xmx1g`. Commits
`git commit --only -- <rutas>`, español, sin atribución a IA. Si cambias módulos de `src/lib` compartidos, regenera y
verifica `functions/compartido`.

## Diagnóstico

Auditoría independiente (7-nov) sobre las 6 ramas de funciones: sin críticos ni altos; medios M-1 (guardia de emulador
débil: App Check/CORS dependen solo de `FUNCTIONS_EMULATOR`), M-2 (el cliente puede escribir en `historial` tipos y
marcas reservadas a funciones), M-3 (admin cambia `feriasAsignadas` de cualquier usuario mientras
`configuracion/funciones.usuariosServidor` esté apagado); bajos B-1 a B-5.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, son correcciones puntuales de autorización y validación.

## Tarea 1 — M-1: una sola guardia de emulador

Todos los `onCall` de `app/functions/src/index.js` usan `appCheckDesactivado()` de `config.js` (doble condición
`FUNCTIONS_EMULATOR` + `FIREBASE_EMULATOR_HUB`) para `enforceAppCheck`, `exigirAppCheck` y `cors`. Ningún
`process.env.FUNCTIONS_EMULATOR === "true"` suelto. Test `tests/unit/guardiaEmulador.test.js` (el del informe). Agrega
`consumeAppCheckToken: true` en las funciones de administración y exportación si la versión de firebase-functions lo
soporta (verifica con la doc/código instalado; si no, anótalo).

## Tarea 2 — M-2: la bitácora no acepta del cliente lo reservado al servidor

En `app/firestore.rules`: `sectores_actualizados`, `plantilla_guardada` y el campo `plantillaId` fuera de
`tipoHistorialValido`/lista del cliente (coherente con D1); `detalles.operacion` no puede tomar valores reservados
(`venta_servidor`, `funcion_admin`, `feria_desde_plantilla`, `feria_duplicada`, `reporte_exportado`); corte barato.
Test de reglas del informe (dev, admin, vend → assertFails) + control positivo de un tipo legítimo del cliente.

## Tarea 3 — M-3 y B-1: asignación de ferias

Regla de `usuarios` para admin: solo `feriasAsignadas` de un destino con rol `vendedor`, del mismo municipio que quien
escribe (compatibilidad: ambos sin municipio cuenta como mismo), y admin con permiso `gestion_ferias`. En
`usuarios/nucleo.js` (`asignarFeria`): municipio del destino igual al de quien llama salvo devs, aunque la feria no
tenga municipio. Tests del informe (reglas y unitario). Documenta en `docs/` que el despliegue enciende
`configuracion/funciones.usuariosServidor=true` tras publicar las funciones.

## Tarea 4 — B-2, B-3, B-4, B-5

- B-2: `reporteVentas` aplica `evaluarFrecuencia` como la exportación; el resumen no lee `compradores` (solo el detalle).
  La exención de MFA del alcalde se mantiene (decisión documentada) pero con App Check estricto.
- B-3: `exportar_contacto` en `PERMISOS` y `DESCRIPCION_PERMISOS` si aún no está; test `validarPermisos`.
- B-4: `rutParcial` muestra solo los 2 primeros dígitos y el verificador (`12.***.***-K`); actualiza los tests que fijen
  la máscara anterior (autorizado) y verifica las vistas de inscritos.
- B-5: claves de idempotencia de permisos y plantillas con prefijo de la función (`usuarios:`/`plantillas:`), como sectores.

## Tarea 5 — Verificación final

`final`: `npm run test:unit`, reglas completas (0 fallos), funciones (unit + integración), `copiarCompartido --verificar`,
build + verificarBundle en modo CI, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

Exigir MFA al alcalde; modo estricto de tenant.

PLAN_LISTO
