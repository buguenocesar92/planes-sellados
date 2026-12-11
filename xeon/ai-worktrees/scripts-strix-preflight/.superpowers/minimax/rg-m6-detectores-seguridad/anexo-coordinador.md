# Anexo del coordinador para la ronda 2 (corrección de revision-1.md)

Corrige EXACTAMENTE los dos ítems de revision-1.md. Nada más (el blindaje GIT_NO_LAZY_FETCH / versión de git va en otro frente).

## Ítem 1 — explicar los totales (evidencia ya reproducida por el arquitecto)
- `ordenia`: NO es caída. `/home/cesar/Dev/ordenia` no es un repo git (`git rev-parse` falla) y solo contiene `.next/`
  (salida de build). El principal (sin git, `alcance: todo (sin git)`) analiza 6 archivos dentro de `.next/`;
  el secundario excluye `.next` por `IGNORAR_DIRS`. `python3 ./pattern-detector.py --json /home/cesar/Dev/ordenia` → exit 0.
  Ejecútalo tú y registra la salida y el exit con `tee -a`, más esta explicación.
- `seguridad-graneros` (694 vs 651) y `web-graneros` (145 vs 144): averigua por tipo y archivo qué explica la
  diferencia (p. ej. HARDCODED_COUPLING en tests, IGNORAR_DIRS vs EXCLUIR_RUTAS) y anótalo en verificacion.txt
  con los conteos por tipo de cada detector. Si alguna diferencia es una DECISIÓN distinta sobre el mismo
  archivo/línea en un tipo comparado, es un defecto: corrígelo.

## Ítem 2 — submódulos en el modo diff (reproducido por el arquitecto)
Repro: filtro `clean` en `.git/modules/sub/config` + `*.py filter=malo` en `.git/modules/sub/info/attributes` +
`sub/s.py` modificado → `universal-pattern-detector --json --base HEAD <repo>` lo EJECUTA; `--todo` y el secundario no;
`git diff ... --ignore-submodules=all` con el entorno del detector no lo ejecuta.
Cambio: en `seleccionar()` añade `"--ignore-submodules=all"` justo después de `"--no-textconv"` en la llamada a
`_git(repo, "diff", ...)`, con el comentario: los submódulos traen su propia config con filtros que `_entorno_git`
no enumera, y su contenido nunca se analiza (gitlinks).
Test (añádelo a tests/test_detectores_seguridad.py antes de `if __name__`, primero en ROJO):

```python
class TestGitNoEjecutaFiltrosDeSubmodulos(BaseRepoTemporal):
    """S1b: un filtro clean declarado en la config de un SUBMÓDULO no se ejecuta en el modo diff."""

    def setUp(self):
        super().setUp()
        self.env["GIT_ALLOW_PROTOCOL"] = "file"
        sub = self.raiz / "origen-sub"
        sub.mkdir()
        for args in (("init", "-q"), ("add", "-A"), ("commit", "-q", "--no-verify", "-m", "s")):
            if args[0] == "add":
                (sub / "s.py").write_text("x = 1\n", encoding="utf-8")
            subprocess.run(["git", "-C", str(sub), "-c", "user.name=p", "-c", "user.email=p@e.invalid", *args],
                           capture_output=True, env=self.env, check=True)
        self.iniciar_git()
        self.escribir("app/a.py", PY_SEIS_PARAMETROS)
        self.commit()
        self.git("-c", "protocol.file.allow=always", "submodule", "-q", "add", str(sub), "sub")
        self.git("commit", "-q", "--no-verify", "-m", "sub")
        modulo = self.base / ".git" / "modules" / "sub"
        (modulo / "info").mkdir(exist_ok=True)
        (modulo / "info" / "attributes").write_text("*.py filter=malo\n", encoding="utf-8")
        self.marcador = self.raiz / "PWNED_submodulo"
        subprocess.run(["git", "--git-dir", str(modulo), "config", "filter.malo.clean",
                        f"touch {shlex.quote(str(self.marcador))}; cat"], capture_output=True, env=self.env, check=True)
        (self.base / "sub" / "s.py").write_text("x = 2\n", encoding="utf-8")

    def test_control_positivo_git_diff_sin_ignorar_submodulos_si_ejecuta(self):
        subprocess.run(["git", "-C", str(self.base), "diff", "--name-only", "HEAD"],
                       capture_output=True, env=self.env)
        self.assertTrue(self.marcador.exists(),
                        "el repo de prueba no ejercita el filtro del submódulo: el test no detectaría la regresión")

    def test_principal_diff_con_base(self):
        self.principal("--base", "HEAD", str(self.base))
        self.assertFalse(self.marcador.exists(), "principal --base HEAD ejecutó el filtro del submódulo")

    def test_principal_diff_base_por_defecto(self):
        self.principal(str(self.base))
        self.assertFalse(self.marcador.exists(), "principal (diff) ejecutó el filtro del submódulo")

    def test_secundario(self):
        self.secundario(str(self.base))
        self.assertFalse(self.marcador.exists(), "secundario ejecutó el filtro del submódulo")
```
Verificación: el test nuevo (rojo y verde), la suite completa (233 OK, skipped=1) y `git status --short -- api-exports` vacío,
todo con `tee -a` a verificacion.txt. Commit: `git commit --only -m "security(detectores): el diff ignora submódulos (sus filtros no se ejecutan)" -- universal-pattern-detector tests/test_detectores_seguridad.py`
