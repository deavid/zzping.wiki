# Cómo compilar & instalar

## Paquetes necesarios: (Ubuntu 18.04)

### Instalación de Rust y descarga del Repositorio

* git - para clonar el repositorio
* curl - para descargar e instalar rustup

### Compilar zzping-daemon & zzping-lib

* build-essential - para poder compilar varias de las dependencias

### Compilar zzping-gui

**X11**:
* pkgconf
* libx11-dev
* libxrender-dev
* xserver-xorg-dev
* libexpat1-dev

**Vulkan**: (Motor gráfico)
* libvulkan libvulkan-dev mesa-vulkan-drivers vulkan-utils

(mesa-vulkan-drivers es adecuado para gráficas Intel. NVidia tiene un paquete propio)

**NOTA:** mesa-vulkan-drivers o equivalente es necesario para **ejecutar** el programa, no para compilarlo.

### Linea de comandos para instalar dependencias

```
$ sudo apt install git curl 
$ sudo apt install git curl build-essential
$ sudo apt install pkgconf libx11-dev libxrender-dev xserver-xorg-dev libexpat1-dev
$ sudo apt install libvulkan libvulkan-dev mesa-vulkan-drivers vulkan-utils
```

## Instalar RustUp según la web

Este programa no tiene ningún requisito especial, simplemente la documentación da por sentado que Cargo y Rust están instalados.

`$ curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`

Ver: https://www.rust-lang.org/tools/install

## Descargar este repositorio

Como cualquier repositorio Git:

```
$ cd
$ mkdir -p git/rust
$ cd git/rust
$ git clone https://github.com/deavid/zzping.git
$ cd zzping
$ ls
```

Si quieres usar la versión beta, haz:

```
$ git checkout beta
```

## Actualizar el repositorio

Igual que en cualuier repositorio git:

`$ git pull`

Si te da conflictos, **haz backup** los ficheros que den problemas y ejecuta:

```
$ git reset --hard
$ git pull
```

Eso borrará tus cambios locales y permitirá que pull funcione. No borra los logs, pero sí los cambios en el código o en los ficheros de configuración.

## Compilar zzping

El repositorio tiene tres programas distintos, simplemente compila cada uno de ellos por separado:

```
$ cd zzpinglib; cargo build; cargo build --release; cd ..
$ cd zzpingd; cargo build; cargo build --release; cd ..
$ cd zzping-gui; cargo build; cargo build --release; cd ..
```

# Pasos una vez instalado

## Iniciar demonio para realizar pings

1. Configurar target hosts en zzpingd/daemon_config.ron
2. Ejecutar:
   ```
   $ cd zzpingd/
   $ ./run.sh
   ```

Pedirá permisos de Root. Son necesarios para realizar ping. La utilidad run.sh activa los permisos mínimos para el binario.

Los resultados serán grabados en zzpingd/logs/; creará un fichero por cada target host y por cada hora.

**ATENCION**: Los logs se sobreescriben si tienen el mismo nombre. Reiniciar la utilidad zzpingd sobreescribirá la última hora.

## Iniciar GUI para ver en tiempo real

1. Configurar zzping-gui/gui_config.ron. Cambia `display_address: "192.168.0.1"` a la IP del host que desees ver a tiempo real. Sólo un host a la vez está soportado.
2. Ejecutar:
   ```
   $ cd zzping-gui/
   $ cargo run --release
   ```

Esto se conectará por UDP al servidor zzpingd. Por defecto viene configurado a localhost usando los puertos 7878+7879. No es necesario modificar esto a no ser que se quiera usar esta funcionalidad a través de la red.

**NOTA**: El servidor no tiene autenticación ni cifrado por UDP. Tampoco tiene soporte de conexiones. Sólo un host en un solo puerto puede  recibir los datos. Cualquier programa que pueda escuchar en ese puerto recibe los datos a la vez. Los datos están en claro y un atacante puede fácilmente decodificarlos.

## Iniciar GUI para ver el histórico

**NOTA**: Esta funcionalidad está disponible a partir de la versión 0.2, que actualmente está en la rama beta.

En estos momentos los logs de zzpingd son incompatibles con zzping-gui, ya que este último usa un formato más comprimido. Para poder ver los logs hay que primero transformarlo. Las utilidades para leer y transformar estos ficheros están en zzpinglib.

Para transformar un fichero, ejecuta:

```
$ cd zzpinglib
$ cargo run --release --bin datareadq -- \
  -i ../zzpingd/logs/pingd-log-9.9.9.9-20201201T08.log \
  -o ../dataread-9.9.9.9-20201201T08.log
```

Luego, vamos a la GUI y pasamos el fichero que queramos:

```
$ cd zzping-gui/
$ cargo run --release -i ../dataread-9.9.9.9-20201201T08.log
```

### Agregar varios ficheros en uno solo

La GUI solo soporta visualizar un fichero a la vez, pero es posible juntar varios ficheros en uno. Simplemente le pasamos la lista de ficheros a datareadq y generará un fichero único completo:

```
$ cargo run --release --bin datareadq -- \
  -i ../zzpingd/logs/pingd-log-9.9.9.9-20201201T*.log \
  -o ../dataread-9.9.9.9-20201201-day.log
```

Hay que tener en cuenta que los ficheros se agregan en el mismo orden que se pasa la llamada, y que Bash (o otras shells) despliegan los wildcards alfabéticamente. Esto debería funcionar correctamente, pero si el fichero se genera sin un orden estrictamente incremental causará problemas al visualizar.

También, si hay huecos, la visualización dará algunos problemas menores, aunque consigue mostrarlo bastante bien.

Es importante no mezclar ficheros de distintos hosts, ya que los ficheros no contienen la información de a qué host pertenecen y la GUI terminará mezclándolo todo.

Es posible unir un día o incluso una semana, pero es poco recomendable intentar visualizar más, ya que la GUI cargará todos los datos en memoria y puede agotar la memoria del equipo en el proceso. El arranque también será bastante lento si se intenta visualizar una semana o más.
