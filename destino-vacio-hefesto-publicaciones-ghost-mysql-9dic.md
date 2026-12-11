# hefesto-publicaciones-ghost-mysql — la puerta de «destino vacío» falla cerrada (9-dic-2026)

**Repo:** `Hefesto-spa/hefesto-publicaciones-ghost-mysql` · **Rama:** `coolify`
**Commits:** `e62e7ff` (puerta) · `d4e6d92` (escáner de secretos) · **Software:** Ghost + MySQL 8

> **Nada de push, PR ni merge**: este carril deja el trabajo local.

## 1. Qué era la puerta y qué le faltaba

La restauración comprueba, antes de escribir, que la base de destino **no tenga ninguna tabla**. El código
anterior:

```python
count = dc("exec", "-T", "db", "sh", "-ec",
           'MYSQL_PWD="$MYSQL_PASSWORD" exec mysql -u"$MYSQL_USER" "$MYSQL_DATABASE" '
           '-Nse "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema=DATABASE()"',
           capture_output=True, text=True).stdout.strip()
if count != "0":
    raise RespaldoError("La base del destino no esta vacia; no se sobrescribe", 5)
```

Dos fallos:

1. **La puerta no fallaba cerrada.** `dc` corría con `check=True`: si la consulta fallaba (contenedor caído,
   base inexistente, permisos), la excepción se escapaba tal cual —un `CalledProcessError` con el stderr crudo—
   en vez de abortar con el **código 5** de la puerta. Y una respuesta **vacía** (la consulta sin número) caía en
   `count != "0"` y se reportaba como *"la base no está vacía"*: el mensaje decíamos una cosa y la causa era otra.
2. La cuenta no tenía forma de **degradar a «0 tablas»**: nunca, pero tampoco lo decía el código.

Ahora la cuenta se hace con `check=False` y se decide a mano:

```python
proc = dc("exec", "-T", "db", "sh", "-ec",
          'MYSQL_PWD="$MYSQL_PASSWORD" exec mysql -u"$MYSQL_USER" "$MYSQL_DATABASE" '
          '-Nse "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema=DATABASE()"',
          capture_output=True, text=True, check=False)
if proc.returncode != 0:
    raise RespaldoError("No se pudo leer el numero de tablas de la base del destino: " + ..., 5)
salida = (proc.stdout or "").strip()
if not salida.isdigit():
    raise RespaldoError("La base del destino no devolvio un numero de tablas", 5)
if int(salida) != 0:
    raise RespaldoError("La base del destino ya tiene " + salida + " tablas: ...", 5)
```

La cuenta **sigue atada** a la base donde escribe la restauración: el cliente se conecta a `"$MYSQL_DATABASE"`
y cuenta las tablas de esa misma base (`DATABASE()`), no las de la base por defecto del contenedor.

## 2. La prueba nueva y el bloque de ROJO

`tests/destino_vacio.bats` (nuevo, 7 casos) y el stub de Docker ampliado (`tests/stubs/docker`): ahora el stub
puede simular que la cuenta **falla** (`STUB_SQL_RC`), que **no devuelve un número** (`STUB_SQL_OUT`), **qué base**
mira la cuenta (`STUB_SQL_BASE`, `STUB_SQL_TABLAS_<BASE>`) y **dejar por escrito** los comandos ejecutados
(`STUB_SQL_CMD_FILE`).

**ROJO comprobado** revirtiendo **solo** el cambio de producción (`git apply -R` sobre el diff de
`scripts/restore.py`) y volviendo a correr la suite:

```
1..7
ok 1 la cuenta va atada a la base donde restaura
ok 2 la puerta rechaza con 5 un destino que ya tiene tablas
not ok 3 la puerta aborta con 5 si la cuenta de tablas no se puede hacer
#   `[ "$status" -eq 5 ]' failed      <- el error se escapaba como excepcion
not ok 4 la puerta aborta con 5 si la cuenta de tablas no es un numero
#   `[[ "$output" != *"no esta vacia"* ]]' failed   <- se reportaba como "no esta vacia"
ok 5 un respaldo sin firma se rechaza antes de mirar el destino
ok 6 la puerta decide por la base de destino, no por la base por defecto
ok 7 la puerta rechaza con 5 si la base de destino tiene tablas aunque la por defecto este vacia
```

Con el código anterior, **una cuenta que fallaba no bloqueaba con el código de la puerta**: se escapaba como
excepción y una respuesta sin número se anunciaba como «la base no está vacía».

**VERDE** con el cambio aplicado: **7/7**.

## 3. La suite completa, en verde

```
bats tests/*.bats   ->   28 ok, 0 fallos
```

(21 de `backup_restore.bats` y los 7 nuevos de `destino_vacio.bats`.)

## 4. Los tres escáneres, en 0

| Escáner | Resultado |
|---|---|
| `red-team-fuzzer .` | **exit 0** — 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | **exit 0** — 0 ALTO, 0 MEDIO, 5 BAJO (preexistentes: `main` y el módulo común) |
| `gitleaks detect --source . --no-banner --redact` | **exit 0** — 0 filtraciones (con la 8.30.1 del host y con la 8.18.4 fijada en CI) |

El `gitleaks` salía con **exit 1** antes de este carril, y no era por una filtración: `.gitleaks.toml` declaraba
la lista en las dos formas (`[allowlist]` y `[[allowlists]]`) y gitleaks 8.19+ **rechaza de plano** un archivo con
las dos — el escáner no llegaba ni a arrancar, así que el escaneo de secretos **no se estaba haciendo**. Se deja
solo la forma de mapa, que leen igual la 8.18.4 de CI y las 8.19+ (comprobado con las dos versiones).

## 5. Commits locales

```
e62e7ff fix(respaldo): la puerta de destino vacio falla cerrada
d4e6d92 fix(ci): el escaner de secretos no llegaba a correr
```

Mensajes en español, con el porqué, **sin atribución a IA**. Nada de push, PR ni merge.

## 6. Lo que este carril NO toca

- `scripts/respaldo_contrato.py` y `scripts/respaldo_firma.py` (el carril de la firma los edita: la parte de la
  firma no se ha tocado aquí).
- La receta de despliegue, el compose y los secretos.
