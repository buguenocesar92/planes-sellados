# Reporte seg-e2e-develop-r1

## Causas (commit que lo introdujo → arreglo)
1. reflow 207 px: #400 (botón «Registrar» en una 2.ª fila de la barra móvil, fe314fad/6bfe4711). Arreglo de producto en `BarraDeSala.tsx` (195 px, límite 200 intacto).
2. registrar-incidente: `ModalDeRegistro` (fe314fad) vaciaba el informante al abrir pero el `<details>` seguía abierto; el clic del test lo cerraba. Producto: se pliega al abrir.
3. comprobante: #403 (7973080d) agregó el enlace; el test ahora apunta al párrafo «Consulta en qué va…». Aserción igual de estricta.
4. denuncia-errores: commit de origen `ffcca604` (`git log -S comportamientoDelDesplazamiento`), que introdujo `behavior: 'smooth'` en `irAlCampo`. Revisión 4: se quitó el `reducedMotion` del spec (el camino por defecto es el suave) y se arregló el producto: tras el desplazamiento suave se espera `scrollend` (respaldo de 700 ms) y, si el mensaje sigue fuera de `window.innerHeight`, se llama a `scrollIntoView({block:'center',behavior:'auto'})`. Test Vitest nuevo (rojo con la corrección retirada, verde con ella). Límite: el rojo del E2E NO se reproduce en local a 390×844 ni con el interruptor `denuncia-en-react` encendido (10/10 en verde antes del arreglo; sin el interruptor el test se salta, y por eso la primera corrida «roja» de esta ronda salió con 1 skipped); el fallo del CI depende de la VM lenta. Por eso la evidencia del rojo es el test unitario, que modela el desplazamiento que no llega.
5. CLS /login 0.198: pintado parcial (solo escudo) cuando el HTML llega lento; la tarjeta centrada saltaba. Reproducido con proxy (`cls-troceado.mjs` envuelto en `cls-login.sh`, retraso de 1500 ms: 0.1979, y=302 h=305 → y=102 h=706, idéntico al CI; registrado con `--rojo` sobre la vista anterior a 004520cc y en verde sobre HEAD); arreglo `rel=expect blocking=render` + `#fin-de-tarjeta`; CLS 0. Test de contrato nuevo. No es una regresión de un commit concreto: depende de la lentitud del servidor.
6. Tarea 1: en la verificación se usó la ruta `_plans` (symlink a `_planes`), el plan decía `_planes`; mismo directorio.

## Pendiente / límites
- La suite Pest final (`tests/Feature tests/Unit`) tarda más de 10 min; el primer intento quedó cortado por el límite de 10 min de comandos (bloque «inicio» sin «fin» en verificacion.txt, no editado a mano). Ver estado en el resumen de la sesión.
- Contenedores propios: `seg-e2e-r1-db`, `seg-e2e-r1-redis` (detenidos al terminar).

## Notas de la ronda 4
- La primera corrida `--rojo` de los 5 specs de esta ronda salió con exit 1 por `auth.setup` (la base de los contenedores reiniciados estaba vacía): falso rojo por entorno; se migró con `--seed`, se encendió `denuncia-en-react` como hace el CI (ci.yml:725) y se repitió.
- Un bloque `--rojo` de Vitest quedó con exit 143: lo maté yo (un test mío colgaba al reportar un diff de nodos DOM); el siguiente rojo es el válido.
- Vitest completo: dos corridas con 1 fallo en `FotosDelHecho.test.tsx` («role alert», pasa sola en 2 s) con la máquina a carga 60; la tercera, 4290/4290.
- Pest final no se repitió: esta ronda no cambió PHP (9208 passed del bloque anterior sigue vigente). tsc y escáneres sí se repiten.

## Evidencia de la ronda 2 (arquitecto, 21:33)
- CLS /login: rojo sobre el árbol anterior a 004520cc en `verificacion.txt:30512-30515` (exit=1, CLS ≥ 0.1); verde sobre HEAD en `:30516-30519` (exit=0).
- Playwright de los 5 specs con el arreglo 86e77ede (denuncia sin reducedMotion): verde desde `verificacion.txt:31309`, corrido por el arquitecto después del commit. Corridas previas fallidas por entorno: contenedores detenidos, base tmpfs vacía (se migró con --seed y se encendió denuncia-en-react como ci.yml:715-724) y la sesión cacheada `e2e/.auth/reflow-operador.json` (20 min) invalidada al re-sembrar (reflow:116 redirigía a login; el CI parte sin ese archivo).
