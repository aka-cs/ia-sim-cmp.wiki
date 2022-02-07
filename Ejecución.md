# Compilador

Como se explica en la sección dedicada al compilador, este es el encargado de transformar el código KT en código python para definir conceptos y comportamientos de la simulación. Para compilar código KT en código python ejecutable es necesario invocar al intérprete de python pasando como primer argumento la localización de la carpeta `src` donde se encuentra el código del compilador. El resultado de este llamado colocará el código transpilado en una carpeta llamada `out` junto a la carpeta `src`. Si se desea ejecutar el código transpilado, solamente debemos llamar al intérprete de python pasando como primer parámetro la localización de la carpeta `out` creada.

## Cómo compilar un archivo diferente ?

Para compilar un archivo diferente debemos utilizar un segundo parámetro a la hora de invocar al intérprete para compilar. Que sería la localización del archivo a ejecutar. Suponiendo que el directorio actual sea la raíz de este proyecto, entonces los siguientes comandos permiten compilar el código de ejemplo que incluímos en el repositorio.

```sh
$ python src examples/Taxi/program.kt
```

```sh
$ python src examples/PickUpVehicle/simple_graph.kt
```

# Docker

El proyecto está preparado ser utilizado desde docker. Podemos construir la imagen del contenedor de forma sencilla con el comando `build` desde la raíz del proyecto.

```sh
$ docker build -t $name .
```

Cómo podemos compilar y ejecutar un código con esta imagen ? Se debe crear un volumen a la hora de ejecutar el container que relacione la carpeta donde está el código con la carpeta `/run/` en el container, y utilizar una variable de entorno llamada `FILE` donde se especifique el nombre del archivo a compilar incluyendo la extensión. Asumiendo que el directorio actual es el directorio raíz del repositorio para ejecutar los códigos de ejemplo se utilizarían los comandos:

```sh
docker run -v "$(pwd)/examples/Taxi/":/run/ -e FILE="program.kt" $name
```

```sh
docker run -v "$(pwd)/examples/PickUpVehicle/":/run/ -e FILE="simple_graph.kt" $name
``` 