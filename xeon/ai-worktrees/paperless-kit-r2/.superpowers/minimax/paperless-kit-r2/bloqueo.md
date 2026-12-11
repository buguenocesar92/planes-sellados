# Bloqueo paperless-kit-r2 — Tarea 6, paso 0 (2026-12-10)

El chequeo previo `echo previo; bash scripts/ensayo_sin_restos.sh` salió 1 (registrado en `verificacion.txt`):

```
previo
hefesto-archivo-ensayo-a_default
ERROR: quedaron restos del ensayo (arriba)
```

Inspección de solo lectura (`docker network inspect`):

- `hefesto-archivo-ensayo-a_default`: creada 2026-12-08 12:48:17 -03, 0 contenedores conectados,
  proyecto compose `hefesto-archivo-ensayo-a`, subred `10.253.61.0/24`.
- Fecha coincide con el trabajo de la rama vieja `feature/integracion-kit-8dic` (8-dic): probable resto de un ensayo
  cortado ahí (la `limpiar()` vieja bajaba los proyectos antes de borrar los Postgres sueltos, así que la red quedaba).
- `test ! -e "$HOME/.cache/hefesto-archivo-ensayos"` salió 0 (no hay corrida de la rama vieja en curso visible).

Según el plan: no se borró nada y el ensayo NO se corrió. Tareas 1-5 hechas y en verde; Tarea 6 y Tarea final
pendientes.

Para desbloquear (decisión del arquitecto/César, fuera del alcance del constructor):
`docker network rm hefesto-archivo-ensayo-a_default` si se confirma que no es de otra sesión viva; después repetir la
Tarea 6 desde el paso 0.

---
**Resuelto por el arquitecto (10-dic):** borró la red `hefesto-archivo-ensayo-a_default` (ver ESTADO.md).

# Bloqueo paperless-kit-r2 — Tarea 6, paso 1: falla el ensayo (2026-12-10, relanzamiento)

Paso 0 en verde (registrado): `echo previo; bash scripts/ensayo_sin_restos.sh` → 0 («sin restos del ensayo»);
`echo antes; test ! -e "$HOME/.cache/hefesto-archivo-ensayos"` → 0.

`bash scripts/ensayo_restauracion.sh "$HOME/.cache/hefesto-archivo-ensayos-r2"` → **exit=1** (registrado). La
instancia de origen levantó y quedó sana; falló al inyectar los datos sintéticos:

```
== inyectando datos sinteticos en la instancia de origen
Traceback (most recent call last):
  ...
  File "<string>", line 3, in <module>
  File ".../django/db/models/query.py", line 948, in get_or_create
  ...
django.core.exceptions.FieldError: Cannot resolve keyword 'slug' into field. Choices are: color, documents, id,
is_inbox_tag, is_insensitive, mailrule, match, matching_algorithm, name, owner, owner_id, tn_ancestors_count, ...

FALLO: no se pudieron crear los datos sinteticos
```

Causa: `scripts/ensayo_restauracion.sh:227` hace `Tag.objects.get_or_create(name='$ETIQUETA', slug='etiqueta-ensayo')`,
pero el modelo `Tag` de `paperlessngx/paperless-ngx:3.3.1` no tiene campo `slug`. Viene de `98e0ac9` (traído de
`3bb3ffc`); la Tarea 4 no lo tocó. Arreglo probable (decisión del arquitecto, re-plan): quitar `slug=...` de esa línea
(`Tag.objects.get_or_create(name='$ETIQUETA')`) y revisar si el resto del ensayo asume el slug al comprobar la etiqueta
restaurada.

Limpieza tras el fallo (registrada): `echo despues; test ! -e "$HOME/.cache/hefesto-archivo-ensayos"` → 0;
`bash scripts/ensayo_sin_restos.sh` → 0 («sin restos del ensayo»); `$HOME/.cache/hefesto-archivo-ensayos-r2` no
existe. El bloque de `verificar.sh` cerró con `fin` (no hizo falta limpieza de emergencia).

No se tocó código. Tarea final NO corrida (el plan manda PARAR).

Nota: la comprobación posterior (`ensayo_restauracion.sh:299`) busca la etiqueta solo por `name`; no depende del slug.
