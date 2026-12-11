# dev-8c carril tokens-headless (2-dic)

## Scaffold (buguenocesar92/hefesto-scaffold)
- Worktree ~/ai-worktrees/hefesto-tokens-headless, rama fix/tokens-headless-permiso-propio.
- El slug viejo tokens-headless-permiso-propio queda descartado: no tenía policy, la crítica dio error con DeepSeek y el rojo local de SQLite era por otro motivo. Lo reemplaza **tokens-headless-r2**, sellado sobre la base 57254085.
- Crítica: Copilot ronda 1 OBJECIONES y ronda 2 OBJECIONES, ambas corregidas. En la ronda 3 Copilot no tenía cuota (rc=3), así que siguió un Opus de solo lectura: OBJECIONES corregidas en la 3 y SIN_OBJECIONES en la 4.
- Contenido del plan:
  - permiso manage_headless_api_token;
  - HeadlessApiTokenPolicy con viewAny, create y update;
  - canViewAny pasa por la policy;
  - authorize en issueToken y en revoke;
  - se borra form(), código muerto que ofrecía '*';
  - Shield: el permiso entra en custom_permissions y el recurso en resources.exclude;
  - seeder sin asignarlo a administrator;
  - bitácora sin el secreto;
  - CHANGELOG.
- La Tarea 1 son solo los tests, para dejar el rojo en el CI del PR antes de implementar (lo pidió el coordinador).
- Constructor: sonnet, porque MiniMax devolvió rc=6 en el carril hermano a las 03:09.

## calify-fit-api y hefesto-cotizador
- Worktrees ~/ai-worktrees/<repo>-tokens-headless desde origin/develop (c8fa5bf y c854948), rama fix/tokens-headless-permiso-propio.
- El recurso, la página, la config de Shield y el seeder son idénticos al scaffold (diff).
- Planes calify-tokens-headless (7f99de6) y cotizador-tokens-headless (c8ea03f), sellados. La crítica Opus de solo lectura dio SIN_OBJECIONES.
- Constructor: solo Claude (sonnet), porque son carriles con datos de clientes.
- dev-9f confirmó que no hay choque; solo puede rozar CHANGELOG.md.
- Datos de producción: no consultados. Los dos repos tienen el mismo hueco en origin/develop; si están desplegados con usuarios, la exposición es real.

## Estado
- 03:27: la Tarea 1 está construida en los tres repos y la verificación con php -l espera en la cola de carga-segura (máximo 4, ocupada por otras sesiones).

## 04:15 — PR y slugs vigentes
- Slugs vigentes: hefesto-scaffold **tokens-headless-r3**, calify **calify-tokens-headless-r2**, cotizador **cotizador-tokens-headless-r2**.
  - Los slugs anteriores quedaron con un `inicio` sin `fin` cuando el constructor relanzó el `php -l` atascado en la cola.
  - Mismo plan. La base es el commit anterior a los tests.
- PR a develop: hefesto-scaffold #190, calify-fit-api #55, hefesto-cotizador #21. Las ramas de los PR solo llevan los tests; el arreglo se construye en ramas LOCALES `fix/tokens-headless-permiso-propio-arreglo`, con sonnet.
- **Rojo real de calify #55** (head 37a7044): fallan solo los 12 tests nuevos, 1953 pasan. Motivos:
  - 200 donde debía haber 403 para view_any_user;
  - 403 para manage_headless_api_token;
  - no existe la policy;
  - conteo de policies 7 en vez de 8.
  Detalle en .superpowers/minimax/calify-tokens-headless-r2/rojo-ci.txt.
- El scaffold #190 no puede dar el rojo:
  - `composer audit` falla por avisos de Filament 5.11.0, entre ellos GHSA-qvqf «Mounted action authorization can be bypassed»;
  - gitleaks falla en todos los PR.
  - Destraba: #184 (dev-da, Filament 5.12.4 y fix de gitleaks).
- El cotizador #21 tampoco puede dar el rojo:
  - composer no clona el paquete privado hefesto-laravel-candados en pull_request;
  - falla «Política de workflows», igual que en #17 a #19.
  - Destraba: #20 (dev-9f).
- calify y cotizador: Pint rechazaba el nombre completo de PermissionRegistrar que venía literal del plan. Commit de estilo con un `use` (37a7044 y 062b550): 2 líneas, mismo comportamiento.

## Estado 2-dic ~05:50

| PR | Estado | CI | Revisión |
|---|---|---|---|
| cotizador #21 | **Fusionado por dev-86** (fa930cb8) | Verde estricto en 5dda36f | r3: APROBADO (Opus) más revisor-rama Opus LISTO |
| calify #55 | **Fusionado por dev-86** (b68e566f) | Verde estricto en 761e341 | r3: APROBADO (Opus) |
| scaffold #190 | Abierto, HEAD ffba0725 (merge de develop c4830398; el único conflicto, en CHANGELOG, se resolvió juntando las dos entradas) | Último verde en 4e8c755f. Los runs sobre ffba0725 fallaron con steps=0 por el **bloqueo de facturación de Actions** | r4: APROBADO (Opus). El revisor-rama Opus validó el arreglo; su único NO LISTO fue el conflicto, ya resuelto. r5 sellado y sin usar, por regla de dev-86 |

**Rojos reales** (solo fallan los 12 tests nuevos):
- cotizador: r2/rojo-ci.txt.
- calify: r2/rojo-ci.txt.
- scaffold: r3/rojo-ci.txt.

**RolesSeeder:128/139:**
- Los errores vienen de antes (git blame) y `phpstan.neon` no analiza `database/`.
- El comando de PHPStan del plan se corrigió en r3/r4.

**Riesgo 2 del revisor:** si se le da `manage_headless_api_token` a `administrator`, `RolesSeeder::syncPermissions` se lo quita en `env:provision`. Se documenta en PR de documentación aparte:
- **cotizador-doc-permiso-headless:** worktree ~/ai-worktrees/hefesto-cotizador-tokens-headless-doc, rama docs/permiso-tokens-headless, base fa930cb, plan sellado.
- **calify-doc-permiso-headless:** worktree ~/ai-worktrees/calify-fit-api-tokens-headless-doc, misma rama, base b68e566, plan sellado.
- Constructores haiku encolados detrás del `composer install` en carga-segura, que está muy congestionada.
- El scaffold espera a que entre #190.

**Pendiente:**
1. Cuando vuelva Actions, hacer `gh run rerun <id> --failed` en los runs de ffba0725 (46840687707, 46840687732, 46840687668 y 46840688168). Después, anexar un final remoto nuevo a tokens-headless-r4 con `evidencia-pr.sh hefesto-scaffold 190` y avisar al coordinador.
2. Documentación:
   - construir;
   - verdes locales;
   - push y PR a develop;
   - revisar con gemini,claude (basta un APROBADO);
   - final remoto cuando vuelva Actions.
3. PR de documentación del scaffold cuando entre #190.

## Auditoría de exposición (preparada, NO ejecutada; espera autorización de César)

**Pregunta:** antes del arreglo (cotizador fa930cb8 y calify b68e566f), ¿alguna cuenta que no era super_admin emitió o
revocó tokens Headless desde el panel?

**Fuente:**
- El panel registra cada emisión y revocación en `activity_log` (spatie/activitylog), con:
  - `log_name='headless'`;
  - `event` en `token_emitido` o `token_revocado`;
  - `causer_id`, el usuario que la hizo;
  - `subject_id`, que es `headless_api_tokens.id`.
- Las emisiones por `artisan headless:token` no tienen causer: las hace quien tiene shell, y quedan fuera del vector.
- Comprobado en `ListHeadlessApiTokens.php:56-59` y `HeadlessApiTokenResource.php:69-72`, iguales en los dos repos.

**Cómo correrla:** en solo lectura, con un usuario de base de datos que solo tenga SELECT o dentro de una
transacción `READ ONLY`. En cada repo por separado: no cruza datos entre sistemas.

**Qué sale:** solo conteos e ids. No sale ningún nombre, correo ni RUT, ni el valor o el prefijo de un token.

SQL estándar (vale en PostgreSQL y MariaDB):

```sql
-- 1) Acciones sobre tokens hechas por cuentas que NO tienen el rol super_admin
SELECT a.event,
       a.causer_id                      AS emisor_id,
       a.subject_id                     AS token_id,
       a.created_at                     AS cuando,
       t.revoked_at IS NOT NULL         AS revocado_hoy,
       CAST(t.abilities AS CHAR(255)) LIKE '%write:%' AS tiene_escritura
FROM activity_log a
LEFT JOIN headless_api_tokens t ON t.id = a.subject_id
WHERE a.log_name = 'headless'
  AND a.event IN ('token_emitido', 'token_revocado')
  AND a.causer_id IS NOT NULL
  AND NOT EXISTS (
        SELECT 1
        FROM model_has_roles mr
        JOIN roles r ON r.id = mr.role_id
        WHERE mr.model_id = a.causer_id
          AND mr.model_type LIKE '%User'
          AND r.name = 'super_admin')
ORDER BY a.created_at;

-- 2) Resumen en conteos
SELECT a.event, COUNT(*) AS acciones, COUNT(DISTINCT a.causer_id) AS emisores
FROM activity_log a
WHERE a.log_name = 'headless'
  AND a.event IN ('token_emitido', 'token_revocado')
  AND a.causer_id IS NOT NULL
  AND NOT EXISTS (
        SELECT 1 FROM model_has_roles mr JOIN roles r ON r.id = mr.role_id
        WHERE mr.model_id = a.causer_id AND mr.model_type LIKE '%User' AND r.name = 'super_admin')
GROUP BY a.event;

-- 3) Control: tokens activos sin entrada de emisión en el log (emitidos por CLI o borrados del log)
SELECT t.id AS token_id, t.created_at
FROM headless_api_tokens t
WHERE t.revoked_at IS NULL
  AND NOT EXISTS (SELECT 1 FROM activity_log a
                  WHERE a.log_name = 'headless' AND a.event = 'token_emitido' AND a.subject_id = t.id);
```

En PostgreSQL, usa `CAST(t.abilities AS TEXT)` en lugar de `CAST(... AS CHAR(255))`.

**Límite:**
- La consulta mira el rol actual de cada cuenta, no el que tenía en la fecha de la acción. Si alguien dejó de
  ser super_admin, aparece como falso positivo. Si alguien pasó a serlo después, se oculta.
- Si `activity_log` se purga (`activitylog:clean`), las entradas antiguas no existen.
- Antes de concluir «sin exposición», mira la retención configurada en `config/activitylog.php`.

**Si 1) devuelve filas:**
- Revocar esos `token_id` activos desde el panel con super_admin.
- Pedir a César que decida sobre la notificación según la Ley 21.719 si `tiene_escritura=1` o si el token se usó:
  mira `last_used_at` en `headless_api_tokens`.
