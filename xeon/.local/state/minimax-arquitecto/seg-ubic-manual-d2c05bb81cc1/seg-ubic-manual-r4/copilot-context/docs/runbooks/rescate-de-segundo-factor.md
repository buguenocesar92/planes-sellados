# Rescate del segundo factor

Qué hacer cuando una persona perdió el teléfono (o la llave) con que confirma su ingreso y no puede
entrar. Hay dos caminos, y el que se usa depende de si queda otro administrador que pueda actuar.

## 1. Desde el panel: «Restablecer segundo factor» (lo normal)

**Cuándo:** hay **otro** administrador vigente con aplicación autenticadora propia (una passkey sola
no alcanza: la confirmación es su código TOTP) que puede entrar al panel. Es el caso de siempre: un funcionario o un administrador perdió su teléfono.

**Quién:** un administrador del sistema, desde su propia sesión. Nadie lo pide ni lo hace por chat:
la persona afectada lo pide por un canal en el que se la reconozca (en persona o por teléfono a un
número conocido), y quien restablece comprueba que es ella.

**Requisitos de quien actúa** (si falta uno, la acción no aparece):

- rol administrador y cuenta vigente;
- su sesión se verificó con aplicación autenticadora o passkey (con el código por correo no basta);
- tiene aplicación autenticadora registrada: su código vigente es la confirmación;
- no es su propia cuenta (para la propia, ver el camino 2 o pedírselo a otro administrador).

**Pasos:** Usuarios → la cuenta → «Restablecer segundo factor» (en la fila o en la ficha de
edición) → escribir el código de 6 dígitos de tu aplicación autenticadora y el motivo (sin correos
ni datos de personas: «perdió su teléfono el 28-11») → «Restablecer».

**Qué hace:**

- borra su aplicación autenticadora, sus passkeys, sus códigos de recuperación y sus equipos de
  confianza;
- cierra todas sus sesiones (web y tiempo real) y rota el «recordarme»;
- revoca **todos** sus tokens de la API (la app de terreno incluida) y sus llaves de huella de
  terreno: el teléfono perdido deja de operar en su siguiente petición;
- **no** cambia la contraseña: la persona entra con su contraseña de siempre, recibe un código por
  correo y, si es administradora con la regla del método fuerte encendida, el sistema la lleva a
  registrar uno antes de usar el panel;
- avisa por correo a la persona y a los demás administradores vigentes (quién, a quién, cuándo y el
  motivo).

**Si el teléfono fue ROBADO** (no sólo perdido): el restablecimiento no cambia la contraseña y
quien tiene el teléfono puede conocerla. Además de restablecer, en la misma ficha revocar el
teléfono de terreno («Revocar un teléfono») y rotar la contraseña de la cuenta.

**Motivo:** hasta 200 caracteres, sin correos, sin direcciones web (`http://`, `https://`, `www.`)
y sin `[ ] < >`: va a la auditoría y al correo de los administradores.

**Topes:** 3 intentos por hora por administrador (un código equivocado cuenta). Pasado el tope, el
panel lo dice y hay que esperar.

**Verificar en la auditoría:** Auditoría → registro de actividad, log `seguridad`, evento
`mfa.restablecido`: `causer` es quien actuó, `subject` la cuenta, y las propiedades llevan el motivo,
el `ip_hash` (nunca la IP en claro) y cuántos métodos y tokens se borraron.

## 2. Desde el servidor: `panel:codigo-de-rescate` (cuando no queda nadie)

**Cuándo:**

- no queda ningún otro administrador con aplicación autenticadora que pueda entrar al panel (el aviso «Pocos
  administradores pueden restablecer un segundo factor» del panel y la revisión «Administradores con
  método fuerte» de Salud del sistema lo anticipan);
- la cuenta afectada es la única administradora;
- el correo no sale (Graph caído) y nadie recibe el código.

**Quién:** el administrador de sistemas con acceso al VPS por la VPN/Tailscale (`ssh graneros`).
**Nunca** se pide ni se entrega por chat: ni el comando, ni la contraseña temporal, ni el código.

**Pasos:**

```bash
ssh graneros
cd <directorio del despliegue>
docker compose exec app php artisan panel:codigo-de-rescate <correo> --force
```

**Qué hace:** rota la contraseña a una temporal que muestra **una sola vez**, rota el «recordarme»,
corta todas las sesiones de la cuenta y muestra un código de un solo uso que vive 5 minutos
(`muni-mfa.rescate.vigencia_minutos`). **No borra los métodos**: la persona entra con la contraseña
temporal y ese código, y desde ahí cambia la contraseña y, si perdió el teléfono, quita el método
viejo y registra uno nuevo en «Métodos de verificación». Si después hay otro administrador, puede
usar el camino 1 para borrar los métodos perdidos.

Ambos datos se le entregan a la persona en persona o por teléfono a un número conocido.

**Verificar en la auditoría:** log `mfa`, evento `mfa.rescate_emitido` (sin la contraseña ni el
código).

## Después de cualquiera de los dos

- Confirmar con la persona que pudo entrar y registró un método nuevo.
- Si nadie pidió el restablecimiento (llega el correo sin que nadie lo esperara): revisar la
  actividad de la cuenta que actuó, cortarle las sesiones y rotarle la contraseña.
