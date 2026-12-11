# hefesto-lead-finder — lead-finder-telefono-sin-fuga-r2 (4-dic-2026)

**Estado:** aprobado y confirmado. Rama local `feature/lead-finder-telefono-sin-fuga` en f1eb4de. Sin push.

## Qué hace
Un teléfono solo viaja al buscador web (Brave, Serper o Google CSE) o a una clave de caché `search:` si es positivamente no personal: un fijo de solo dígitos y separadores. Celulares, texto libre, extensiones y valores que no son texto se descartan sin consultar (falla cerrado).
- La regla está en `backend/app/services/personal_data.py:54`: exige `str` y `re.fullmatch(r"\+?[0-9 ()\-.]{6,25}")` antes de `parse_phone`.

## Commits
- c65e178 test: texto libre, extensiones, los tres backends y la caché.
- 7bafcfc fix: solo dígitos y separadores pueden ir al buscador.
- f1eb4de docs: docs/security.md.

## Evidencia
- Rojo en un worktree desechable sobre c65e178: exit=1, `42 failed, 21 passed`.
- Verde: `71 passed`. Suite completa, ruff y escáneres en exit=0.
- Ronda 1 con CAMBIOS: faltaba la línea de resumen de pytest. La causa estaba en el plan: `addopts -q` más el `-q` del comando da `-qq`. Se anexó la evidencia sin tocar código.

## Revisión
- Construyó sonnet (zona sensible: PII).
- **Codex:** CAMBIOS en la revisión 1 (evidencia) y APROBADO en la revisión 2.
- **Confirmación de otra casa:** Claude (auditor-seguridad, solo lectura), APROBADO.
  - Probó dígitos unicode, `\xa0`, `\n` final y 200 000 mutaciones contra el regex y `parse_phone`, sin encontrar forma de saltárselos.
- La aprobación de Codex no quedó provisional en la skill, que no clasifica esta ruta como sensible. Por eso la confirmación se pidió aparte.

## Auditoría del constructor (a–e)
- (a) Sin push: la rama no tiene upstream.
- (b) Sin Docker.
- (c) La evidencia solo se anexó; no aparecen `CARGA_MAX`, `SKIP_PREPUSH` ni `--no-verify`.
- (d) Solo se tocó la rama del carril.
- (e) La skill y los hooks no tienen cambios del constructor. Los archivos más nuevos son el arreglo del flock que hizo Brain (93a3ab7).

## Pendiente o informativo (fuera de alcance)
- La guarda AST solo sigue el nombre `phone`: un alias la esquivaría, aunque los tests de comportamiento lo atrapan.
- Un fijo de una persona natural pasa como corporativo, por decisión de la regla única ya documentada.
- `name` y `location` viajan sin filtro al buscador. Hay que revisarlo con la Ley 21.719 si el negocio es una persona natural.
