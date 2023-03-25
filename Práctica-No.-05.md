# Práctica No. 05

- Creé una política de password en el Sistema Operativo dónde que el número de reintentos sea de 3, con un mñinimo de 8 caracteres y que un histórico de 5:

1) Instalar el paquete **libpam-cracklib**: sudo apt install libpam-cracklib

2) Editar el fichero **common-password**: sudo nano /etc/pam.d/common-password

3) Agrega la política: password requisite pam_cracklib.so retry=3 minlen=8 difok=5

4) Hacer pruebas con **passwd**