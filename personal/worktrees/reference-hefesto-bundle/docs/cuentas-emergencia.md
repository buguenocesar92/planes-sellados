# Cuentas de emergencia (break-glass) de WordPress y Odoo

Insumo del prompt 7, Fase 0 (spec §2.6). Cada tenant tiene una cuenta administradora local en WordPress y otra en Odoo,
creadas por el bootstrap (`scripts/bootstrap/wp.sh` y `odoo.sh`). Sirven para entrar cuando el acceso normal falla
(contraseña perdida del cliente, sistema bloqueado) y, si algún día se activa el SSO (Fase 1), cuando el proveedor de
identidad esté caído. No se usan para el trabajo diario.

## Dónde están las credenciales

- Archivo: `tenants/<CLIENT_ID>/secretos.sops.env`, cifrado con **sops** y la clave **age** de Hefesto (decisión B1/C9:
  SOPS + age; la clave privada vive en Vaultwarden, nunca en el repositorio).
- Las contraseñas las genera n8n en el alta y llegan al bootstrap por stdin; nunca por argumentos, entorno ni logs.
- NO VERIFICADO: el nombre exacto de las variables de las dos cuentas dentro del archivo; confirmarlo al cifrar el
  primer `secretos.env` real y anotarlo aquí.

## Quién puede descifrarlas

Solo quien tenga la clave privada age de Hefesto (hoy, César). Para leer una:

```bash
sops decrypt tenants/<CLIENT_ID>/secretos.sops.env
```

Se descifra a pantalla en una terminal propia; no se redirige a un archivo ni se pega en chats, tickets ni correos.

## Cómo se usa

1. Anotar **antes** de entrar el motivo en `audit_log` del registro (tabla `registry.audit_log`): `actor_type = 'admin'`,
   `actor_ref` con quién entra, `tenant_id`/`client_id` del tenant, `action = 'breakglass.used'`, `subject_type` el sistema
   (`wordpress` u `odoo`) y el motivo en `before_state` (texto corto, sin datos personales ni contraseñas).
2. Descifrar la credencial del sistema que corresponde (comando de arriba) y entrar por la URL del tenant
   (`/wp-login.php` en WordPress; el inicio de sesión de Odoo en `erp-<slug>`).
3. Hacer solo lo necesario y cerrar sesión. La sesión caduca sola según `sesion_horas` del plan (WordPress y Odoo).
4. Anotar el cierre en `audit_log` (`breakglass.closed`).

Todo uso deja constancia en `audit_log`; un uso sin fila previa es una incidencia de seguridad.

## Rotación posterior (obligatoria)

Después de **cada** uso, la contraseña de esa cuenta se rota: n8n genera una nueva, el bootstrap la fija otra vez (la
entrada `admin_password` de `wp.sh` y `odoo.sh` reaplica la contraseña de la cuenta existente), se vuelve a cifrar
`secretos.sops.env` con `sops` y se anota `breakglass.rotated` en `audit_log`. Además se rota ante cualquier sospecha de
filtración y según el calendario del tenant.

## Lo que no hace este runbook

No crea cuentas nuevas ni da acceso al cliente. Un cliente que perdió su contraseña usa el flujo normal de recuperación;
la cuenta de emergencia es de Hefesto.
