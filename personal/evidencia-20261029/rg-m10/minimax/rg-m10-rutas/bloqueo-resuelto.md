# Bloqueo en la Tarea 2 (hallazgo 2): la premisa no se cumple con el git instalado

El plan pide confirmar el formato real antes de dar el rojo por válido. Lo confirmé y no coincide.

Con git 2.43.0, `LC_ALL=C` y `-c core.quotepath=true`, un directorio ilegible produce estos warnings en stderr (probado en repos temporales):

    warning: could not open directory 'café/': Permission denied
    warning: could not open directory 'a"b/': Permission denied
    warning: could not open directory 't<TAB>z/': Permission denied

El warning usa la ruta cruda, sin comillas ni escapes octales. Nunca aparece `'"caf\303\251/"'`.

Consecuencias:
- `test_git_directorio_no_rastreado_ilegible_con_acentos_se_declara_decodificado` ya pasa SIN cambios. No puede dar rojo: el bug no existe en la práctica. Salida: ver verificacion.txt, sección "T2 rojo" y la ejecución de `-k acentos` (OK).
- Los dos tests unitarios sí están en rojo, pero solo prueban un decodificador sobre una entrada sintética que git no genera.
- Implementar `_desescapar_ruta_git` sería dañino: un directorio cuyo nombre real empiece y termine con `"` (por ejemplo `"x"`) se decodificaría mal. Con git 2.43 nada lo justifica.
- `core.quotepath=off` en `CONFIG_GIT_FIJA` es inofensivo, pero tampoco arregla nada observable.

Estado:
- Tarea 1: hecha y commiteada (ac41117).
- Tarea 2: NO implementada. Los tests nuevos están escritos en `tests/test_detectores_fallos_silenciosos.py` sin commitear.
- Tareas 3 y 4: no iniciadas, porque la instrucción es detenerse ante un plan imposible de cumplir.

Decisión necesaria del arquitecto: descartar el hallazgo 2, o indicar con qué versión/configuración de git se reproduce.

Notas sobre la Tarea 1:
- `python3 -m unittest tests.x` no importa el módulo (`test_detectores_seguridad` no está en el path). Usé `python3 -m unittest discover -s tests -p 'test_detectores_fallos_silenciosos.py' -k <Clase>`.
- El test del plan necesitó `_correr(codigos=(0, 1))`, porque el hallazgo ERROR de semgrep devuelve exit 1.
Resuelto: hallazgo 2 descartado por el arquitecto
