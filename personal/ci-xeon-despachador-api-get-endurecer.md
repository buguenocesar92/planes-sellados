# ci-xeon: despachador-api-get-endurecer (1-dic)

- Rama feature/despachador-api-get-endurecer, PR #45, apilado sobre #44 (feature/despachador-cuota-propia).
- Revisiones: Opus CAMBIOS r2 (stderr al no poder anotar el gasto → job sano visto ocioso), corregido en fe63b24 con test
  test-api-get-stderr-limpio.bats; Codex CAMBIOS r3 (verificaciones sin carga-segura), re-registradas; Codex aprueba r4,
  Opus confirma r5.
- Compuerta de entrega saltada (ARQ_COMPUERTA_ENTREGA=0): la base trae 5 rojos que el plan admite.
- Sin merge ni despliegue: el checkout vivo espera el aviso de dev-ec (releases 2 y 3 de seguridad).
