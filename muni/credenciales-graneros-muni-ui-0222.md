# credenciales-graneros: laravel-muni-ui 0.17.1 → 0.22.2 (23-nov-2026)

- PR a develop: https://github.com/muni-graneros/credenciales-graneros/pull/89 (rama `chore/claude-muni-ui-0222-20261123`, commit b08ba92). Sin release ni deploy: el release a main va después de los de MFA 1.26.1 (dev-23).
- Cambio: el constraint pasa a `^0.22`. En el lock solo cambia laravel-muni-ui, porque Filament 5.11.3 ya cumple el `conflict` >=5.10.1. Se republicó `public/vendor/muni-ui/filament.css`. Con eso llegan el borde 3:1, la franja institucional, el scroll-padding bajo la barra superior y el foco de la barra lateral.
- No aplica: componentes `<x-muni::…>`, porque el repo no los usa. Tampoco cambia la CSP: sigue `style-src 'unsafe-inline'`, sin nonce.
- Test nuevo `MuniUiAlDiaTest`: exige que la copia publicada sea idéntica (sha256) a la del paquete instalado. Así cualquier subida futura sin republicar falla en CI.
- Verificación: rojo y verde registrados. Suite Pest completa en verde (106 tests, 1273 aserciones), PHPStan nivel 8, Pint, `npm run build`, red-team-fuzzer y universal-pattern-detector sin hallazgos altos. Revisión: APROBADO (Claude Opus, ronda 2; la ronda 1 se rechazó por los assets de Filament que el `composer install` del worktree había republicado y que se devolvieron al estado commiteado).
- Constructor: Sonnet headless, porque MiniMax devolvió rc=6, sin saldo.
- Entorno: la suite corre con `~/.local/share/muni-ui-0222/cred-test.sh`, que usa PHP del host y MariaDB/Redis efímeros. La imagen musl `muni-php-runtime` no define `GLOB_BRACE` y tumba `MitigacionPhp2ShellTest`.
- CI: en cola en el Xeon al abrir el PR.
- Pendiente:
  - `.githooks/strix-guard.sha256` no está versionado en este repo. Solo existe en el checkout principal, y desde un worktree el push falla con «falta el pin». Se empujó con `STRIX_GUARD_PIN` apuntando a ese archivo (hash vigente da34f9…, igual que el de los demás repos municipales), así que el escáner corrió.
  - Los assets de Filament commiteados no corresponden a Filament 5.11.3 del lock: `vendor:publish --tag=laravel-assets` los cambia, y faltan 3 archivos js nuevos. Queda fuera de este PR.
