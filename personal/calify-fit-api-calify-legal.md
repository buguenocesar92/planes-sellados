# calify-fit-api — calify-legal (6-dic-2026)

- PR #67 → develop, cabeza 75fd170; ci-github.sh rc=0 (10/10 verdes).
- Términos y privacidad versionados e inmutables (triggers pgsql/mariadb), /legal/* público solo lectura (también en el rol api y sin firma en el gateway), aprobación del responsable desde el panel con traza, legal:verificar diario.
- Construyó sonnet; revisó Opus (zona sensible): APROBADO en ronda 3. Plan sellado sin la crítica 13 por decisión de dev-8e.
- Verificación local: 2095 passed pgsql, 50 legales en MariaDB, PHPStan 8, Pint, red-team-fuzzer y universal-pattern-detector en 0. UI: axe sin serios/críticos tras corregir contraste de la insignia y nombres de tablas.
- Pendiente César: revisar los [REVISAR CÉSAR] de los borradores, publicar y aprobar la v1 desde el panel en producción. Caché de 5 min tras aprobar.
