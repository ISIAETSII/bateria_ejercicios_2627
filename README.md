# Batería de ejercicios · Examen práctico de Ingeniería del Software

Cada `ejercicioNN.md` es un examen completo e independiente, con su propio repositorio de partida. Hazlos
como el examen real, en 1 hora y 50 minutos. [anexo.md](anexo.md) es común a todos.

## Antes de empezar en tu Ubuntu

* Necesitas lo mismo que en las prácticas (Python 3.13, git y Docker) y conexión a internet.
* MariaDB tiene que estar como en la instalación manual de uvlhub, con la base de datos `uvlhubdb`, el
  usuario `uvlhubdb_user` y la contraseña `uvlhubdb_password`. Es lo que trae el `.env.example` y lo que
  hay en el aula, así que el `.env` no se toca.
* Instala `act` como se explica en [instalar_act.md](instalar_act.md). En el aula ya está instalado.
* Si no tienes `curl`, instálalo con `sudo apt install -y curl`.
* Los enunciados usan `~/Escritorio`. Si tu Ubuntu está en inglés, usa `~/Desktop`.
* La primera vez se descargan las imágenes de Docker y de `act`, así que tardarás más que en el aula.

## Para hacer otro ejercicio

Todos usan la misma carpeta y el mismo proyecto de Docker Compose. Antes de empezar otro, borra lo del
anterior. Cada bloque es una sola orden.

1. Entra en el repositorio del ejercicio anterior. **Cambia `<tuUVUS>`.**

   ```bash
   cd ~/Escritorio/examen_isia_<tuUVUS>
   ```

2. Borra sus contenedores, sus volúmenes y sus imágenes.

   ```bash
   docker compose down -v --rmi local
   ```

3. Vuelve al escritorio.

   ```bash
   cd ~/Escritorio
   ```

4. Borra el repositorio, el `.tar` y el bundle. **Cambia `<tuUVUS>` (sale dos veces).**

   ```bash
   sudo rm -rf examen_isia_<tuUVUS> examen_isia_<tuUVUS>.tar listo_examen.bundle
   ```
