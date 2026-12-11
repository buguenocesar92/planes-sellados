# Plan: la venta revalida el día de la jornada guardada (venta-puestos, 2026-10-29)

## Diagnóstico
Verificación adversarial del slug `s1s2-residuales-2026-10-29` (aprobado): `app/firestore.rules:121-128` (`esFechaDeLaJornada`) no aplica `enElDia` (`:142-144`) al documento `config/dia` guardado. Un `config/dia` escrito con las reglas anteriores (con `hasta` a +25 h) sigue autorizando ventas hasta vencer (caso Y5 de `/tmp/claude-1000/-home-cesar-Dev/09acec04-772c-4e99-8bc1-27a0f4c55a2c/scratchpad/adv-venta/adv2.rules.test.js`; reutilízalo).

## Tarea 1 (PROVISIONAL): revalidar la jornada guardada
- Test primero (rojo): sembrar con `withSecurityRulesDisabled` un `config/dia` con `hasta` a +25 h de `desde` → la venta falla; jornada válida del día → la venta pasa; suite de reglas completa en verde.
- Regla: `esFechaDeLaJornada` exige además que el documento guardado cumpla la misma condición de día que su escritura (`desde` y `hasta - 1s` en el día `fecha` con ambos desfases). Reutiliza la función, sin duplicar lógica.
- Documentar en `docs/hardening-2026-10-27.md`: tras desplegar estas reglas, una jornada abierta con las reglas viejas deja de autorizar ventas si no cumple el día; reabrirla desde el panel.

## Tarea 2: verificación
Suite de reglas completa (emulador en 8396 con copia de `firebase.test.json` si 8380 está ocupado; nunca 8181), `npm run test:unit`, `npm run build`. `verificacion.txt` con `tee -a` y `echo "EXIT=$?"`. Commit `git commit --only`, en español, PROVISIONAL, sin atribución a IA.

## Fuera de alcance
Limpiar documentos legados en producción (requiere Admin SDK y autorización), publicar.

PLAN_LISTO
