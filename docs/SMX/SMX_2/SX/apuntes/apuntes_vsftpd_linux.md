##### 4.3.1.8 Instalar vsftpd

- **vsftpd (Very Secure FTP Daemon)** es el servidor FTP más usado en Linux.
- Actualizamos los repositorios, instalamos el paquete y lo dejamos activado al arrancar el sistema.

==Realizar captura de pantalla==
```bash
sudo apt update
sudo apt install -y vsftpd

# Arrancar ahora y en cada inicio del sistema
sudo systemctl enable --now vsftpd
```

##### 4.3.1.9 Crear un usuario local y la estructura de carpetas

- Previamente crearemos un usuario y su contraseña con los siguientes comandos.
- Luego crearemos una carpeta raíz, que es la que se publicará por FTP.

    ```bash
    # Crear el usuario (pedirá la contraseña de forma interactiva)
    sudo adduser usuario

    # Crear la carpeta raíz FTP y la subcarpeta de trabajo (si no existen)
    sudo mkdir -p /home/usuario/ftp/documentos
    ```

##### 4.3.1.10 Permisos del sistema de archivos

- En Linux los permisos se controlan con **propietario, grupo y modo** (`chown` y `chmod`). Solo existe **una capa** de permisos: la del sistema de archivos (no hay reglas de autorización aparte como en IIS).
- vsftpd **enjaula** (*chroot*) al usuario en su carpeta raíz. Por seguridad, vsftpd **se niega a funcionar si la carpeta raíz de la jaula tiene permiso de escritura** para el usuario. Por eso:
    1. La carpeta raíz (`/home/usuario/ftp`) será **de solo lectura** y no pertenecerá al usuario.
    1. La subcarpeta `documentos` sí será **escribible** por el usuario.

==Realizar captura de pantalla==
```bash
# Raíz de la jaula: sin permiso de escritura
sudo chown nobody:nogroup /home/usuario/ftp
sudo chmod a-w /home/usuario/ftp

# Subcarpeta de trabajo: el usuario puede leer y escribir
sudo chown usuario:usuario /home/usuario/ftp/documentos

# Archivo de prueba para verificar la descarga
echo "Hola FTP" | sudo tee /home/usuario/ftp/documentos/documento.txt
sudo chown usuario:usuario /home/usuario/ftp/documentos/documento.txt
```

!!! info "Explicación de los comandos"
    |Parte|Significado|
    |||
    |chown nobody:nogroup|Cambia el propietario y el grupo de la carpeta (usuario sin privilegios)|
    |chmod a-w|Quita el permiso de escritura (**w**) a todos (**a**ll)|
    |chown usuario:usuario|Da la propiedad de la carpeta al usuario FTP|
    |tee|Escribe el texto en un archivo (necesario con `sudo` en lugar de `>`)|

##### 4.3.1.11 Configuración, autenticación y SSL

- Configuramos cómo se identifican los usuarios en el servidor FTP:
    - Se **desactiva el acceso anónimo**.
    - Se **activan los usuarios locales** (usuario y contraseña del sistema) con permiso de escritura.
    - Se **enjaula** a cada usuario en su carpeta.
- También se dejará **el cifrado SSL/TLS desactivado**, para que clientes sencillos como ftp.exe puedan conectarse sin cifrar.
- Hacemos una copia de seguridad del archivo original y creamos uno nuevo. Aquí también se incluye la configuración del modo pasivo (ver apartado siguiente).

==Realizar captura de pantalla==
```bash
# Copia de seguridad de la configuración original
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak

# Nueva configuración
sudo tee /etc/vsftpd.conf > /dev/null <<'EOF'
# --- Básico ---
listen=YES
listen_ipv6=NO
use_localtime=YES
xferlog_enable=YES
connect_from_port_20=YES
dirmessage_enable=YES

# --- Autenticación ---
anonymous_enable=NO
local_enable=YES
write_enable=YES
local_umask=022
pam_service_name=vsftpd

# --- Jaula (chroot) ---
chroot_local_user=YES
local_root=/home/usuario/ftp
secure_chroot_dir=/var/run/vsftpd/empty

# --- SSL/TLS desactivado ---
ssl_enable=NO

# --- Modo pasivo (ver apartado 4.3.1.12) ---
pasv_enable=YES
pasv_min_port=50000
pasv_max_port=50100
pasv_address=3.91.15.145
EOF
```

!!! info "Explicación de los parámetros principales"
    |Parámetro|Significado|
    |||
    |anonymous_enable=NO|Desactiva el acceso anónimo|
    |local_enable=YES|Permite entrar con los usuarios locales del sistema|
    |write_enable=YES|Permite escribir, crear y borrar archivos|
    |chroot_local_user=YES|Encierra al usuario dentro de su carpeta|
    |local_root|Carpeta que verá el usuario como `/`|
    |ssl_enable=NO|Sin cifrado SSL/TLS|

##### 4.3.1.12 Modo pasivo (rango y IP externa)

- Son las últimas 4 líneas del archivo anterior (ya configuradas):
    - `pasv_enable`: activa el modo pasivo.
    - `pasv_min_port` y `pasv_max_port`: definen el rango de puertos (50000-50100) que usará el servicio FTP para el canal de datos.
    - `pasv_address`: indica la IP pública con la que el servidor se anunciará a los clientes en modo pasivo. Es necesaria cuando el servidor está detrás de NAT (como en AWS); de lo contrario anunciaría su IP privada y el cliente no podría conectar al canal de datos.

!!! warning "Este paso deberá repetirse cada vez que la instancia tenga una IP pública nueva"

    ```bash
    # Cambiar la IP pública anunciada (sustituir 3.91.15.145 por la nueva)
    sudo sed -i 's/^pasv_address=.*/pasv_address=3.91.15.145/' /etc/vsftpd.conf

    # Reiniciar el servicio FTP para aplicar los cambios
    sudo systemctl restart vsftpd
    ```

    Para evitarlo se puede asignar una **Elastic IP** a la instancia.

##### 4.3.1.13 Firewall

- Definiremos las reglas de firewall para el servicio FTP.
- En Ubuntu el firewall es **ufw**, que suele venir **desactivado** por defecto. Si no está activo, estos comandos no tienen efecto, pero conviene dejarlos documentados.
- En AWS, además, hay que abrir los mismos puertos en el **Security Group** de la instancia (TCP 21 y TCP 50000-50100).

```bash
# Abrir el puerto de control 21
sudo ufw allow 21/tcp
# Abrir el rango pasivo
sudo ufw allow 50000:50100/tcp
# Comprobar las reglas
sudo ufw status
```

##### 4.3.1.14 Arrancar y verificar

- Finalmente reiniciaremos el servicio y comprobaremos si está operativo y escuchando en el puerto 21.

==Realizar captura de pantalla==
```bash
sudo systemctl restart vsftpd
sudo systemctl status vsftpd
sudo ss -tlnp | grep ':21'
```

##### 4.3.1.15 Primeras pruebas de conexión

!!! tip "Conexión con cliente ftp.exe de consola (Windows)"
    - Abriremos una consola de `PowerShell` y ejecutaremos los siguientes comandos.  
    ==Realizar captura de pantalla==
    ```bash
    C:\> ftp 3.91.15.145
    ```
    - Una vez conectado, veremos el mensaje:
    ```bash
    230 Login successful.
    ftp>
    ```
    - Intentaremos listar los archivos con el comando `ls`.
    ```bash
    ftp> ls
    ```
    - Fallará con un error en el canal de datos (por ejemplo, `425 Failed to establish connection`) porque el cliente ftp.exe de Windows no soporta el modo pasivo y el servidor no puede conectar de vuelta con el cliente.
    - Para salir del cliente ftp.exe, escribiremos el comando `bye`.
    ```bash
    ftp> bye
    ```

!!! tip "Conexión con curl.exe de consola (Windows)"
    - Abriremos una consola de `PowerShell` y ejecutaremos los siguientes comandos.  
    ==Realizar captura de pantalla==
    ```bash
    C:\> curl.exe ftp://3.91.15.145/documentos/ --user `<nombre de usuario>`:`<contraseña>`
    ```
    - Veremos el listado de la carpeta `documentos` (en este caso, `documento.txt`).
    - Para descargar el archivo:
    ```bash
    C:\> curl.exe ftp://3.91.15.145/documentos/documento.txt --user `<nombre de usuario>`:`<contraseña>` -o documento.txt
    ```

!!! tip "Conexión con cliente ftp de Linux (opcional)"
    - Desde otra máquina Linux (instalar con `sudo apt install ftp`):
    ```bash
    $ ftp 3.91.15.145
    ftp> ls
    ftp> get documentos/documento.txt
    ftp> bye
    ```
    - Si falla el canal de datos, activar o desactivar el modo pasivo con el comando `passive`.

!!! info "Si algo falla"
    - **Registro de vsftpd:** `sudo tail -f /var/log/vsftpd.log`
    - **Error `500 OOPS: vsftpd: refusing to run with writable root inside chroot()`:** la carpeta raíz (`/home/usuario/ftp`) tiene permiso de escritura. Repetir el apartado 4.3.1.10.
    - **Error `530 Login incorrect`:** contraseña errónea o usuario inexistente.
    - **Listado o descarga se cuelgan:** revisar el rango pasivo en el Security Group y en `ufw`, y que `pasv_address` coincida con la IP pública actual.
