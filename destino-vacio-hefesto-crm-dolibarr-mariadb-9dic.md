# hefesto-crm-dolibarr-mariadb — la puerta de «destino vacío» mira la base donde restaura (9-dic-2026)

**Repo:** `Hefesto-spa/hefesto-crm-dolibarr-mariadb` · **Rama:** `feature/minimax-integracion-grupo-a-dolibarr`
**Commit:** `fc826a8` · **Software:** Dolibarr 24.0.2 + MariaDB

> **Nada de push, PR ni merge**: este carril deja el trabajo local.

## 1. Qué era la puerta y qué le faltaba

La restauración comprueba, antes de escribir, que la base de destino **no tenga ninguna tabla**: si tuviera,
`pg`/`mariadb` dejaría el respaldo encima de datos que no son los del respaldo.

El código ya fallaba cerrado (si la cuenta no se podía hacer, abortaba con **5**), pero la cuenta **no iba atada
a la base donde se restaura**:

```python
# antes: el cliente se conectaba a la base por defecto del contenedor y filtraba
# por nombre; el nombre de la base estaba repetido en dos sitios distintos.
'-e "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema = \\"$MARIADB_DATABASE\\""'
```

El riesgo es de *deriva*: el filtro por nombre duplica el nombre de la base, y la restauración escribe en
`mariadb -u "$MARIADB_USER" "$MARIADB_DATABASE"`. Si esos dos sitios se apartan (un compose nuevo, una variable
renombrada, un overlay), **la puerta cuenta una base y la restauración escribe en otra**: deja pasar un destino
lleno de datos.

Ahora el cliente se conecta a la base de destino y cuenta las tablas de **esa** base:

```python
'MYSQL_PWD="$MARIADB_PASSWORD" mariadb -u "$MARIADB_USER" -N -B "$MARIADB_DATABASE" '
'-Nse "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema=DATABASE()"'
```

`DATABASE()` es la base a la que está conectado el cliente: la cuenta no puede apartarse de la base donde
escribe la restauración por construcción.

## 2. La prueba nueva y el bloque de ROJO

`tests/destino_vacio.bats` (nuevo, 7 casos) y el stub de Docker ampliado (`tests/stubs/docker`) para poder
simular tres cosas que antes no se podían: que la cuenta **no se pueda hacer**, que **no devuelva un número**, y
**qué base** está mirando la cuenta (`STUB_SQL_BASE`, `STUB_SQL_TABLAS_<BASE>`, `STUB_SQL_RC`,
`STUB_SQL_CMD_FILE`).

**ROJO comprobado** revirtiendo **solo** el cambio de producción (`git apply -R` sobre el diff de
`scripts/restore.py`) y volviendo a correr la suite:

```
1..7
not ok 1 la cuenta va atada a la base donde restaura
#   `[ "$output" -ge 1 ]' failed      <- la cuenta no usaba DATABASE()
ok 2 la puerta rechaza con 5 un destino que ya tiene tablas
ok 3 la puerta aborta con 5 si la cuenta de tablas no se puede hacer
ok 4 la puerta aborta con 5 si la cuenta de tablas no es un numero
ok 5 un respaldo sin firma se rechaza antes de mirar el destino
ok 6 la puerta decide por la base de destino, no por la base por defecto
ok 7 la puerta rechaza con 5 si la base de destino tiene tablas aunque la por defecto este vacia
```

Con el código anterior, la puerta **miraba otra base**: el caso 1 es el que lo detecta.

**VERDE** con el cambio aplicado: **7/7**.

## 3. La suite completa, en verde

```
bats tests/*.bats   ->   34 ok, 0 fallos
```

(22 de `backup_restore.bats`, 5 de `catalogo.bats` y los 7 nuevos de `destino_vacio.bats`. El
`ensayo_restauracion_real.sh` necesita Docker de verdad y no corre en esta suite.)

## 4. Los tres escáneres, en 0

| Escáner | Resultado |
|---|---|
| `red-team-fuzzer .` | **exit 0** — 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | **exit 0** — 0 ALTO, 0 MEDIO, 6 BAJO (preexistentes: `main` y `opciones_restore`) |
| `gitleaks detect --source . --no-banner --redact` | **exit 0** — 0 filtraciones |

## 5. Commit local

```
fc826a8 fix(respaldo): la puerta de destino vacio mira la base donde restaura
```

Mensaje en español, con el porqué, **sin atribución a IA**. Nada de push, PR ni merge.

## 6. Lo que este carril NO toca

- `scripts/respaldo_contrato.py` y `scripts/respaldo_firma.py` (el carril de la firma los edita: la parte de la
  firma no se ha tocado aquí).
- La receta de despliegue, el compose y los secretos.
