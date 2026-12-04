# Examen práctico · Ingeniería del Software · Grado en IA · 2026/27

1 hora y 50 minutos · 10 puntos

Vas a añadir a Listo un filtro en *Mis tareas* para ver todas las tareas, solo las pendientes o solo las
completadas.

Solo puedes usar una hoja escrita a mano, por las dos caras. No puedes comunicarte con nadie ni usar
asistentes de IA. Todo el examen se hace en local y solo se corrige el `.tar` que entregues en Enseñanza
Virtual antes de la hora de fin. La CI se ejecuta en tu máquina con `act`: la orden te la da el
enunciado y [anexo.md](anexo.md) explica cómo leer su salida.

**NOTA IMPORTANTE.** En caso de detectar un uso que viole las reglas anteriormente descritas, se le
retirará la prueba y se activarán los mecanismos contemplados en el "Reglamento de régimen disciplinario
de los estudiantes de la Universidad de Sevilla".

## Paso 0 (no puntúa)

Cada bloque es una sola orden: cópiala, pégala en la terminal y pulsa Enter. Los pasos 9 a 15 no traen
la orden porque ya sabes hacerlos. Donde aparezca uno de estos marcadores, cámbialo antes de pulsar
Enter, quitando también los símbolos `<` y `>`.

* `<tuUVUS>`: tu UVUS. Si es `juaperlop`, `examen_isia_<tuUVUS>` pasa a ser `examen_isia_juaperlop`.
* `<tucorreo>`: lo que va antes de `@alum.us.es` en tu correo de la US, que no siempre coincide con tu
  UVUS.
* `<Nombre Apellidos>`: tu nombre y apellidos.

1. Ve al escritorio.

   ```bash
   cd ~/Escritorio
   ```

2. Descarga el repositorio del examen.

   ```bash
   curl -fL -o listo_examen.bundle "https://hdvirtual.us.es/discovirt/index.php/s/R7rQCNiKtMJtTGN/download"
   ```

3. Crea tu repositorio a partir de él. **Cambia `<tuUVUS>`.**

   ```bash
   git clone listo_examen.bundle examen_isia_<tuUVUS>
   ```

4. Entra en tu repositorio. **Cambia `<tuUVUS>`.**

   ```bash
   cd examen_isia_<tuUVUS>
   ```

5. Pon tu nombre en los commits. **Cambia `<Nombre Apellidos>`.**

   ```bash
   git config user.name "<Nombre Apellidos>"
   ```

6. Pon tu correo en los commits. **Cambia `<tucorreo>`.**

   ```bash
   git config user.email "<tucorreo>@alum.us.es"
   ```

7. Crea la carpeta de las evidencias.

   ```bash
   mkdir evidencias
   ```

8. Crea el `.env`. Ya trae la base de datos, el usuario y la contraseña de MariaDB del aula, así que no
   hay que tocarlo.

   ```bash
   cp .env.example .env
   ```

9. Crea el entorno virtual `.venv` con Python 3.13.

10. Actívalo.

11. Instala las dependencias de `requirements.txt`.

12. Crea las tablas.

13. Carga los datos de ejemplo.

14. Crea desde `main` la rama `filtrar-estado` y cámbiate a ella. El código, los tests y la CI se hacen
    en esa rama.

15. Arranca Listo. Queda en http://localhost:5000, con el usuario `demo@listo.app` y la contraseña
    `demo1234`. Se para con Ctrl+C. Si abres otra terminal, entra antes en tu repositorio (paso 4) y
    activa el entorno virtual (paso 10).

Cada evidencia se genera con la orden indicada y se commitea en `evidencias`. Es la salida real de la
orden, sin editar. Donde pone `<tu orden>`, la orden la eliges tú.

## Pregunta 1 · Temas 6, 7 y 8 (4 puntos)

Todo va en la feature `tasks`.

**1.1 Servicio (1).** En `services.py`, crea `list_tasks_by_status(user, status)`, que devuelve las
tareas del usuario (solo las suyas) con ese estado, en el mismo orden que `list_tasks`. `status` vale
`todas`, `pendientes` o `completadas`, y con cualquier otro valor lanza `ValueError`.

**1.2 Ruta (1).** En `routes.py`, haz que la vista `index` de `/tasks/` acepte el parámetro `estado` en la
URL, por defecto `todas`, y muestre solo las tareas de ese estado, obtenidas con el servicio. Los
contadores de pendientes y completadas siguen contando todas las tareas del usuario. Si `estado` no es
válido, muestra `Filtro no válido.` con la categoría `warning` y vuelve a `/tasks/` sin filtro.

**1.3 Plantilla y CSS (1).** En `tasks/index.html`, encima de la lista, añade tres enlaces con la clase
`nav-link`, con `id="filter-todas"`, `id="filter-pendientes"` e `id="filter-completadas"` y los textos
`Todas`, `Pendientes` y `Completadas`. Cada uno lleva a `/tasks/` con su valor de `estado` en la URL,
por ejemplo `/tasks/?estado=pendientes`. El del filtro actual lleva además la clase `active` y
`aria-current="page"`, y los otros no. Si el usuario tiene tareas pero ninguna en el filtro elegido, en
lugar de la lista se muestra `No hay tareas en este filtro.` En `style.css`, el título de las tareas
completadas pasa a verse en el color `#198754`.

**1.4 JavaScript (1).** Todo el código va en `tasks.js`. Si pones JavaScript en `tasks/index.html` (un
`<script>` con código o un atributo como `onclick` u `onsubmit`), el apartado vale 0.

* (0,5) Para que `tasks.js` sepa el filtro, añade a `tasks/index.html`, debajo de los enlaces,
  `<input type="hidden" id="filtro" value="{{ estado }}">`. Al marcar o desmarcar una tarea con un
  filtro que no sea `todas`, quítala de la lista. Si en la página no queda ninguna tarea, añade a la
  lista un `li` con la clase `list-group-item` y el texto `No hay tareas en este filtro.`
* (0,5) Al marcar o desmarcar una tarea, los contadores siguen contando todas las tareas del usuario,
  también con un filtro.

## Pregunta 2 · Tema 2 (2 puntos)

* **2.1 (0,5)** El código, los tests y la CI van en la rama `filtrar-estado`, creada desde `main`.
* **2.2 (0,5)** Haz al menos cuatro commits atómicos, con mensajes en español que empiecen por un verbo.
* **2.3 (0,5)** Cuando el código, los tests y la CI estén terminados y commiteados, fusiona la rama en
  `main` dejando un commit de merge y borra la rama.
* **2.4 (0,5)** Crea en `main` la etiqueta anotada `v1.7.0`.

## Pregunta 3 · Tema 3 (2 puntos)

* **3.1 (1)** En `test_services.py` de `tasks`, añade dos tests del nuevo servicio (0,5 cada uno).
  * Con dos tareas pendientes y una completada. Comprueba que `pendientes` devuelve las dos pendientes y
    `completadas` solo la completada.
  * Con una tarea completada de otro usuario. Comprueba que `completadas` no la devuelve.
* **3.2 (0,5)** En `ci.yml`, haz que la CI se pueda lanzar a mano y que se ejecute con Python 3.13 y
  3.14. Con el código y los tests terminados y todo commiteado, ejecútala con `act` para el evento
  `push`. Los dos jobs tienen que terminar en `Job succeeded`. Evidencia:

  ```bash
  act push -W .github/workflows/ci.yml | tee evidencias/3.2.log
  ```
* **3.3 (0,5)** Con el código y los tests terminados, el proyecto tiene que pasar en local el linter, el
  formato y los tests. Evidencias, una orden por cada una:

  ```bash
  ruff check . | tee evidencias/3.3-linter.log
  ```

  ```bash
  ruff format --check . | tee evidencias/3.3-formato.log
  ```

  ```bash
  pytest | tee evidencias/3.3-tests.log
  ```

## Pregunta 4 · Tema 4 (2 puntos)

* **4.1 (0,5)** Arranca Listo con Docker Compose, con la aplicación en el puerto 8085 y MariaDB en el
  3311, sin tocar `docker-compose.yml`. Evidencia:

  ```bash
  docker compose ps | tee evidencias/4.1.log
  ```

* **4.2 (0,5)** Ejecuta los tests de la feature `home` (carpeta `app/features/home`) dentro del
  contenedor `web`, sin `-q`, para que se vea el `rootdir`. Evidencia:

  ```bash
  <tu orden> | tee evidencias/4.2.log
  ```

* **4.3 (0,5)** Con el usuario demo, crea desde la aplicación la tarea `Filtrar <tuUVUS>` y genera la
  evidencia `4.3-a` con la orden de abajo. Borra los contenedores con Compose, vuelve a arrancar y genera
  `4.3-b` con la misma orden, cambiando `4.3-a` por `4.3-b`. Bórralos junto con sus volúmenes, vuelve a
  arrancar y genera `4.3-c` igual. **Cambia `<tuUVUS>`.**

  ```bash
  docker compose exec db mariadb -uuvlhubdb_user -puvlhubdb_password uvlhubdb -e "SELECT NOW(), @@hostname, COUNT(*) FROM tasks WHERE title = 'Filtrar <tuUVUS>'" | tee evidencias/4.3-a.log
  ```

* **4.4 (0,5)** Sin Compose, construye la imagen `listo-filtros` con la etiqueta `0.7` y pasa
  con ella todos los tests, sin `-q`, en un contenedor que se borre al acabar. Evidencias, una
  orden por cada una:

  ```bash
  docker image ls listo-filtros | tee evidencias/4.4-imagen.log
  ```

  ```bash
  <tu orden> | tee evidencias/4.4-tests.log
  ```

  ```bash
  docker ps -a | tee evidencias/4.4-contenedores.log
  ```

## Entrega

Antes de la hora de fin, con todo commiteado en `main`, la etiqueta creada y la rama borrada, empaqueta
la carpeta del proyecto en un `.tar` en el escritorio, sin el entorno virtual, y comprueba que lleva las
carpetas `evidencias` y `.git`.

1. Ve al escritorio.

   ```bash
   cd ~/Escritorio
   ```

2. Crea el `.tar`. **Cambia `<tuUVUS>` (sale dos veces).**

   ```bash
   tar -cf examen_isia_<tuUVUS>.tar --exclude=.venv examen_isia_<tuUVUS>
   ```

3. Compruébalo. **Cambia `<tuUVUS>`.** Tiene que mostrar dos líneas.

   ```bash
   tar -tf examen_isia_<tuUVUS>.tar | grep -E '/evidencias/$|\.git/HEAD$'
   ```

Sube `examen_isia_<tuUVUS>.tar` a Enseñanza Virtual. Se corrige lo que esté commiteado en `main`.

---

**Esto es un examen de prueba y no es necesario subirlo a ningún sitio.**
