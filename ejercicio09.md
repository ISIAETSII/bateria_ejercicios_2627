# Examen práctico · Ingeniería del Software · Grado en IA · 2026/27

1 hora y 50 minutos · 10 puntos

Vas a añadir a Listo un selector en *Mis tareas* para ordenar las tareas por fecha de creación o por
título.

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
   curl -fL -o listo_examen.bundle "https://hdvirtual.us.es/discovirt/index.php/s/kGGxC5siejG2ks6/download"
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

14. Crea desde `main` la rama `ordenar-tareas` y cámbiate a ella. El código, los tests y la CI se hacen
    en esa rama.

15. Arranca Listo. Queda en http://localhost:5000, con el usuario `demo@listo.app` y la contraseña
    `demo1234`. Se para con Ctrl+C. Si abres otra terminal, entra antes en tu repositorio (paso 4) y
    activa el entorno virtual (paso 10).

Cada evidencia se genera con la orden indicada y se commitea en `evidencias`. Es la salida real de la
orden, sin editar. Donde pone `<tu orden>`, la orden la eliges tú.

## Pregunta 1 · Temas 6, 7 y 8 (4 puntos)

Todo va en la feature `tasks`.

**1.1 Servicio (1).** En `services.py`, crea `list_tasks_sorted(user, order)`, que devuelve las tareas
del usuario (solo las suyas), siempre con las pendientes antes que las completadas y, dentro de cada
grupo, en el orden que indica `order`.

* `recientes`, de la más reciente a la más antigua.
* `antiguas`, de la más antigua a la más reciente.
* `alfabetico`, por título en orden alfabético.

Con cualquier otro valor de `order`, lanza `ValueError`.

**1.2 Ruta (1).** En `routes.py`, haz que la vista `index` de `/tasks/` lea el orden del parámetro
`orden` de la URL (por ejemplo `/tasks/?orden=antiguas`) y muestre las tareas en ese orden con el
nuevo servicio. Si no viene, el orden es `recientes`. Si no es válido, muestra el mensaje
`Orden no válido.` con la categoría `warning` y redirige a la lista de tareas.

**1.3 Plantilla y CSS (1).** En `tasks/index.html`, junto a **Nueva tarea**, añade un formulario GET
hacia la lista de tareas con `id="sort-form"`. Dentro, un `<select id="sort-select" name="orden">` con
estas opciones, en este orden y con la del orden actual seleccionada.

* Valor `recientes` y texto `Más recientes`.
* Valor `antiguas` y texto `Más antiguas`.
* Valor `alfabetico` y texto `Alfabético`.

Cada opción se escribe así, con `selected` solo en la seleccionada:
`<option value="antiguas" selected>Más antiguas</option>`.

Detrás del `select`, un botón `id="sort-submit"` con las clases `btn btn-outline-secondary` y el texto
`Ordenar`. En `style.css`, el fondo de las tareas completadas pasa a ser `#fff3cd`.

**1.4 JavaScript (1).** Todo el código va en `tasks.js`. Si pones JavaScript en `tasks/index.html` (un
`<script>` con código o un atributo como `onclick` u `onsubmit`), el apartado vale 0.

* (0,5) Al cambiar la opción del `select`, envía el formulario `sort-form`.
* (0,5) Oculta el botón **Ordenar** añadiéndole la clase `d-none`.

## Pregunta 2 · Tema 2 (2 puntos)

* **2.1 (0,5)** El código, los tests y la CI van en la rama `ordenar-tareas`, creada desde `main`.
* **2.2 (0,5)** Haz al menos tres commits atómicos, con mensajes en español que empiecen por un verbo.
* **2.3 (0,5)** Cuando el código, los tests y la CI estén terminados y commiteados, fusiona la rama en
  `main` dejando un commit de merge y borra la rama.
* **2.4 (0,5)** Crea en `main` la etiqueta anotada `v2.9.0`.

## Pregunta 3 · Tema 3 (2 puntos)

* **3.1 (1)** En `test_routes.py` de `tasks`, añade dos tests (0,5 cada uno).
  * Con dos tareas pendientes y una completada, creadas sin seguir el orden alfabético. Comprueba que
    `list_tasks_sorted` con `alfabetico` devuelve primero las pendientes por orden alfabético y después
    la completada.
  * Con la sesión iniciada, pide `/tasks/?orden=prioridad` siguiendo la redirección y comprueba que la
    página tiene el mensaje `Orden no válido.`.
* **3.2 (0,5)** En `ci.yml`, haz que la CI se ejecute con Python 3.13 y 3.14 y añade al final del job un
  paso `Versiones` que enseñe las librerías instaladas. Con el código y los tests terminados y todo
  commiteado, ejecútala con `act` para el evento `push`. Los dos jobs tienen que terminar en
  `Job succeeded`. Evidencia:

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

* **4.1 (0,5)** Arranca Listo con Docker Compose, con la aplicación en el puerto 8070 y MariaDB en el
  3333, sin tocar `docker-compose.yml`. Evidencia:

  ```bash
  docker compose ps | tee evidencias/4.1.log
  ```

* **4.2 (0,5)** Ejecuta los tests de la feature `tasks` (carpeta `app/features/tasks`) dentro del
  contenedor `web`, sin `-q`, para que se vea el `rootdir`. Evidencia:

  ```bash
  <tu orden> | tee evidencias/4.2.log
  ```

* **4.3 (0,5)** Con el usuario demo, crea desde la aplicación la tarea `Ordenar <tuUVUS>` y genera la
  evidencia `4.3-a` con la orden de abajo. Borra los contenedores con Compose, vuelve a arrancar y genera
  `4.3-b` con la misma orden, cambiando `4.3-a` por `4.3-b`. Bórralos junto con sus volúmenes, vuelve a
  arrancar y genera `4.3-c` igual. **Cambia `<tuUVUS>`.**

  ```bash
  docker compose exec db mariadb -uuvlhubdb_user -puvlhubdb_password uvlhubdb -e "SELECT NOW(), @@hostname, COUNT(*) FROM tasks WHERE title = 'Ordenar <tuUVUS>'" | tee evidencias/4.3-a.log
  ```

* **4.4 (0,5)** Sin Compose, construye la imagen `listo-orden` con la etiqueta `2.9` y pasa con
  ella todos los tests, sin `-q`, en un contenedor que se borre al acabar. Evidencias, una
  orden por cada una:

  ```bash
  docker image ls listo-orden | tee evidencias/4.4-imagen.log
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
