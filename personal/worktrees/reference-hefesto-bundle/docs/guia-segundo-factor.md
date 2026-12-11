# Guía de segundo factor (2FA) por sistema

Insumo de la pantalla «Mis sistemas» del portal. Solo dice lo que se comprobó; lo demás se marca así. Fecha de la
consulta: 2026-10-04.

**Honestidad sobre las pruebas:** la comprobación a mano contra un tenant levantado (T0.2 del plan) no se pudo hacer
desde el entorno donde se escribió esta guía (sin acceso a Docker). Cada sección dice «NO probado en contenedor» y cita la
fuente oficial leída. Cuando se levante el tenant de prueba, se cambia esa línea por `probado con <imagen>:<tag>`. Odoo ya se probó así el
2026-10-04 (su sección lo dice); WordPress y Chatwoot siguen sin probar.

## WordPress

- Versión: `wordpress:7.1.3-php8.3-apache` (la fijada en `plantilla/compose.base.yml`; desde el 2026-10-21 trae
  PHP 8.3.36, que es la versión parcheada de CVE-2026-109618/109619 — la 7.1.2-fixada se quedó en 8.3.35).
- Estado: NO probado en contenedor.
- Lo que trae: el núcleo de WordPress no trae segundo factor propio; la documentación oficial lo resuelve con plugins
  (https://developer.wordpress.org/advanced-administration/security/mfa/).
- Lo que implica aquí: la plantilla fija `DISALLOW_FILE_MODS=true` (el cliente no instala plugins), así que el cliente
  no puede activarse un plugin de 2FA por su cuenta. Mientras Hefesto no incluya uno en el pack, WordPress no trae 2FA
  disponible para el cliente: la guía de la pantalla no debe prometerlo.
- Qué sí decirle al cliente: usar un gestor de contraseñas y una contraseña larga; la sesión caduca sola (`sesion_horas`
  del plan).

## Odoo

- Versión: `odoo:19.0-20260926` (la fijada en `plantilla/compose.base.yml`).
- Estado: probado con odoo:19.0-20260926 (2026-10-04, `tests/vivo/odoo-json2.sh`: tenant desechable con el bootstrap real).
- Lo que trae: el módulo `auth_totp` («Two-Factor Authentication (TOTP)», licencia LGPL-3, depende solo de `web`) está en
  el código de Community de la rama 19.0
  (https://github.com/odoo/odoo/blob/19.0/addons/auth_totp/__manifest__.py). Funciona con aplicaciones de
  autenticación (código de 6 dígitos).
- Comprobado en vivo: el bootstrap lo deja instalado (`auth_totp` es `auto_install`, no hace falta listarlo en
  `odoo-modulos.py`), y un usuario lo activa él mismo: la acción «activar 2FA» de su perfil pide la contraseña
  (comprobación de identidad), muestra el secreto/QR y pide un código de 6 dígitos; desde ahí entrar con la contraseña
  lleva a la pantalla del código y con el código entra. La sesión web del admin sale con la duración de `sesion_horas`
  (cookie de 12 h con el plan de prueba). Con 2FA activo, las integraciones siguen entrando con API key (JSON-2).
- NO VERIFICADO: los rótulos exactos de la pantalla en español (se probó por las mismas llamadas que hace el cliente web,
  sin navegador ni traducción `es_CL` cargada).

## Chatwoot

- Versión: instalación compartida de Hefesto (decisión 3-1); sin imagen fijada en este bundle (la versión la
  fija el repositorio de infraestructura; no consultada).
- Estado: NO probado en contenedor.
- Lo que trae: el código de la rama `develop` de Chatwoot incluye MFA por usuario (API de perfil con activar, verificar
  con código y desactivar; códigos de respaldo)
  (`app/controllers/api/v1/profile/mfa_controller.rb`). NO VERIFICADO que exista en la versión desplegada ni que esté
  habilitado en la instalación compartida.
