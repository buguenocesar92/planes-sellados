# Anexo del arquitecto (3-dic)

- Aclaración del plan: donde dice «que `output().errorOutput()` no contenga `not up to date`», se refiere a que
  `$r->output().$r->errorOutput()` no contenga ese texto, con `$r` el resultado de `Process::…->run([...])`.
- Prohibido Docker (no hay `## Docker permitido`) y prohibido push: el push lo hace el arquitecto.
