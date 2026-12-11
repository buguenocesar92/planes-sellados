# PROPUESTA (pendiente de César; NO es parte del anexo hasta que la confirme)
Reemplaza «la llave offline de César» del anexo de la prueba por una TERCERA identidad age dedicada, `prueba-retiro`.
- Volcado de retiro (carril tenant-volcado-retiro): la clave age por tenant (`tenants/<id>.age.key.age`) se cifra para
  `llavero.destinatarios` (llave maestra offline + segunda copia) MÁS la pública de `prueba-retiro`, en un archivo
  aparte `retiro.destinatarios-prueba` (una sola línea `age1…`), usado SOLO por el volcado de retiro, nunca por
  `recuperacion/` ni por sops. Test: `.sops.yaml` y la regla de `recuperacion/` no contienen esa pública; el volcado sí.
- La prueba mensual en el VPS desechable recibe por stdin la privada de `prueba-retiro`, nunca la maestra. Test: el
  script rechaza una identidad cuya pública esté en `llavero.destinatarios` (sale 3, `identidad_maestra_no_permitida`).
- Runbook (César, en persona, una vez):
    age-keygen -o /media/<USB-PRUEBA>/hefesto-prueba-retiro.age-identity   # medio distinto del de la llave maestra
    age-keygen -y /media/<USB-PRUEBA>/hefesto-prueba-retiro.age-identity > retiro.destinatarios-prueba
    git add retiro.destinatarios-prueba && git commit -m "retiro: pública de la identidad de prueba"
  Re-envolver las claves por tenant existentes: `make retiro-reenvolver` (lo agrega el carril; requiere la llave maestra,
  corre en el equipo de César, nunca en nube).
- Alcance de una filtración de `prueba-retiro`: solo volcados de tenants dados de baja; nunca recuperación general.
