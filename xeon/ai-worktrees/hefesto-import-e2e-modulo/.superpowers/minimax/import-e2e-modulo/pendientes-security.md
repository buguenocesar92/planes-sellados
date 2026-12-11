# Hallazgos de `scaffold security` anteriores a la rama

`scaffold security` salió con 1. Archivos de la rama contra `main`: 241.
Generado por `comprobar-security.py`; no editar a mano.

## gitleaks: ok

## semgrep: falla, exit 1

- `php.lang.security.injection.tainted-filename.tainted-filename` en `app/Support/Despliegue/SecretosDeArchivo.php:41`
- `php.lang.security.injection.tainted-filename.tainted-filename` en `app/Support/Despliegue/SecretosDeArchivo.php:41`
- `php.lang.security.injection.tainted-filename.tainted-filename` en `app/Support/Despliegue/SecretosDeArchivo.php:45`

## composer-audit: falla, exit 1

```text
+-------------------+----------------------------------------------------------------------------------+
| Package           | league/csv                                                                       |
| Severity          |                                                                                  |
| CVE               | NO CVE                                                                           |
| Title             | CharsetConverter - Denial of Service through unbounded buffering of invalid      |
|                   | multibyte sequences                                                              |
| URL               | https://github.com/thephpleague/csv/security/advisories/GHSA-m9j4-54gj-jvf8      |
| Affected versions | >=9.22,<9.28|>=9.28.0,<9.28.1|>=9.29.0,<9.29.1                                   |
| Reported at       | 2026-11-22T00:00:00+00:00                                                        |
| Advisory ID       | PKSA-kwst-yd6p-pksp                                                              |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | symfony/html-sanitizer                                                           |
| Severity          |                                                                                  |
| CVE               | CVE-2026-133756                                                                  |
| Title             | CVE-2026-133756: HtmlSanitizer Doesn't Check Meta Refresh URLs Whose Time        |
|                   | Follows a Vertical Tab or a Unicode Space: Incomplete Fix for CVE-2026-121373    |
| URL               | https://symfony.com/cve-2026-133756                                              |
| Affected versions | >=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.51|>=7.0.0,<7.1.0|>=7. |
|                   | 1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.24|>=8.0.0,<8.1.0|>=8.1.0, |
|                   | <8.1.12                                                                          |
| Reported at       | 2026-11-25T09:18:49+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | symfony/http-kernel                                                              |
| Severity          |                                                                                  |
| CVE               | CVE-2026-133743                                                                  |
| Title             | CVE-2026-133743: Inline Fragments Let Untrusted Forwarded Headers Change the     |
|                   | URLs of asset() and absolute_url(): Incomplete Fix for CVE-2026-123339           |
| URL               | https://symfony.com/cve-2026-133743                                              |
| Affected versions | >=2.0.0,<3.0.0|>=3.0.0,<4.0.0|>=4.0.0,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2 |
|                   | .0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.57|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,< |
|                   | 6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.51|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3. |
|                   | 0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.24|>=8.0.0,<8.1.0|>=8.1.0,<8.1.12                  |
| Reported at       | 2026-11-25T09:12:09+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | symfony/mailer                                                                   |
| Severity          |                                                                                  |
| CVE               | CVE-2026-133751                                                                  |
| Title             | CVE-2026-133751: Mailer's require_tls Can Be Bypassed by a Man in the Middle     |
| URL               | https://symfony.com/cve-2026-133751                                              |
| Affected versions | >=7.3.0,<7.4.0|>=7.4.0,<7.4.24|>=8.0.0,<8.1.0|>=8.1.0,<8.1.12                    |
| Reported at       | 2026-11-25T09:22:46+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | symfony/mailer                                                                   |
| Severity          |                                                                                  |
| CVE               | CVE-2026-133755                                                                  |
| Title             | CVE-2026-133755: Mailer Trusts Replies That a Man in the Middle Injects Right    |
|                   | After STARTTLS                                                                   |
| URL               | https://symfony.com/cve-2026-133755                                              |
| Affected versions | >=7.3.0,<7.4.0|>=7.4.0,<7.4.24|>=8.0.0,<8.1.0|>=8.1.0,<8.1.12                    |
| Reported at       | 2026-11-25T09:22:46+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | symfony/routing                                                                  |
| Severity          |                                                                                  |
| CVE               | CVE-2026-133746                                                                  |
| Title             | CVE-2026-133746: UrlGenerator Can Still Generate URLs to Another Host:           |
|                   | Incomplete Fix for CVE-2026-45065                                                |
| URL               | https://symfony.com/cve-2026-133746                                              |
| Affected versions | >=2.0.0,<3.0.0|>=3.0.0,<4.0.0|>=4.0.0,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2 |
|                   | .0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.57|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,< |
|                   | 6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.51|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3. |
|                   | 0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.24|>=8.0.0,<8.1.0|>=8.1.0,<8.1.12                  |
| Reported at       | 2026-11-25T09:12:09+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
+-------------------+----------------------------------------------------------------------------------+
| Package           | symfony/routing                                                                  |
| Severity          |                                                                                  |
| CVE               | CVE-2026-133754                                                                  |
| Title             | CVE-2026-133754: UrlGenerator Lets Host Placeholder Values Send Generated URLs   |
|                   | to Another Host                                                                  |
| URL               | https://symfony.com/cve-2026-133754                                              |
| Affected versions | >=2.0.0,<3.0.0|>=3.0.0,<4.0.0|>=4.0.0,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2 |
|                   | .0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.57|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,< |
|                   | 6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.51|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3. |
|                   | 0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.24|>=8.0.0,<8.1.0|>=8.1.0,<8.1.12                  |
| Reported at       | 2026-11-25T09:12:09+00:00                                                        |
+-------------------+----------------------------------------------------------------------------------+
```

## npm-audit: ok

