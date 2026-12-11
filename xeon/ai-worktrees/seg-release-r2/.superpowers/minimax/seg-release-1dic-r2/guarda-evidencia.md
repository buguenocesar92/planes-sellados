# Evidencia de la guarda de árbol limpio en las tandas anteriores

Las tandas del 3-dic se corrieron con _planes/release-r2-tareas.sh. El script comprueba la guarda (git diff --quiet, diff --cached --quiet y sin archivos no rastreados) y SALE sin verificar si falla, pero la imprimía en su propia salida en vez de en verificacion.txt. Salida literal de la tanda 1-5,7-12,14-17:
```
comandos en el plan: 17
guarda: árbol limpio
prerrequisito 6: imagen de tests presente
prerrequisito 7: composer.lock igual al de seg-android-runner
== [1] 1dic-r2 2 'test -f tests/Feature/PestEnSerieSegunElRunnerTest.php && grep -q "runner.environment == .github-ho
== [2] 1dic-r2 1 'test "$(composer install --dry-run --no-interaction --no-progress 2>&1 | grep -c "Nothing to instal
== [3] 1dic-r2 1 '~/bin/carga-segura seg-rel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /h
== [4] 1dic-r2 2 '~/bin/carga-segura seg-rel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /h
== [5] 1dic-r2 3 '~/bin/carga-segura seg-rel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /h
== [7] 1dic-r2 4 'node -e "const e=require(\"./tools/ci/npm-audit-excepciones.json\");process.exit(e.some(x=>/tar/i.t
== [8] 1dic-r2 4 'node -e "const p=require(\"./package-lock.json\").packages;const t=Object.entries(p).filter(([k])=>
== [9] 1dic-r2 4 'npm audit --json > /home/cesar/ai-worktrees/_planes/tmp-seg-rel-r2-audit.json; node tools/ci/audita
== [10] 1dic-r2 4 'node --test tests/js/auditar-npm.test.js'
# fail 0
== [11] 1dic-r2 4 'composer validate --no-check-publish --no-check-all'
== [12] 1dic-r2 4 'php8.4 /home/cesar/ai-worktrees/seg-release-r2/.superpowers/minimax/seg-release-1dic-r2/composer-or
== [14] 1dic-r2 final 'bash /home/cesar/ai-worktrees/seg-release-r2/.superpowers/minimax/seg-release-1dic-r2/rutas-den
== [15] 1dic-r2 final 'actionlint -ignore SC2012 -ignore SC2016 -ignore SC2221 -ignore SC2222 -ignore "label \"municip
== [16] 1dic-r2 final 'red-team-fuzzer .'
== [17] 1dic-r2 final 'universal-pattern-detector --with-semgrep --base 5b9a819a .'
guarda final: árbol limpio

[exited with code 0]
```

Desde el 4-dic la guarda se registra en verificacion.txt con verificar.sh (comando literal del plan, punto 4) antes de cada tanda: ver la última tanda (6 y 13).
guarda() { git diff --quiet && git diff --cached --quiet && test -z "$(git ls-files --others --exclude-standard)"; }
guarda && echo "guarda: árbol limpio" || { echo "guarda: ÁRBOL SUCIO, no se verifica"; git status --short | head; exit 1; }
