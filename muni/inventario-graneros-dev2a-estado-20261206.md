# inventario-graneros: estado del carril dev-2a (6-dic, pausa hasta el 10-dic)

## Hecho y en producción (release #32, merge 12c0217, desplegado 4-dic)
- #18 CI rápido · #29 super admins + cuentas desactivables (migración `desactivada_en` aplicada con respaldo previo) · #30 portada con muni-ui · #31 shared 1.27.3.
- Verificado: `/up` 200, `migrate:status` sin pendientes, shared v1.27.3, contenedores healthy. `APLICAR_MIGRACIONES` de vuelta en `false`.
- Super admins: 4 creadas, 1 desactivada (la anterior). Claves en `secretos-graneros/inventario/admin-inicial.enc.env` (PR #52, fusionado).
- Correo por Microsoft Graph: `correo:probar` en prod OK (permiso concedido, vence en 615 días); envío de prueba a soporte@ sin error. Falta confirmar recepción en la bandeja.

## Pendiente (desde el 10-dic)
- laravel-muni-ui 0.24: requiere publicar laravel-muni-mfa con `|| ^0.24` (lo publica César); luego bump + hash del kit en `RepositoriosDeComposerTest`.
- Extraer hero, pasos y rejilla de la portada a laravel-muni-ui (orden de CEREBRO, ahora que la portada está en producción).
- Observaciones menores de la revisión de la portada: `package-lock.json` name `inv-landing` → `deps-al-dia`; `.ai/rules/sitio-publico.md:47` dice foco de 2 px (ahora 3).
- Carril purga/PropagaSupresion (prioridad 2 de inventario).
- Ola Graneros: control-acceso #189 y licencias #183 (regenerar lock excluyendo majors), plataforma (#133 cinco Dockerfiles, #142 conflicto, par polars #136/#137, PR nuevo de shared), credenciales #100.
- Pausados por la decisión del 6-dic: instrumentos formales de ciberseguridad, atencionvecino #190; port del fix #396 a discapacidad (pedido de dev-ac).
- Limpieza: worktrees `inv-super-admins-rojo`, `inv-ci-rapido-r6`, `inv-landing`, `inv-landing-r3`, `inv-shared-1273` (todas sus ramas ya están fusionadas).
