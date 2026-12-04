# Anexo · Cómo leer la salida de `act`

Este anexo vale para todos los ejercicios.

`act` ejecuta en tu máquina, con Docker, el workflow de `.github/workflows/ci.yml`, como lo haría GitHub
con un push. No sube nada a GitHub ni necesita cuenta. Ya está instalado y configurado en el equipo, con
todo descargado, así que funciona sin conexión. No cambies su configuración.

La orden de `act` te la da el enunciado: cópiala tal cual y lánzala desde la raíz del repositorio. No
hace falta saber nada más de `act`.

Cómo se lee la salida.

* Cada línea empieza con el nombre del workflow y del job entre corchetes, por ejemplo `[CI/test]`. Si la
  CI lanza varios jobs, por ejemplo uno por cada versión de Python, sus líneas se mezclan.
* Cada paso empieza con `⭐ Run Main` y su nombre, y termina en `✅  Success` o `❌  Failure`. Si un paso
  falla, justo encima está su salida con el motivo.
* Al final de cada job aparece `🏁  Job succeeded` o `Job failed`, y eso es lo que se mira en tu evidencia.

Ten en cuenta lo siguiente.

* `act` usa la carpeta tal como está, con los cambios sin commitear incluidos.
* Cada job tarda alrededor de un minuto.
* Los jobs no usan los puertos de tu máquina, así que puedes lanzarlo con Docker Compose arrancado.
* La evidencia es la salida completa, guardada con `tee` como indica el enunciado.
