# Bloqueo: Tareas 7 y 8 esperan a que #155 llegue a develop

## Qué pasa

La sección «Precondición sobre #155» del plan exige, antes de la Tarea 7, que el catálogo de
módulos de la fábrica F1 esté en la base de esta rama. La comprobación es:

```
git cat-file -e HEAD:schemas/catalogo-modulos/v1.json && git cat-file -e HEAD:schemas/catalogo-modulos/v1.schema.json
```

Y sale distinto de 0:

```
fatal: ruta 'schemas/catalogo-modulos/v1.json' no existe en 'HEAD'
```

Lo mismo en la base, `origin/develop` @ `a62d497a`:

```
git cat-file -e origin/develop:schemas/catalogo-modulos/v1.json
fatal: ruta 'schemas/catalogo-modulos/v1.json' no existe en 'origin/develop'
```

El PR #155 (rama `origin/feature/fabrica-f1-catalogo`, cabeza `976461c3`) sigue abierto y su
merge no ha llegado a `origin/develop`.

## Motivo exacto

Tareas 7–8 dependen de #155: leen `schemas/catalogo-modulos/v1.json` (ids, versiones y estados
de los módulos) y replican los patrones de `schemas/catalogo-modulos/v1.schema.json`. Sin esos
archivos en el árbol no hay qué validar ni contra qué comparar: el test de la Tarea 7 lee
`schemas/catalogo-modulos/v1.json` y el de la Tarea 8 compara contra él.

## Qué se hizo y qué no

- Tareas 1–6: hechas, con su verificación en verde y su commit local.
- Tareas 7–8: no hechas. El constructor **no** fusiona, no rebasea ni cherry-pickea #155 por su
  cuenta.

## Qué falta y quién lo hace

Rebase de `feature/pu-contratos` sobre `origin/develop` pendiente del orquestador, cuando #155
esté fusionado. Después de eso, las Tareas 7 y 8 se construyen sin cambios en el plan.
