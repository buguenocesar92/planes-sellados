# Anexo del arquitecto para todo constructor de dev-8c (2-dic)
Manda sobre los comandos de verificación del plan que impliquen carga.
- En el Xeon no se corre carga: ni docker (ni pest.sh con docker), ni la suite completa, ni PHPStan completo, ni E2E,
  ni Playwright, ni builds de front.
- Corre solo los tests puntuales de cada tarea (los archivos que nombra el plan), siempre con
  `~/bin/carga-segura <nombre> -- <comando>`.
- No ejecutes los pasos `final` ni hagas push o PR: los verifica el CI del PR en GitHub y los hace el arquitecto.
- Commit local por tarea con `git commit --only -- <rutas>`, mensaje en español y sin atribución a la IA.
- Prohibido: editar verificacion.txt; tocar ~/.local/state, la skill, phpstan.neon, pint.json, .githooks y composer.*
  salvo que el plan lo pida; subir CARGA_MAX_*; leer entornos o credenciales ajenas; inspeccionar contenedores o
  procesos ajenos; pkill.

## carga-segura: siempre con un comando explícito (aviso de seguridad, 2-dic)
Usa siempre `~/bin/carga-segura <nombre> -- <comando>`. Nunca lo invoques sin argumentos, con --help, con -i ni con
`VAR=valor` sueltos: hoy cualquiera de esos casos imprime el entorno completo, tokens incluidos.
Si ves un entorno volcado en un archivo, avisa a dev-8c sin imprimir los valores.

## Bloques VERIFICAR interrumpidos (coordinador, 2-dic)
Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Cola de carga-segura (2-dic)
Si `verificar.sh` está esperando cupo en carga-segura, eso es normal: puede tardar 20 minutos o más. NO lo cortes, NO lo
relances y NO lances otro `verificar.sh` en paralelo. Espera a que termine. Un verificar cortado deja un inicio sin su
fin, y eso invalida todo el slug.
