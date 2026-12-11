# Hefesto: pruebas faltantes (resumen, 1-dic)

La spec completa está en `~/ai-worktrees/hefesto-spec-pruebas-faltantes/docs/superpowers/specs/2026-12-01-pruebas-faltantes-design.md`,
rama `feature/docs-spec-pruebas-faltantes-20261201` de hefesto-scaffold. El commit es local, sin push.
La spec corresponde a la orden de expansión §3b. Todo se hizo leyendo el código: no se corrió ninguna suite (pausa de
carga). La única ejecución fue `pest --help`, por `carga-segura`.

## Lo que la orden suponía y no es así
- **La API headless no usa Sanctum.** Usa un token propio, `HeadlessApiToken`, con el middleware
  `EnsureVpnOrTunnelAccess`.
- **El cobro no está en el núcleo.**
  - Las suscripciones viven en los workflows n8n de `mvp/hefesto-bundle` y en el SQL de `hefesto-registro`. El
    bundle está en la rama `bugfix/strix-*`.
  - La caja está en `hefesto-pos` y los topes de IA en `hefesto-portal`.
  - El núcleo solo aporta la aritmética: IVA, venta y caja.
- **El núcleo no usa `hefesto-laravel-mfa` ni `hefesto-laravel-acceso`.** Tiene su propio MFA, más débil.
- **Los clientes siguen en Coolify.** Las islas rootless alojan solo los proyectos propios de Hefesto.

## Los 5 huecos de mayor riesgo
1. **Mora 30–60.** No está implementada y hoy se cobra el período impago (`b-cobranza.json:618`). Además, el servicio
   se borra el día 31.
2. **MFA del núcleo.**
   - El código queda en claro en la base.
   - La marca de verificación no está atada a la cuenta.
   - La sesión no se regenera al verificar.
3. **Monto o moneda manipulados en Flow.** La lógica existe (`01-flow-procesar.json:209`), pero ningún test la cubre.
4. **Step-up.** No hay implementación real ni ventana de tiempo, y el perfil deja cambiar el correo sin verificarlo.
5. **Aislamiento entre islas.** Solo se prueba el renderizado, no la ejecución: nada comprueba que la isla A no llegue
   a la base o al Redis de la B. Los tenants en Coolify no tienen ninguna prueba de aislamiento.

También quedan documentados:
- La API con token no tiene `throttle`.
- El POS redondea con coma flotante y no tiene paridad con los vectores del núcleo.
- Las firmas comparten vectores copiados a mano entre lenguajes.
- La deriva de tipos TS no se prueba en las PR.
- Ningún E2E recorre un pago ni el MFA real.

## Mutación
Se elige **Pest mutate**, no Infection:
- Ya está instalado (Pest 4.7.8, plugin 4.0.1) y `make mutacion` existe.
- Las opciones se confirmaron con `pest --help`.

El alcance es `packages/hefesto-php` (Chile, Crypto, StateMachine, Declarativo) más los middleware de autenticación.
La línea base se fija con trinquete, y Chile y Crypto apuntan a ≥ 90 %. El trabajo corre semanal en el Xeon.

## CI (diciembre, 2.000 minutos de GitHub)
- **Por PR:** Pest de contrato, MFA y step-up (+1–2 min); bats de cobro solo cuando cambian workflows o migraciones;
  paridad del POS.
- **De noche en el Xeon:** Playwright de cobro y de MFA, y la mutación (semanal).
- **En el servidor, por timer:** aislamiento de islas.

Si todo corriera en GitHub serían unos 700 minutos. Con el Xeon, solo las PR gastan minutos de GitHub.

## Carriles, en orden
1. cobro-flow-contrato
2. mfa-nucleo-endurecer
3. cobro-mora-30-60
4. api-headless-matriz-token
5. stepup-ventana-y-perfil
6. islas-aislamiento-vivo
7. islas-secretos-unicos
8. pos-paridad-nucleo
9. mutacion-nucleo
10. tope-ia-concurrencia
11. e2e-mfa-nucleo
12. e2e-cobro-portal
13. api-openapi-conformidad
14. contrato-vectores-firma
15. islas-caddy-enrutamiento
16. coolify-tenants-aislamiento
17. sso-oidc-contrato
18. tipos-ts-en-pr
19. cotizador-deriva-rutas

Pueden ir en paralelo los carriles 1, 2, 4, 6, 8, 10 y 14.

## Decisiones para César
1. **Mora después del día 60.** ¿Qué pasa con quien paga después del día 60? Además, hay que alinear la spec de cobro,
   que hoy dice día 10/30.
2. **Prorrateo al subir de plan.** ¿Se prorratea o no?
3. **MFA del núcleo.** ¿Se corrige el MFA propio o se adopta el paquete?
4. **API headless.** ¿Sigue con el token propio o pasa a Sanctum?
5. **Clientes en Coolify.** ¿Se prueba su aislamiento ahí o se migran a islas?
6. **Rama del cobro.** ¿Cuál es la canónica y desplegada: `bundle` o `pos` (`strix-*`)?
7. **Segundo factor.** ¿Entran TOTP o passkeys en el alcance?
