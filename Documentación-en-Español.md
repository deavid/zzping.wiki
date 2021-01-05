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

