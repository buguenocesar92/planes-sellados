# hefesto-cotizador: salud de CI integrada (PR #20, 2-dic)

- PR #20 https://github.com/buguenocesar92/hefesto-cotizador/pull/20 (bugfix/claude-ci-salud → develop), head d464d62. CI 7 pass + 2 skipping.
- Por qué integrado: cada arreglo dejaba rojo lo que corregían los otros (circular); se integraron por cherry-pick y la evidencia remota de cada carril es #20 con contención por patch-id.
- Carriles y veredicto (control manual OK en todos):
  - ci-salud-restos (MFA memo.route por Livewire 4.4.10 + seeder isDemoEnvironment con test del DatabaseSeeder completo): APROBADO (Codex).
  - ci-pins-condicionales (check-toolchain-pins omite piezas ausentes, falla cerrado con pieza presente y pin faltante/ilegible; stdout/stderr separados): 3 rondas; APROBADO sobre d464d62.
  - ci-paquete-privado → r2 (r1 invalidado por una comprobación de logs mal formulada por mí): COMPOSER_GH_TOKEN solo en ramas propias y dependabot, nunca forks; el token entra a grep por -f; política rechaza `composer config -g/--global` y secrets fuera de `env:`; tests con composer/jq falsos que validan el token exacto. APROBADO (Claude opus) sobre d464d62.
  - deps-audit (filament 5.12.2, symfony 8.1.12/13, league/csv 9.30, script de audit): código en #20. Su ronda 2 (test endurecido: cve/title, stderr separado, b9d68ff) entra por separado en un PR chico, acordado con el coordinador.
- Pendiente: merge de #20 (coordinador); PR chico de b9d68ff; cerrar #8, #12, #13, #17, #18 con explicación; portar detector endurecido a #19.
