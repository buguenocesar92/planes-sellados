# infra-contabo: firewall-ssh-v6-reversion (23-nov-2026)

- Rama `bugfix/firewall-ssh-v6-reversion` (desde main 3a16f42; el repo no tiene develop), PR #63 → main (borrador).
- Commits: 0beea23 (verificador v6), 06b69e9 (reversión desde el final), d555afb (cierre del 22 con VPN probada),
  5a9e255 (argumentos estrictos de firewall-armar-reversion).
- Revisión: Claude Opus, ronda 1, VEREDICTO: APROBADO (salida 0). Gemini y Copilot en enfriamiento. DeepSeek sin saldo
  (402): el plan se selló sin crítica.
- Verificación local: bats tests/ 1501 ok; yamllint, ansible-lint, make shellcheck, red-team-fuzzer y
  universal-pattern-detector salen 0.
- Formato asumido (ufw 0.36.2-6, Ubuntu 24.04, backend_iptables.get_status líneas 333-376):
  `443/tcp                    ALLOW IN    2400:cb00::/32` (sin «(v6)»). `(v6)` solo con Anywhere (::/0).
- Nada aplicado en producción.
