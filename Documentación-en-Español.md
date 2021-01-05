# Cómo compilar & instalar

TBD.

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
