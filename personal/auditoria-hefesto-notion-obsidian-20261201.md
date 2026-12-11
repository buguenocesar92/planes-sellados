# Auditoría notion-obsidian (1-dic-2026)
Rama y commit auditados: `origin/main` @ `187fc89` (worktree `~/ai-worktrees/auditoria-20261201/notion-obsidian`) · Stack: Python 3 + requests + PyYAML, unidad systemd de usuario · Qué hace: sincroniza en un solo sentido las páginas de Notion compartidas con una integración hacia una carpeta de la bóveda Obsidian, descargando adjuntos · Toca: auth (token de integración Notion) sí · cobro no · datos personales: indirectamente (copia lo que haya en las páginas de Notion compartidas)
Alcance leído: `client.py`, `sync.py`, `cli.py`, `markdown.py` (saneo de nombres, adjuntos, enlaces), `systemd/*`, README; barrido de secretos en todo el historial (6 commits) · No se leyó: tests, resto del render de bloques de `markdown.py`.

Superficie de ataque: pequeña. Herramienta local sin puertos abiertos; la única entrada no confiable es el contenido de Notion (títulos, URLs de bloques), que llega de la propia cuenta.

## Hallazgos

### [BAJA] NO-1 El manifiesto local decide qué archivo se borra (ruta absoluta o con `..`)
- Categoría: seguridad
- Dónde: `notion_obsidian/sync.py:180-184` (borrado por renombre) y `sync.py:116-117`; el manifiesto se lee sin validar en `sync.py:251-259`
- Vector: quien pueda escribir en `<salida>/.notion-sync.json` (la bóveda, que puede estar sincronizada con otro equipo o servicio) pone `"ruta": "/home/cesar/otra/nota.md"` o `"../../x.md"`; `self.salida / previa["ruta"]` descarta `salida` con una ruta absoluta y el proceso borra ese archivo si sus primeras 40 líneas empiezan con `---` y contienen `origen: notion`. Impacto acotado por esa marca, pero es escritura fuera de la carpeta de salida.
- Test que lo reproduce (pytest):
  ```python
  def test_manifiesto_no_borra_fuera_de_salida(tmp_path):
      fuera = tmp_path / "fuera.md"; fuera.write_text("---\norigen: notion\n---\n")
      salida = tmp_path / "Notion"; salida.mkdir()
      (salida / ".notion-sync.json").write_text(json.dumps({"paginas": {"p1": {"ruta": str(fuera), "editado": "x"}}}))
      cliente = ClienteFalso(paginas=[pagina("p1", "Nueva", editado="y")])
      Sincronizador(cliente, salida, log=lambda m: None).correr()
      assert fuera.exists()  # hoy falla: se borra
  ```
- Arreglo sugerido: resolver la ruta y exigir `destino.resolve().is_relative_to(salida.resolve())` antes de `unlink()` o de contarla como huérfana.

### [BAJA] NO-2 Timer cada 20 s: búsqueda completa y reescritura de los índices de bases en cada corrida
- Categoría: rendimiento
- Dónde: `systemd/notion-obsidian.timer` (`OnUnitActiveSec=20s`); `sync.py:176-177` (solo `tipo == "page"` puede saltarse, las notas de base se re-renderizan siempre); `sync.py:127-132` (`/search` + una query por base en cada corrida)
- Vector: no es un ataque. ~4 300 corridas al día, cada una con `/search` paginado y una consulta por base, y escritura en disco de cada nota índice aunque no cambie (ruido en cualquier sincronizador o git de la bóveda). Con muchas bases se acerca al límite de 3 req/s de Notion y el 429 se paga con esperas.
- Test que lo reproduce (pytest):
  ```python
  def test_base_sin_cambios_no_se_reescribe(tmp_path):
      cliente = ClienteFalso(bases=[base("b1", editado="t")], filas={"b1": []})
      s = lambda: Sincronizador(cliente, tmp_path, log=lambda m: None).correr()
      s(); r = s()
      assert r.escritas == 0  # hoy 1: el índice de la base se reescribe siempre
  ```
- Arreglo sugerido: comparar el contenido renderizado antes de escribir (o un hash de sellos de filas) y subir el intervalo a 1–5 min.

## Por confirmar
- `systemd/notion-obsidian.service` apunta a `%h/Dev/notion-obsidian/.venv/...` y el checkout vive en `~/Dev/personal/notion-obsidian`: si no hay enlace, el timer no corre (operativo, no seguridad). Igual el README apunta a `~/Dev/obsidian-vault-ecosistema/` y la bóveda actual es `~/ObsidianVaultEcosistema/`.
- `client.py:44`: `float(Retry-After)` revienta con `ValueError` si Notion manda una fecha HTTP en vez de segundos; la corrida termina en «ERROR fatal». Notion hoy manda segundos.
- Datos personales: lo que se comparta con la integración se copia en claro a la bóveda (y a donde se sincronice la bóveda). Riesgo de proceso (Ley 21.719, minimización), no de código: conviene que el README lo advierta.

## Lo que está bien (breve)
- Sin secretos en árbol ni historial. Token pedido con `getpass`, validado y guardado con `chmod 600`; aviso si el archivo es legible por otros; el token nunca se imprime ni va a logs (`cli.py:20-56`).
- Sin SSRF: el host de la API está fijo (`client.py:10`); las URLs `external` no se descargan, solo se enlazan (`markdown.py:296-298`); las de tipo `file` se bajan sin cabecera de autorización y con tope de 50 MB (`client.py:88-110`).
- Sin path traversal desde Notion: `nombre_archivo` reemplaza `/` y `\` y recorta puntos (`markdown.py:45-51`); el nombre del adjunto sale de `Path(...).name` con prefijo del id de bloque (`markdown.py:303-305`).
- Frontmatter con `yaml.safe_dump`; las notas ajenas a Notion quedan protegidas salvo `--forzar` (`sync.py:185-188`). Sin `subprocess`, `eval` ni `pickle`.
