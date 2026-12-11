# laravel-muni-mfa: mfa-1262 (1.26.2), aprobado el 23-nov-2026

- **Bug:** en paginaweb, con 1.26.0, un super_admin autorizado recibía un 403 seco en `/mfa/ajustes` si su sesión había entrado con un solo factor. Pasa con un dispositivo confiable, con un solo canal real o entrando solo con TOTP.
- **Arreglo:**
  - El middleware `ReforzarSesionParaAjustes` y la clase `RefuerzoDeSesion` piden en `/verificar-mfa` el factor que falta y vuelven a `/mfa/ajustes` por una ruta fija, así que no hay open redirect.
  - Nunca piden el mismo canal ni un código de recuperación.
  - Una cuenta sin TOTP ni passkey va a `/mfa/metodos` con un aviso.
  - El 403 queda solo para quien no está autorizado, para las sesiones sin método y para las que entraron con un código de recuperación.
- **`/mfa/metodos`:** no tenía el mismo callejón sin salida (`ExigirMfaVerificado.php:26` y `MetodosDeVerificacion.php:162` solo exigen `estaVerificada()`).
- **Flujo:** el plan lo selló Claude (sin la crítica de DeepSeek, que no tenía saldo). Construyó Fable porque MiniMax no pudo. Aprobó Claude en la ronda 1.
- **Verificación (la corrí yo):**
  - suite de 938 tests en verde (912 de base + 26 nuevos);
  - PHPStan nivel 8 sin errores.
- **Sin migraciones ni variables nuevas.**
- **Rama local:** `bugfix/claude-mfa-1262-stepup-ajustes-20261123` (3 commits sobre `088a31e`). Worktree: `/tmp/ai-worktrees/laravel-muni-mfa-1262`.

## Para César (en este repo, el push y el tag los haces tú)

```bash
git -C /tmp/ai-worktrees/laravel-muni-mfa-1262 push -u origin bugfix/claude-mfa-1262-stepup-ajustes-20261123
GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr create -R muni-graneros/laravel-muni-mfa --base develop \
  --head bugfix/claude-mfa-1262-stepup-ajustes-20261123 --title "fix(ajustes): pide el factor que falta en vez de 403 (1.26.2)" --fill
# con el CI del Xeon en verde:
GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr merge <N> -R muni-graneros/laravel-muni-mfa --merge
git -C ~/Dev/muni/laravel-muni-mfa fetch origin
git -C ~/Dev/muni/laravel-muni-mfa tag -a v1.26.2 origin/develop -m "1.26.2: /mfa/ajustes pide el factor que falta"
git -C ~/Dev/muni/laravel-muni-mfa push origin v1.26.2
GH_TOKEN="$(gh auth token --user muni-graneros)" gh release create v1.26.2 -R muni-graneros/laravel-muni-mfa --title v1.26.2 --notes "Ver CHANGELOG: /mfa/ajustes pide el factor que falta en vez de responder 403."
```

Antes de poner el tag, comprueba que `origin/develop` sea el merge del PR.

Con el tag publicado, sigue subir el paquete a 1.26.2 en los 6 sistemas, con el mismo carril de lock que se usó para 1.26.1.
