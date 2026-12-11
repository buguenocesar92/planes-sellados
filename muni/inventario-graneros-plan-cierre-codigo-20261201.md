# Inventario Graneros: plan para terminar el código (1-dic)

Pedido de César, vía dev-ec, con prioridad 2 (seguridad va primero). Corre un carril pesado a la vez por
`carga-segura`, con al menos 8 GB disponibles y carga de 30 o menos, sin adelantarse a los carriles de seguridad
de dev-8b. Los roles: Opus arquitecto, MiniMax construye (sonnet headless como respaldo) y Codex revisa.

Las estimaciones son de reloj, con el Xeon sin congestión. Si la guarda de carga frena, se alargan.

| Orden | Carril | Alcance | Estado | Estimación |
|---|---|---|---|---|
| 1 | Fase 0 de despliegue (`bugfix/dev-68-fase0-despliegue`) | H1–H9 de despliegue, H10–H15 de exposición pública (MFA para todos, throttle, CSP y cookies, telemetría con token y límites, Redis y MariaDB sin puertos, Caddy público) y las tareas 10–11 del auditor (TRUSTED_PROXIES obligatorio, mitigación del runner, redacción de logs) | Construido; re-verificación en serie y revisión de Codex en curso | 1–2 h hasta el push; después, PR (lo abre dev-ec) y CI |
| 2 | #5 planilla DAF, ronda 2 | Escape reversible del apóstrofo, gatillos de ancho completo, negativos válidos y test con PhpSpreadsheet (hallazgos de Codex) | En construcción | 1–2 h, más el CI |
| 3 | #6 cabecera de la consola | Renombrar el spec a `accesibilidad-consola-foco-no-tapado.spec.ts` para que bloquee en el paso de accesibilidad del CI | Listo para hacer | 30 min, más el CI |
| 4 | Responsable de la sala en memoria | La ronda deja de guardar `responsable` en IndexedDB: queda en memoria de la sesión; tests vitest y e2e | Por planificar | 1 h, más el CI |
| 5 | Importador con fórmula real (PENDIENTE #21) | Una celda con fórmula de Excel se importa con su valor calculado o se rechaza con un error claro, nunca como el texto `=…` | Por planificar | 1–2 h, más el CI |
| 6 | Bitácora de la consola (PENDIENTE #17) | Fecha legible, textos en español en vez de `created` o `User #5`, columna «Detalle» visible en 390 px | Mío: dev-28 confirmó que no es de su carril | 1–2 h, más el CI |
| 7 | Subir muni-ui a 0.23.2 cuando la publique dev-5d | Trae el contraste del foco en la barra móvil y el RUN enmascarado en el listado ARCOP. Después se vuelven a medir en vivo | Depende de dev-5d | 30 min después del tag |
| 8 | Cierre | Suite completa sobre develop; PENDIENTE, CHANGELOG y README al día (rama `feature/docs-dev-68-…`) | Al final | 1 h |
| 9 | Despliegue público | `/security-review` del diff y de la superficie pública; César carga los secretos con sops; instancia en el VPS; release develop→main con AUTORIZAR_MAIN=1 | Plan en `inventario-graneros-primer-despliegue-plan.md` | Medio día, con César presente para los secretos |

Total del código, carriles 1–8: unas 8–11 h de reloj en serie.

## Lo que no es código y sigue esperando decisión (PENDIENTE)

#7 mapeo recinto→dirección (DAF), #10 Mobiliario frente a la hoja Listas (DAF), #11 si la PWA abre sin señal,
#12 tamaño del OCR, destino de traslado y quién cierra una auditoría, #13 firma del `.ps1`, #14 tema claro en
terreno, #16 acta PDF etiquetada (solo si se publica). Sin verificar y a cargo de César o la DAF: #18 la planilla
en Excel real y #19 la cámara en un teléfono físico.

## Supuesto que tiene que confirmar César

En «terminar #5 y #6» leo dos decisiones:
- **#5:** fusionar con el apóstrofo visible para la DAF (PENDIENTE #15).
- **#6:** fusionarlo aunque el subagente lo abrió esquivando el hook.

Si no es así, terminan el CI y quedan sin fusionar.
