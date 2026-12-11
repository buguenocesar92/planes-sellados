# seguridad-graneros: «Desvincular funcionario» (2026-11-17)

Rama `feature/claude-roles-y-patrullero-20261117` en el worktree `/tmp/ai-worktrees/seguridad-roles-y-patrullero`.
**No despliega y no publica**: el plan deja el push, el PR y la aplicación de la migración en producción
fuera de alcance. La revisión del arquitecto sigue pendiente.

## Qué se hizo y por qué

Una sola acción para cuando una persona deja la municipalidad: la cuenta queda **inhabilitada sin
borrarse**, sin roles, sin permisos directos, sin tokens, con las sesiones cerradas y la contraseña
rotada. «Reincorporar» quita la inhabilitación y **no devuelve nada** (ni roles, ni tokens, ni
contraseña): los roles se asignan a mano, a la vista.

La pieza que sostiene todo lo demás es `users.desvinculado_en` (timestamp nullable; null = vigente)
y **un punto único** —`App\Support\Acceso\SoloCuentasVigentes`— que deja la cuenta fuera de *toda*
autenticación: el proveedor de usuarios (ingreso web, ingreso del panel, sesiones abiertas, segundo
factor, passkey y recuperación de contraseña) y los tokens de Sanctum. La tercera consulta que no
pasa por el proveedor —la emisión del token de la app de terreno— filtra con el mismo criterio
(`User::vigentes()`). La cuenta no se borra y **no lleva global scope**: auditoría, incidentes,
turnos y procedimientos siguen resolviendo su nombre. Ninguna puerta dice que la cuenta existe: la
respuesta es la misma que para un correo sin cuenta.

Lo demás: el permiso `desvincular_user` (existe, ningún rol lo recibe, el administrador lo tiene por
el `Gate::before` de Shield y la acción exige además el rol), el «último administrador» contado entre
las cuentas vigentes, la dotación de turnos sin cuentas desvinculadas, y en Usuarios las dos
acciones (fila y ficha), la columna «Estado» con texto e icono, el filtro por estado y el candado de
servidor que impide asignar roles a una cuenta desvinculada.

El turno abierto donde la persona figure **no se cierra**: la acción lo avisa, muestra el móvil y
pide confirmar; lo cierra la central. Cerrarlo desde ahí saltaría el odómetro, los incidentes en
curso y el traspaso.

## Evidencia verificada el 17-11-2026

| Corrida (comandos del plan, en orden) | exit |
|---|---|
| Suite Pest A–I + Unit (`tests/Unit tests/Feature/[A-I]*`) | **0** — 305 pruebas, 34 229 aserciones |
| Suite Pest J–Z (`tests/Feature/[J-Z]*`) | **0** — 9 854 aserciones |
| PHPStan nivel 8 (repo entero) | **0** — `[OK] No errors` |
| Pint (repo entero) | **0** — `{"tool":"pint","result":"passed"}` |
| `red-team-fuzzer --base 0b6211c3` | **0** — 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep --base 0b6211c3` | **0** — 0 ALTO, 0 MEDIO, 17 BAJO |
| Árbol limpio | **0** |

Cada comando quedó registrado con su **código de salida real** en
`.superpowers/minimax/desvincular-funcionario/verificacion.txt`. La compuerta de entrega
(`comprobar-entrega.sh`: plan + evidencia + rutas cambiadas + rutas sin commitear) sale **0**.

Commits (uno por tarea, más dos `test:` de candados que la suite completa descubrió):

`22530676` · `0fa713a3` · `9cc2e1b6` · `60a10dfc` · `4717abb3` · `ee36003b`

## Pendientes y riesgos

- **Falta el despliegue.** Al desplegar: aplicar `docs/migraciones/2026-11-18-desvinculado-en.sql.txt`
  **antes** de desplegar el código (sin la columna, el proveedor de usuarios falla en cada
  autenticación) y volver a sembrar los roles para crear el permiso `desvincular_user`.
- **La revisión del arquitecto sigue pendiente** (esta ronda resolvió el único motivo que la
  compuerta mecánica había dado: dos verificaciones interrumpidas, ya cerradas y con la suite
  entera re-corrida en verde).
- Los 17 hallazgos BAJO del detector de patrones no se tocaron: cada ajuste propuesto es un patrón
  de diseño y el plan evaluó expresamente que esta solución **no** amerita uno.
- La supresión de datos personales **no** se toca: la cuenta queda con sus datos, y la supresión
  sigue por el flujo ARCOP (Ley 21.719), que es otro acto con su propia base de licitud.
