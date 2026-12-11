Revisé el plan contra `docs/INSTALACION.md`, `tests/test_odoo_conf_seguro.py`, `compose/docker-compose.yaml` y `verificar.sh`. No encontré nada que bloquee: el plan corrige la ventana en la que se podía entrar con `admin`/`admin`, y sus verificaciones se cumplen sobre el código real.

**Lo que comprobé:**
- **Bloques a reemplazar.** Los textos de §1 paso 5 (`docs/INSTALACION.md:40-42`) y §2 paso 4 (`docs/INSTALACION.md:73-78`) coinciden letra por letra con el archivo. La línea de inserción `self.assertIn("id -un", texto)` existe en `tests/test_odoo_conf_seguro.py:232`.
- **"Ran 22 tests" es correcto.** El archivo tiene 6 + 8 + 7 + 1 tests (`PlantillaConf`, `ComposeOdoo`, `Renderizador`, `Documentacion`). Los `subTest` no cambian esa cuenta.
- **La fase en rojo es real.** `` "`admin` / `admin`" `` está hoy en `docs/INSTALACION.md:73`, así que la primera aserción nueva falla. El único fallo es el de `Documentacion`, lo que da `FAILED (failures=1)`. La lógica `! {…}` con `--rojo` encaja con `verificar.sh:181-185`: con `--rojo` el script sale 0 solo si el comando falló.
- **El `grep -c … -eq 6` es exacto.** Las seis líneas que lo cumplen son las nuevas: dos con `getpass.getpass(`, una con `base.user_admin`, una con `env.cr.commit()`, la de `Repite` y una con `vacío`. Hoy ninguna línea del archivo cumple esos patrones.
- **La aserción de orden funciona.** Después del cambio, `distribuidora.<base>:8069` ya no aparece en §1 ni en la tabla de variables (ahí solo está `distribuidora.<base>`). Su primera aparición pasa a ser §2 paso 5, después de `getpass`. La aserción que ya existía en la línea 224 y `"\n5. Domain del servicio `odoo`"` (línea 241) siguen cumpliéndose.
- **Sin dominio no hay ruta pública.** El compose no tiene `labels` de Traefik ni `ports` (`compose/docker-compose.yaml:19-37`). Con el dominio vacío en Coolify, Odoo no queda publicado.
- **`odoo shell`.** Revierte la transacción al salir, así que el `env.cr.commit()` explícito hace falta. Con `stop=True` no levanta el servidor HTTP. El `-c /tmp/odoo.conf` y las credenciales por variable de entorno siguen el mismo patrón del paso 3, que ya está en el runbook.
- **Referencias del runbook.** §4 sigue apuntando a «§2 paso 4» (`docs/INSTALACION.md:110`), y ese paso sigue siendo el que fija la clave.

**Tres mejoras opcionales; ninguna cambia el resultado:**
1. En `plan.md:97`, la frase «Las dos líneas siguientes, que no cambian, son (…) no cambian.» está redactada al revés y repite «no cambian». Mejor: «Las dos líneas siguientes (`` `ADMIN_PASSWD requerido` o el log… `` y `` menos de 32 caracteres`, corrige… ``) quedan igual.» El bloque a reemplazar es explícito, así que el implementador no se va a confundir.
2. La comprobación de largo y de coincidencia usa `assert`. Si el proceso corriera con `-O` o con `PYTHONOPTIMIZE`, el `assert` se saltaría sin aviso. La imagen oficial `odoo:19.0` no define esa variable, así que hoy no hay riesgo. Si se quiere cubrir, el `assert` se puede reemplazar por `(len(p) >= 16 and p == getpass.getpass("Repite: ")) or sys.exit("no coinciden o es corta")`, con `import sys` y ajustando la aserción del test a ese texto. No puede ser un `if`, porque en una sola línea con `;` da error de sintaxis.
3. `--db_password "$POSTGRES_PASSWORD"` deja la clave de Postgres visible en `ps` dentro del contenedor mientras el comando corre. Ya pasaba en el paso 3 y queda fuera de este alcance.

CRITICA: SIN_OBJECIONES
