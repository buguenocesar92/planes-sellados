# Diagnóstico de la fixture AWS

En gitleaks 8.30.1 la regla `aws-access-token` usa la expresión `\b((?:A3T[A-Z0-9]|AKIA|ASIA|ABIA|ACCA)[A-Z2-7]{16})\b` y exige entropía mínima 3. La definición pública está en el código fuente de la versión 8.30.1: https://github.com/gitleaks/gitleaks/blob/v8.30.1/cmd/generate/config/rules/aws.go

La fixture fija conserva el prefijo `AKIA`, pero de los 16 caracteres de su sufijo el único fuera del alfabeto `[A-Z2-7]` es el dígito `8` (los otros 15 pertenecen a `[A-Z2-7]`). Ese solo carácter basta para que no case con la expresión, así que nunca llega a la comprobación de entropía. La nueva fixture genera 16 caracteres distintos de `[A-Z2-7]`, por lo que satisface la forma real y supera el umbral de entropía.
