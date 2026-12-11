# Crítica post hoc con Codex — `auditoria-rls-r2` (20261203T1619)

- Plan criticado: `.superpowers/minimax/auditoria-rls-r2/plan.md`, sha256 `e0a9baf5569aed1fb596a58d29c0e086426c0f14bdf881cba311213df33f747e`
- Motivo: Gemini en enfriamiento (16:17), deepseek 402 y copilot no respondió; regla del coordinador dev-8e, 3-dic.

1. **`v_portal_addons` no queda probado por tenant.**  
   Plan `plan.md:237-239,277-292`; repo `tests/99_aislamiento_por_tenant.bats:49-51,89-104`. `VISTAS_DE_TENANT` omite `v_portal_addons` y la semilla no crea `tenant_addons`; una implementación con el GUC equivocado podría pasar.  
   Corrección mínima: sembrar un addon por tenant e incluir `v_portal_addons` en `VISTAS_DE_TENANT`.

2. **La migración rompe lecturas existentes de `ops_reader` y `n8n_writer`.**  
   Plan `plan.md:71-77` afirma que esos roles quedan idénticos, pero repo `migraciones/0002_portal_estudio.sql:100-102` les concede las vistas que ahora filtran por GUC (`migraciones/0020...sql:98-119`). Sus consultas sin contexto pasan a devolver cero filas. El test `tests/60_portal_estudio.bats:209-215` solo comprueba que la consulta no falle, no que entregue datos.  
   Corrección mínima: decidir y documentar el contrato de esos roles; preservar vistas operativas sin filtro o adaptar todos sus consumidores y probar lecturas no vacías.

3. **El plan puede dejar producción funcionalmente vacía aunque todo el CI pase.**  
   Plan `plan.md:800-813,861-867`; repo no contiene el cambio de `hefesto-portal`. La rama prospecto de `oneTimeCharges` y `prospectPayments`, además de `tenantsParaPanel`, quedan en cero hasta desplegar cambios externos; sin embargo esos cambios están “fuera de alcance” y no son una dependencia/gate verificable del plan.  
   Corrección mínima: convertir el despliegue del portal y la nueva credencial del panel en prerrequisitos explícitos, con smoke test antes de aplicar `0020`.

4. **La verificación final exige comandos no definidos ni instalados por el repo/CI.**  
   Plan `plan.md:847-855`; `Makefile:19-27` y `.github/workflows/ci.yml:19-32` solo preparan `bats` y `shellcheck`; no existe `red-team-fuzzer` ni `universal-pattern-detector` en el repo. La verificación no es reproducible y puede fallar por `command not found`.  
   Corrección mínima: proporcionar rutas/versiones e instalación de ambos analizadores, o eliminarlos de los criterios obligatorios.

VEREDICTO: OBJECIONES 4
