César, 29-nov noche (vía dev-ec). Entidad: PERSONAL. Arquitecto Fable 5.2. EMPIEZA SOLO con carga < 30 y >= 8 GB libres.
1. Bug del hook strix-guard: en 22 pushes no interactivos (script ~/bin/publicar-ramas-hefesto, `git push -u origin
   refs/heads/X:refs/heads/X` bajo nice/ionice) el pre-push dijo «strix-guard: no se pudo leer la lista de refs del push;
   no se declara limpio» y bloqueó. Repos: infra-contabo (8), hefesto-scaffold (5), arcop-open-gen-auditor (2),
   lead-finder (2), acceso, arcop-panel, candados, shared, pos. Log: ~/Dev/reports/personal/publicar-ramas-hefesto-
   20261129.log(.detalle). Reproduce con un test bats y corrígelo en el strix-guard canónico (~/Dev/scripts/strix-guard),
   sin rebajar el control (fallar cerrado sigue siendo correcto si de verdad no hay refs). Ojo con el pin sha256 del
   strix-guard en cada repo (memoria strix-guard-pin-desactualizado): si cambia el hash, propágalo.
2. 12 pushes de hefesto-scaffold bloqueados por «secretos detectados»: el archivo de detalle se sobrescribe y solo quedó
   la última pasada. Vuelve a escanear cada rama pendiente (gitleaks sobre su rango contra origin), clasifica cada
   hallazgo sin imprimir valores (falso positivo → allowlist por huella con justificación; real → avisar a César, no
   publicar). Haz que el detalle no se sobrescriba (un archivo por rama).
3. Con 1 y 2 resueltos, vuelve a correr ~/bin/publicar-ramas-hefesto (solo repos privados) y reporta ok/falla/salta.
   Ramas tmp/, respaldo/, chore/, h4/, limpio/ las bloquea la política del Xeon a propósito: no las renombres para
   publicarlas; lista cuáles parecen trabajo real para que César decida.
Nunca --no-verify ni HUMAN_OVERRIDE. Avance en ~/Dev/reports/personal/avance-20261129.md y aviso a dev-ec.
