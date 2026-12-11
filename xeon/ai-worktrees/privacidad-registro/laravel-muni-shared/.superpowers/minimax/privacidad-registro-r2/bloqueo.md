# Bloqueo privacidad-registro-r2 — Tarea final (2026-12-10)

Tarea 1 en verde (commit 174010a). Paso 0 de la Tarea final OK (no existe vendor/orchestra/testbench-core/laravel/.env).

El comando final salió con exit=1 en `composer audit --no-dev --format=plain`. Lo anterior pasó:
pint --test OK, phpstan (nivel repo) [OK] No errors, phpstan nivel 8 sobre Registro + RegistroTratamientoCommand [OK] No errors,
pest: 735 passed, 7 skipped (1857 assertions). red-team-fuzzer y universal-pattern-detector no llegaron a correr (cadena &&).

Causa: advisories publicados el 2026-12-02 contra las versiones instaladas en vendor/ según el composer.lock local
(composer.lock no está versionado: `git ls-files composer.lock` vacío). Ajeno al cambio de este plan (que solo quita
un archivo del índice). Arreglarlo exige `composer update`, prohibido por el plan.

## Salida literal de composer audit

```
Found 14 security vulnerability advisories affecting 3 packages:
Package: guzzlehttp/guzzle
Severity: low
Advisory ID: PKSA-3vmw-783p-b41f
CVE: NO CVE
Title: Response header lines misread as separate headers in guzzlehttp/guzzle
URL: https://github.com/guzzle/guzzle/security/advisories/GHSA-q8xj-qg45-4pvq
Affected versions: <7.17.4|>=8.0.0,<8.6.4
Reported at: 2026-12-07T03:07:02+00:00
--------
Package: guzzlehttp/guzzle
Severity: low
Advisory ID: PKSA-qbjw-g7cw-56zd
CVE: NO CVE
Title: Proxy credentials disclosed to tunneled origins by the stream handler in guzzlehttp/guzzle
URL: https://github.com/guzzle/guzzle/security/advisories/GHSA-fhrc-5gm6-wm85
Affected versions: >=7.3.0,<7.17.1|>=8.0.0,<8.6.1
Reported at: 2026-12-01T16:52:08+00:00
--------
Package: laravel/framework
Severity: medium
Advisory ID: PKSA-t3j2-z489-s8s7
CVE: NO CVE
Title: Operator injection in the two-argument form of whereRelation(), wherePivot() and whereNot()
URL: https://github.com/laravel/framework/security/advisories/GHSA-4829-mfp9-g3rr
Affected versions: >=13.0.0,<13.46.0|<12.77.0
Reported at: 2026-12-09T09:22:01+00:00
--------
Package: laravel/framework
Severity: medium
Advisory ID: PKSA-3hwq-8887-7jyg
CVE: NO CVE
Title: TrustProxies accepts non-path X-Forwarded-Prefix values, allowing generated URLs and password reset links to point to another host
URL: https://github.com/laravel/framework/security/advisories/GHSA-mgcq-m6gm-6rf9
Affected versions: <12.76.0|>=13.0.0,<13.46.0
Reported at: 2026-12-09T00:00:00+00:00
--------
Package: laravel/framework
Severity: medium
Advisory ID: PKSA-5dj2-fd25-jhbd
CVE: NO CVE
Title: Memory exhaustion in validation message formatting via placeholders in wildcard array keys
URL: https://github.com/laravel/framework/security/advisories/GHSA-95r9-r7qm-3h5q
Affected versions: <12.76.0|>=13.0.0,<13.46.0
Reported at: 2026-12-09T00:00:00+00:00
--------
Package: laravel/framework
Severity: medium
Advisory ID: PKSA-wc5q-4dzj-9kcd
CVE: NO CVE
Title: Unvalidated X-Forwarded-Prefix from trusted proxies allows URL injection into generated URLs and password-reset mail
URL: https://github.com/laravel/framework/security/advisories/GHSA-584h-q53v-xhgf
Affected versions: <12.76.0|>=13.0.0,<13.46.0
Reported at: 2026-12-09T00:00:00+00:00
--------
Package: laravel/framework
Severity: medium
Advisory ID: PKSA-xdzw-wz88-g4fr
CVE: NO CVE
Title: Unescaped Vite asset tag attributes with trusted X-Forwarded-Prefix allow HTML injection in framework
URL: https://github.com/laravel/framework/security/advisories/GHSA-ghf7-h74p-xxrm
Affected versions: <12.76.0|>=13.0.0,<13.46.0
Reported at: 2026-12-09T00:00:00+00:00
--------
Package: laravel/framework
Severity: medium
Advisory ID: PKSA-h3t8-9js4-fnmt
CVE: NO CVE
Title: Open redirect bypass in RedirectResponse::enforceSameOrigin() via backslash URL parser mismatch
URL: https://github.com/laravel/framework/security/advisories/GHSA-fm9p-5jp3-v552
Affected versions: <12.76.0|>=13.0.0,<13.46.0
Reported at: 2026-12-09T00:00:00+00:00
--------
Package: laravel/framework
Severity: medium
Advisory ID: PKSA-d6ry-5qks-bts3
CVE: NO CVE
Title: IP spoofing
URL: https://github.com/laravel/framework/security/advisories/GHSA-hr84-34m6-4g4j
Affected versions: >13.19.0,<13.45.0
Reported at: 2026-12-02T09:36:22+00:00
--------
Package: laravel/framework
Severity: medium
Advisory ID: PKSA-8xww-thk8-8pd2
CVE: NO CVE
Title: Distinct validation rule bypass with invalid UTF-8 array keys
URL: https://github.com/laravel/framework/security/advisories/GHSA-c7rh-m4h3-jw44
Affected versions: <12.75.0|>=13.0.0,<13.45.0
Reported at: 2026-12-02T00:00:00+00:00
--------
Package: laravel/framework
Severity: medium
Advisory ID: PKSA-72qz-99bg-gc1h
CVE: NO CVE
Title: Denial of Service using the `distinct` validation rule
URL: https://github.com/laravel/framework/security/advisories/GHSA-jrc9-gpx2-4p3r
Affected versions: <12.75.0|>=13.0.0,<13.45.0
Reported at: 2026-12-02T00:00:00+00:00
--------
Package: laravel/framework
Severity: medium
Advisory ID: PKSA-9k58-88tz-n56v
CVE: NO CVE
Title: Input validation bypass using `distinct` empty keys
URL: https://github.com/laravel/framework/security/advisories/GHSA-w89r-9vfr-qfrm
Affected versions: <12.75.0|>=13.0.0,<13.45.0
Reported at: 2026-12-02T00:00:00+00:00
--------
Package: nesbot/carbon
Severity: medium
Advisory ID: PKSA-f7y1-63y2-26n7
CVE: CVE-2026-141398
Title: isoFormat() and translatedFormat() take quadratic time in the length of the format string
URL: https://github.com/CarbonPHP/carbon/security/advisories/GHSA-2v85-79j8-g549
Affected versions: >=2.0.0,<=3.15.1
Reported at: 2026-12-02T10:40:00+00:00
--------
Package: nesbot/carbon
Severity: medium
Advisory ID: PKSA-4m8w-st5d-6d84
CVE: CVE-2026-140253
Title: CarbonInterval::fromString() takes quadratic time in the number of parts (CPU exhaustion from a long duration string)
URL: https://github.com/CarbonPHP/carbon/security/advisories/GHSA-5m4p-gmwq-gpww
Affected versions: >=1.25.0,<=3.15.1
Reported at: 2026-12-02T10:39:45+00:00
```
