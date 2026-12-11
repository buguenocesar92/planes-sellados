# Bloqueo en la Tarea 1: dos tests de aceptación se contradicen

## Estado
- Código de la Tarea 1 completo y SIN COMMIT (queda en el árbol de trabajo). La Tarea 2 no se empezó.
- Pest del área: 1 test en rojo (exit 1). Los demás pasan (460 aserciones; los «warnings» son el aviso de phpdotenv).
- PHPStan: `[OK] No errors`. Pint `--test`: PASS, 9 archivos (antes corrigió estilo en el correo y el modelo).
- Los bloques reales están en `verificacion.txt`; el último bloque de Pest de la tarea 1 está en rojo.

## Motivo
En `tests/Feature/Reportes/ReintentoDelReporteDiarioTest.php` (texto exacto del plan), dos tests parten del mismo
estado y reintentan a la misma hora, pero esperan lo contrario:

| Test | Entrega de alcaldía antes de reintentar | Reintento | Espera |
|---|---|---|---|
| «quien ya recibió el reporte no lo recibe de nuevo…» | `pendiente`, `updated_at` 07:00 (la reclamó el comando a mano) | 08:30 | `[]` |
| «un correo encolado sin noticias por más de una hora…» | `pendiente`, `updated_at` 07:00 | 08:30 | `[alcaldia]` |

El reloj está fijo a las 07:00 por `travelTo` en `beforeEach`, así que el comando a mano del primer test deja
`updated_at` a las 07:00. A las 08:30 van 90 minutos, y el contrato (`MINUTOS_SIN_NOTICIAS = 60`) obliga a reclamarla.
El primer test falla con: «el correo de alcaldía ya está en la cola: el reintento no lo duplica».

Lo único distinto en la fila es `intentos` (2 contra 1). Decidir con ese campo sería una regla que el plan no define,
y no la implementé.

## Comprobación hecha
En una copia desechable del test (ya borrada, no está en `verificacion.txt` ni en git) cambié SÓLO la hora del
reintento del primer test, de `2026-11-24 08:30:00` a `2026-11-24 07:30:00`: pasan los 13 tests (70 aserciones).

## Decisión que falta (arquitecto)
- **A (recomendada):** en el test «quien ya recibió…», usar `reintentoA('2026-11-24 07:30:00')`. No cambia ninguna
  aserción ni el contrato, y el escenario queda igual a lo que dice su mensaje (el correo recién encolado). Como el
  cron es `30 8-23`, esa hora sólo existe en el test; la ventana de 60 min ya la cubre el otro test.
- **B:** si un reenvío hecho a mano no debe reclamarse a los 90 minutos, hay que cambiar el contrato de `reclamar()`
  y definir la regla nueva.

Dato para decidir: con el contrato actual, un trabajo que siga en la cola más de 60 minutos se vuelve a encolar.
`send()` descarta el segundo si el primero ya quedó `enviado`, pero no protege dos envíos simultáneos.

## Para retomar con A
1. Cambiar esa hora, correr el comando de Pest de la Tarea 1 y hacer el commit con `git commit --only` sobre las 9
   rutas de `git status` (los archivos nuevos necesitan antes `git add -- <rutas>`).
2. Seguir con la Tarea 2.

## Otros ajustes, para la revisión
- **Arnés del test** (permitido por el plan; va explicado en el commit): `MailManager` deja en caché el mailer con la
  cola que tenía al resolverse (`MailManager.php:153`), así que un segundo `Queue::fake()` no recibía nada. Agregué el
  helper `reintentoColaNueva()` (`Queue::fake()` + `Mail::forgetMailers()`) con su `use`, y reemplaza los 5
  `Queue::fake()`. Las aserciones no cambian.
- **Comando `reportes:diario-jefatura`:** el reclamo va dentro del `try` para soltar el candado también si falla.
  `marcarFallido()` sólo corre si el destinatario llegó a reclamarse, para no degradar una entrega en vuelo.
- **`failed()`:** primero suelta el candado y escribe el log, y después marca la base. Si la base no responde, el
  fallo ya quedó registrado.
