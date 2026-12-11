# Auditoría ecosistema-obsidian (1-dic-2026)
Rama y commit auditados: `origin/main` @ `5142ea4` (worktree `~/ai-worktrees/auditoria-20261201/ecosistema-obsidian`) · Stack: Python 3.11+ + PyYAML, unidad systemd de usuario, CI en GitHub Actions · Qué hace: genera notas Markdown de arquitectura (stack, modelos, recursos Filament, conteo de rutas, grafo de codebase-memory) de los repos listados en `~/Dev/mani.yaml` y de `~/Dev/kraftdo/` dentro de una bóveda Obsidian · Toca: auth no · cobro no · datos personales no (solo metadatos de código)
Alcance leído: `catalog.py`, `generator.py`, `graph.py` (llamada a subprocess), `detectors.py` (qué archivos lee de cada repo), `cli.py` vía grep, `systemd/*`, `.github/workflows/ci.yml`, README; barrido de secretos en todo el historial (34 commits) · No se leyó: `notes.py` completo (solo el render de la descripción), tests.

Superficie de ataque: mínima. Herramienta local, sin red ni puertos; las entradas son `mani.yaml` y archivos de repos propios (`composer.json`, `package.json`, `pyproject.toml`, README, nombres de archivo). No lee `.env` ni ejecuta git en los repos ajenos.

## Hallazgos

### [BAJA] EO-1 La bóveda generada mezcla las tres entidades (Graneros, MuniKit, KraftDo)
- Categoría: seguridad (separación de entidades / proceso)
- Dónde: `ecosistema_obsidian/generator.py:14` (`ENTITY_BY_TAG` con `muni`, `munikit`, `kraftdo`) y `generator.py:36-57` (todo bajo un mismo `Generado/`)
- Vector: no hay atacante; la regla de César es no mezclar entidades. Esta herramienta escribe en una sola bóveda las descripciones, modelos, recursos y rutas de los repos municipales, de muni-kit/Codelco y de Hefesto. Si esa bóveda se sincroniza o se comparte con una cuenta de una entidad, arrastra metadatos de las otras. Además usa el nombre «KraftDo», retirado. Según la memoria, `scaffold obsidian:sync` la reemplazó y excluye muni-kit.
- Test que lo reproduce (pytest):
  ```python
  def test_munikit_no_entra_al_vault(tmp_path):
      catalogo = [Project("x", tmp_path, ["munikit"])]
      assert entity_folder_for(catalogo[0]) is None  # hoy devuelve "MuniKit"
  ```
- Arreglo sugerido: si sigue en uso, quitar `munikit` del mapa y renombrar KraftDo → Hefesto; si ya la reemplazó `obsidian:sync`, desactivar el timer y archivar el repo.

### [BAJA] EO-2 `project.name` de `mani.yaml` se usa como nombre de archivo sin sanear
- Categoría: seguridad
- Dónde: `catalog.py:30-33` (nombre tal cual del YAML) → `generator.py:50` (`entity_dir / f"{project.name}.md"`)
- Vector: quien edite `~/Dev/mani.yaml` (solo el usuario local) con una clave `../../algo` hace que la herramienta escriba fuera de `Generado/`. Exige escribir en el home de César: es endurecimiento.
- Test que lo reproduce (pytest):
  ```python
  def test_nombre_con_puntos_no_escapa(tmp_path):
      p = Project("../../fuera", tmp_path, ["kraftdo"])
      write_vault(tmp_path / "vault", [p], {p.name: RepoFacts(kind="generic", name=p.name)}, datetime.now(timezone.utc))
      assert not (tmp_path / "fuera.md").exists()  # hoy se crea
  ```
- Arreglo sugerido: descartar (o sanear con `Path(name).name`) los nombres con separadores o `..` en `load_mani_catalog`.

### [BAJA] EO-3 CI en runner hosted de GitHub con acciones sin fijar por SHA
- Categoría: seguridad (cadena de suministro)
- Dónde: `.github/workflows/ci.yml` (`runs-on: ubuntu-latest`, `actions/checkout@v7`, `actions/setup-python@v6`)
- Vector: un tag movido en una acción de terceros ejecuta código en el CI. Impacto bajo (`permissions: contents: read`, sin secretos). Además contradice la política vigente de llevar el CI al Xeon.
- Test que lo reproduce: `grep -E 'uses: [^@]+@v[0-9]+$' .github/workflows/ci.yml` devuelve líneas (hoy 2).
- Arreglo sugerido: fijar por SHA y pasar al runner del Xeon (o deshabilitar si el repo se archiva).

## Por confirmar
- Rendimiento: `graph.py:101-108` llama a `codebase-memory-mcp` en serie, un repo tras otro, con `timeout=120`. Con ~140 repos y el binario colgado, la corrida diaria podría tardar horas. No se midió.
- `systemd/ecosistema-obsidian.service` apunta a `%h/Dev/ecosistema-obsidian`, pero el checkout está en `~/Dev/personal/ecosistema-obsidian`: según su propio README, el timer fallaría en silencio. Saber si el timer sigue activo.

## Lo que está bien (breve)
- Sin secretos en árbol ni historial.
- `subprocess.run` con lista de argumentos, sin `shell=True`, con timeout y payload JSON serializado (`graph.py:101-108`); sin `eval`, `pickle` ni `yaml.load` inseguro (`yaml.safe_load` en `catalog.py:28`).
- Lista de exclusión dura para repos de secretos (`catalog.py:12-17`); el detector no lee `.env`, solo manifiestos, README y nombres de archivo.
- `rmtree` acotado a `<vault>/Generado` (`generator.py:32-35`), documentado en el README.
