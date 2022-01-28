# Práctica No. 2

- Creé una instancia con Amazon Linux 2, del tipo free-tier en la VPC default, con acceso SSH y AMI Debian.
- Cree una llave SSH para conectarse a dicha instancia.
- Conectarse a la instancia.
- Agregue dos discos EBS de 8GB cada uno.
- Creé una sistema LV de 12GB, con formato ext4 y que se monte automáticamente en **/mnt/cice/** cuando reinicié la instancia.
- Ahora agregue otro disco duro EBS de 15GB y extienda el LV y el Filesystem anterior a 22GB.
- Reinicie la instancia y compruebe que todo esta correctamente creando una sencilla estructura de directorio.
- Muestre la salida del comando **mount** filtrando solamente el Filesystem creado por LVM.
- Eliminar todo.