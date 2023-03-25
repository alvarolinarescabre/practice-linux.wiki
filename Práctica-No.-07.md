# Práctica No. 07

- Creé los siguientes delegación de privilegio con sudo a un usuario:

1) Crear un usuario llamado **user_00**: sudo adduser user_00
2) Asignarle un password: passwd user_00
3) Agregué el usuario al grupo **sudo**: usermod -aG sudo user_00
4) Cambie el editor de **vim** a **nano** para visudo: export EDITOR=nano visudo
5) Ahora abrimos el fichero **/etc/sudoers**: visudo
6) Creé un permiso al usuario **user_00** que permita lo siguiente:
> * Permitir crear y eliminar directorios
> * Permitir reiniciar servicios
> * Permitir instalar paquetes
> * Todo sin pedir password
7) Haga pruebas