# Bloqueo registro-tls-r3 (construir-b)

Tarea 3, bloque 8 (shell) salió 2. Reanudar con --desde 8 tras corregir.

```
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: oneline has been deprecated. Use another callback plugin, or vendor and/or move the oneline callback to a collection. This feature will be removed from ansible-core version 2.23.
Origin: <unknown>

oneline

[DEPRECATION WARNING]: tree has been deprecated. Use another callback plugin, or vendor and/or move the tree callback to a collection. This feature will be removed from ansible-core version 2.23.
Origin: <unknown>

tree

WARNING  Skipped installing collection dependencies due to running in offline mode.
WARNING  Listing 7 violation(s) that are fatal

# Rule Violation Summary

  7 syntax-check profile:min tags:core,unskippable

Failed: 7 failure(s), 0 warning(s) in 273 files processed of 655 encountered. Profile 'moderate' was required.
syntax-check[unknown-module]: couldn't resolve module/action 'community.general.timezone'. This often indicates a misspelling, missing collection, or incorrect module path.
roles/base/tasks/main.yml:36:3

syntax-check[unknown-module]: couldn't resolve module/action 'community.general.ufw'. This often indicates a misspelling, missing collection, or incorrect module path.
roles/firewall/tasks/main.yml:47:3

syntax-check[unknown-module]: couldn't resolve module/action 'community.docker.docker_image'. This often indicates a misspelling, missing collection, or incorrect module path.
roles/hefesto-pos/tasks/main.yml:56:3

syntax-check[unknown-module]: couldn't resolve module/action 'community.crypto.openssh_keypair'. This often indicates a misspelling, missing collection, or incorrect module path.
roles/islas-hermes/tasks/codigo.yml:5:3

syntax-check[unknown-module]: couldn't resolve module/action 'ansible.posix.mount'. This often indicates a misspelling, missing collection, or incorrect module path.
roles/montajes/tasks/main.yml:12:3

syntax-check[unknown-module]: couldn't resolve module/action 'community.docker.docker_compose_v2'. This often indicates a misspelling, missing collection, or incorrect module path.
roles/n8n/handlers/main.yml:5:3

syntax-check[unknown-module]: couldn't resolve module/action 'ansible.posix.authorized_key'. This often indicates a misspelling, missing collection, or incorrect module path.
roles/ssh/tasks/main.yml:84:7


```
