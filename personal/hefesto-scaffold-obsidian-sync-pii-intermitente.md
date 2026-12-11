# hefesto-scaffold — obsidian-sync-pii-intermitente (PR #275), 10-dic

Causa: no era el reloj. El temporal de los tests llevaba 12 hex al azar; con un 9 y ocho dígitos seguidos, la línea
`repo_local:` (línea 6 de la nota) se leía como móvil chileno (~0,15 % por temporal). El detector no se tocó: helper
`sufijoTemporalSinDigitos()` en tests/Generador/Nucleo/ayudas.php y los 8 temporales de ObsidianSync* lo usan.
ObsidianSyncTemporalesTest caracteriza la causa. Revisión Opus: APROBADO. CI verde.
