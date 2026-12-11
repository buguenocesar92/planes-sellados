# Reporte: tokens-habilidades-cerradas

Lista cerrada `HeadlessApiToken::HABILIDADES` (`read:ssg`, `write:cms`) validada en `issue()`; pantalla y consola
capturan `InvalidArgumentException` sin emitir nada.

## Condición previa al despliegue (decide César)

`allowsAbility()` sigue honrando tokens antiguos con `'*'`. Consulta de SOLO LECTURA (no ejecutada) para listarlos:

```sql
SELECT id, name, token_prefix, abilities, expires_at, revoked_at
FROM headless_api_tokens
WHERE revoked_at IS NULL
  AND (expires_at IS NULL OR expires_at > NOW())
  AND JSON_CONTAINS(abilities, '"*"');
```

Ajustar los nombres de columnas de revocación/caducidad si difieren en el esquema real.
