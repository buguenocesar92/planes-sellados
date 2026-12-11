# Reporte: integ-antispam-rspamd

Commits (locales, sin push): 40433b9 (T1), 87a271e + ce46324 (T2), 79d12ae (T3), 2ae55f2 (T4).

- T1: tests/receta.bats; el kit ya cumplía. Verificación registrada, exit 0.
- T2: tests/ensayo-restauracion.sh (Redis real + archivos). Registrada exit 0 con seeded_keys=1,
  keys_after_flush=0, restored_keys=1, restored_files=2 (rspamd-data redis-data). Defecto real del
  contrato corregido (opción a): *.key (DKIM) y id_rsa se cifran con age (--age-recipient/AGE_RECIPIENT),
  sin excepciones a `_secret`; `crear` valida el tar antes del manifiesto. VALIDACION.txt creado.
  Nota: el script usa ~/.cache si /tmp no tiene inodos libres (tmpfs lleno el 6-dic).
- T3: catalogo.yaml completado sin tocar claves previas; Redis 8 marcado NO VERIFICADO
  (LICENCIAS.md del kit dice BSD, error pendiente de corregir, fuera de este plan).
- T4: ci.yml solo añade shellcheck/bash -n de tests/*.sh. DESVIACIÓN: añadí `age python3-yaml` al apt-get
  porque los tests nuevos los necesitan y sin ellos la CI queda en rojo. gitleaks exit 0, sin .gitleaks.toml.

Evidencia NO registrada en verificacion.txt (ver bloqueo.md: bloque abierto por un corte del arnés):
- ensayo tras el fix (ce46324), directo: exit=0, mismas 4 líneas.
- `bats tests/` completo (8+1 ok), py_compile, shellcheck, gitleaks: exit 0.
- red-team-fuzzer . → exit 0 (0 alto, 0 medio); universal-pattern-detector --with-semgrep . → exit 0.

Pendiente reportado: no existe script de producción que lleve volúmenes → staging (lo hace el ensayo);
backup-rspamd.sh/restore-rspamd.sh usan otro formato. Documentado en deploy/README.md.

## Revisión 1
- Corregido: VALIDACION.txt sin la ruta absoluta del host (commit docs(respaldo)).
- Sin cambio, por mandato del plan (correcciones 1 y 2): .env.example conserva valores no secretos; el ensayo informa claves Redis, no filas.
- No resoluble por mí: registro en verificacion.txt de T3/T4/escáneres (bloque abierto, ver bloqueo.md). Corridos directo, todos exit 0, tras el último commit.
