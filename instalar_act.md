# Instalar `act` para practicar en tu Ubuntu

Esto es solo para practicar en tu ordenador. El día del examen se usan las imágenes del aula, donde `act`
ya está instalado y configurado, con todo descargado. Allí no tienes que instalar nada ni cambiar su
configuración.

La orden de `act` la da cada enunciado, y cómo se lee su salida está en [anexo.md](anexo.md).

## Requisitos

Docker instalado y funcionando sin `sudo`, como en el tema 4. Compruébalo con esta orden.

```bash
docker run --rm hello-world
```

Si da `permission denied` sobre `docker.sock`, añade tu usuario al grupo `docker` y cierra sesión y
vuelve a entrar.

```bash
sudo usermod -aG docker $USER
```

## Instalación

Cada bloque es una sola orden. Descarga la última versión de `act` en `/usr/local/bin`.

```bash
curl -fsSL "https://github.com/nektos/act/releases/latest/download/act_Linux_$(uname -m | sed s/aarch64/arm64/).tar.gz" | sudo tar -xz -C /usr/local/bin act
```

Comprueba que responde.

```bash
act --version
```

## Configuración

Indica a `act` la misma imagen del runner que hay en el aula. Así no te pregunta qué imagen usar la
primera vez y los jobs se ejecutan igual que en el examen. Crea la carpeta de su configuración.

```bash
mkdir -p ~/.config/act
```

Escribe en ella la imagen del runner.

```bash
echo "-P ubuntu-latest=catthehacker/ubuntu:act-24.04" > ~/.config/act/actrc
```

## Primera ejecución

Desde la raíz de tu repositorio, con conexión a internet, ejecuta el workflow para el evento `push`.

```bash
act push -W .github/workflows/ci.yml
```

La primera vez descarga la imagen del runner (unos 2,3 GB en disco), las actions y las versiones de
Python que pida el workflow, así que tarda varios minutos. Las siguientes ejecuciones tardan alrededor de
un minuto por job.

## Problemas frecuentes

* `Cannot connect to the Docker daemon` o `permission denied`. Docker no está arrancado o tu usuario no
  está en el grupo `docker` (ver Requisitos).
* `CPU ISA level is lower than required`. Estás usando otra imagen del runner. Revisa que
  `~/.config/act/actrc` tiene la línea de la configuración.
* `act` te pregunta qué imagen usar (`Large`, `Medium`, `Micro`). No encuentra `~/.config/act/actrc`.
  Vuelve a crearlo como en Configuración.
