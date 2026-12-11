1. `frontend/src/views/Suppressions.tsx:206,259`: la SPA todavía muestra que las supresiones afectan “campañas” y que permitirán contactar mediante campañas, contradiciendo el retiro del envío. Reemplazar esos textos para referirse únicamente a la exclusión o inclusión en exportaciones.

2. `frontend/src/layoutOverflow.test.ts:56`: se debilitó sin necesidad la prueba global de cantidad de vistas (`>20` a `>15`); las 21 vistas actuales aún cumplen el umbral original. Restaurar `toBeGreaterThan(20)`.

VEREDICTO: CAMBIOS
1. `frontend/src/views/Suppressions.tsx:206,259`: la SPA todavía muestra que las supresiones afectan “campañas” y que permitirán contactar mediante campañas, contradiciendo el retiro del envío. Reemplazar esos textos para referirse únicamente a la exclusión o inclusión en exportaciones.

2. `frontend/src/layoutOverflow.test.ts:56`: se debilitó sin necesidad la prueba global de cantidad de vistas (`>20` a `>15`); las 21 vistas actuales aún cumplen el umbral original. Restaurar `toBeGreaterThan(20)`.

VEREDICTO: CAMBIOS
