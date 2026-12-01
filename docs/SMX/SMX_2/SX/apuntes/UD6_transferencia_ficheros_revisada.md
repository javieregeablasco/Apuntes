<!-- NUEVO: criterio de evaluación b) -->

<!-- NUEVO: criterios de evaluación f) y g) -->


#### 4.4.4 FileZilla (cliente gráfico)

1. *Archivo → Gestor de sitios → Nuevo sitio*.
1. Elegir el **Protocolo** (FTP, SFTP) y escribir el servidor, el puerto y el usuario. Para FTPS, en **Cifrado** se elige *Requerir FTP explícito sobre TLS*.
1. En **Tipo de acceso** se puede elegir *Normal*, *Anónimo* o *Pedir contraseña*. Para SFTP con clave, *Archivo de clave*.
1. En la pestaña **Configuración de transferencia** se fija el **modo de transferencia**: *Por defecto*, *Activo* o *Pasivo*, y el número máximo de conexiones simultáneas.
1. Al conectar, el **panel de mensajes** superior muestra los comandos enviados y los códigos de respuesta (`Comando:`, `Respuesta:`). Es la mejor herramienta de depuración.

#### 4.4.5 Comprobar el modo activo y el modo pasivo

Para cumplir el criterio de evaluación f), hay que **demostrar** que se ha probado cada modo y qué ocurre en cada uno.

| Prueba | Modo pasivo | Modo activo |
|---|---|---|
| **FileZilla** (*Configuración de transferencia*) | `Pasivo` | `Activo` |
| **`ftp` en Linux** | `passive` (si indica `Passive mode on`) | `passive` (si indica `Passive mode off`) |
| **`curl`** | Opción por defecto (usa `EPSV`/`PASV`) | `--ftp-port -` |
| **`lftp`** | `set ftp:passive-mode on` | `set ftp:passive-mode off` |

**Cómo saber qué modo se está usando**

- **En el panel de mensajes de FileZilla**: en pasivo aparece `Comando: PASV` y `Respuesta: 227 Entering Passive Mode (...)`. En activo aparece `Comando: PORT ...`.
- **En Wireshark**: el filtro `ftp.request.command == "PASV" || ftp.request.command == "PORT"` muestra qué orden se envió. Con `tcp.port == 20` se ven las conexiones de datos del modo activo, y con `tcp.port >= 50000 && tcp.port <= 50100` las del modo pasivo.

**Resultados esperables**

- **Pasivo sin rango abierto en el firewall:** el login funciona, pero el listado se queda colgado y termina con error `425` o con *timeout*.
- **Pasivo con IP privada en AWS:** el servidor anuncia una IP no alcanzable y se produce *timeout* (apartado 2.6).
- **Activo desde un equipo detrás de NAT:** el servidor no puede conectar con el cliente y el listado falla.
- **Activo en la misma red local sin firewall:** funciona.

#### 4.4.6 Errores típicos y cómo diagnosticarlos

| Síntoma | Causa más probable | Qué comprobar |
|---|---|---|
| `530 Login incorrect` / `530 User cannot log in` | Usuario o contraseña erróneos, anónimo deshabilitado o usuario no autorizado | Credenciales, regla de autorización del sitio, `userlist_enable` en vsftpd |
| `550 Access is denied` / `Permission denied` | Falta de permisos NTFS o de Linux sobre la carpeta | Permisos de la carpeta y regla de autorización de IIS |
| `425 Can't open data connection` | Cortafuegos o NAT bloquea el canal de datos | Rango pasivo, `pasv_address`, reglas del firewall y del Security Group |
| `421 Too many connections` o `421 Timeout` | Se alcanzó el límite de conexiones o expiró por inactividad | Apartado 5.5 (límites) |
| `500 OOPS: vsftpd: refusing to run with writable root inside chroot()` | La raíz del enjaulado tiene permisos de escritura | Apartado 5.4.1 |
| `534 Policy requires SSL` / fallo de TLS | El servidor exige FTPS y el cliente usa FTP plano | Cifrado del sitio en el cliente |
| El listado de directorios se queda colgado | Fallo en el canal de datos (modo pasivo mal configurado) | Apartado 2.6 y 4.4.5 |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | La clave del servidor SSH ha cambiado | Apartado 3.6.1 |
| `Permission denied (publickey)` | La clave pública no está bien instalada o sus permisos son incorrectos | `authorized_keys`, permisos (`chmod 600`) y `ssh -v` |
| `Connection timed out` en el puerto 22 | Puerto cerrado o servicio parado | Security Group, firewall, `Get-Service sshd` o `systemctl status ssh` |

## 5 - Gestión de usuarios, aislamiento, bastionado y auditoría

### 5.1 Tipologías de usuarios en un servidor de ficheros (Anónimos, Locales y Virtuales)

Un aspecto clave en la administración de un servicio de transferencia de ficheros es determinar cómo se identifican los usuarios y qué alcance de permisos reciben:

1. **Acceso anónimo (`anonymous` o `ftp`):**
    - **Propósito:** Permitir que cualquier usuario de Internet descargue recursos públicos (manuales, documentación, parches, distribuciones de software) sin necesidad de contar con una cuenta previa en el sistema.
    - **Credenciales:** Se utiliza convencionalmente el identificador `anonymous` y, como contraseña, cualquier cadena de texto (tradicionalmente la dirección de correo del visitante).
    - **Regla de seguridad vital:** Los usuarios anónimos deben configurarse con **permisos estrictos de solo lectura (`Read-only`)**. Otorgar permisos de escritura o borrado a usuarios anónimos constituye una negligencia crítica, ya que permitiría a actores maliciosos utilizar el almacenamiento del servidor para alojar contenido ilegal, herramientas de ataque o malware.

2. **Usuarios locales del sistema operativo:**
    - **Propósito:** Empleados o usuarios autorizados que disponen de una cuenta de usuario creada en la base de datos de seguridad local del sistema operativo anfitrión (la base de datos SAM en Windows Server o los ficheros `/etc/passwd` y `/etc/shadow` en Linux).
    - **Riesgo:** Si un atacante compromete la contraseña de un usuario local a través de FTP sin cifrar, podría llegar a reutilizar dichas credenciales para acceder a otros servicios locales del servidor (como RDP o SSH).

3. **Usuarios virtuales:**
    - **Propósito:** Cuentas de usuario que existen únicamente en la configuración interna del servicio FTP o en una base de datos externa (MySQL, MariaDB, ficheros Berkeley DB), sin correspondencia directa con cuentas de inicio de sesión del sistema operativo.
    - **Beneficio:** Todas las cuentas virtuales se mapean a un único usuario del sistema sin privilegios de ejecución (como el usuario `nobody` o `ftp`), logrando el máximo grado de aislamiento y seguridad frente a posibles brechas de acceso.

### 5.2 Creación de usuarios y grupos

<!-- NUEVO: criterio de evaluación c) -->

Para no asignar permisos usuario por usuario, se crea un **grupo** (por ejemplo, `ftpusuarios`), se mete en él a las cuentas autorizadas y se asignan los permisos al grupo.

#### 5.2.1 En Windows Server (IIS)

```powershell
New-LocalGroup -Name "FTPUsuarios" -Description "Usuarios del servicio FTP"
$pass = Read-Host -AsSecureString "Contraseña"
New-LocalUser -Name "usuari_ventas" -Password $pass -PasswordNeverExpires
Add-LocalGroupMember -Group "FTPUsuarios" -Member "usuari_ventas"
```

En IIS, un usuario necesita **dos permisos** para poder operar. El acceso efectivo es **la intersección** de ambos, es decir, el más restrictivo:

| Capa | Dónde se configura | Qué controla |
|---|---|---|
| **Reglas de autorización FTP** | Sitio FTP → *Reglas de autorización FTP* | Quién puede entrar al sitio (usuarios, grupos o todos) y con qué permiso: *Lectura* y/o *Escritura* |
| **Permisos NTFS** | Propiedades de la carpeta → *Seguridad* | Qué puede hacer la cuenta en el sistema de ficheros: lectura, modificación, etc. |

!!! example "Ejemplo"
    Se crea la regla *Permitir → grupo FTPUsuarios → Lectura y Escritura*, pero la carpeta solo concede a ese grupo permiso NTFS de *Lectura*. El usuario podrá descargar, pero al subir recibirá `550 Access is denied`.

También se puede restringir el acceso por origen con *Restricciones de direcciones IP y dominios de FTP* (permitir o denegar IP o rangos).

#### 5.2.2 En Linux (vsftpd)

```bash
sudo groupadd ftpusuarios
sudo useradd -m -s /usr/sbin/nologin -G ftpusuarios usuari_ventas
sudo passwd usuari_ventas
echo "/usr/sbin/nologin" | sudo tee -a /etc/shells
```

!!! note "¿Por qué `/etc/shells`?"
    Para que el usuario pueda entrar **solo por FTP** y no por consola, se le asigna un shell sin acceso (`nologin`). Pero el módulo PAM de vsftpd rechaza las cuentas con shells que no estén en `/etc/shells`, por lo que hay que añadirlo.

vsftpd ofrece dos listas de control complementarias:

| Directiva | Fichero | Función |
|---|---|---|
| `userlist_enable=YES` + `userlist_file=/etc/vsftpd.userlist` + `userlist_deny=NO` | Lista de usuarios | **Lista blanca:** solo pueden entrar los usuarios escritos en el fichero (uno por línea). Con `userlist_deny=YES` es una lista negra |
| `chroot_local_user=NO` + `chroot_list_enable=YES` + `chroot_list_file=/etc/vsftpd.chroot_list` | Lista de excepciones del enjaulado | Enjaula **solo** a los usuarios de la lista (o a todos menos a ellos, según `chroot_local_user`) |
| `/etc/ftpusers` | Lista del sistema | Usuarios que **nunca** pueden entrar por FTP (por defecto `root` y otras cuentas de sistema) |

#### 5.2.3 En OpenSSH

El acceso se limita con directivas de `sshd_config`:

```text
AllowGroups sftpusers      # solo los miembros de este grupo pueden entrar por SSH
DenyUsers  invitado        # lista negra de usuarios
```

### 5.3 Configuración del acceso anónimo

<!-- NUEVO: criterio de evaluación d) -->

El acceso anónimo está **desactivado por defecto** en la mayoría de servidores. Si se activa, debe ser de **solo lectura** (apartado 5.1).

#### 5.3.1 En IIS

1. En el sitio FTP, abrir *Autenticación de FTP* y **habilitar** *Autenticación anónima*.
1. En *Reglas de autorización FTP*, añadir una regla: *Permitir acceso → Usuarios anónimos → **solo Lectura***.
1. En la carpeta física, la identidad anónima (por defecto `IUSR`) necesita **solo permiso NTFS de lectura**.
1. Si el sitio usa aislamiento de usuarios por directorio (apartado 5.4.2), los anónimos aterrizan en `LocalUser\Public`.

#### 5.3.2 En vsftpd

```ini
anonymous_enable=YES            # activa el acceso anónimo
anon_root=/srv/ftp              # carpeta a la que accede el anónimo
no_anon_password=YES            # no pedir contraseña (opcional)
anon_upload_enable=NO           # NO permitir subir ficheros
anon_mkdir_write_enable=NO      # NO permitir crear carpetas
anon_other_write_enable=NO      # NO permitir borrar ni renombrar
anon_max_rate=51200             # límite de 50 KB/s (ver apartado 5.5)
```

!!! warning "Permisos de la carpeta"
    La carpeta `anon_root` **no debe ser escribible** por el usuario `ftp`. Un anónimo que pueda escribir en ella podría subir contenido ilegal aunque `anon_upload_enable` esté en `NO` si otra directiva se cambia por error.

**Comprobación:** al conectar con usuario `anonymous`, el servidor debe responder `230 Login successful`, y cualquier intento de `put` debe devolver `550 Permission denied`.

### 5.4 Mecanismos de enjaulado y aislamiento de usuarios (chroot y LocalUser)

<!-- CORREGIDO: numeración (antes 4.2) y la solución recomendada para el error del chroot escribible -->

- Por defecto, si un servidor FTP autentica a un usuario local sin medidas de confinamiento, el usuario aterrizará en su carpeta personal pero tendrá la capacidad técnica de emitir órdenes `cd ..` y navegar libremente hacia directorios raíz del sistema (como `C:\Windows\System32` o `/etc`), pudiendo consultar ficheros confidenciales del sistema operativo.

- Para impedirlo, se aplica el mecanismo de **enjaulado** (*chroot jail* / *User Isolation*):

#### 5.4.1 Enjaulado en Linux con `vsftpd` (`chroot`)

1. **La directiva `chroot_local_user=YES`** instruye a `vsftpd` a realizar una llamada de sistema `chroot()`, convirtiendo el directorio asignado al usuario en su nueva raíz lógica del sistema de ficheros (`/`). Cualquier intento de subir a un nivel superior es bloqueado por el propio kernel.
1. **El error del chroot escribible:** Por seguridad, `vsftpd` se niega a enjaular a un usuario si su directorio raíz tiene permisos de escritura, para evitar una vulnerabilidad conocida de elevación de privilegios. En ese caso aborta con:  
    `500 OOPS: vsftpd: refusing to run with writable root inside chroot()`
1. **Solución recomendada:** la raíz de la jaula **no es escribible** y se crea dentro una subcarpeta donde sí puede escribir:
    ```bash
    sudo chown root:root /home/usuari_ventas
    sudo chmod a-w /home/usuari_ventas
    sudo mkdir /home/usuari_ventas/ficheros
    sudo chown usuari_ventas:usuari_ventas /home/usuari_ventas/ficheros
    ```
1. **Atajo para entornos de laboratorio:** la directiva `allow_writeable_chroot=YES` desactiva la comprobación y permite que la raíz sea escribible. Es rápida, pero **debilita la seguridad**, así que no se recomienda en producción.

#### 5.4.2 Aislamiento de usuarios en Windows Server (IIS `LocalUser`)

1. En el Administrador de IIS, la característica **Aislamiento de usuarios FTP** (*FTP User Isolation*) se configura seleccionando la opción **Directorio de nombre de usuario**.
1. El servidor exige crear una estructura de carpetas estricta bajo la raíz del sitio FTP denominada `LocalUser`:
    - `C:\inetpub\ftproot\LocalUser\<nombre_de_usuario>`: Cada usuario local autenticado es confinado automáticamente a su carpeta homónima. Desde su cliente FTP, esa carpeta aparecerá como la raíz `/`, sin permitirle ver ni acceder a las carpetas de otros compañeros ni al resto del disco duro.
    - `C:\inetpub\ftproot\LocalUser\Public`: Carpeta compartida a la que son dirigidos los usuarios anónimos o no aislados.

#### 5.4.3 Enjaulado en SFTP con OpenSSH

<!-- NUEVO -->

OpenSSH permite confinar a un grupo de usuarios para que **solo puedan usar SFTP**, sin consola y sin salir de su carpeta:

```text
# /etc/ssh/sshd_config
Subsystem sftp internal-sftp

Match Group sftpusers
    ChrootDirectory /srv/sftp/%u
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
```

- `Match Group`: aplica las directivas siguientes solo a los miembros del grupo.
- `ChrootDirectory`: define la nueva raíz del usuario (`%u` se sustituye por su nombre).
- `ForceCommand internal-sftp`: obliga a usar solo SFTP e impide abrir una consola.

!!! warning "Requisito de permisos"
    El directorio indicado en `ChrootDirectory` y todos sus padres deben pertenecer a **root** y **no ser escribibles** por el grupo ni por otros. El usuario escribe en una **subcarpeta** propia, igual que en vsftpd. Si no se cumple, la conexión se cierra con el error `bad ownership or modes for chroot directory`.

OpenSSH para Windows también admite `ChrootDirectory` con `internal-sftp`.

### 5.5 Límites de conexiones, tiempos y velocidad

<!-- NUEVO: criterio de evaluación e) -->

Un servidor sin límites es vulnerable a la saturación, ya sea por un ataque o por un uso abusivo. Los límites se establecen para **cada modo de acceso**: anónimos, usuarios locales y conexiones desde una IP.

| Qué se limita | vsftpd | IIS FTP | OpenSSH |
|---|---|---|---|
| **Conexiones simultáneas totales** | `max_clients=50` | Sitio → *Configuración avanzada* → *Conexiones* → **Máximo de conexiones** | `MaxStartups 10:30:60` (conexiones sin autenticar) |
| **Conexiones por dirección IP** | `max_per_ip=3` | No dispone. Se puede restringir por IP con *Restricciones de direcciones IP y dominios de FTP* | Cortafuegos (`ufw limit`, `fail2ban`) |
| **Tiempo de inactividad del control** | `idle_session_timeout=300` | *Tiempo de espera del canal de control* (segundos) | `ClientAliveInterval` / `ClientAliveCountMax` (ver 5.6.2) |
| **Tiempo de inactividad del canal de datos** | `data_connection_timeout=300` | *Tiempo de espera del canal de datos* | No aplica |
| **Velocidad (usuarios locales)** | `local_max_rate=1048576` (bytes/s) | No dispone de forma nativa (se puede aplicar *QoS basada en directivas* de Windows) | No dispone de forma nativa |
| **Velocidad (anónimos)** | `anon_max_rate=51200` (bytes/s) | No dispone | No aplica |
| **Número de sesiones por conexión SSH** | No aplica | No aplica | `MaxSessions 5` |
| **Rango de puertos pasivos** | `pasv_min_port` / `pasv_max_port` | *Data Channel Port Range* | No aplica |
| **Espacio en disco** | Cuotas del sistema (`quota`) | Cuotas de NTFS o de FSRM | Cuotas del sistema |

Cuando un cliente supera el máximo de conexiones, el servidor responde `421 Too many connections` y cierra la conexión de control.

Además, IIS incluye el panel **Sesiones actuales de FTP** (*FTP Current Sessions*), donde se ve quién está conectado, desde qué IP y qué está transfiriendo, y desde donde se puede **desconectar** a un usuario.

!!! info "El rango pasivo también es un límite"
    Cada transferencia simultánea en modo pasivo consume un puerto del rango. Un rango de 100 puertos limita en la práctica a unas 100 transferencias a la vez.

### 5.6 Administración remota segura con SSH y bastionado (Hardening)

<!-- CORREGIDO: numeración (antes 4.3) y varias directivas mal explicadas -->

- La administración de servidores en entornos modernos exige canales cifrados y robustos frente a accesos no autorizados.
- El protocolo **SSH (Secure Shell)** sobre el **puerto 22 TCP** reemplazó a protocolos vulnerables antiguos como Telnet y Rlogin.

#### 5.6.1 Autenticación por parejas de claves asimétricas

La autenticación tradicional por usuario y contraseña es susceptible a ataques de fuerza bruta mediante diccionarios automatizados. La mejor práctica de seguridad consiste en emplear **criptografía de clave pública**:

1. **Clave Privada (*Private Key*):**  
    - Permanece **exclusivamente en el dispositivo cliente** del administrador.
    - Debe protegerse mediante una frase de paso (*passphrase*) que la cifra en disco.
    - **Bajo ninguna circunstancia debe enviarse por la red ni entregarse a terceros**.

1. **Clave Pública (*Public Key*):**  
    - Puede distribuirse libremente sin comprometer la seguridad.
    - Se almacena en el servidor remoto en el fichero:
        - En Linux: `~/.ssh/authorized_keys` del usuario correspondiente.
        - En Windows Server: `C:\ProgramData\ssh\administrators_authorized_keys` (para miembros del grupo Administradores) o `C:\Users\<usuario>\.ssh\authorized_keys`.

1. **Algoritmos recomendados:**
    - **RSA:** Mínimo de 2048 o 4096 bits.
    - **Ed25519:** Algoritmo moderno basado en curvas elípticas (EdDSA), con claves mucho más compactas, mayor velocidad de cálculo y resistencia criptográfica superior frente a ataques.

#### 5.6.2 Bastionado (*Hardening*) del servicio OpenSSH

Para proteger un servidor expuesto a Internet en la nube frente a intrusiones automatizadas, se aplican las siguientes directivas en su fichero de configuración (`/etc/ssh/sshd_config` o `C:\ProgramData\ssh\sshd_config`):

```text
PasswordAuthentication no
PermitRootLogin no
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
AllowGroups sftpusers sshadmins
```

1. **Desactivación de autenticación por contraseña (`PasswordAuthentication no`):**  
   Fuerza que cualquier conexión deba autenticarse obligatoriamente mediante una clave asimétrica válida. Si un atacante lanza un ataque de fuerza bruta con millones de contraseñas de diccionario, no podrá acertar ninguna, porque el servidor no acepta contraseñas.
1. **Desactivación del acceso directo de superusuario (`PermitRootLogin no`):**  
   Impide que se intente iniciar sesión directamente como `root` en Linux. Se debe ingresar con un usuario estándar y posteriormente elevar privilegios mediante `sudo`. En **Windows** esta directiva no aplica a la cuenta `Administrator`, porque OpenSSH usa las cuentas de Windows. Para bloquearla se usa `DenyUsers Administrator` o, mejor, `AllowGroups` con los grupos autorizados.
1. **Limitación de intentos de autenticación (`MaxAuthTries 3`):**  
   Cierra la **conexión** tras tres intentos erróneos. Ojo: un atacante puede volver a conectar y empezar de nuevo, por lo que esta directiva **no frena por sí sola los escaneos masivos**. Para bloquear la IP que falla repetidamente se usa una herramienta como **`fail2ban`**, que lee `/var/log/auth.log` y añade reglas al cortafuegos.
1. **Detección de clientes caídos (`ClientAliveInterval 300` y `ClientAliveCountMax 2`):**  
   El servidor envía un mensaje de comprobación cada 300 segundos y, si el cliente no responde dos veces seguidas, cierra la sesión. Sirve para **liberar sesiones de clientes que han desaparecido** (corte de red, equipo apagado). **No cierra a un usuario conectado que simplemente esté inactivo**, porque su cliente sigue respondiendo. Para cerrar sesiones inactivas en Linux se define la variable de shell `TMOUT=300` (por ejemplo, en `/etc/profile.d/timeout.sh`).
1. **Restricción de usuarios (`AllowGroups`):**  
   Solo los miembros de los grupos indicados pueden iniciar sesión. Es el mecanismo más fiable para reducir la superficie de ataque.

!!! danger "Antes de desactivar las contraseñas"
    **Comprueba que el acceso por clave funciona antes de poner `PasswordAuthentication no`**, y hazlo **abriendo una segunda sesión sin cerrar la primera**. Si activas el cambio con la clave mal instalada, te quedarás **sin acceso al servidor**, y en la nube (AWS) recuperarlo es largo y complicado. Después de editar `sshd_config`, valida la sintaxis con `sudo sshd -t` y reinicia el servicio.



### 7.3 Cuestionario de repaso

1. ¿Por qué FTP usa dos conexiones TCP y qué ventaja aporta separarlas?
1. Un servidor responde `227 Entering Passive Mode (203,0,113,10,195,100)`. ¿A qué IP y a qué puerto debe conectar el cliente?
1. ¿Por qué el modo activo suele fallar cuando el cliente está detrás de un NAT?
1. Un usuario consigue iniciar sesión pero el listado de directorios se queda colgado. Indica dos posibles causas.
1. ¿Qué diferencia hay entre FTPS explícito e implícito? ¿Cuál se considera obsoleto?
1. ¿Es SFTP "FTP con cifrado"? Razona la respuesta.
1. ¿Por qué se desaconseja el protocolo SCP original? ¿Qué hace OpenSSH 9.0 con el comando `scp`?
1. ¿Qué error de vsftpd aparece si la raíz del enjaulado es escribible y cuál es la solución recomendada?
1. En IIS, un usuario tiene permiso de *Escritura* en la regla de autorización pero solo *Lectura* en NTFS. ¿Qué ocurre al subir un fichero?
1. ¿Por qué hay que comprobar el acceso por clave antes de poner `PasswordAuthentication no`?
1. ¿Qué pasa con la configuración pasiva de un servidor en AWS al detener y volver a arrancar la instancia si no tiene Elastic IP?
1. ¿Qué te indica en un log de IIS la línea `STOR /subir.exe 550 5` de un usuario `anonymous`?

??? success "Respuestas (versión del profesor)"
    1. Porque el canal de control permanece abierto para órdenes mientras el de datos se abre solo para transferir. Así el cliente puede enviar órdenes como `ABOR` durante una transferencia larga.
    1. A la IP **203.0.113.10** y al puerto 195 × 256 + 100 = **50020**.
    1. Porque el servidor intenta abrir una conexión entrante hacia una IP privada (la que va en `PORT`) y el cortafuegos o NAT del cliente la descarta como tráfico no solicitado.
    1. El servidor anuncia su IP privada en la respuesta `227`; el rango de puertos pasivos no está abierto en el firewall o el Security Group; no se ha configurado la IP externa; o se está usando modo activo detrás de NAT.
    1. En el explícito se conecta al puerto 21 y se pide el cifrado con `AUTH TLS`. En el implícito se usa un puerto dedicado (990) y el TLS empieza nada más conectar. El **implícito** es el obsoleto.
    1. No. Es un protocolo distinto que funciona como subsistema de SSH, con un solo puerto (22) y autenticación de SSH. Tampoco es FTP tunelizado.
    1. Porque en el protocolo antiguo el servidor decide qué ficheros envía y el cliente no puede verificarlo del todo, así que un servidor malicioso podía sobrescribir ficheros. Desde OpenSSH 9.0 el comando `scp` usa SFTP internamente.
    1. `500 OOPS: vsftpd: refusing to run with writable root inside chroot()`. Se soluciona quitando la escritura a la raíz (`chmod a-w`) y creando una subcarpeta escribible. El atajo es `allow_writeable_chroot=YES`.
    1. El acceso es la intersección de ambos permisos: el usuario podrá leer, pero al subir recibirá `550 Access is denied`.
    1. Porque si la clave no funciona, nadie podrá entrar al servidor al estar las contraseñas desactivadas.
    1. La IP pública cambia, por lo que `pasv_address` o *External IP Address of Firewall* dejan de ser correctos. El login funciona, pero las transferencias fallan por *timeout*.
    1. Un intento de subir un ejecutable por parte de un usuario anónimo, denegado (`550`, error Win32 `5`). Es un evento sospechoso: hay que revisar la IP de origen y valorar deshabilitar el acceso anónimo.

<!-- 
#### 4.4.2 SFTP, SCP y SSH

```bash
sftp usuario@203.0.113.10             # sesión interactiva
sftp -P 2222 usuario@203.0.113.10     # puerto distinto del 22 (P mayúscula)
sftp -i ~/.ssh/id_ed25519 usuario@203.0.113.10   # con clave privada
```

Dentro de la sesión `sftp`: `ls`, `lls` (listado local), `cd`, `lcd`, `pwd`, `lpwd`, `get fichero`, `get -r carpeta`, `put fichero`, `mkdir`, `rm`, `chmod`, `bye`.

```bash
scp informe.pdf usuario@203.0.113.10:/home/usuario/       # subir
scp usuario@203.0.113.10:/var/log/auth.log .              # descargar
scp -r carpeta/ usuario@203.0.113.10:/srv/datos/          # carpeta completa
```

**Generar y copiar un par de claves:**

```bash
ssh-keygen -t ed25519 -C "alumno@aula"      # crea ~/.ssh/id_ed25519 y .pub
ssh-copy-id usuario@203.0.113.10             # instala la clave pública (Linux/macOS)
```

En un **servidor Windows** no existe `ssh-copy-id`. La clave pública se copia a mano en `C:\Users\<usuario>\.ssh\authorized_keys` o, si el usuario es administrador, en `C:\ProgramData\ssh\administrators_authorized_keys`, y hay que ajustar los permisos de este último:

```powershell
icacls.exe "$env:ProgramData\ssh\administrators_authorized_keys" /inheritance:r /grant "Administrators:F" /grant "SYSTEM:F"
```

#### 4.4.3 `curl` y `lftp`

```bash
# Descarga por FTP
curl -u usuari_ventas ftp://203.0.113.10/manual.pdf -O

# FTPS explícito (certificado autofirmado: -k lo acepta)
curl --ssl-reqd -k -u usuari_ventas ftp://203.0.113.10/manual.pdf -O

# Subida por SFTP
curl -u usuario -T informe.pdf sftp://203.0.113.10/home/usuario/

# lftp con FTPS explícito y modo pasivo desactivado (modo activo)
lftp -u usuari_ventas ftp://203.0.113.10
lftp :~> set ftp:ssl-force true
lftp :~> set ssl:verify-certificate no
lftp :~> set ftp:passive-mode off
``` -->