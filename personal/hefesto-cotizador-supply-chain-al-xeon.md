# hefesto-cotizador — supply-chain-al-xeon (23-nov-2026)

- Rama `bugfix/supply-chain-al-xeon` desde origin/develop → PR #11 a develop (borrador hasta CI verde).
- Cambio: los jobs de firma/attestation de `supply-chain.yml` usan la expresión RUNNER_CI de los demás jobs; `check-workflow-policy.sh` rechaza runs-on hospedados fijos; test `tests/Feature/PoliticaDeRunnersTest.php`.
- Construyó MiniMax; revisión: VEREDICTO APROBADO (claude opus, ronda 1): /tmp/ai-worktrees/hefesto-cotizador-supply-chain-al-xeon/.superpowers/minimax/supply-chain-al-xeon/revision-1.md
- Los jobs provenance/cosign sólo corren en push a main (provenance además sólo si el repo es público; hoy privado → se omite): el PR no los ejecuta.
