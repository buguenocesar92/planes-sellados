# seguridad-graneros: anonimizar-codigos (2026-11-27)

- Rama: bugfix/claude-anonimizar-codigos-consulta-20261127 (desde 046fbc9c), HEAD 869fffbb, sin push.
- Bug (Ley 21.719): Persona::anonimizar() no borraba los codigos de consulta; con folio + codigo /consultar seguia mostrando el caso del vecino anonimizado.
- Arreglo: borra los codigos de sus incidentes (withTrashed) antes del update, todo en DB::transaction, igual que AnonimizarDenunciantes.
- Commits: b5f08841 (tests rojos), cb062be6 (fix), 869fffbb (CHANGELOG).
- Verificacion: Pest del area + DocumentacionAlDiaTest verdes, PHPStan OK, Pint OK, red-team-fuzzer y universal-pattern-detector sin hallazgos.
- Revision: Claude Opus, ronda 1, VEREDICTO: APROBADO (final).
- Pendiente fuera de alcance: anonimizar() no redondea latitud/longitud del afectado (el comando si); direccion sin decidir.
