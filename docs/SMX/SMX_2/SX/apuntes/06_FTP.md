---
ciclo: CFGM - Técnico en Sistemas Microinformáticos y Redes
title: Servicios en red
module number: 0227
lesson: UD. 6.0 - Servicio de transferencia de archivos
author: Javier Egea Blasco  
layout: default  
year: 26-27  
keywords: SMX, SMR, SX, SR
schedule: 233h - 7h/w
---

![Descripción de la imagen](./img_6/img_6_1.png){ .img2 .marginbottom40}

**Resultados de aprendizaje y criterios de evaluacion que se evaluarán en esta unidad.**  

| **Resultados de aprendizaje de la unidad didáctica:**|
||
| **RA3. Gestiona servicios de transferencia de ficheros describiendo sus características e instalando los servidores y clientes correspondientes.**|

|**Criterios de evaluación de la unidad didáctica:**|
||
|**a) Se ha establecido la utilidad y modo de operación del servicio de transferencia de ficheros.**|
|**b)** Se ha instalado un servicio de transferencia de ficheros. |
|**c)** Se han creado usuarios y grupos para acceso remoto al servidor.|
|**d)** Se ha configurado el acceso anónimo.|
|**e)** Se han establecido límites en los distintos modos de acceso.|
|**f)** Se ha comprobado el acceso al servidor, tanto en modo activo como en modo pasivo.|
|**g)** Se han realizado pruebas con clientes en línea de comandos y en modo gráfico.|

!!! warning "Nota:"
    Los criterios de evaluación en negrita será evaluados durante la FCT.

## 1 - Presentación y evolución de los servicios de transferencia de ficheros

- La transferencia de archivos a través de redes informáticas constituye uno de los **servicios cliente-servidor** más antiguos y esenciales de la arquitectura TCP/IP.
- Antes del desarrollo de la World Wide Web (www) y del protocolo HTTP(S), la necesidad primordial de los centros de cálculo universitarios y militares era compartir programas ejecutables, conjuntos de datos masivos y documentos entre ordenadores distantes y con **sistemas operativos heterogéneos**.

### 1.1 Evolución histórica: Del RFC 114 al RFC 959

- El protocolo **FTP (File Transfer Protocol)** nació formalmente el 16 de abril de 1971 con la publicación del **RFC 114** por Abhay Bhushan en el MIT, operando sobre las primeras redes de conmutación de paquetes de ARPANET y la pila NCP (*Network Control Program*).
- En 1980 el protocolo se rediseñó en el **RFC 765** para funcionar sobre TCP/IP. ARPANET abandonó definitivamente NCP y adoptó TCP/IP el **1 de enero de 1983**, y en octubre de 1985 se consolidó FTP con la publicación del **RFC 959**, que continúa siendo el estándar fundacional vigente hoy en día.
- A lo largo de las décadas, FTP ha evolucionado mediante diversas ampliaciones (*RFC extensions*), destacando:
   1. **RFC 2228 (FTP Security Extensions):** Introduce mecanismos de autenticación y cifrado mediante comandos como `AUTH TLS`.
   1. **RFC 2428 (FTP Extensions for IPv6 and NATs):** Define los comandos `EPRT` (*Extended Port*) y `EPSV` (*Extended Passive*) para dar soporte al direccionamiento IPv6 y facilitar la interoperabilidad con pasarelas NAT complejas.
   1. **RFC 3659 (Extensions to FTP):** Añade comandos modernos como `MLST` y `MLSD` para obtener listados de ficheros con metadatos estandarizados e información horaria en UTC.
   1. **RFC 4217 (Securing FTP with TLS):** Define el funcionamiento de FTPS explícito sobre la base de la RFC 2228.

### 1.2 FTP y modelo TCP/IP

![Posición de FTP en las capas del modelo TCP/IP](./img_6/img-6-3.png){.sietecinco .margintop10 .marginbottom20 .marco}

- FTP se sitúa en la **Capa de Aplicación** (capa 4 de TCP/IP, que equivale a las capas 5, 6 y 7 del modelo OSI: sesión, presentación y aplicación).
- Para el transporte de la información, se apoya de forma estricta en el protocolo **TCP (Transmission Control Protocol)** en la capa de transporte.
- La elección de TCP (frente a protocolos no orientados a conexión como UDP) es indispensable por tres factores determinantes:  
    1. **Fiabilidad absoluta:** Cada paquete de datos debe ser confirmado mediante ACKs para asegurar que ni un solo byte del fichero transferido se pierda o llegue corrupto.
    1. **Entrega secuencial y ordenada:** Garantiza que los segmentos fragmentados en la red se reensamblen en el destino en el orden exacto.
    1. **Control de flujo y congestión:** Regula la velocidad de transmisión adaptándose a la capacidad del receptor y a las condiciones de congestión de los enlaces de red.

!!! info "Contraejemplo: TFTP (Trivial FTP, RFC 1350)"
    - Existe una versión simplificada llamada **TFTP** que utiliza **UDP (puerto 69)**, no tiene autenticación, ni listado de directorios, ni cifrado, y implementa su propia confirmación por bloques.
    - Se usa en redes locales para el **arranque por red (PXE)** y para cargar firmwares y configuraciones en equipos de red (routers, switches, teléfonos IP).
    - Nunca debe exponerse a Internet.

### 1.3 Modelo cliente-servidor y arquitectura de servicios

![Esquema cliente-servidor de FTP](./img_6/img-6-5.jpeg){.sietecinco .margintop10 .marginbottom20 .marco}

- FTP sigue el paradigma **cliente-servidor**:  
  - El **servidor FTP** es un proceso que permanece a la escucha de peticiones en el puerto TCP 21, esperando que los clientes se conecten y soliciten transferencias de ficheros o listados de directorios.
  - El **cliente FTP** es un programa que se ejecuta en la máquina del usuario final, capaz de establecer la conexión con el servidor, enviar órdenes y recibir datos.

### 1.4 Casos de uso corporativos en la administración de sistemas

A pesar del auge de protocolos web (HTTP/HTTPS) y APIs REST, los servicios de transferencia de ficheros basados en FTP, FTPS y SFTP siguen siendo pilares en las infraestructuras de IT:

1. **Despliegue y mantenimiento de portales web:** Carga de contenidos HTML, scripts PHP, hojas de estilo CSS y elementos multimedia en servidores web de alojamiento (*hosting* compartido o dedicado).
1. **Gestión de dispositivos de red y telecomunicaciones:** Actualización masiva de firmwares e imágenes de sistemas operativos (Cisco IOS, JunOS), y volcado de configuraciones en *switches*, *routers* y cortafuegos.
1. **Copias de seguridad remotas (*backups*):** Automatización nocturna del envío de volcados de bases de datos (SQL) y ficheros de archivo comprimidos hacia servidores de almacenamiento remoto (*off-site*).
1. **Intercambio B2B (*Business-to-Business*):** Intercambio automático de albaranes, facturas electrónicas (EDI) y ficheros de transacciones bancarias entre sistemas centrales de diferentes organizaciones.

### 1.5 Alternativas a FTP para mover ficheros

FTP no es la única forma de compartir ficheros. Conviene saber cuándo usar cada tecnología:

| Tecnología | Puerto(s) | Uso típico | Observaciones |
|---|:---:|---||
| **TFTP** | UDP 69 | Arranque PXE, firmwares y configuraciones de equipos de red | Sin autenticación ni cifrado. Solo en redes locales de confianza |
| **SMB / CIFS** | TCP 445 | Carpetas compartidas en redes Windows (y Samba en Linux) | Pensado para la red local, no para Internet. Se estudia en la unidad de recursos compartidos |
| **rsync (sobre SSH)** | TCP 22 | Copias de seguridad y sincronización incremental | Solo transfiere las diferencias entre ficheros. Alternativa moderna a `scp` |
| **WebDAV** | TCP 80 / 443 | Edición de ficheros remotos sobre HTTP(S) | Atraviesa fácilmente los cortafuegos al usar el puerto 443 |
| **HTTP(S)** | TCP 80 / 443 | Descarga pública de ficheros | Solo descarga de forma habitual. Es lo más sencillo para repositorios públicos |

### 2.2 Tipos de datos: ASCII vs Binario

- El RFC 959 contempla distintos modos de interpretar la información transmitida a través del canal de datos
- Su correcta elección permitirá evitar la corrupción irreversible de los ficheros transferidos, especialmente cuando se trabaja con sistemas operativos heterogéneos (Windows, Linux, macOS):

| Modo de Transferencia | Comando FTP | Comportamiento del protocolo | Tipos de ficheros compatibles | Riesgo de corrupción |
|---|:---:|---|---||
| **Modo ASCII / Texto** | `TYPE A` | - Convierte automáticamente los caracteres de salto de línea entre sistemas operativos emisores y receptores.<br>- En Windows las líneas terminan en `CR+LF` (`\r\n`, bytes `0x0D 0x0A`), mientras que en Linux/UNIX terminan únicamente en `LF` (`\n`, byte `0x0A`). | Ficheros de texto plano (`.txt`, `.html`, `.css`, `.csv`, `.php`). | **Muy alto:** Si se transfiere un ejecutable, imagen o zip en modo ASCII, el servidor alterará los bytes `0x0D` y `0x0A`, destruyendo por completo la estructura del archivo. |
| **Modo Binario / Imagen** | `TYPE I` | Transmite el archivo byte a byte de forma idéntica, sin interpretar ni modificar ningún carácter ni secuencia de escape. | Ejecutables (`.exe`), imágenes (`.png`, `.jpg`), comprimidos (`.zip`, `.tar.gz`), bases de datos, PDFs. | **Nulo:** Conserva la integridad matemática del fichero íntegra. Es el modo por defecto en clientes modernos como FileZilla. |

## 2 - Protocolo FTP (RFC 959)

### 2.1 Canal de control y Canal de datos

La gran particularidad de FTP frente a casi todos los demás protocolos de red (HTTP, SSH o SMTP) radica en que **no utiliza una única conexión para todo**, sino que desacopla la comunicación en **dos conexiones TCP independientes con ciclos de vida y propósitos completamente distintos**:

![Canal de control (puerto 21) y canal de datos entre cliente y servidor FTP](./img_6/img-6-2.jpeg){.cien}

!!! info "Canal de control (Puerto 21 TCP por defecto)"
    - Es la conexión principal (*out-of-band signaling*). Se establece al inicio de la sesión entre el cliente y el puerto de escucha 21 TCP del servidor.
    - Permanece **abierta de forma continua** durante toda la sesión del usuario.
    - Por este canal circulan exclusivamente órdenes cortas en texto ASCII (como `USER`, `PASS`, `LIST`, `RETR`, `QUIT`) emitidas por el cliente y las correspondientes respuestas numéricas de estado de 3 dígitos generadas por el servidor.
    - Por este canal **nunca viaja el contenido de los archivos** ni los listados de directorios.

!!! info "Canal de datos (Puertos variables TCP / Puerto 20 en modo activo)"
    - Es una conexión efímera que se abre **bajo demanda** únicamente cuando el cliente solicita una acción que implica intercambio de información volumétrica: transferir un fichero (subida con `STOR` o descarga con `RETR`) o solicitar el listado de archivos de una carpeta (`LIST` o `NLST`).
    - Una vez finalizada la transmisión del archivo o entregado el listado, el canal de datos **se cierra inmediatamente**. Si el usuario desea descargar otro fichero a continuación, se negociará y abrirá una nueva conexión de datos independiente.

!!! question "💡 ¿Por qué FTP desacopló el control de los datos?"
    - Este diseño permite al cliente enviar órdenes de interrupción (como el comando `ABOR` para abortar una descarga) a través del canal de control mientras un archivo enorme se está descargando por el canal de datos, sin tener que esperar a que termine de llegar la totalidad del flujo de bytes.

### 2.2 Tipos de datos ASCII vs Binario

- El RFC 959 contempla distintos modos de interpretar la información transmitida a través del canal de datos.
- Su correcta elección permitirá evitar la corrupción irreversible de los ficheros transferidos, especialmente cuando se trabaja con sistemas operativos heterogéneos (Windows, Linux, macOS):

| Modo de Transferencia | Comando FTP | Comportamiento del protocolo | Tipos de ficheros compatibles | Riesgo de corrupción |
|---|:---:|---|---||
| **Modo ASCII / Texto** | `TYPE A` | - Convierte automáticamente los caracteres de salto de línea entre sistemas operativos emisores y receptores.<br>- En Windows las líneas terminan en `CR+LF` (`\r\n`, bytes `0x0D 0x0A`), mientras que en Linux/UNIX terminan únicamente en `LF` (`\n`, byte `0x0A`). | Ficheros de texto plano (`.txt`, `.html`, `.css`, `.csv`, `.php`). | **Muy alto:** Si se transfiere un ejecutable, imagen o zip en modo ASCII, el servidor alterará los bytes `0x0D` y `0x0A`, destruyendo por completo la estructura del archivo. |
| **Modo Binario / Imagen** | `TYPE I` | Transmite el archivo byte a byte de forma idéntica, sin interpretar ni modificar ningún carácter ni secuencia de escape. | Ejecutables (`.exe`), imágenes (`.png`, `.jpg`), comprimidos (`.zip`, `.tar.gz`), bases de datos, PDFs. | **Nulo:** Conserva la integridad matemática del fichero íntegra. |

!!! warning "¿Qué modo se usa por defecto?"
    - Según el RFC 959, el tipo por defecto de una sesión FTP es **ASCII** (`TYPE A`). Por eso, con el cliente de consola `ftp`, conviene escribir `binary` antes de transferir ficheros que no sean de texto.
    - **FileZilla** usa por defecto el modo **Auto**: transfiere en ASCII los ficheros cuya extensión está en su lista de tipos de texto y en binario el resto. Se puede forzar en *Editar → Configuración → Transferencias → Tipos de archivo*.
    - **SFTP no tiene este problema**: transfiere siempre los bytes tal cual, sin conversión de saltos de línea.

### 2.3 Repertorio de comandos estándar de FTP (RFC 959)

Las órdenes que viajan por el canal de control son palabras mnemotécnicas de 3 o 4 caracteres en texto plano ASCII seguidas de parámetros y delimitadas por el terminador `CRLF` (`\r\n`):

!!! tip "Autenticación e inicio de sesión:"
    - `USER <nombre>`: Envía el identificador del usuario que desea iniciar sesión.
    - `PASS <contraseña>`: Envía la contraseña de dicho usuario.
    - `QUIT`: Cierra la conexión de control y finaliza la sesión en el servidor.

!!! tip "Navegación e inspección del sistema de ficheros:"
    - `PWD` (*Print Working Directory*): Muestra la ruta del directorio de trabajo actual en el servidor.
    - `CWD <ruta>` (*Change Working Directory*): Cambia al directorio especificado (equivalente a `cd`).
    - `CDUP` (*Change to Parent Directory*): Sube un nivel en el árbol jerárquico de directorios (equivalente a `cd ..`).
    - `MKD <directorio>` (*Make Directory*): Crea una nueva carpeta en la ruta remota.
    - `RMD <directorio>` (*Remove Directory*): Elimina la carpeta remota indicada.

!!! tip "Operaciones de transferencia y gestión de ficheros:"
    - `LIST`: Solicita el listado detallado de ficheros y directorios (permisos, tamaño, fecha de modificación, similar a `ls -la`). Se entrega a través del canal de datos.
    - `NLST` (*Name List*): Solicita una lista simple con únicamente los nombres de los ficheros.
    - `RETR <fichero>` (*Retrieve*): Descarga el archivo solicitado desde el servidor hacia el cliente.
    - `STOR <fichero>` (*Store*): Sube y almacena un archivo desde el cliente en el servidor.
    - `DELE <fichero>` (*Delete*): Elimina el fichero especificado del servidor.
    - `RNFR <origen>` / `RNTO <destino>` (*Rename From / Rename To*): Renombran un fichero. Se envían siempre en pareja.
    - `REST <posición>` (*Restart*): Indica el byte desde el que se reanuda una transferencia interrumpida.
    - `ABOR` (*Abort*): Aborta la transferencia en curso. Se envía por el canal de control.

!!! tip "Negociación del canal de datos:"
    - `PORT <h1,h2,h3,h4,p1,p2>`: Indica al servidor la dirección IP y el puerto TCP en el que el cliente espera la conexión de datos (Modo Activo).
    - `PASV`: Solicita al servidor que abra un puerto pasivo y espere la conexión del cliente (Modo Pasivo).
    - `EPRT` / `EPSV`: Versiones extendidas de `PORT` y `PASV` (RFC 2428) con soporte de IPv6. Se explican en el apartado 2.5.3.
    - `TYPE <A|I>`: Establece el tipo de representación de los datos (`A` para ASCII, `I` para binario/imagen).

<!-- NUEVO: comandos de seguridad y utilidades que el texto menciona pero no listaba -->
!!! tip "Seguridad e información del servidor:"
    - `AUTH TLS`: El cliente solicita cifrar el canal de control con TLS (RFC 2228 y 4217).
    - `PBSZ 0`: Fija el tamaño de búfer de protección. En TLS siempre vale 0.
    - `PROT <P|C>`: Fija el nivel de protección del canal de datos: `P` (*Private*, cifrado) o `C` (*Clear*, sin cifrar).
    - `SYST`: El servidor indica su sistema operativo (por ejemplo, `215 Windows_NT`).
    - `FEAT`: El servidor lista las extensiones que admite (`AUTH TLS`, `EPSV`, `MLST`, `UTF8`...).
    - `SIZE <fichero>` y `MDTM <fichero>`: Tamaño y fecha de modificación de un fichero.
    - `NOOP`: No hace nada. Sirve para mantener viva la conexión de control.

!!! note "No confundir los comandos del protocolo con los comandos del cliente"
    Los comandos anteriores son los que **viajan por la red**. Los clientes de consola (`ftp`, `lftp`) tienen sus propios comandos más amigables, que internamente se traducen a los del protocolo:

    | Escribes en el cliente `ftp` | El cliente envía al servidor |
    |---|---|
    | `open servidor` + usuario y contraseña | `USER` y `PASS` |
    | `ls` / `dir` | `PASV` (o `PORT`) + `LIST` |
    | `cd carpeta` | `CWD carpeta` |
    | `pwd` | `PWD` |
    | `get fichero` | `PASV` (o `PORT`) + `RETR fichero` |
    | `put fichero` | `PASV` (o `PORT`) + `STOR fichero` |
    | `delete fichero` | `DELE fichero` |
    | `mkdir carpeta` | `MKD carpeta` |
    | `binary` / `ascii` | `TYPE I` / `TYPE A` |
    | `bye` / `quit` | `QUIT` |

    Para ver estos comandos en pantalla se puede activar el modo depuración (`debug` en `ftp`, o el panel de mensajes de FileZilla).

### 2.4 Códigos de respuesta del servidor

- Cada vez que el cliente emite una orden por el canal de control, el servidor responde obligatoriamente con un **código numérico de tres dígitos** acompañado de un texto descriptivo legible para humanos.

- La taxonomía del primer dígito categoriza de manera unívoca la respuesta:

![Clasificación de los códigos de respuesta FTP según su primer dígito](./img_6/img-6-4.jpeg){.cien}

| Primer dígito | Tipo de respuesta | Significado |
|:-:|---||
| `1xx` | Positiva preliminar | La orden se ha aceptado y se está iniciando la acción. Hay que esperar otra respuesta |
| `2xx` | Positiva de finalización | La acción se ha completado con éxito |
| `3xx` | Positiva intermedia | La orden se ha aceptado, pero el servidor necesita más información (por ejemplo, la contraseña) |
| `4xx` | Negativa transitoria | La acción no se ha realizado, pero el error puede ser temporal. Se puede reintentar |
| `5xx` | Negativa permanente | La acción no se ha realizado y repetirla igual no servirá. Hay que cambiar algo |

El segundo dígito indica la categoría: `x0x` sintaxis, `x1x` información, `x2x` conexiones, `x3x` autenticación y `x5x` sistema de ficheros.

| Código | Significado canónico del RFC 959 | Contexto habitual en el laboratorio y producción |
|:-:|---||
| `125` | *Data connection already open; transfer starting.* | Variante de `150` cuando el canal de datos ya estaba abierto. |
| `150` | *File status okay; about to open data connection.* | Notificación previa al inicio del flujo de datos en operaciones `LIST`, `RETR` o `STOR`. |
| `200` | *Command okay.* | La orden solicitada (por ejemplo, `TYPE I` o `PORT`) se ha procesado con éxito. |
| `220` | *Service ready for new user.* | Mensaje de bienvenida (*banner*) enviado por el servidor nada más abrir el canal de control en el puerto 21. |
| `221` | *Service closing control connection.* | Respuesta a `QUIT`. La sesión se cierra correctamente. |
| `226` | *Closing data connection. Requested file action successful.* | La transferencia del archivo o el listado del directorio ha finalizado completamente sin errores. |
| `227` | *Entering Passive Mode (h1,h2,h3,h4,p1,p2).* | Respuesta a la orden `PASV`, proporcionando la IP y puerto efímero del servidor para la conexión de datos. |
| `229` | *Entering Extended Passive Mode (\|\|\|puerto\|).* | Respuesta a `EPSV`: solo incluye el puerto, no la IP. |
| `230` | *User logged in, proceed.* | Autenticación correcta de las credenciales introducidas. El usuario entra a su directorio raíz. |
| `234` | *AUTH command OK; starting TLS handshake.* | El servidor acepta `AUTH TLS` y comienza el cifrado (FTPS explícito). |
| `250` | *Requested file action okay, completed.* | Respuesta correcta a `CWD`, `DELE`, `RMD`, `RNTO`... |
| `257` | *"PATHNAME" created.* | Respuesta a `PWD` y a `MKD`: indica la ruta. |
| `331` | *User name okay, need password.* | Respuesta al comando `USER`; el nombre de cuenta es reconocido y el servidor aguarda el comando `PASS`. |
| `421` | *Service not available, closing control connection.* | El servidor está saturado de conexiones o se ha superado el tiempo máximo de inactividad (*timeout*). |
| `425` | *Can't open data connection.* | Fallo de negociación de red al intentar abrir el canal de datos (típico cuando un firewall bloquea los puertos). |
| `426` | *Connection closed; transfer aborted.* | La conexión de datos se cortó a mitad de transferencia (red inestable, `ABOR` o timeout). |
| `450` | *Requested file action not taken. File unavailable (busy).* | Fichero ocupado o bloqueado temporalmente. Se puede reintentar. |
| `500` | *Syntax error, command unrecognized.* | La orden enviada por el cliente no existe o contiene parámetros sintácticamente inválidos. |
| `530` | *Not logged in.* | Credenciales erróneas (usuario/contraseña incorrectos) o acceso anónimo denegado por directiva. |
| `534` | *Request denied for policy reasons.* | El servidor exige TLS y el cliente intenta conectar sin cifrar, o no admite TLS. |
| `550` | *Requested action not taken. File unavailable or access denied.* | **El código de error más frecuente:** El usuario intenta leer, escribir o borrar un fichero sobre el que no tiene permisos NTFS/Linux, o la ruta indicada no existe. |

### 2.5 Modos de transferencia: Modo Activo (PORT) vs Modo Pasivo (PASV)

- La diferencia fundamental entre ambos modos radica en **quién toma la iniciativa para abrir la conexión TCP del canal de datos**:

#### 2.5.1 Modo Activo

![Diagrama de una transferencia FTP en modo activo](./img_6/img-6-6.png){.cien .marco .marginbottom20}

1. El cliente abre la conexión de control desde un puerto local (1035) hacia el puerto 21 del servidor.
1. Antes de transferir, el cliente abre el puerto 1036 en escucha y se lo comunica al servidor con PORT 192,168,1,50,4,12 (puerto = 4 × 256 + 12 = 1036).
1. El servidor confirma el comando con un ACK por el canal de control (21 → 1035).
1. El servidor inicia la conexión de datos desde su puerto 20 hacia la IP del cliente y el puerto 1036, y envía los datos.
1. El cliente confirma la recepción con un ACK (1036 → 20).

!!! question "Actividad"
    :one: ¿Qué comando FTP de envío de datos ilustra la imagen anterior?  
    :two: ¿Qué comando se usaría para enviar datos en vez de recibirlos?

??? success "Solución"
    1. En la imagen es el **servidor quien envía los datos al cliente**, es decir, una descarga con **`RETR`** (el mismo mecanismo se aplica a `LIST`, porque el listado también viaja por el canal de datos).
    1. Para **enviar** un fichero desde el cliente al servidor se usaría **`STOR`**. En ese caso es el cliente quien envía los datos por el canal de datos, pero la conexión se sigue abriendo igual: desde el puerto 20 del servidor hacia el cliente.

!!! warning "Limitaciones del modo activo"
    - Los clientes domésticos y corporativos suelen estar detrás de **un router con NAT/PAT y un cortafuegos con inspección de estado**.
    - El **comando PORT** incluye la IP privada del cliente, que no es alcanzable desde Internet.
    - **Cuando el servidor envía el SYN desde su puerto 20** hacia el puerto del cliente, **el cortafuegos lo trata como tráfico entrante no solicitado y lo descarta** (normalmente en silencio). La conexión de control no sirve de referencia, porque es otra conexión.
    - **Solo funciona si el router tiene un ALG de FTP activo que reescriba la IP y el puerto en PORT y abra el puerto dinámicamente**. Con FTPS el ALG no puede inspeccionar el tráfico, así que la conexión de datos falla igualmente.
    - Por eso en Internet se usa casi siempre **el modo pasivo**, donde es el cliente quien inicia ambas conexiones.

#### 2.5.2 Modo Pasivo

Para solventar el bloqueo originado por los cortafuegos de los clientes, se introdujo el modo pasivo:

![Diagrama de una transferencia FTP en modo pasivo](./img_6/img-6-7.png){.cien .marco .marginbottom20}

1. El cliente abre la conexión de control desde un puerto local (1035) hacia el puerto 21 del servidor.
1. Al necesitar datos, el cliente envía la orden PASV.
1. El servidor reserva un puerto efímero libre (ej. TCP 50020) y responde por el canal de control con 227 Entering Passive Mode (203,0,113,10,195,100). El puerto es 195 × 256 + 100 = 50020.
1. El cliente inicia la conexión de datos desde otro puerto local (1036) hacia el puerto 50020 del servidor. El servidor responde con SYN-ACK y el cliente cierra el handshake con ACK.
1. Como el cliente inicia ambas conexiones (1035 → 21 y 1036 → 50020), los cortafuegos locales y los routers NAT admiten los paquetes de respuesta en estado ESTABLISHED / RELATED.

#### 2.5.3 Modos extendidos: EPRT y EPSV

- El RFC 2428 definió `EPRT` y `EPSV` para soportar IPv6, porque `PORT` y `PASV` solo pueden transportar direcciones IPv4 de 32 bits.
- Con **`EPSV`** el servidor responde únicamente con el puerto: `229 Entering Extended Passive Mode (|||50020|)`. **No envía su IP**, y el cliente usa la misma dirección con la que abrió el canal de control.
- Esto **atenúa el problema de la IP privada** del apartado 2.6: aunque el servidor no conozca su IP pública, el cliente conectará a la dirección correcta. Sigue siendo necesario limitar y abrir el rango de puertos pasivos.
- Los clientes modernos (FileZilla, `curl`, `lftp`) prueban `EPSV` primero y recurren a `PASV` si el servidor no lo admite.

### 2.6 Problemática del Modo Pasivo en entornos NAT y Cloud (AWS)

- El modo pasivo evita que el cliente tenga que aceptar conexiones entrantes, pero traslada el problema al servidor: si el servidor está detrás de un NAT o en la nube (por ejemplo, AWS), hay que configurarlo para que el cliente pueda alcanzar el puerto de datos.

- Caso sin configurar, donde la conexión de datos falla.
    ![Fallo del modo pasivo cuando el servidor anuncia su IP privada](./img_6/img-6-8.png){.cien .marco .marginbottom20 .margintop10}

- Puntos a configurar:  

    !!! tip ":one: - El servidor desconoce su IP pública."
        - En AWS EC2, la máquina virtual solo ve su IP privada (ej. 172.31.25.100).
        - La IP pública la gestiona el Internet Gateway de Amazon, que hace la traducción.
        - Sin configuración adicional, el servidor responde a PASV con su IP privada: 227 Entering Passive Mode (172,31,25,100,195,100).
        - El cliente intenta conectarse a esa IP, que no es enrutable desde Internet, y la conexión termina por timeout.

    !!! tip ":two: - Hay que indicar la IP pública en el servidor."
        - El administrador debe configurar la IP pública para que se envíe en la respuesta 227:
        - En vsftpd: parámetro `pasv_address`.
        - En IIS (Windows): campo *External IP Address of Firewall* (en la característica *Compatibilidad con firewall FTP* del sitio).
        - En AWS conviene usar una **Elastic IP**, porque la IP pública normal **cambia al detener y volver a iniciar la instancia**. Como en las prácticas se detienen las instancias al terminar (apartado 5.8), sin Elastic IP habría que reconfigurar la IP pública del servidor FTP en cada sesión.
  
    !!! tip ":three: - Hay que limitar el rango de puertos pasivos."
        - Por defecto, el servidor puede elegir cualquier puerto efímero del sistema (unos 16.000 en Windows, más de 28.000 en Linux).
        - Abrir un rango tan grande en el cortafuegos es inviable e inseguro. Se debe fijar un rango reducido, por ejemplo del 50000 al 50100, y dimensionarlo según las transferencias simultáneas esperadas (cada transferencia usa un puerto).
        - En vsftpd: parámetros `pasv_min_port` y `pasv_max_port`.
        - En IIS: *Data Channel Port Range* en *Compatibilidad con firewall FTP* del nodo del servidor.
  
    !!! tip ":four: - Hay que abrir los puertos en todos los cortafuegos."
        Deben permitirse las conexiones entrantes en:
         1. El Security Group de AWS (Inbound Rules): puerto 21 (control) y el rango pasivo (50000-50100).
         1. El cortafuegos del sistema operativo (Windows Firewall o iptables/ufw): los mismos puertos.
        !!! note "Los Security Groups son stateful, así que no hace falta una regla de salida para las respuestas."

- Escenario con `pasv_address` configurado con la IP pública. El Internet Gateway reenvía el tráfico hacia la IP privada del servidor.
    ![Modo pasivo funcionando con la IP pública configurada en el servidor](./img_6/img-6-9.png){.cien .marco .marginbottom20 .margintop10}

!!! example "Resumen de la configuración pasiva en vsftpd"
    ```ini
    pasv_enable=YES
    pasv_min_port=50000
    pasv_max_port=50100
    pasv_address=203.0.113.10
    ```

## 3 - Seguridad en los protocolos de transferencia y acceso remoto

### 3.1 Vulnerabilidades del protocolo FTP tradicional

- El protocolo FTP original fue concebido en los años 70 y fijado en su forma actual en 1985, bajo un paradigma de confianza mutua dentro de redes académicas cerradas.
- Como consecuencia, **carece por completo de mecanismos criptográficos nativos**:  
    1. **Exposición total de credenciales:** Las órdenes `USER` y `PASS` viajan en texto plano por el canal de control. Cualquier analizador de protocolos conectado a la red local o en puntos intermedios de enrutamiento puede interceptar las contraseñas sin esfuerzo (*sniffing*  + `Wireshark`).
    1. **Intercepción y manipulación de datos:** Los archivos transferidos carecen de firmas de integridad o cifrado confidencial, permitiendo a un atacante en posición de intermediario (*Man-in-the-Middle*) leer el contenido o inyectar código malicioso en descargas de ejecutables.

### 3.2 FTPS: FTP sobre TLS

- FTPS añade cifrado TLS al protocolo FTP sin cambiar su modelo de comandos.
- La RFC 4217 define su funcionamiento, basado en la extensión de seguridad de la RFC 2228.
- El servidor se identifica con un certificado digital X.509.

#### 3.2.1 FTPS explícito (FTPES)

1. El cliente se conecta al puerto 21 TCP en texto claro y recibe el banner de bienvenida.
1. El cliente envía AUTH TLS para pedir que se cifre la conexión. Si el servidor acepta, responde 234.
1. Ambos realizan el handshake TLS. El servidor presenta su certificado y el cliente lo valida. Desde ese momento, el canal de control va cifrado con el algoritmo negociado.
1. El cliente envía USER y PASS ya por el canal cifrado.
1. Para cifrar también los datos, el cliente envía PBSZ 0 y PROT P (nivel Private). Sin PROT P, los datos viajan en claro.
1. Si el servidor no admite TLS (por ejemplo, responde 534), es el cliente quien decide si continúa sin cifrar o aborta.

#### 3.2.2 FTPS implícito (en desuso)

1. El cliente se conecta a un puerto dedicado: 990 TCP para control (y 989 TCP como puerto de origen de datos en modo activo).
1. El handshake TLS se realiza nada más abrir la conexión, antes de cualquier comando FTP. No existe AUTH TLS.
1. Estado actual: no está estandarizado y se considera obsoleto. Requiere puertos adicionales y no permite negociar capacidades como el explícito. Aun así, sigue presente en sistemas heredados (IIS y vsftpd todavía lo admiten).

!!! warning "Una consecuencia práctica que enlaza con el modo activo y pasivo:"
    - Como el canal de control va cifrado, los ALG de los routers no pueden leer PORT ni 227.
    - Por eso en FTPS conviene usar **el modo pasivo con un rango de puertos fijo y la IP externa configurada**.

### 3.3 SFTP: SSH File Transfer Protocol (El estándar seguro monocanal)

Existe una confusión conceptual muy extendida: **SFTP NO es FTP con cifrado**. Tampoco es FTP "tunelizado" dentro de SSH ni *Simple FTP*.

- **SFTP (SSH File Transfer Protocol)** es un protocolo totalmente independiente, diseñado desde cero por el grupo de trabajo `secsh` de la IETF como un **subsistema de SSH-2 (Secure Shell)**. Es un protocolo de **acceso remoto a ficheros**: permite transferir, pero también listar, renombrar, borrar, cambiar permisos y reanudar transferencias. Nunca se publicó como RFC definitivo (quedó como borrador, *draft*), pero la versión 3 está implementada de forma universal.
- **Arquitectura de conexión única (Monocanal):** A diferencia de la doble conexión de FTP, SFTP canaliza absolutamente todo (autenticación, navegación, listados, transferencias y control de flujo) a través de **un único puerto TCP: el puerto 22**.
- **Beneficios operativos determinantes:**
    1. **Cero problemas con NAT y cortafuegos:** Basta con permitir el puerto 22 TCP en los grupos de seguridad y reglas de red. No requiere rangos de puertos efímeros ni configuraciones de IP pública pasiva.
    1. **Cifrado extremo a extremo nativo:** Todo el canal viaja protegido por los algoritmos de intercambio de claves Diffie-Hellman y cifrados simétricos de alta seguridad (ChaCha20, AES-GCM).
    1. **Autenticación avanzada:** Se integra de forma nativa con los mecanismos de autenticación de SSH, permitiendo el acceso tanto por contraseñas como mediante **parejas de claves asimétricas pública/privada** sin intervención de contraseñas.

### 3.4 SCP: Secure Copy Protocol

- Es una utilidad de transferencia punto a punto no interactiva basada en el protocolo `rcp` (*Remote Copy*) de los sistemas BSD, operando igualmente sobre el túnel seguro de **SSH (puerto 22 TCP)**. Para copiar, el cliente abre una sesión SSH y ejecuta en el servidor el propio comando `scp` en modo origen o destino.
- **Diferencia con SFTP:** SCP está orientado a la copia directa de archivos mediante una orden puntual de línea de comandos (ej. `scp archivo.txt usuario@servidor:/ruta/`). No mantiene una sesión interactiva de gestión del sistema de ficheros. SFTP, por contra, permite además reanudar descargas, listar directorios, crear o borrar carpetas y modificar permisos y atributos de ficheros.
- **¿Por qué se desaconseja?** El protocolo SCP/RCP original deja que sea el **servidor** quien decida qué nombres de fichero envía, sin que el cliente pueda comprobarlo del todo. Un servidor malicioso o comprometido podía sobrescribir ficheros del cliente. Es un defecto de diseño y no se corrige sin romper la compatibilidad.
- **Situación actual:** desde **OpenSSH 9.0**, el comando `scp` transfiere internamente usando **SFTP**. El comando se mantiene por comodidad (sintaxis conocida), pero el protocolo antiguo ya no se usa por defecto. Para scripts nuevos se recomienda `sftp` o `rsync` sobre SSH.

### 3.5 Tabla resumen de protocolos

| Criterio técnico | FTP clásico (RFC 959) | FTPS Explícito (FTPES) | FTPS Implícito (Legacy) | SFTP (SSH File Transfer) | SCP (Secure Copy) |
|---|:---:|:---:|:---:|:---:||
| **Protocolo base** | FTP | FTP + TLS/SSL | FTP + TLS/SSL | SSH-2 (Subsistema) | SSH-2 (ejecuta `scp` en remoto sobre la sesión) |
| **Cifrado de datos y credenciales** | ❌ No (Texto claro) | ✔️ Sí (TLS 1.2 / 1.3) | ✔️ Sí (TLS 1.2 / 1.3) | ✔️ Sí (Cifrado SSH) | ✔️ Sí (Cifrado SSH) |
| **Puertos de red utilizados** | TCP 21 (control) + TCP 20/dinámicos (datos) | TCP 21 (control) + Puertos pasivos (datos) | TCP 990 (control) + TCP 989/dinámicos | **Únicamente TCP 22** | **Únicamente TCP 22** |
| **Número de conexiones TCP** | 2 independientes | 2 independientes | 2 independientes | **1 única multiplexada** | **1 única conexión** |
| **Complejidad en NAT / Firewalls** | Muy alta (bloqueo en modo activo) | Alta (requiere abrir rango pasivo e IP pública) | Alta (requiere abrir puertos específicos) | **Mínima (solo requiere abrir el puerto 22)** | **Mínima (solo requiere abrir el puerto 22)** |
| **Mecanismo de autenticación** | Usuario / Contraseña en texto plano | Usuario / Contraseña (cifradas por TLS). **El certificado X.509 identifica al servidor**; el del cliente es opcional | Usuario / Contraseña (cifradas por TLS). **El certificado X.509 identifica al servidor**; el del cliente es opcional | Contraseña o **Claves asimétricas (RSA/Ed25519)** | Contraseña o **Claves asimétricas (RSA/Ed25519)** |
| **Interoperabilidad interactiva** | Sí (cliente gráfico y consola) | Sí (cliente gráfico y consola) | Sí (compatibilidad reducida) | Sí (FileZilla, consola interactiva `sftp`) | No (comando directo de copia puntual) |
| **Estado actual (en desuso vs. uso vigente)** | 🚫 **En desuso.** No debe usarse en redes no confiables: expone credenciales y datos. Solo se tolera en redes aisladas o por compatibilidad con equipos antiguos. | ✅ **Vigente.** Es la forma estándar de FTPS (RFC 4217). Se usa cuando se necesita mantener infraestructura FTP con cifrado y certificados. | 🚫 **En desuso (legacy).** Nunca fue estandarizado oficialmente (anterior a RFC 4217). Solo se mantiene por compatibilidad; se recomienda migrar a FTPES o SFTP. | ✅ **Recomendado.** Es el estándar de facto actual para transferencias seguras de ficheros, en servidores, automatización y entornos cloud. | ⚠️ **Obsoleto / desaconsejado.** El protocolo SCP/RCP original tiene debilidades de seguridad conocidas. OpenSSH 9.0+ lo implementa internamente sobre SFTP, y el comando `scp` se mantiene solo por comodidad. Se recomienda `sftp` o `rsync` sobre SSH. |

### 3.6 Verificación de la identidad del servidor

Hasta ahora hemos visto cómo el servidor identifica al usuario. Pero el **cliente también debe comprobar que habla con el servidor auténtico**, y no con un atacante que se hace pasar por él (*Man-in-the-Middle*).

#### 3.6.1 En SSH/SFTP: la huella de la clave del servidor

1. En la **primera conexión**, el cliente muestra un aviso como este:
       ```text
       The authenticity of host '203.0.113.10' can't be established.
       ED25519 key fingerprint is SHA256:3b0kR...q9Yw.
       Are you sure you want to continue connecting (yes/no/[fingerprint])?
       ```

1. El administrador debería **comparar esa huella con la real** del servidor, que se obtiene en el propio servidor con:
       ```bash
       ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
       ```

1. Al aceptar, la clave se guarda en `~/.ssh/known_hosts` del cliente.
1. En conexiones posteriores, si la clave **cambia**, el cliente muestra `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` y se niega a conectar. Puede ser una reinstalación legítima del servidor... o un ataque. Si es legítimo, se elimina la entrada antigua con `ssh-keygen -R servidor`.

#### 3.6.2 En FTPS: el certificado X.509

- El cliente valida que el certificado esté **firmado por una CA de confianza**, que el nombre del certificado **coincida con el del servidor** y que **no esté caducado**.
- En el laboratorio se suele usar un **certificado autofirmado** (sin CA). Por eso FileZilla muestra el diálogo *Certificado desconocido* con la huella del certificado, y el usuario decide si confiar en él (`Confiar siempre en este certificado`).
- En producción debe usarse un certificado emitido por una CA reconocida (por ejemplo, Let's Encrypt), para que los clientes no tengan que aceptar avisos que acostumbran a ignorar.

!!! warning "Aceptar sin leer anula el cifrado"
    Si el usuario acepta siempre cualquier aviso, el cifrado sigue existiendo, pero un atacante en medio podría presentar su propia clave o certificado y descifrar todo el tráfico.

## 4 - Ecosistema de software: Servidores y Clientes (Windows y Linux)

### 4.1 Software de Servidor

- **Internet Information Services (IIS - Rol Servidor FTP):** Servidor FTP empresarial desarrollado por Microsoft e integrado de forma nativa en las ediciones de Windows Server. Proporciona administración centralizada mediante interfaz gráfica (`inetmgr`) o PowerShell, soportando FTPS (explícito, y también implícito si se enlaza al puerto 990), aislamiento de usuarios basado en directorios o Active Directory, y registro de logs en formato W3C.

!!! warning "IIS no ofrece SFTP"
    El servidor FTP de IIS solo implementa FTP y FTPS. Para ofrecer **SFTP** en Windows hay que instalar **OpenSSH Server**.

- **vsftpd (Very Secure FTP Daemon):** Servidor FTP estándar de referencia en distribuciones Linux (Ubuntu, Debian, Red Hat). Reconocido por su seguridad extrema frente a desbordamientos de búfer, bajo consumo de recursos y alto rendimiento. Su configuración reside en el fichero de texto plano `/etc/vsftpd.conf` en Debian y Ubuntu, y en `/etc/vsftpd/vsftpd.conf` en Red Hat y derivadas.
- **OpenSSH Server (`sshd`):** Servicio de administración y acceso remoto multiplataforma que proporciona simultáneamente servicios de consola remota, SFTP y SCP. Disponible de forma nativa tanto en distribuciones Linux (`/etc/ssh/sshd_config`) como característica opcional en Windows Server (`C:\ProgramData\ssh\sshd_config`).

### 4.2 Software de Cliente

- **FileZilla Client:** Herramienta gráfica multiplataforma (Windows, Linux, macOS) líder en el sector. Presenta una interfaz de doble panel (árbol local a la izquierda y árbol remoto a la derecha), con soporte nativo para FTP, FTPS y SFTP, gestor de sitios protegidos y reanudación automática de transferencias interrumpidas.
- **WinSCP:** Cliente gráfico para Windows de SFTP, SCP y FTP(S). Muy usado en administración y permite automatizar tareas con scripts.
- **PuTTY y PuTTYgen:** Suite de utilidades de conectividad para entornos Windows. Permite el acceso a la consola SSH remota de servidores y, mediante la herramienta **PuTTYgen**, la generación, conversión y gestión de parejas de claves criptográficas en formato propietario `.ppk` (*PuTTY Private Key*).
- **Clientes integrados de consola (CLI):** Utilidades nativas en terminales de Linux y PowerShell en Windows, como `ftp`, `sftp`, `scp`, `ssh` y `curl`. Otros clientes de consola muy completos son `lftp` (Linux) y `curl`.

### 4.3 Instalación de los servicios en Windows y Linux

#### 4.3.1 Tarea-RA3-CEb-1 - Servidor FTP de IIS (Windows Server) y OpenSSH

!!! warning "Obligatorio seguir las normas para la presentación de trabajos escritos."

- En esta tarea se abordará la puesta en marcha de dos servicios de transferencia de ficheros sobre un servidor Windows, con enfoques y niveles de seguridad distintos.
- Por un lado, se instalará y configurará el **servicio FTP de Microsoft IIS** (**I**nternet **I**nformation **S**ervices), que permite publicar un sitio FTP con control de usuarios, permisos de acceso, aislamiento de directorios y cifrado opcional mediante FTPS (TLS/SSL con certificado X.509).
- Por otro lado, se desplegará **OpenSSH Server**, que ofrece SFTP a través de un único puerto (TCP 22) y admite autenticación por contraseña o por claves asimétricas.

##### 4.3.1.1 Lanzar una instancia EC2 con Windows Server 2025 en AWS

- En la consola de **EC2** lanzar una instancia con los siguientes parámetros:

    ==Realizar captura de pantalla==  

    | Parámetro de configuración | Valor requerido |
    |||
    | **Nombre** | `Servidor_FTPSSH` |
    | **Imagen de aplicaciones** | `Microsoft Windows Server 2025 Base` (64 bits x86) |
    | **Tipo de instancia** | **`t3.large`** (Recomendado — 2 vCPU, 8 GiB RAM) |
    | **Par de claves** | `vockey` (par de claves RSA `.pem` proporcionado por AWS Academy) |
    | **Configuración de red** | VPC predeterminada (**172.31.0.0/16**) |
    | **Configuración de red** | Subred (**172.31.32.0/20**) |
    | **Configuración de red** | Asignar IP pública automáticamente (**Habilitar**) |
    | **Firewall (grupos de seguridad)** | Crear grupo de seguridad / Nombre: SG-WindowsServer-FTP |
    | **Configurar almacenamiento** | `30 GiB` gp3 (SSD de uso general) |

##### 4.3.1.2 Preparación de la instancia en AWS y apertura de puertos

Antes de configurar los servicios en la máquina, debemos configurar el **Security Group** de AWS para que autorice las conexiones RDP, SSH y los puertos requeridos por FTP.

1. Acceder a la consola de AWS → **EC2** → Seleccionar nuestra instancia → en la tabla resumen buscar **Seguridad** y hacer clic en **Grupos de seguridad**.

1. En la sección **Reglas de entrada** → pulsar en el botón **Editar reglas de entrada** → **Agregar regla**:  
![Pulsar el botón Agregar regla en Reglas de entrada](./img_6/04_boton_agregar_regla.png){.marco .leftcincocero .margintop10 .marginbottom20}

1. Añadir las 5 reglas requeridas:
    1. **RDP:** Puerto `3389` TCP (para administrar gráficamente la máquina).
    1. **SSH:** Puerto `22` TCP (para el servidor OpenSSH).
    1. **FTP Control:** Puerto `21` TCP.
    1. **FTP Pasivo (Windows):** Rango de puertos `50000-50100` TCP.
    1. **FTP Pasivo (Ubuntu):** Rango de puertos `40000-40100` TCP.

    ==Realizar captura de pantalla==  
    ![Tabla de reglas de entrada del Security Group completada](./img_6/06_tabla_reglas_entrada.png){.marco .margintop10}

##### 4.3.1.3 Conexión RDP a la instancia de Windows Server

- Para administrar gráficamente nuestra instancia nos conectaremos a través del protocolo **RDP (Remote Desktop Protocol)** utilizando el cliente nativo de Windows (*Conexión a Escritorio remoto* / `mstsc`).
- Como las máquinas desplegadas en AWS EC2 se crean con una contraseña aleatoria y cifrada, debemos descifrarla primero utilizando la clave privada `.pem`.

!!! warning "Atención al inicio de sesión en ordenadores con dominio del instituto (SICE / Dominio corporativo)"
    - Si realizamos la práctica desde un equipo del aula que está integrado en un dominio corporativo o educativo, Windows asumirá por defecto que el usuario pertenece al dominio del centro (ej. `CENTRO\Administrator`). Esto provocará un fallo de credenciales erróneas.
    !!! success "Solución"
        - Pulsar en **Más opciones** → **Usar otra cuenta** → escribir como **Nombre de usuario**: `.\Administrator`

##### 4.3.1.4 Instalación del rol Servidor FTP (IIS)

1. En **Server Manager**, pulsar en el enlace central **Add roles and features**.
![Acceso a Agregar roles y características desde Server Manager](./img_6/11_server_manager_add_roles.png){.marco .margintop10 .marginbottom20}

1. Avanzar por las pantallas preliminares (**Before You Begin**, **Installation Type** y **Server Selection**) manteniendo los valores por defecto pulsando **Next**.
1. En la pantalla **Server Roles**:
   - Marcar la casilla **Web Server (IIS)** (si aparece la ventana emergente solicitando características requeridas, confirmar haciendo clic en **Add Features**).
1. Avanzar por **Features** y **Web Server Role (IIS)** hasta llegar a la pantalla **Role Services**:
   - Desplegar la categoría **FTP Server** y marcar las casillas **FTP Service** y **FTP Extensibility**.
   - Verificar que en **Management Tools** queda marcada la **IIS Management Console**.  
   ==Realizar captura de pantalla==  
    ![Selección de los servicios de rol FTP Server en IIS](./img_6/12_iis_ftp_role_services.png){.marco .margintop10 .marginbottom20}
1. En la pantalla **Confirmation**, revisar los elementos y pulsar el botón **Install**.
1. Una vez completado el proceso, la barra de progreso mostrará el mensaje **Installation succeeded** y se activará el botón **Close**.  
==Realizar captura de pantalla==  
![Instalación completada con éxito de IIS y FTP Server](./img_6/13_instalacion_completada_iis_ftp.png){.marco .margintop10 .marginbottom20}

##### 4.3.1.5 Instalación del rol Servidor FTP (IIS) por CLI

1. Como método alternativo a la interfaz gráfica, podremos usar una línea de comandos.
1. Abrir una consola de `PowerShell` como **administrador**.
1. Para instalar el rol FTP (IIS) ejecutaremos los siguientes comandos:

    !!! warning "No ejecutar los comandos si ya habeís instalado los roles en el punto anterior."
       ```powershell
       Install-WindowsFeature -Name Web-Server, Web-Ftp-Server, Web-Ftp-Service, Web-Ftp-Ext, Web-Mgmt-Console
       ```

##### 4.3.1.6 Comprobar los servicios

- Para comprobar que los servicios se han instalado correctamente, ejecutaremos el siguiente comando.

       ```powershell
       Get-WindowsFeature Web-Ftp*
       ```

    ==Realizar captura de pantalla==  
    ![Instalación completada con éxito de IIS y FTP Server](./img_6/img-6-10.png){.margintop10 .marginbottom20}

##### 4.3.1.7 Instalación y activación del Servidor OpenSSH

- En las imágenes oficiales de Windows Server proporcionadas por Amazon Web Services (AWS EC2), la característica de **OpenSSH Server** ya viene preinstalada en el sistema como característica opcional (**Optional feature**), por lo que únicamente es necesario verificar su presencia e iniciar su servicio.

    !!! tip "Comprobación gráfica mediante Configuración:"
        1. Pulsar el botón **Inicio** de Windows → hacer clic en **Settings**.
        1. Ir a **System** → **Optional features**.
        1. En la sección **Added features** (Características añadidas), escribir `ssh` en el filtro de búsqueda.
        1. Comprobar que **OpenSSH Server** figura ya como instalado (la casilla de selección solo sirve si deseamos desinstalar el servicio).
        1. Pulsar **Close** para cerrar la ventana.  
        ==Realizar captura de pantalla==
        ![Comprobación de OpenSSH Server preinstalado en Optional features](./img_6/14_openssh_server_optional_features.png){.marco .leftcincocero .margintop10 .marginbottom20 }

    !!! tip "Inicio y arranque del servicio OpenSSH (Consola gráfica de Servicios):"
        1. Pulsar `Windows + R`, escribir `services.msc` y pulsar Enter (o desde **Server Manager** -> menú superior **Tools** -> **Services**).
        1. Localizar en la lista el servicio **OpenSSH SSH Server**.
        1. Hacer clic derecho sobre él → ir a **Properties**.
            1. Cambiar el **Tipo de inicio** (**Startup type**) a **Automático** (**Automatic**).
            1. Pulsar en el botón **Iniciar** (**Start**).
            1. Pulsar **OK**.  
        ==Realizar captura de pantalla==
        ![Servicio OpenSSH SSH Server en ejecución y en inicio automático](./img_6/15_servicio_openssh_running.png){.marco .cien .margintop10 .marginbottom20}

    !!! abstract "Alternativa por PowerShell"
        - Abrir una consola de **PowerShell como Administrador** y ejecutar:  
        ```powershell
        Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
        Start-Service sshd
        Set-Service -Name sshd -StartupType Automatic
        ```

- Normalmente la habilitación de OpenSSH crea una regla en el firewall de windows. Verificaremos si esa regla existe con:
       ```powershell
       Get-NetFirewallRule -Name *ssh*
       ```
    ==Realizar captura de pantalla==
    ![img](./img_6/img-6-18.png){ .cien  .marginbottom20}

- Si no aparece la regla, la crearemos con:
       ```powershell
       New-NetFirewallRule -Name sshd -DisplayName "OpenSSH Server (sshd)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
       ```

##### 4.3.1.8 Crear un usuario local y la estructura de carpetas

- Previamente crearemos un usuario y su contraseña con los siguiente comandos.
- Luego crearemos una carpeta raíz, que es la que se publicará por FTP.

       ```bash
       # Crear y almacenar la contraseña de forma segura 
       $pwd = Read-Host -AsSecureString "Contrasenya"

       # Agregar el usuario local con la contraseña y que no caduque
       New-LocalUser -Name "usuario" -Password $pwd -PasswordNeverExpires

       # Asignar una carpeta al usuario (C:\FTP_raiz\documentos) y crearla si no existe
       New-Item -ItemType Directory -Path C:\FTP_raiz\documentos -Force
       ```

##### 4.3.1.9 Permisos NTFS

- **NTFS (New Technology File System)** es el sistema de archivos que usa Windows para organizar y guardar los datos en el disco.
- Cuando el FTP de IIS recibe una operación, se comprueban **2 capas de permisos**, y las dos deben permitir la acción:
    1. **Reglas de autorización de FTP (en IIS)**: "¿puede este usuario leer/escribir por FTP?"
    1. **Permisos NTFS (en el disco)**: "¿puede este usuario leer/escribir en esta carpeta de Windows?"

    ==Realizar captura de pantalla==
       ```bash
       icacls C:\FTP_raiz /grant "usuario:(OI)(CI)M"
       ```

    !!! info "Explicación del comando"
        |Parte|Significado|
        |||
        |usuario|Usuario al que se da el permiso|
        |M|Modify: leer, escribir, modificar y borrar|
        |(OI)|Object Inherit: lo heredan los archivos de dentro|
        |(CI)|Container Inherit: lo heredan las subcarpetas|

##### 4.3.1.10 Crear el sitio FTP

- Creamos el sitio FTP en IIS para poder acceder a él mediante el servicio FTP.

    ==Realizar captura de pantalla==
       ```bash
       # 1. Cargar el módulo de administración de IIS
       Import-Module WebAdministration
       # 2. Crear el sitio FTP
       New-WebFtpSite -Name "MiSitioFTP" -Port 21 -PhysicalPath "C:\FTP_raiz" -Force
       ```

##### 4.3.1.11 Autenticación y SSL

- Configuramos cómo se identifican los usuarios en el sitio FTP (activando la autenticación básica con usuario y contraseña y desactivando el acceso anónimo)
- También se dejará **el cifrado SSL/TLS como opcional**, para que clientes sencillos como ftp.exe puedan conectarse sin cifrar.

       ```bash
       # Cargar el módulo de administración de IIS
       Import-Module WebAdministration
       
       # Configurar la autenticación básica de usuario
       Set-ItemProperty "IIS:\Sites\MiSitioFTP" -Name ftpServer.security.authentication.basicAuthentication.enabled -Value $true
       
       # Configurar la autenticación anónima (desactivada) 
       Set-ItemProperty "IIS:\Sites\MiSitioFTP" -Name ftpServer.security.authentication.anonymousAuthentication.enabled -Value $false
       
       # Configurar el cifrado SSL/TLS como opcional
       Set-ItemProperty "IIS:\Sites\MiSitioFTP" -Name ftpServer.security.ssl.controlChannelPolicy -Value 0
       Set-ItemProperty "IIS:\Sites\MiSitioFTP" -Name ftpServer.security.ssl.dataChannelPolicy -Value 0
       ```

##### 4.3.1.12 Autorización (lectura y escritura para el usuario)

- Configuramos los permisos de acceso al sitio FTP para el usuario creado previamente, permitiendo lectura y escritura.

       ```powershell
       Add-WebConfiguration "/system.ftpServer/security/authorization" -Value @{accessType="Allow"; users="usuario"; permissions=3} -PSPath IIS:\ -Location "MiSitioFTP"
       ```

##### 4.3.1.13 Modo pasivo (rango y IP externa)

- Abriremos una consola de `PowerShell` y ejecutaremos los siguientes comandos.
- Los 2 primeros comandos definirán los puertos que usará el servicio FTP, para el canal de datos (50000-50100).
- El tercero indicará la IP pública con la que el servidor se anunciará a los clientes en modo pasivo.

       ```powershell
       # 1. Cargar el módulo de administración de IIS
       Import-Module WebAdministration
       
       # 2. Rango de puertos pasivos del canal de datos (global)
       Set-WebConfigurationProperty -PSPath 'MACHINE/WEBROOT/APPHOST' -Filter "system.ftpServer/firewallSupport" -Name lowDataChannelPort -Value 50000
       Set-WebConfigurationProperty -PSPath 'MACHINE/WEBROOT/APPHOST' -Filter "system.ftpServer/firewallSupport" -Name highDataChannelPort -Value 50100
       
       # 3. IP pública que se anunciará a los clientes en modo pasivo (por sitio)
       Set-WebConfigurationProperty -PSPath 'MACHINE/WEBROOT/APPHOST' -Filter "/system.applicationHost/sites/site[@name='MiSitioFTP']/ftpServer/firewallSupport" -Name externalIp4Address     -Value "3.88.4.151"
       
       # 5. Reiniciar el servicio FTP para aplicar los cambios
       Restart-Service ftpsvc
       ```

##### 4.3.1.14 Firewall de Windows

- Definiremos las reglas de firewall de windows para el servicio FTP.

       ```powershell
       # Abrir el el puerto de control 21 en el firewall de Windows
       New-NetFirewallRule -DisplayName "FTP 21" -Direction Inbound -Protocol TCP -LocalPort 21 -Action Allow
       # Abrir el rango pasivo en el firewall de Windows
       New-NetFirewallRule -DisplayName "FTP pasivo" -Direction Inbound -Protocol TCP -LocalPort 50000-50100 -Action Allow
       # Reiniciar el servicio FTP para aplicar los cambios
       Restart-Service ftpsvc
       ```

##### 4.3.1.15 Arrancar y verificar

- Finalmente arrancaremos el servicio y comprobaremos si está operativo.

    ==Realizar captura de pantalla==
       ```powershell
       Restart-Service ftpsvc
       Get-Website
       Get-Service ftpsvc
       ```

##### 4.3.1.16 Primeras pruebas de conexión

!!! warning "Este paso deberá repetirse cada vez que la instancia tenga una IP pública nueva"

    ```bash
    # IP pública nueva (a nivel de sitio)
    Set-WebConfigurationProperty -PSPath 'MACHINE/WEBROOT/APPHOST' -Filter "system.applicationHost/sites/site[@name='MiSitioFTP']/ftpServer/firewallSupport" -Name externalIp4Address -Value "3.91.15.145"
    # Reiniciar el servicio FTP para aplicar los cambios
    Restart-Service ftpsvc
    ```

!!! tip "Conexión con cliente ftp.exe de consola (Windows)"
    - Abriremos una consola de `PowerShell` y ejecutaremos los siguientes comandos.  
    ==Realizar captura de pantalla==
    ```bash
    C:\> ftp 3.91.15.145
    ```
    - Una vez conectado, veremos el mensaje:
    ```bash
    230 User logged in.
    ftp>
    ```
    - Intentaremos listar los archivos con el comando `ls`.
    ```bash
    ftp> ls
    ```
    - Primero, nos devolverá un mensaje `150 Opening ASCII mode data connection` y luego un **error 501** porque el cliente ftp.exe no soporta el modo pasivo en Windows 10/11.
    ```bash
    150 Opening ASCII mode data connection
    501 PORT command failed.
    ftp>
    ```
    - Para salir del cliente ftp.exe, escribiremos el comando `bye`.
    ```bash
    ftp> bye
    ```

!!! tip "Conexión con curl.exe de consola (Windows)"
    - Abriremos una consola de `PowerShell` y ejecutaremos los siguientes comandos.  
    ==Realizar captura de pantalla==
    ```bash
    C:\> curl.exe ftp://3.91.15.145/ --user `<nombre de usuario>`:`<contraseña>`
    ```
    - Dependiendo del contenido de la carpeta, veremos un listado de archivos o un mensaje de error si no hay ninguno.
    ![img](./img_6/img-6-19.png){ .cien .margintop10}

##### 4.3.1.17 Entrega de la tarea

!!! warning "Entrega de la tarea"

    - Subir vuestra tarea guardando el archivo como RA3-CEb-1 a la tarea correspondiente de aules.
    - La estrutura de vuestra tarea deberá seguir las [**Normas para la Presentación de Trabajos Escritos**](./0_RedaccionTareas.md). 
    - Realizar las capturas de pantalla mínimas exigidas en los apuntes.
    - Comentar las capturas de pantalla explicando el trabajo realizado para llegar a ese punto y el resultado obtenido.
    - A partir del momento de apertura de la tarea, dispondréis de **2 semanas** para subir vuestros trabajos.
    - Pasado ese tiempo la tarea se cerrará y ya no será posible subir vuestras respuestas.

#### 4.3.2 Tarea-RA3-CEb-2 - Instalar VSFTP y OpenSSH en Ubuntu Server 26.04 LTS

##### 4.3.2.1 Lanzar una instancia EC2 con Ubuntu Server 26.04 en AWS

- En la consola de **EC2** lanzar una instancia con los siguientes parámetros:

    ==Realizar captura de pantalla==  

    | Parámetro de configuración | Valor requerido |
    |||
    | **Nombre** | `Servidor_VSFTPD` |
    | **Imagen de aplicaciones** | `Ubuntu Server 26.04 LTS` |
    | **Tipo de instancia** | **`t3.large`** (Recomendado — 2 vCPU, 8 GiB RAM) |
    | **Par de claves** | `vockey` (par de claves RSA `.pem` proporcionado por AWS Academy) |
    | **Configuración de red** | VPC predeterminada (**172.31.0.0/16**) |
    | **Configuración de red** | Subred (**172.31.32.0/20**) |
    | **Configuración de red** | Asignar IP pública automáticamente (**Habilitar**) |
    | **Firewall (grupos de seguridad)** | **Seleccionar un grupo de seguridad existente → SG-WindowsServer-FTP** |
    | **Configurar almacenamiento** | `20 GiB` gp3 (SSD de uso general) |

- Resultado esperado.
    ![img](./img_6/img-6-11.png){.marco .leftsietecero .margintop10 .marginbottom20}

##### 4.3.2.2 Preparación de la instancia en AWS y apertura de puertos

- Al igual que en la tarea anterior , debemos configurar el **Security Group** de AWS para que autorice las conexiones RDP, SSH y los puertos requeridos por FTP.
- En este caso no será necesario realizar ninguna operación al utilizar el mismo grupo de seguridad `SG-WindowsServer-FTP` que la instancia `Servidor_FTPSSH`, que ya hemos configurado previamente.

    ==Realizar captura de pantalla==  
    ![img](./img_6/img-6-12.png){.marco .leftsietecero .margintop10 .marginbottom20}

##### 4.3.2.3 Instalación del servicio VSFTPD (Linux, Debian/Ubuntu)

1. Para instalar el servicio ejecutaremos los siguientes comandos

       ```bash
       sudo apt update
       sudo apt upgrade -y
       sudo apt install vsftpd
       sudo systemctl enable --now vsftpd
       sudo systemctl status vsftpd
       sudo ufw allow 21/tcp
       sudo ufw allow 50000:50100/tcp
       ```

    !!! tip "Explicación de los comandos"
        1. `sudo apt install vsftpd`→ Instala vsftpd (Very Secure FTP Daemon).
        1. `sudo systemctl enable --now vsftpd` → Hace dos cosas a la vez:
            - `enable`: El servicio arrancará automáticamente cada vez que se inicie el sistema.
            - `--now`: Lo arranca ya mismo, sin esperar a reiniciar.
        1. `sudo systemctl status vsftpd` → Muestra el estado del servicio → Si todo va bien → active (running) en verde.
        1. `sudo ufw allow 21/tcp`→ Abre el puerto 21 en el firewall UFW. Es el puerto de control de FTP.
        1. `sudo ufw allow 50000:50100/tcp` → Abre un rango de puertos (50000 a 50100) para el modo pasivo de FTP. **Este rango debe coincidir con lo que se configure en `/etc/vsftpd.conf`**:
            ```bash
            pasv_enable=YES
            pasv_min_port=50000
            pasv_max_port=50100
            ```

1. Si todo ha ido bien veremos al final del log el `status del servicio`:  
    ==Realizar captura de pantalla==  
    ![img](./img_6/img-6-13.png){ .cien .margintop10 .marginbottom20}

1. Configuración mínima de `VSFTPD`  

    !!! warning "Importante:"
        Después de cada cambio en `/etc/vsftpd.conf` hay que reiniciar el servicio con `sudo systemctl restart vsftpd`.

    !!! tip "Editar el archivo `/etc/vsftpd.conf` e introducir la siguiente configuración"

        ```ini
        # Acceso
        listen=YES
        anonymous_enable=NO
        local_enable=YES
        write_enable=YES
        local_umask=022
        # listen_ipv6 # se debe comentar esta directiva
        # Enjaulado
        chroot_local_user=YES
        # Modo pasivo
        pasv_enable=YES
        pasv_min_port=50000
        pasv_max_port=50100
        pasv_address=<IP pública> 34.201.130.98
        # Registro
        xferlog_enable=YES
        vsftpd_log_file=/var/log/vsftpd.log
        ```

1. Activar **FTPS explícito**
    - Para activar **FTPS explícito** debemos generar **un certificado** y añadir estas directivas al archivo `/etc/vsftpd.conf`:

    - Generar un certificado.

           ```bash
           sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
           -keyout /etc/ssl/private/vsftpd.key -out /etc/ssl/certs/vsftpd.pem
           ```

        ==Realizar captura de pantalla==
            ![img](./img_6/img-6-14.png){ .cien .margintop10 .marginbottom20}

    - Añadir / modificar las siguientes directivas del archivo `/etc/vsftpd.conf`.

          ```ini
          ssl_enable=YES
          rsa_cert_file=/etc/ssl/certs/vsftpd.pem
          rsa_private_key_file=/etc/ssl/private/vsftpd.key
          force_local_logins_ssl=YES
          force_local_data_ssl=YES
          ssl_tlsv1=NO
          ssl_sslv2=NO
          ssl_sslv3=NO
          require_ssl_reuse=NO
          ```

1. Reiniciar el servicio y comprobar su estado.
    - Reinciaremos y comprobaremos el servicio con:
            ```bash
            sudo systemctl restart vsftpd
            sudo systemctl status vsftpd
            ```
        ==Realizar captura de pantalla==
            ![img](./img_6/img-6-15.png){ .cien .margintop10 .marginbottom20}

        !!! tip "Error típico con FileZilla"
            Si FileZilla muestra `522 SSL connection failed; session reuse required`, añadir `require_ssl_reuse=NO` y reiniciar vsftpd.

    - Si hay errores visualizaremos el `log` con:
            ```bash
            sudo journalctl -xeu vsftpd --no-pager | tail -20
            ```
        ![img](./img_6/img-6-16.png){ .cien .marginbottom20}

##### 4.3.2.4 Instalación de OpenSSH Server

!!! note "Nombre del servicio"
    En Debian y Ubuntu el servicio se llama `ssh`. En Red Hat y derivadas se llama `sshd`.

- Para instalar OpenSSH ejecutaremos los siguientes comandos:
        ```bash
        sudo apt install openssh-server
        sudo systemctl enable --now ssh
        sudo ufw allow 22/tcp
        ```

    ==Realizar captura de pantalla==
        ![img](./img_6/img-6-17.png){ .cien .margintop10 .marginbottom20}

- Como podemos ver en el log de la instalación, `SFTP (OpenSSH)` funciona, sin instalar nada, porque va incluido como subsistema (`Subsystem sftp ...` en `sshd_config`). Solamente hemos tenido que habilitarlo.

##### 4.3.2.5 Crear un usuario local y la estructura de carpetas

- Previamente crearemos un usuario y su contraseña con los siguientes comandos.
- Luego crearemos una carpeta raíz, que es la que se publicará por FTP.
        ```bash
        # Crear el usuario (pedirá la contraseña de forma interactiva)
        sudo adduser usuario

        # Crear la carpeta raíz FTP y la subcarpeta de trabajo (si no existen)
        sudo mkdir -p /home/usuario/ftp/documentos
        ```

##### 4.3.2.6 Permisos del sistema de archivos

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
        sudo ls /home/usuario/ftp/documentos/
        ```

    !!! info "Explicación de los comandos"
        |Parte|Significado|
        |||
        |chown nobody:nogroup|Cambia el propietario y el grupo de la carpeta (usuario sin privilegios)|
        |chmod a-w|Quita el permiso de escritura (**w**) a todos (**a**ll)|
        |chown usuario:usuario|Da la propiedad de la carpeta al usuario FTP|
        |tee|Escribe el texto en un archivo (necesario con `sudo` en lugar de `>`)|

- Listado de archivos creados dentro del directorio `/home/usuario/ftp/documentos/`  
==Realizar captura de pantalla==
![img](./img_6/img-6-20.png)

##### 4.3.2.7 Configuración, autenticación y SSL

- Configuramos cómo se identifican los usuarios en el servidor FTP:
    1. Se **desactiva el acceso anónimo**.
    1. Se **activan los usuarios locales** (usuario y contraseña del sistema) con permiso de escritura.
    1. Se **enjaula** a cada usuario en su carpeta.
- También se dejará **el cifrado SSL/TLS desactivado**, para que clientes sencillos como ftp.exe puedan conectarse sin cifrar.

- Hacemos una copia de seguridad del archivo original y creamos uno nuevo. Aquí también se incluye la configuración del modo pasivo (ver apartado siguiente).
        ```bash
        # Copia de seguridad de la configuración original
        sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak
        ```

- Comprobamos que las siguientes directivas existen y sus valores son los correctos
        ```bash
        # Nueva configuración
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

        # --- Modo pasivo ---
        pasv_enable=YES
        pasv_min_port=50000
        pasv_max_port=50100
        pasv_address=3.91.15.145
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

##### 4.3.2.8 Modo pasivo (rango y IP externa)

- Son las últimas 4 líneas del archivo anterior (ya configuradas):
    1. `pasv_enable`: activa el modo pasivo.
    1. `pasv_min_port` y `pasv_max_port`: definen el rango de puertos (50000-50100) que usará el servicio FTP para el canal de datos.
    1. `pasv_address`: indica la IP pública con la que el servidor se anunciará a los clientes en modo pasivo. Es necesaria cuando el servidor está detrás de NAT (como en AWS); de lo contrario anunciaría su IP privada y el cliente no podría conectar al canal de datos.

!!! warning "Este paso deberá repetirse cada vez que la instancia tenga una IP pública nueva"

    ```bash
    # Cambiar la IP pública anunciada (sustituir 3.91.15.145 por la nueva)
    sudo sed -i 's/^pasv_address=.*/pasv_address=3.91.15.145/' /etc/vsftpd.conf

    # Reiniciar el servicio FTP para aplicar los cambios
    sudo systemctl restart vsftpd
    ```

- Después de reiniciar el servicio FTP comprobaremos su estado.
        ```bash
        # Comprobar estado
        sudo systemctl status vsftpd
        ```

    ==Realizar captura de pantalla==
    ![img](./img_6/img-6-21.png)

##### 4.3.2.9 Firewall

- Definiremos las reglas de firewall para el servicio FTP.

       ```bash
       # Abrir el puerto de control 21
       sudo ufw allow 21/tcp
       # Abrir el rango pasivo
       sudo ufw allow 50000:50100/tcp
       # Comprobar las reglas
       sudo ufw status
       ```

    ==Realizar captura de pantalla==  
    ![img](./img_6/img-6-22.png)

- En Ubuntu el firewall es **ufw**, que suele venir **desactivado** por defecto. Si no está activo, estos comandos no tienen efecto, pero conviene dejarlos documentados.
- En AWS, además, hay que abrir los mismos puertos en el **Security Group** de la instancia (TCP 21 y TCP 50000-50100).

##### 4.3.2.10 Arrancar y verificar

- Finalmente reiniciaremos el servicio y comprobaremos si está operativo y escuchando en el puerto 21.

       ```bash
       sudo systemctl restart vsftpd
       sudo systemctl status vsftpd
       sudo ss -tlnp | grep ':21'
       ```

    ==Realizar captura de pantalla==
    ![img](./img_6/img-6-23.png)

##### 4.3.2.11 Primeras pruebas de conexión

!!! tip "Conexión con cliente ftp.exe de consola (Windows)"
    - Abriremos una consola de `PowerShell` y ejecutaremos los siguientes comandos.  
    ```bash
    C:\> ftp 3.93.1.149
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
    ==Realizar captura de pantalla==  
    ![img](./img_6/img-6-24.png){.margintop10}

!!! tip "Conexión con curl.exe de consola (Windows)"
    - Abriremos una consola de `PowerShell` y ejecutaremos los siguientes comandos.  
    ```bash
    C:\> curl.exe ftp://<IP instancia>/documentos/ --user <nombre de usuario>:<contraseña>
    ```
    - Veremos el listado de la carpeta `documentos`.
    - Para descargar el archivo:
    ```bash
    C:\> curl.exe ftp://<IP instancia>/documentos/documento.txt --user <nombre de usuario>:<contraseña> -o documento.txt
    ```
    - Resultados esperados:  
    ==Realizar captura de pantalla==  
    ![img](./img_6/img-6-25.png){.marginbottom10}
    ![img](./img_6/img-6-26.png){.marginbottom10}
    ![img](./img_6/img-6-27.png)

!!! tip "Conexión con cliente ftp de Linux"
    - Desde otra máquina Linux (p.e. `Ubuntu_Cliente_FTP`, `t3.micro`, `SG-WindowsServer-FTP`), instalar el cliente FTP con `sudo apt install ftp`:
    ```bash
    $ ftp 3.93.1.149
    ftp> ls
    ftp> get documentos/documento.txt
    ftp> bye
    ```
    - Si falla el canal de datos, activar o desactivar el modo pasivo con el comando `passive`.

    - Resultados esperados:  
    ==Realizar captura de pantalla== 
    ![img](./img_6/img-6-28.png){.marginbottom10}
    ![img](./img_6/img-6-29.png)

!!! info "Si algo falla"
    - **Registro de vsftpd:** `sudo tail -f /var/log/vsftpd.log`
    - **Error `500 OOPS: vsftpd: refusing to run with writable root inside chroot()`:** la carpeta raíz (`/home/usuario/ftp`) tiene permiso de escritura. Repetir el apartado 4.3.2.6.
    - **Error `530 Login incorrect`:** contraseña errónea o usuario inexistente.
    - **Listado o descarga se cuelgan:** revisar el rango pasivo en el Security Group y en `ufw`, y que `pasv_address` coincida con la IP pública actual.

##### 4.3.2.12 Entrega de la tarea

!!! warning "Entrega de la tarea"

    - Subir vuestra tarea guardando el archivo como RA3-CEb-2 a la tarea correspondiente de aules.
    - La estrutura de vuestra tarea deberá seguir las [**Normas para la Presentación de Trabajos Escritos**](./0_RedaccionTareas.md). 
    - Realizar las capturas de pantalla mínimas exigidas en los apuntes.
    - Comentar las capturas de pantalla explicando el trabajo realizado para llegar a ese punto y el resultado obtenido.
    - A partir del momento de apertura de la tarea, dispondréis de **2 semanas** para subir vuestros trabajos.
    - Pasado ese tiempo la tarea se cerrará y ya no será posible subir vuestras respuestas.

## 5 - Gestión de usuarios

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

### 5.2 RA3-CEc - Creación de usuarios y grupos

- Para no asignar permisos usuario por usuario, se crea un **grupo** (por ejemplo, `FTPUsuarios`), se mete en él a las cuentas autorizadas y se asignan los permisos al grupo.
- También crearemos un sitio FTP nuevo, centrando la práctica en la creación de grupos y usuarios.

#### 5.2.1 Windows Server (IIS)

1. Primero eliminaremos el sitio FTP creado para pruebas en prácticas anteriores.

       ```powershell
       Import-Module WebAdministration
       # Si Stop-Website falla ir directamente a Remove-WebSite
       Stop-WebSite -Name "MiSitioFTP"
       Remove-WebSite -Name "MiSitioFTP"
       ```

1. Creamos la carpeta raíz del nuevo sitio. Debe existir **antes** de crear el sitio.

       ```powershell
       New-Item -ItemType Directory -Path "C:\FTP_Usuarios_SMX2\documentos" -Force
       ```

1. Creamos el nuevo sitio FTP `FTP-SMX2` apuntando a esa carpeta.

       ```powershell
       Import-Module WebAdministration
       New-WebFtpSite -Name "FTP-SMX2" -Port 21 -PhysicalPath "C:\FTP_Usuarios_SMX2\documentos" -Force
       ```

1. Para crear un grupo y un usuario local en Windows Server, ejecutaremos los siguientes comandos:

       ```powershell
       New-LocalGroup -Name "FTPUsuarios" -Description "Usuarios del servicio FTP"
       $pass = Read-Host -AsSecureString "Contraseña"
       New-LocalUser -Name "alumno_SMX2" -Password $pass -PasswordNeverExpires
       Add-LocalGroupMember -Group "FTPUsuarios" -Member "alumno_SMX2"
       ```

    **Donde**:

    - `FTPUsuarios` es el grupo al que se asignan los permisos.
    - `alumno_SMX2` es el usuario que se añade al grupo.

    Comprobamos que el grupo y el usuario se han creado correctamente:

       ```powershell
       Get-LocalGroup -Name "FTPUsuarios"
       Get-LocalGroupMember -Group "FTPUsuarios"
       Get-LocalUser -Name "alumno_SMX2"
       ```

    ==Realizar captura de pantalla==
    ![img](./img_6/img-6-30.png){.marginbottom20}

1. Como ya hemos visto, en IIS un usuario (o grupo) necesita **dos permisos** para poder operar. El acceso efectivo es **la intersección** de ambos, es decir, el más restrictivo:

    | Capa | Dónde se configura | Qué controla |
    |---|---| |
    | **Reglas de autorización FTP** | Sitio FTP → *Reglas de autorización FTP* | Quién puede entrar al sitio (usuarios, grupos o todos) y con qué permiso: *Lectura* y/o *Escritura* |
    | **Permisos NTFS** | Propiedades de la carpeta → *Seguridad* | Qué puede hacer la cuenta en el sistema de ficheros: lectura, modificación, etc. |

    !!! example "Ejemplo"
        - Se crea la regla *Permitir → grupo FTPUsuarios → Lectura y Escritura*, pero la carpeta solo concede a ese grupo permiso NTFS de *Lectura*.
        - El usuario podrá descargar, pero al subir recibirá `550 Access is denied`.

    !!! note "Restricciones de direcciones IP"
        - También se puede restringir el acceso por origen con *Restricciones de direcciones IP y dominios de FTP* (permitir o denegar IP o rangos).

1. Empezamos por la **capa NTFS**: concedemos permisos al grupo sobre la carpeta raíz del sitio FTP.

       ```powershell
       # Declarar permisos de lectura y escritura para el grupo FTPUsuarios
       icacls "C:\FTP_Usuarios_SMX2\documentos" /grant "FTPUsuarios:(OI)(CI)M"
       ```

    **Donde**:

    - `(OI)(CI)` hace que el permiso se herede a archivos y subcarpetas.
    - `M` es el permiso de *Modificar* (lectura, escritura y borrado).
    - Para solo lectura se usaría `R`.

    ==Realizar captura de pantalla==
    ![img](./img_6/img-6-31.png)

    !!! note "También se puede hacer de forma gráfica:"
        - Vamos a *Propiedades de la carpeta → Seguridad → Editar → Agregar* → `FTPUsuarios` → marcar *Modificar*.
        ![img](./img_6/img-6-32.png){.marco .margintop10 .marginbottom20}

1. Configuramos la **autenticación** del sitio. `New-WebFtpSite` crea el sitio pero no activa ningún método de acceso, así que sin este paso nadie podría iniciar sesión.

       ```powershell
       # Activar autenticación básica (usuario y contraseña)
       Set-ItemProperty "IIS:\Sites\FTP-SMX2" -Name ftpServer.security.authentication.basicAuthentication.enabled -Value $true
       # Desactivar autenticación anónima
       Set-ItemProperty "IIS:\Sites\FTP-SMX2" -Name ftpServer.security.authentication.anonymousAuthentication.enabled -Value $false
       ```

    !!! warning "Anónima"
        - Si se deja activada la autenticación anónima, cualquiera podría entrar sin usuario.

1. Como no tenemos certificado, permitiremos conexiones **sin SSL**. Si no, el cliente fallará al conectar.

       ```powershell
       Set-ItemProperty "IIS:\Sites\FTP-SMX2" -Name ftpServer.security.ssl.controlChannelPolicy -Value 0
       Set-ItemProperty "IIS:\Sites\FTP-SMX2" -Name ftpServer.security.ssl.dataChannelPolicy -Value 0
       ```

1. Ahora la **capa FTP**: creamos la regla de autorización que permite al grupo leer y escribir en el sitio.

       ```powershell
       Add-WebConfiguration "/system.ftpServer/security/authorization" -Value @{
           accessType  = "Allow"
           roles       = "FTPUsuarios"
           permissions = "Read,Write"
       } -PSPath IIS:\ -Location "FTP-SMX2"
       ```

    !!! note "También se puede hacer de forma gráfica:"
        - En el *Administrador de IIS*: *Sitio FTP → Reglas de autorización FTP → Agregar regla de permiso* → *Roles o grupos de usuarios especificados* → `FTPUsuarios` → marcar *Lectura* y *Escritura*.  
        ==Realizar captura de pantalla==  
        ![img](./img_6/img-6-33.png){.marco .margintop10 .marginbottom20}

1. Abrimos el **firewall** para el nuevo sitio. Es necesario el puerto 21 (canal de control).

       ```powershell
       New-NetFirewallRule -DisplayName "FTP-SMX2 (21)" -Direction Inbound -Protocol TCP -LocalPort 21 -Action Allow
       ```

    !!! note "Modo pasivo"
        - Si los clientes usan modo pasivo, también hay que abrir el rango de puertos de datos configurado en IIS (*Compatibilidad con firewall de FTP*).
        - Al instalar el rol FTP suele crearse una regla predefinida ("Servidor FTP"), pero conviene comprobarla y no darla por hecha.

    ![img](./img_6/img-6-41.png){.marginbottom20}

1. Configuramos el **modo pasivo**. El cliente abre una segunda conexión para los datos, y para ello hay que definir el rango de puertos en IIS, abrirlo en el firewall y anunciar la IP pública de la instancia.

       ```powershell
       # Rango de puertos de datos en IIS (configuración a nivel de servidor)
       Set-WebConfigurationProperty -PSPath 'MACHINE/WEBROOT/APPHOST' -Filter "system.ftpServer/firewallSupport" -Name "lowDataChannelPort" -Value 50000
       Set-WebConfigurationProperty -PSPath 'MACHINE/WEBROOT/APPHOST' -Filter "system.ftpServer/firewallSupport" -Name "highDataChannelPort" -Value 50100

       # Regla del firewall de Windows para ese rango
       New-NetFirewallRule -DisplayName "FTP pasivo" -Direction Inbound -Protocol TCP -LocalPort 50000-50100 -Action Allow
       ```

    !!! warning "IP pública cambiante (AWS)"
        - La IP pública cambia cada vez que se lanza el laboratorio, así que este paso hay que **repetirlo en cada arranque**.
        - La IP se obtiene de los metadatos de la instancia y se configura como IP externa del sitio FTP:

        ```powershell
        # Obtener la IP pública de la instancia (IMDSv2)
        $token = Invoke-RestMethod -Method PUT -Uri "http://169.254.169.254/latest/api/token" -Headers @{"X-aws-ec2-metadata-token-ttl-seconds"="21600"}
        $ip = Invoke-RestMethod -Uri "http://169.254.169.254/latest/meta-data/public-ipv4" -Headers @{"X-aws-ec2-metadata-token"=$token}
        Write-Host "IP pública: $ip"

        # Anunciarla como IP externa del sitio FTP
        Set-ItemProperty "IIS:\Sites\FTP-SMX2" -Name ftpServer.firewallSupport.externalIp4Address -Value $ip

        # Reiniciar el servicio FTP para aplicar los cambios
        Restart-Service ftpsvc
        ```

    !!! warning "Security Group de AWS"
        - Esos pasos se han hecho en una práctica anterior pero es importante recordarlos.
        - En la consola de AWS, *EC2 → Instancia → Seguridad → Security Group → Reglas de entrada*, hay que permitir **TCP 21** y **TCP 50000-50100**.
        - Sin estas reglas, el firewall de Windows puede estar bien y el FTP seguir sin funcionar desde fuera.

1. Arrancaremos el servicio y comprobaremos si está operativo.

       ```powershell
       Restart-Service ftpsvc
       Get-Website
       Get-Service ftpsvc
       ```

    ==Realizar captura de pantalla==
        ![img](./img_6/img-6-42.png){.marginbottom20}

1. Por último, **probamos el servicio**. Si todo ha ido bien, el usuario `alumno_SMX2` podrá entrar al sitio FTP y subir y descargar archivos.

    !!! tip "ftp.exe"
        - En nuestro ordenador introduciendo la IP pública de vuestra instancia:
        ```powershell
        ftp <IP pública>
        ```
        - Usuario: `alumno_SMX2` y su contraseña.
        - Comprobamos que podemos listar (`dir`), subir (`put`) y descargar (`get`) un archivo. Esos comandos no fucionaran porque el cliente `ftp.exe` de Windows no soporta el modo pasivo.

        ==Realizar captura de pantalla==  
        ![img](./img_6/img-6-43.png)

    !!! tip "curl.exe"
        - Crear archivos de texto dentro de la carpeta `/FTP_Usuarios_SMX2/documentos` para ilustrar la ejecución del comando que haremos a continuación.
        - En nuestro ordenador ejecutaremos el siguiente comando para listar la carpeta de usuarios pertenecientes al grupo `FTPUsuarios`:
        ```powershell
        curl.exe ftp://<IP instancia>/ --user <nombre de usuario>
        ```

        ==Realizar captura de pantalla==
        ![img](./img_6/img-6-44.png)

#### 5.2.2 Linux (vsftpd)

1. Primero dejamos limpia la configuración de prácticas anteriores. Guardamos una copia de la configuración actual de vsftpd, que reescribiremos más adelante.

       ```bash
       sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak
       ```

1. Eliminamos el grupo y el usuario de prácticas anteriores y los creamos de nuevo:

       ```bash
       # Eliminar restos de la práctica anterior (ignorar errores si no existen)
       sudo userdel -r alumno_SMX2
       sudo groupdel FTPUsuarios

       # Crear el grupo y el usuario
       sudo groupadd FTPUsuarios
       sudo useradd -M -d /srv/FTP_Usuarios_SMX2/documentos -s /usr/sbin/nologin -G FTPUsuarios alumno_SMX2
       sudo passwd alumno_SMX2
       grep -qx "/usr/sbin/nologin" /etc/shells || echo "/usr/sbin/nologin" | sudo tee -a /etc/shells
       ```

    !!! note "Explicación de los comandos"
        - `userdel -r` y `groupdel` eliminan el usuario (con su carpeta personal) y el grupo anteriores.
        - `FTPUsuarios` es el grupo al que se asignan los permisos.
        - `alumno_SMX2` es el usuario que se añade al grupo.
        - `-d /srv/FTP_Usuarios_SMX2/documentos` fija como directorio personal la carpeta del servicio FTP (que crearemos en el paso siguiente), y `-M` evita crear una carpeta en `/home`.
        - `-s /usr/sbin/nologin` le asigna un shell sin acceso a consola.

    !!! note "¿Por qué `usermod -d` / `-d`?"
        - vsftpd entra primero en el directorio personal del usuario (el de `/etc/passwd`) y después aplica `local_root`.
        - Si ese directorio no existe, el login falla con `500 OOPS: cannot change directory`.
        - Con `-d` el directorio personal de `alumno_SMX2` pasa a ser la carpeta del servicio, y el grupo `FTPUsuarios` recibirá permisos sobre ella en el paso siguiente.

    !!! note "¿Por qué `/etc/shells`?"
        - Para que el usuario pueda entrar **solo por FTP** y no por consola, se le asigna un shell sin acceso (`nologin`).
        - El módulo PAM de vsftpd rechaza las cuentas con shells que no estén en `/etc/shells`.
        - El `grep -qx ... ||` solo añade la línea si no estaba, para no duplicarla.

    - Comprobamos que el grupo y el usuario se han creado correctamente:
           ```bash
           getent group FTPUsuarios
           id alumno_SMX2
           getent passwd alumno_SMX2
           ```

    - `getent passwd` debe mostrar `/srv/FTP_Usuarios_SMX2/documentos` como directorio personal.  
        ==Realizar captura de pantalla==
        ![img](./img_6/img-6-45.png){.marginbottom20}

1. Como en IIS, en vsftpd un usuario necesita **dos permisos** para poder operar. El acceso efectivo es **la intersección** de ambos, es decir, el más restrictivo:

    | Capa | Dónde se configura | Qué controla |
    |---|---||
    | **Configuración de vsftpd** | `/etc/vsftpd.conf` y `/etc/vsftpd.userlist` | Quién puede entrar al sitio (lista de usuarios) y si se permite escribir (`write_enable`) |
    | **Permisos del sistema de ficheros** | `chown` y `chmod` sobre la carpeta | Qué puede hacer la cuenta en las carpetas: lectura, escritura, etc. |

    !!! example "Ejemplo"
        - Con `write_enable=YES` en vsftpd, pero la carpeta sin permiso de escritura para el grupo `FTPUsuarios`.
        - El usuario podrá descargar, pero al subir recibirá `553 Could not create file`.

    !!! note "Listas de control de vsftpd"
        - `/etc/vsftpd.userlist` con `userlist_deny=NO` es una **lista blanca**: solo entran los usuarios escritos en el fichero (uno por línea). Con `userlist_deny=YES` sería una lista negra.
        - `chroot_list_enable=YES` + `chroot_list_file=/etc/vsftpd.chroot_list` define excepciones del enjaulado. Se combina con `chroot_local_user` para enjaular solo a los usuarios de la lista o a todos menos a ellos.
        - `/etc/ftpusers` es la lista del sistema: usuarios que **nunca** pueden entrar por FTP (por defecto `root` y otras cuentas de sistema).

1. Empezamos por la **capa del sistema de ficheros**: creamos la carpeta del servicio y concedemos permisos al grupo.

       ```bash
       # Crea la carpeta contenedora y la subcarpeta de documentos (equivale a C:\FTP_Usuarios_SMX2\documentos).
       # La opción -p crea también las carpetas intermedias si no existen.
       sudo mkdir -p /srv/FTP_Usuarios_SMX2/documentos

       # Carpeta contenedora: propiedad de root y de su grupo root.
       sudo chown root:root /srv/FTP_Usuarios_SMX2
       # Permisos 755: root puede leer, escribir y entrar; el resto (incluido el grupo FTPUsuarios) solo puede leer y entrar, sin escribir.
       sudo chmod 755 /srv/FTP_Usuarios_SMX2

       # Carpeta documentos (raíz de los usuarios locales): propiedad de root, con el grupo FTPUsuarios como grupo propietario.
       sudo chown root:FTPUsuarios /srv/FTP_Usuarios_SMX2/documentos
       # Permisos 775: root y el grupo FTPUsuarios pueden leer, escribir y entrar; el resto solo puede leer y entrar.
       sudo chmod 775 /srv/FTP_Usuarios_SMX2/documentos
       ```

    !!! note "Eplicación de los comandos"
        - `/srv/FTP_Usuarios_SMX2/documentos` es la raíz del servicio (equivale a `C:\FTP_Usuarios_SMX2\documentos`).
        - `root:FTPUsuarios` hace que el grupo `FTPUsuarios` sea el propietario de grupo de la carpeta.
        - `775` da lectura y escritura al propietario y al grupo, y solo lectura al resto.
        - Para solo lectura al grupo se usaría `755`.

1. Configuramos el **servicio vsftpd**. Escribimos un fichero de configuración nuevo con la autenticación y la lista de usuarios.

       <!-- ```bash
       sudo tee /etc/vsftpd.conf > /dev/null <<'EOF'
       listen=YES
       listen_ipv6=NO
       anonymous_enable=NO
       local_enable=YES
       write_enable=YES
       local_umask=022
       chroot_local_user=YES
       user_sub_token=$USER
       local_root=/home/alumno_SMX2/$USER
       secure_chroot_dir=/var/run/vsftpd/empty
       pam_service_name=vsftpd
       userlist_enable=YES
       userlist_file=/etc/vsftpd.userlist
       userlist_deny=NO
       pasv_enable=YES
       pasv_min_port=50000
       pasv_max_port=50100
       EOF
       ``` -->

       <!-- ```bash
       sudo tee /etc/vsftpd.conf > /dev/null <<'EOF'
       listen=YES
       listen_ipv6=NO
       anonymous_enable=NO
       local_enable=YES
       write_enable=YES
       local_umask=022
       chroot_local_user=NO
       user_sub_token=$USER
       local_root=/srv/FTP_Usuarios_SMX2/documentos/$USER
       secure_chroot_dir=/var/run/vsftpd/empty
       pam_service_name=vsftpd
       userlist_enable=YES
       userlist_file=/etc/vsftpd.userlist
       userlist_deny=NO
       pasv_enable=YES
       pasv_min_port=50000
       pasv_max_port=50100
       EOF
       ``` -->
      
       ```bash
       sudo tee /etc/vsftpd.conf > /dev/null <<'EOF'
       listen=YES
       listen_ipv6=NO
       anonymous_enable=NO
       local_enable=YES
       write_enable=YES
       local_umask=022
       chroot_local_user=NO
       local_root=/srv/FTP_Usuarios_SMX2/documentos
       secure_chroot_dir=/var/run/vsftpd/empty
       pam_service_name=vsftpd
       userlist_enable=YES
       userlist_file=/etc/vsftpd.userlist
       userlist_deny=NO
       pasv_enable=YES
       pasv_min_port=50000
       pasv_max_port=50100
       EOF
       ```

       <!-- xferlog_enable=YES
       xferlog_file=/var/log/vsftpd.log
       log_ftp_protocol=YES -->

    !!! note "Explicación de las directrices"
        - `anonymous_enable=NO` desactiva el acceso anónimo y `local_enable=YES` permite entrar con cuentas locales.
        - `write_enable=YES` permite escribir (subir, borrar, crear carpetas).
        - `chroot_local_user=NO` no enjaula a los usuarios: entran en `local_root`, pero pueden salir de esa carpeta con `cd ..` y recorrer el resto del sistema donde los permisos lo permitan.
        - `local_root` es la carpeta donde aterrizan todos los usuarios locales, igual que la raíz del sitio en IIS.
        - `userlist_*` activa la lista blanca de usuarios.
        - `pasv_*` activa el modo pasivo y define el rango de puertos de datos.

    !!! warning "Anónima"
        - Si se deja activada la autenticación anónima, cualquiera podría entrar sin usuario.

1. Ahora la **lista de acceso** (el equivalente a la regla de autorización de IIS). vsftpd no trabaja con grupos en la lista, así que la generamos con los miembros del grupo `FTPUsuarios`:

       ```bash
       getent group FTPUsuarios | cut -d: -f4 | tr ',' '\n' | sudo tee /etc/vsftpd.userlist
       sudo systemctl restart vsftpd
       sudo systemctl status vsftpd
       ```

    !!! note "Nuevos usuarios"
        - Si se añade otro usuario al grupo, hay que volver a ejecutar la primera línea para que entre en la lista.

    ==Realizar captura de pantalla==
    ![img](./img_6/img-6-46.png){.marginbottom20}

1. Abrimos el **firewall** para el nuevo servicio. Es necesario el puerto 21 (canal de control) y el rango de puertos de datos del modo pasivo.

       ```bash
       sudo ufw allow 21/tcp
       sudo ufw allow 50000:50100/tcp
       sudo ufw status
       ```

    !!! warning "UFW inactivo"
        - En muchas instancias de AWS `ufw` viene desactivado (`Status: inactive`). En ese caso las reglas no aplican y no hace falta activarlo.
        - Si lo activamos, también deberemos permitir el puerto 22 (`sudo ufw allow 22/tcp`) o perderemos el acceso SSH.

    !!! note "Security Group de AWS"
        - En la consola de AWS, *EC2 → Instancia → Seguridad → Security Group → Reglas de entrada*, hay que permitir **TCP 21** y **TCP 50000-50100**.
        - Es un firewall aparte del de la máquina y también bloquea.

1. Configuramos el **modo pasivo**. El cliente abre una segunda conexión para los datos, y para ello hay que definir el rango de puertos y anunciar la IP pública de la instancia.

    !!! warning ":one: - Comprobar primero si las directrices `pasv_enable`, `pasv_min_port=50000` y `pasv_min_port=50100` ya están definidas dentro del archivo de configuración `/etc/vsftpd.conf`<br>:two: - Si ya están definidas NO EJECUTAR el siguiente bloque de comandos"
        ```bash
        # Rango de puertos de datos (se hace una sola vez)
        echo "pasv_enable=YES" | sudo tee -a /etc/vsftpd.conf
        echo "pasv_min_port=50000" | sudo tee -a /etc/vsftpd.conf
        echo "pasv_max_port=50100" | sudo tee -a /etc/vsftpd.conf
        ```

    !!! warning "IP pública cambiante (AWS)"
        - La IP pública cambia cada vez que se lanza el laboratorio, así que este paso hay que **repetirlo en cada arranque**.
        - La IP se obtiene de los metadatos de la instancia y se configura como `pasv_address`:

        ```bash
        # Obtener la IP pública de la instancia (IMDSv2)
        TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
        IP=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/public-ipv4)
        echo "IP pública: $IP"

        # Anunciarla como dirección pasiva (sustituyendo la anterior si existe)
        sudo sed -i '/^pasv_address=/d' /etc/vsftpd.conf
        echo "pasv_address=$IP" | sudo tee -a /etc/vsftpd.conf

        # Reiniciar el servicio para aplicar los cambios
        sudo systemctl restart vsftpd
        ```

1. Por último, **probamos el servicio**. Si todo ha ido bien, el usuario `alumno_SMX2` podrá, desde otro equipo (en modo pasivo), entrar y subir y descargar archivos en la carpeta `documentos`:

       ```powershell
       curl.exe -v ftp://IP_PUBLICA/ --user alumno_SMX2
       ```

    ==Realizar captura de pantalla==
        ![img](./img_6/img-6-47.png){.marginbottom20}

#### 5.2.3 OpenSSH (Windows + Linux)

![img](../../../../assets/wip.jpg)

#### 5.2.4 Entrega de la tarea

!!! warning "Entrega de la tarea"

    - Subir vuestra tarea guardando el archivo como RA3-CEc a la tarea correspondiente de aules.
    - La estrutura de vuestra tarea deberá seguir las [**Normas para la Presentación de Trabajos Escritos**](./0_RedaccionTareas.md). 
    - Realizar las capturas de pantalla mínimas exigidas en los apuntes.
    - Comentar las capturas de pantalla explicando el trabajo realizado para llegar a ese punto y el resultado obtenido.
    - A partir del momento de apertura de la tarea, dispondréis de **2 semanas** para subir vuestros trabajos.
    - Pasado ese tiempo la tarea se cerrará y ya no será posible subir vuestras respuestas.

### 5.3 RA3-CEd - Configuración del acceso anónimo

#### 5.3.1 En IIS

1. Ir a **IIS Manager**, en el sitio FTP, abrir *Autenticación de FTP* y **habilitar** *Autenticación anónima*.  
       ```powershell
       Set-ItemProperty "IIS:\Sites\FTP-SMX2" -Name ftpServer.security.authentication.anonymousAuthentication.enabled -Value $true
       ```

    ==Realizar captura de pantalla==
    ![img](./img_6/img-6-37.png){ .marginbottom20 .marco}

1. En *Reglas de autorización FTP*, añadir una regla: *Permitir acceso → Usuarios anónimos →* **solo Lectura**.

       ```powershell
       Add-WebConfiguration "/system.ftpServer/security/authorization" -Value @{
           accessType  = "Allow"
           users       = "?"
           permissions = "Read"
       } -PSPath IIS:\ -Location "FTP-SMX2"
       ```

    ==Realizar captura de pantalla==
    ![img](./img_6/img-6-48.png){.marco .marginbottom20}

1. En la carpeta física, la identidad anónima (por defecto `IUSR`) necesita **solo permiso NTFS de lectura**. Crearemos la carpeta y concederemos el permiso con:

       ```powershell
       New-Item -ItemType Directory -Path "C:\FTP_Usuarios_SMX2\Anonimous\Public" -Force
       icacls "C:\FTP_Usuarios_SMX2\Anonimous\Public" /grant "IUSR:(OI)(CI)R"
       ```

    ==Realizar captura de pantalla==
    ![img](./img_6/img-6-39.png){ .marginbottom20}

1. Ahora hay que **dirigir las conexiones anónimas a esa carpeta**. Como `Anonimous\Public` está fuera de la raíz del sitio, creamos un **directorio virtual** `Public` que apunta a ella:

       ```powershell
       New-WebVirtualDirectory -Site "FTP-SMX2" -Name "Public" -PhysicalPath "C:\FTP_Usuarios_SMX2\Anonimous\Public"
       ```

    !!! note "También se puede hacer de forma gráfica:"
        - En *IIS Manager*: *Sitio FTP → clic derecho → Agregar directorio virtual* → alias `Public` → ruta física `C:\FTP_Usuarios_SMX2\Anonimous\Public`.

    !!! note "Raíz del sitio"
        - El anónimo entra en la raíz del sitio y accede a su carpeta con `cd Public`.
        - Para que pueda iniciar sesión, `IUSR` necesita permiso de lectura sobre la propia raíz, pero **sin herencia** (sin `(OI)(CI)`), de modo que no vea el contenido de las carpetas de dentro:

       ```powershell
       icacls "C:\FTP_Usuarios_SMX2\documentos" /grant "IUSR:R"
       ```

    ==Realizar captura de pantalla==  
    ![img](./img_6/img-6-49.png){ .marginbottom20 .marco}

1. Por último, **probamos el servicio** desde otro equipo (crear antes un archivo en `Anonimous\Public` para tener algo que descargar):

    - Obtener listado de archivos de la carpeta `Public` y descargar contenido.

          ```powershell
          # Anónimo: puede listar y descargar
          curl.exe ftp://13.217.25.109/Public/ --user anonymous:
          curl.exe -o "C:\Users\titan\Desktop\Mi carpeta\documento-descargado.txt" ftp://13.217.25.109/Public/documento-publico.txt --user anonymous:       
          ```

        ==Realizar captura de pantalla==
        ![img](./img_6/img-6-50.png){ .marginbottom20}

    - Subir contenido a la carpeta `Public`: La subida anónima debe fallar con `550 Access is denied`: la capa FTP y la NTFS están en solo lectura.
           ```powershell
           # Usuario normal: sigue pudiendo subir
           curl.exe -T "C:\Users\titan\Desktop\Mi carpeta\documento_subir.txt" ftp://13.217.25.109/Public/ --user anonymous:
           ```

        ==Realizar captura de pantalla==
        ![img](./img_6/img-6-51.png){ .marginbottom20}

#### 5.3.2 En vsftpd

- Primero se crea la estructura de carpetas y se asignan los permisos:

       ```bash
       # Carpeta pública (equivale a C:\FTP_Usuarios_SMX2\Anonimous\Public)
       sudo mkdir -p /srv/FTP_Usuarios_SMX2/Anonimous/Public

       # Carpetas contenedoras: propiedad de root, sin escritura para otros
       sudo chown root:root /srv/FTP_Usuarios_SMX2 /srv/FTP_Usuarios_SMX2/Anonimous
       sudo chmod 755 /srv/FTP_Usuarios_SMX2 /srv/FTP_Usuarios_SMX2/Anonimous

       # documentos: el grupo FTPUsuarios lee y escribe
       # el resto solo lee 
       sudo chown root:FTPUsuarios /srv/FTP_Usuarios_SMX2/documentos
       sudo chmod 775 /srv/FTP_Usuarios_SMX2/documentos

       # Public: solo lectura para el anónimo (equivale a IUSR con R)
       sudo chown root:root /srv/FTP_Usuarios_SMX2/Anonimous/Public
       sudo chmod 755 /srv/FTP_Usuarios_SMX2/Anonimous/Public
       ```

- Los parámetros (directrices) se añaden en `/etc/vsftpd.conf`. Primero borramos la directriz anterior para no duplicarla:

       ```bash
       sudo sed -i '/^anonymous_enable=/d' /etc/vsftpd.conf
       ```

- Luego editamos el archivo `vsftpd.conf` y añadimos las siguientes directrices (parametros).

       ```ini
       # Activa el acceso anónimo
       anonymous_enable=YES
       # Carpeta a la que accede el anónimo
       anon_root=/srv/FTP_Usuarios_SMX2/Anonimous/Public
       # No pedir contraseña (opcional)
       no_anon_password=YES
       # NO permitir subir ficheros
       anon_upload_enable=NO
       # NO permitir crear carpetas
       anon_mkdir_write_enable=NO
       # NO permitir borrar ni renombrar
       anon_other_write_enable=NO
       # Límite de 50 KB/s (51200 bytes/s, ver apartado 5.5)
       anon_max_rate=51200
       ```

- Como usamos lista blanca de usuarios (`userlist_deny=NO`), hay que añadir las identidades del anónimo a `/etc/vsftpd.userlist`. Sin esto, vsftpd rechaza el login anónimo:

       ```bash
       echo -e "anonymous\nftp" | sudo tee -a /etc/vsftpd.userlist
       cat /etc/vsftpd.userlist
       ```

    !!! warning "Regenerar la lista"
        - Si se vuelve a generar la lista a partir del grupo (`getent group FTPUsuarios | ... | tee /etc/vsftpd.userlist`), se sobrescribe el fichero y desaparecen `anonymous` y `ftp`.
        - Hay que volver a añadirlos.

- Después, comprobaremos los permisos y reiniciaremos el servicio:

       ```bash
       # El usuario "ftp" (identidad del anónimo) debe poder atravesar todas las carpetas del camino
       namei -l /srv/FTP_Usuarios_SMX2/Anonimous/Public
       # Comprobar que Public no es escribible por "otros"
       ls -ld /srv/FTP_Usuarios_SMX2/Anonimous/Public
       # Comprobar que el usuario "ftp" existe
       getent passwd ftp
       # Aplicar los cambios
       sudo systemctl restart vsftpd
       ```

    !!! note "Nota"
        - En `namei`, todas las carpetas del camino deben tener `x` para "otros" (`drwxr-xr-x`).
        - `Public` debe aparecer como `drwxr-xr-x root root`.
        ![img](./img_6/img-6-52.png){.margintop10}

    !!! warning "Permisos de la carpeta"
        - La carpeta `anon_root` **no debe ser escribible** por el usuario `ftp`.
        - Con la estructura de la práctica (`root:root` y permisos `755`), el usuario `ftp` cuenta como "otros" y solo tiene lectura, por lo que es correcto.
        - vsftpd enjaula siempre a los anónimos en `anon_root`. Si esa carpeta fuera escribible por `ftp`, se negaría a atender la conexión con `500 OOPS: refusing to run with writable root inside chroot()`.
        - Aunque lo permitiera, un anónimo podría subir contenido ilegal si por error se cambiara otra directiva.

    !!! note "Lista blanca"
        - `anonymous` y `ftp` son los dos nombres con los que vsftpd reconoce al usuario anónimo.
        - Con `userlist_deny=NO`, solo entra quien esté en la lista, y eso incluye al anónimo.

- **Comprobación:** desde otro equipo, el usuario `anonymous` debe poder listar y descargar, y cualquier subida debe fallar. Antes de hacer las pruebas, crear archivos dentro de la carpeta `/srv/FTP_Usuarios_SMX"/Anonimous/Public`.

       ```powershell
       # Listar y descargar
       curl.exe ftp://35.153.200.124/ --user anonymous:
       curl.exe -O ftp://35.153.200.124/<NOMBRE-DEL-ARCHIVO --user anonymous:
       ```

    ==Realizar captura de pantalla==
    ![img](./img_6/img-6-53.png)

       ```powershell
       # Subir (debe fallar con 550 Permission denied)
       curl.exe -T C:\Users\titan\anonimo-subir.txt ftp://35.153.200.124 --user anonymous:
       ```

    ==Realizar captura de pantalla==
    ![img](./img_6/img-6-54.png)

#### 5.3.3 Entrega de la tarea

!!! warning "Entrega de la tarea"

    - Subir vuestra tarea guardando el archivo como RA3-CEd a la tarea correspondiente de aules.
    - La estrutura de vuestra tarea deberá seguir las [**Normas para la Presentación de Trabajos Escritos**](./0_RedaccionTareas.md). 
    - Realizar las capturas de pantalla mínimas exigidas en los apuntes.
    - Comentar las capturas de pantalla explicando el trabajo realizado para llegar a ese punto y el resultado obtenido.
    - A partir del momento de apertura de la tarea, dispondréis de **2 semanas** para subir vuestros trabajos.
    - Pasado ese tiempo la tarea se cerrará y ya no será posible subir vuestras respuestas.

## 6 RA3-CEfg - Pruebas de conexión con clientes (CLI y GUI)

- Ya hemos estado usando clientes de línea de comandos (`ftp.exe` y `curl.exe`) para probar el servicio FTP así que nos centraremos en las pruebas con clientes gráficos (GUI).
- Existen muchos clientes FTP de escritorio, tanto gratuitos como comerciales. Algunos ejemplos son:

    1. **FileZilla** (Windows, Linux, macOS): Cliente FTP/SFTP muy popular y fácil de usar.
    1. **WinSCP** (Windows): Cliente SFTP y SCP con interfaz gráfica.
    1. **Cyberduck** (Windows, macOS): Cliente FTP/SFTP con soporte para servicios en la nube.
    1. **Transmit** (macOS): Cliente FTP/SFTP de pago con muchas funcionalidades.

- En nuestro caso usaremos **WinSCP** para conectarnos al servidor FTP que hemos configurado.

### 6.1 Descargar e instalacion de WinSCP

- Nos conectaremos a nuestra instancia `Servidor_FTPSSH` y descargaremos el instalador de WinSCP desde su página oficial: [https://winscp.net/eng/download.php](https://winscp.net/eng/download.php).

- Una vez descargado, ejecutaremos el instalador y seleccioaremos las siguientes opciones:
    1. Typical installation (Instalación típica) y Next.
    1. User interface style: **Commander**.
    1. En la última ventana deseleccionaremos **Open getting started page**.

- Una vez lanzado, tendremos una interfaz similar a la siguiente:
![img](./img_6/img-6-55.png){.marco .margintop10}

### 6.2 Protocolos disponibles en WinSCP

- Para el inicio de sesión encontraremos hasta 5 protocolos distintos de conexión.
![img](./img_6/img-6-56.png){.marco .margintop10}

!!! tip ":one: - SFTP (SSH File Transfer Protocol)"
    - Protocolo de transferencia y gestión de archivos que funciona sobre SSH.
    - Todo va cifrado (credenciales y datos), usa una sola conexión por el puerto 22 y permite autenticación por contraseña o clave SSH.
    - Es la opción por defecto y la más recomendable cuando el servidor la ofrece.

!!! tip ":two: - SCP (Secure Copy Protocol)"
    - También funciona sobre SSH (puerto 22) y cifra todo, pero es más básico: está pensado para copiar archivos, con menos funciones de gestión que SFTP.
    - Se considera un protocolo heredado, aunque sigue siendo útil en servidores que solo ofrecen acceso SSH.

!!! tip ":three: - FTP (File Transfer Protocol)"
    - El protocolo clásico para transferir archivos.
    - Usa el puerto 21 para control y otra conexión distinta para los datos.
    - Sin cifrado, las credenciales viajan en texto plano.
    - WinSCP permite añadir TLS/SSL (FTPS explícito o implícito) para protegerlo.

!!! tip ":four: - WebDAV (Web Distributed Authoring and Versioning)"
    - Extensión de HTTP que permite gestionar archivos en un servidor web (crear, copiar, mover, borrar).
    - Usa los puertos 80 (HTTP) o 443 (HTTPS, recomendable).
    - Se usa en servicios como Nextcloud, ownCloud o SharePoint.

!!! tip ":five: - Amazon S3 (Simple Storage Service)"
    - No es un protocolo de transferencia clásico, sino el servicio de almacenamiento de objetos de Amazon, accesible mediante HTTPS (puerto 443).
    - No se autentica con usuario y contraseña, sino con un *Access Key ID* y un *Secret Access Key*.
    - Los archivos se guardan en *buckets*, no en un sistema de carpetas tradicional.

!!! success "Tabla resumen"

    | Protocolo | Base | Puerto por defecto | Cifrado | Autenticación | Uso típico |
    |---|---|---|---|---|---|
    | **SFTP** | SSH | 22 | Sí | Usuario/contraseña o clave SSH | Administración segura de servidores |
    | **SCP** | SSH | 22 | Sí | Usuario/contraseña o clave SSH | Copia sencilla de archivos por SSH |
    | **FTP** | FTP (opcional TLS/SSL) | 21 (o 990 en FTPS implícito) | No por defecto; sí con FTPS | Usuario/contraseña | Hosting web, servidores de archivos |
    | **WebDAV** | HTTP/HTTPS | 80 / 443 | Solo con HTTPS | Usuario/contraseña | Nubes privadas, SharePoint, Nextcloud |
    | **Amazon S3** | HTTPS (API de AWS) | 443 | Sí | Access Key + Secret Key | Almacenamiento en la nube de AWS |

!!! info "Conceptos a recordar"
    - SFTP y SCP comparten la base SSH
    - FTP tiene su propia familia (con FTPS como versión cifrada)
    - WebDAV y S3 se apoyan en HTTP/HTTPS para acceder a almacenamiento web o en la nube.

### 6.3 Conexión al servidor FTP en `Servidor_VSFTPD`

!!! warning "IP pública cambiante (AWS)"
    - Como ya hemos dicho, las IPs públicas de nuestras instancias cambian cada vez que se inicia el `laboratory` de AWS.
    - Para poder trabajar en un entorno FTP real, solo podemos usar **el modo de conexión pasiva**, y para ello debemos **actualizar la IP pública** en la configuración de vsftpd.

- Probaremos las diferentes opciones de conexión:
    1. SFTP
    1. SCP
    1. FTP

- En todas obtendremos el mismo resultado:
![img](./img_6/img-6-59.png){.marco .leftcincocero .margintop10 .marginbottom20}

- La única configuración de conexión funcional es **la conexión FTP sin cifrado**.
![img](./img_6/img-6-60.png){.margintop10 .marginbottom20}  
==Realizar captura de pantalla==  
![img](./img_6/img-6-61.png){ .marginbottom20}
==Realizar captura de pantalla de una conexión anónima==

### 6.4 Limitaciones de la configuración actual

- Después de la conexión no cifrada, veremos otro problema: El usuario puede ver navegar a través del sistema de carpetas del ordenador servidor.
![img](./img_6/img-6-61.png){.margintop10 .marginbottom20}
==Realizar captura de pantalla==  
![img](./img_6/img-6-62.png){.margintop10 .marginbottom20}
==Realizar captura de pantalla==  
![img](./img_6/img-6-63.png){.margintop10 .marginbottom20}

- Como es evidente, tendremos que corregir estos 2 problemas en la siguiente tarea:
    1. **Enjaular a los usuarios**.
    1. **Activar FTPS**.

- Otro problema que también tendremos que corregir será establecer límites de velocidad de subida y bajada para los usuarios anónimos y locales así como la capacidad de almacenamiento de los diferentes usuarios o grupos de usuarios.

### 6.5 Entrega de la tarea

!!! warning "Entrega de la tarea"

    - Subir vuestra tarea guardando el archivo como RA3-CEfg a la tarea correspondiente de aules.
    - La estrutura de vuestra tarea deberá seguir las [**Normas para la Presentación de Trabajos Escritos**](./0_RedaccionTareas.md). 
    - Realizar las capturas de pantalla mínimas exigidas en los apuntes.
    - Comentar las capturas de pantalla explicando el trabajo realizado para llegar a ese punto y el resultado obtenido.
    - A partir del momento de apertura de la tarea, dispondréis de **2 semanas** para subir vuestros trabajos.
    - Pasado ese tiempo la tarea se cerrará y ya no será posible subir vuestras respuestas.

## 7 - Tarea RA3-CEe - Bastionado de servicios FTP

**Lista no exhaustiva de debilidades encontradas:**

1. No hay separación entre usuarios: todos ven la misma raíz y los mismos archivos.
1. El anónimo puede enumerar el contenido de la raíz, no solo `Public`.
1. Cualquier miembro del grupo puede modificar o borrar los archivos de los demás.
1. No hay cifrado: las credenciales y los datos viajan en texto plano.
1. No hay límites de velocidad ni de almacenamiento: un usuario puede saturar el servicio y afectar a los demás.
1. No hay auditoría de accesos: no se registran los intentos de conexión ni las transferencias de archivos.
1. No hay control de versiones ni copias de seguridad: si un usuario borra un archivo, no hay forma de recuperarlo.
1. No hay control de integridad: no se verifica que los archivos transferidos no estén corruptos ni hayan sido modificados.
1. No hay control de acceso granular: no se pueden definir permisos distintos para cada usuario o grupo.
1. No hay protección frente a ataques de fuerza bruta ni de denegación de servicio: un atacante puede intentar adivinar contraseñas o saturar el servidor con peticiones.
1. No hay protección frente a malware ni virus: los archivos subidos pueden contener código malicioso que afecte al servidor o a los clientes.
1. ...

### 7.1 Mecanismos de enjaulado y aislamiento de usuarios (chroot y LocalUser)

- Por defecto, si un servidor FTP autentica a un usuario local sin medidas de confinamiento, el usuario aterrizará en su carpeta personal pero tendrá la capacidad técnica de emitir órdenes `cd ..` y navegar libremente hacia directorios raíz del sistema (como `C:\Windows\System32` o `/etc`), pudiendo consultar ficheros confidenciales del sistema operativo.

- Para impedirlo, se aplica el mecanismo de **enjaulado** (*chroot jail* / *User Isolation*):

#### 7.1.1 Aislamiento de usuarios en Windows Server (IIS `LocalUser`)

1. En el Administrador de IIS, *Sitio FTP → Aislamiento de usuarios FTP*, seleccionamos **Aislar usuarios → Directorio de nombre de usuario (deshabilitar directorios virtuales globales)**. El equivalente en PowerShell es:

       ```powershell
       # 1 = Importar el módulo de administración
       Import-Module WebAdministration
       # 2 = Directorio de nombre de usuario
       Set-ItemProperty "IIS:\Sites\FTP-SMX2" -Name ftpServer.userIsolation.mode -Value "IsolateRootDirectoryOnly"
       Restart-Service ftpsvc
       ```

    ==Realizar captura de pantalla==
    ![img](./img_6/img-6-64.png){.marco .marginbottom20}

1. El servidor exige una estructura de carpetas estricta bajo la raíz del sitio FTP (`C:\FTP_Usuarios_SMX2\documentos`), denominada `LocalUser`:

    - `...\documentos\LocalUser\<nombre_de_usuario>`: cada usuario local autenticado queda confinado a su carpeta homónima. Desde el cliente FTP esa carpeta aparece como la raíz `/`, y no puede ver ni acceder a otras carpetas ni al resto del disco.
    - `...\documentos\LocalUser\Public`: carpeta a la que se dirige a los usuarios **anónimos**, que también quedan confinados en ella.

    !!! warning "Sin carpeta, no hay login"
        - Si falta `LocalUser\<usuario>` (o `LocalUser\Public` para el anónimo), el login falla con `530 User cannot log in, home directory inaccessible`.

1. **IIS aísla por usuario, no por grupo.** Como en esta práctica trabajamos con el grupo `FTPUsuarios`, cada miembro tendrá su carpeta de entrada vacía y, dentro, un **directorio virtual** que apunta a la carpeta compartida del grupo. Creamos la carpeta compartida y damos permiso NTFS al grupo:

       ```powershell
       New-Item -ItemType Directory -Path "C:\FTP_Usuarios_SMX2\grupo" -Force
       icacls "C:\FTP_Usuarios_SMX2\grupo" /grant "FTPUsuarios:(OI)(CI)M"
       ```

1. Para **cada miembro** del grupo, creamos su carpeta de entrada y el directorio virtual:

       ```powershell
       New-Item -ItemType Directory -Path "C:\FTP_Usuarios_SMX2\documentos\LocalUser\alumno_SMX2" -Force
       New-WebVirtualDirectory -Site "FTP-SMX2" -Name "LocalUser/alumno_SMX2/compartida" -PhysicalPath "C:\FTP_Usuarios_SMX2\grupo"
       cmd /c mklink /J "C:\FTP_Usuarios_SMX2\documentos\LocalUser\alumno_SMX2\compartida" "C:\FTP_Usuarios_SMX2\grupo"
       ```

    !!! note "También se puede hacer de forma gráfica:"
        - Clic derecho sobre el sitio → *Agregar directorio virtual* → alias `LocalUser/alumno_SMX2/compartida` → ruta física `C:\FTP_Usuarios_SMX2\grupo`.

    !!! warning "Los directorios virtuales anteriores dejan de funcionar"
        - Con este modo, los directorios virtuales colgados de la raíz del sitio no se aplican. **Deben colgar** de `LocalUser\<usuario>`.

1. Preparamos la carpeta del **anónimo**: con el aislamiento activo ya no entra en la raíz, sino en `LocalUser\Public`.

       ```powershell
       New-Item -ItemType Directory -Path "C:\FTP_Usuarios_SMX2\documentos\LocalUser\Public" -Force
       icacls "C:\FTP_Usuarios_SMX2\documentos\LocalUser\Public" /grant "IUSR:(OI)(CI)R"
       ```

    !!! note "La carpeta `Anonimous\Public` ya no se usa. Si queremos conservarla, crearemos un directorio virtual `LocalUser/Public` que apunte a ella."

1. Estructura final de carpetas:

    - `C:\FTP_Usuarios_SMX2\documentos\LocalUser\alumno_SMX2`: carpeta de entrada del usuario `alumno_SMX2`.
    - `C:\FTP_Usuarios_SMX2\documentos\LocalUser\Public`: carpeta de entrada del anónimo.
    - `C:\FTP_Usuarios_SMX2\grupo`: carpeta compartida por todos los miembros del grupo.
    ==Realizar captura de pantalla==  
    ![img](./img_6/img-6-65.png){.marco  }

1. **Comprobación con curl.exe** desde otro equipo:

    - Antes de nada crearemos varios archivos en las carpetas `/alumno_SMX2`, `/alumno_SMX2/compartida` y `/Public` para evidenciar el enjualado.

          ```powershell
          curl.exe -v ftp://204.236.207.87/ --user alumno_SMX2
          curl.exe ftp://204.236.207.87/compartida/ --user alumno_SMX2
          curl.exe ftp://204.236.207.87/ --user anonymous:
          ```

        ==Realizar captura de pantalla==  
            ![img](./img_6/img-6-66.png){ .marginbottom20}

    - Con `curl.exe -v`, el `PWD` responde `/` y no la ruta real del servidor: es la mejora respecto a la configuración sin enjaular.
    - El segundo comando debe mostrar solo `compartida`, no el resto de la estructura.
    - El anónimo debe ver solo el contenido de `Public`.

    !!! note "Límite del enfoque por grupos"
        - El aislamiento separa a los usuarios del resto del sistema, pero **no entre miembros del grupo**: todos comparten `compartida` y cada uno puede modificar o borrar los archivos de los demás.
        - Para separar también a los miembros entre sí, hace falta una carpeta por usuario.

1. **Comprobación con WinSCP** desde otro equipo:

    - En este caso de nada servirá intentar subir carpetas. Nos quedaremos dentro de nuestra `jaula`.  

        ==Realizar captura de pantalla==  
        ![img](./img_6/img-6-67.png){.marginbottom20}  

    - Lo mismo para las conexiones anónimas.  

        ==Realizar captura de pantalla==  
        ![img](./img_6/img-6-68.png){.marginbottom20}

#### 7.1.2 Enjaulado en Linux con `vsftpd` (`chroot`)

1. **La directiva `chroot_local_user=YES`** instruye a `vsftpd` a realizar una llamada de sistema `chroot()`, convirtiendo el directorio asignado al usuario en su nueva raíz lógica del sistema de ficheros (`/`). Cualquier intento de subir a un nivel superior es bloqueado por el propio kernel.

1. **Regla de la jaula:** la carpeta que actúa como raíz **no puede tener permiso de escritura** para el usuario. Si lo tiene, `vsftpd` aborta la conexión con el error:  
   `500 OOPS: vsftpd: refusing to run with writable root inside chroot()`

    - La forma segura de resolverlo es quitar la escritura a la raíz de la jaula (propiedad de `root`) y dar permisos de escritura solo a una **subcarpeta interna**. Es el enfoque que usaremos.
    - La directiva `allow_writeable_chroot=YES` permite saltarse la defensa, pero es **insegura**: no la usaremos.

1. Igual que en IIS (`LocalUser`), cada usuario entra en una carpeta propia, que es su raíz `/`. Como trabajamos con el grupo `FTPUsuarios`, esa carpeta solo contendrá un enlace a la carpeta compartida del grupo. Creamos la estructura y los permisos:

       ```bash
       # Carpeta compartida del grupo (con escritura para el grupo)
       sudo mkdir -p /srv/FTP_Usuarios_SMX2/grupo
       sudo chown root:FTPUsuarios /srv/FTP_Usuarios_SMX2/grupo
       sudo chmod 2775 /srv/FTP_Usuarios_SMX2/grupo

       # Raíz de la jaula del usuario (propiedad de root, SIN escritura) y punto de montaje
       sudo mkdir -p /srv/FTP_Usuarios_SMX2/documentos/LocalUser/alumno_SMX2/compartida
       sudo chown root:root /srv/FTP_Usuarios_SMX2/documentos/LocalUser /srv/FTP_Usuarios_SMX2/documentos/LocalUser/alumno_SMX2
       sudo chmod 755 /srv/FTP_Usuarios_SMX2/documentos/LocalUser /srv/FTP_Usuarios_SMX2/documentos/LocalUser/alumno_SMX2
       ```

    !!! note "Donde"
        - `2775` da lectura y escritura al grupo, y el `2` (*setgid*) hace que los archivos nuevos hereden el grupo `FTPUsuarios`.
        - `LocalUser/alumno_SMX2` es la raíz enjaulada: `755` y propiedad de `root`, por lo que no es escribible por el usuario.
        - `compartida` es el punto de montaje donde enlazaremos la carpeta del grupo.

1. Enlazamos la carpeta compartida dentro de la jaula con un **montaje bind** (equivale al directorio virtual de IIS):

       ```bash
       sudo mount --bind /srv/FTP_Usuarios_SMX2/grupo /srv/FTP_Usuarios_SMX2/documentos/LocalUser/alumno_SMX2/compartida
       ```

    Para que el montaje sobreviva a un reinicio, lo añadimos a `/etc/fstab`:

       ```bash
       echo "/srv/FTP_Usuarios_SMX2/grupo /srv/FTP_Usuarios_SMX2/documentos/LocalUser/alumno_SMX2/compartida none bind 0 0" | sudo tee -a /etc/fstab
       ```

    !!! warning "¿Por qué no un enlace simbólico?"
        - Dentro de una jaula, un enlace simbólico que apunta fuera de ella no se puede seguir, porque el destino no existe en la nueva raíz.
        - El montaje bind sí funciona, porque `compartida` aparece como una carpeta real dentro de la jaula.

1. Modificamos `/etc/vsftpd.conf`. Cambian estas directivas respecto a la práctica sin enjaular:

       ```bash
       sudo sed -i -e '/^chroot_local_user=/d' -e '/^local_root=/d' -e '/^user_sub_token=/d' -e '/^local_umask=/d' /etc/vsftpd.conf
       ```

       ```bash
       sudo tee -a /etc/vsftpd.conf > /dev/null << 'EOF'
       # Enjaular a todos los usuarios locales
       chroot_local_user=YES
       # Sustituir $USER por el nombre del usuario que inicia sesión
       user_sub_token=$USER
       # Raíz de la jaula de cada usuario
       local_root=/srv/FTP_Usuarios_SMX2/documentos/LocalUser/$USER
       # Los archivos subidos son editables por el grupo
       local_umask=002
       EOF
       ```

    !!! note "Donde"
        - `user_sub_token=$USER` hace que `$USER` en `local_root` se sustituya por el nombre del usuario, igual que IIS usa `LocalUser\<usuario>`.
        - `local_umask=002` deja los archivos nuevos con `664`, de modo que los demás miembros del grupo puedan modificarlos.
        - **No** se añade `allow_writeable_chroot`.

    !!! note "Anónimos"
        - El anónimo ya está enjaulado en `anon_root` (`Anonimous/Public`), configurado en 5.3. No necesita nada más.

1. Reiniciamos el servicio y comprobamos:

       ```bash
       sudo systemctl restart vsftpd
       mount | grep compartida
       ls -ld /srv/FTP_Usuarios_SMX2/documentos/LocalUser/alumno_SMX2
       ```

    - `mount` debe mostrar el montaje bind.
    - La carpeta de la jaula debe aparecer como `drwxr-xr-x root root`.

1. Para **cada miembro nuevo** del grupo hay que repetir la creación de su carpeta, el montaje y la línea de `/etc/fstab` (pasos 3 y 4, cambiando el nombre de usuario), y regenerar la lista blanca (y volver a añadir `anonymous` y `ftp`).

1. **Comprobación con curl.exe** desde otro equipo:

    - Antes de nada crearemos varios archivos en las carpetas `/alumno_SMX2`, `/alumno_SMX2/compartida` y `/Anonimous` para evidenciar el enjualado.
        1. Carpeta `/srv/FTP_Usuarios_SMX2/documentos/LocalUser/alumno_SMX/carpeta_usuario`
               ```bash
               sudo mkdir /srv/FTP_Usuarios_SMX2/documentos/LocalUser/alumno_SMX2/carpeta_usuario_SMX2
               ```

        1. Archivos  `doc1_usuario.txt` y `doc2_usuario.txt`
               ```bash
               sudo nano /srv/FTP_Usuarios_SMX2/documentos/LocalUser/alumno_SMX2/carpeta_usuario_SMX2/doc1_usuario.txt
               ```
               ```bash
               sudo nano /srv/FTP_Usuarios_SMX2/documentos/LocalUser/alumno_SMX2/carpeta_usuario_SMX2/doc2_usuario.txt
               ```

        1. Archivo  `compartido.txt`
               ```bash
               sudo nano /srv/FTP_Usuarios_SMX2/documentos/LocalUser/alumno_SMX2/compartida/compartido.txt
               ```

    - Luego haremos unas pruebas de conexión

          ```powershell
          curl.exe -v ftp://52.90.197.72/ --user alumno_SMX2
          curl.exe ftp://52.90.197.72/compartida/ --user alumno_SMX2
          curl.exe ftp://52.90.197.72/ --user anonymous:
          ```

    - En el `PWD` del `curl -v` debe aparecer `/` y no `/srv/FTP_Usuarios_SMX2/documentos`: es la mejora respecto a la configuración sin enjaular.
    - El listado de `/` debe mostrar solo `compartida`, y la subida a `/compartida/` debe funcionar.
    - Una subida directa a `/` debe fallar con `553 Could not create file`, porque la raíz de la jaula no es escribible.

    !!! note "Límite del enfoque por grupos"
        - El enjaulado separa a los usuarios del resto del sistema, pero **no entre miembros del grupo**: todos comparten `compartida` y pueden modificar o borrar los archivos de los demás.
        - Para separarlos entre sí hace falta una carpeta por usuario, como en los apuntes de usuarios únicos.

1. **Comprobación con WinSCP** desde otro equipo:
    - En este caso de nada servirá intentar subir carpetas. Nos quedaremos dentro de nuestra `jaula`.  
    ==Realizar captura de pantalla==  
    ![img](./img_6/img-6-69.png){.marginbottom20}
    - Lo mismo para las conexiones anónimas.  
    ==Realizar captura de pantalla==  
    ![img](./img_6/img-6-70.png){.marginbottom20}  

### 7.2 Cifrado de la transmisión (FTPS)

FTP envía usuario, contraseña y datos **sin cifrar**: cualquiera que capture el tráfico puede leerlos. **FTPS** añade una capa TLS al protocolo FTP.

- **FTPS explícito:** el cliente conecta al puerto 21 y negocia TLS con el comando `AUTH TLS`. Es el modo que usaremos.
- **FTPS implícito:** TLS desde el primer byte, normalmente en el puerto 990. Está en desuso.
- **SFTP** no es FTPS: es otro protocolo sobre SSH (puerto 22) y no lo atiende ni IIS ni vsftpd.

!!! note "Certificado autofirmado"
    - Cifra igual que uno de pago, pero ningún cliente confía en él por defecto, y por eso aparece una advertencia.
    - En producción se usaría un certificado de una autoridad certificadora (por ejemplo, Let's Encrypt).
    - Requiere un nombre de dominio, y la IP de AWS cambia en cada arranque, así que aquí no es viable.

#### 7.2.1 Windows Server (IIS)

1. Creamos un certificado autofirmado en el almacén del equipo:

       ```powershell
       Import-Module WebAdministration
       $cert = New-SelfSignedCertificate -DnsName "ftp.smx2.local" -CertStoreLocation "Cert:\LocalMachine\My" -NotAfter (Get-Date).AddYears(1)
       $cert.Thumbprint
       ```

    !!! note "Donde"
        - `-DnsName` es el nombre del certificado. Al ser autofirmado, no tiene que coincidir con la IP.
        - `Thumbprint` es la huella que identifica al certificado.

    ![img](./img_6/img-6-71.png){.marginbottom20}

1. Asignamos el certificado al sitio FTP y **exigimos SSL**:

       ```powershell
       Set-ItemProperty "IIS:\Sites\FTP-SMX2" -Name ftpServer.security.ssl.serverCertHash -Value $cert.Thumbprint
       Set-ItemProperty "IIS:\Sites\FTP-SMX2" -Name ftpServer.security.ssl.controlChannelPolicy -Value "SslRequire"
       Set-ItemProperty "IIS:\Sites\FTP-SMX2" -Name ftpServer.security.ssl.dataChannelPolicy -Value "SslRequire"
       Restart-Service ftpsvc
       ```

    !!! note "Donde"
        - `controlChannelPolicy` es el canal de órdenes y credenciales, y `dataChannelPolicy` el de datos (listados y archivos).
        - `SslRequire` obliga a cifrar. En 5.2 lo dejamos en `SslAllow` (valor `0`), que permitía las dos opciones.

    !!! note "También se puede hacer de forma gráfica:"
        - *Administrador de IIS → Sitio FTP → Configuración de SSL de FTP* → *Certificado SSL*: seleccionar `ftp.smx2.local` → marcar **Requerir SSL**.  
        ==Realizar captura de pantalla==
        ![img](./img_6/img-6-72.png){.marco .margintop10 .marginbottom20}

    !!! warning "También afecta al anónimo"
        - Con `SslRequire`, el usuario anónimo también debe conectar con TLS.

1. Comprobamos que se ha aplicado:

       ```powershell
       Get-ItemProperty "IIS:\Sites\FTP-SMX2" -Name ftpServer.security.ssl.controlChannelPolicy
       ```

    ![img](./img_6/img-6-73.png){.marginbottom20}

1. El firewall no cambia: siguen valiendo el puerto 21 y el rango pasivo 50000-50100.

1. Reiniciaremos el servicio con:

       ```powershell
       Restart-Service ftpsvc
       ```

#### 7.2.2 Linux (vsftpd)

1. Creamos el certificado y la clave privada con `openssl`:

       ```bash
       sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
         -keyout /etc/ssl/private/vsftpd.key \
         -out /etc/ssl/certs/vsftpd.crt \
         -subj "/CN=ftp.smx2.local"
       sudo chmod 600 /etc/ssl/private/vsftpd.key
       ```

    ![img](./img_6/img-6-74.png){.marginbottom20}

    !!! note "Donde"
        - `-x509 -nodes` genera un certificado autofirmado y una clave sin contraseña, para que el servicio arranque solo.
        - `-days 365` es la validez y `-newkey rsa:2048` la longitud de la clave.
        - La clave privada (`.key`) debe ser legible solo por `root` (`600`).

1. Añadimos las directivas de TLS a `/etc/vsftpd.conf`:

       ```bash
       sudo tee -a /etc/vsftpd.conf > /dev/null <<'EOF'
       # Activar TLS
       ssl_enable=YES
       rsa_cert_file=/etc/ssl/certs/vsftpd.crt
       rsa_private_key_file=/etc/ssl/private/vsftpd.key
       # Obligar a cifrar el login y los datos de los usuarios locales
       force_local_logins_ssl=YES
       force_local_data_ssl=YES
       # Solo protocolos modernos
       ssl_tlsv1=NO
       ssl_sslv2=NO
       ssl_sslv3=NO
       ssl_ciphers=HIGH
       # Compatibilidad con clientes como FileZilla o WinSCP
       require_ssl_reuse=NO
       EOF
       ```

    !!! note "Donde"
        - `force_local_*_ssl=YES` rechaza a los usuarios locales que no usen TLS.
        - `ssl_tlsv1_2=YES` y desactivar las versiones anteriores evita protocolos con fallos conocidos.
        - `require_ssl_reuse=NO` evita errores `522` con clientes que no reutilizan la sesión TLS entre canales.

    !!! note "Anónimos"
        - Por defecto el anónimo **no** está obligado a usar TLS: no tiene credenciales que proteger y solo lee archivos públicos.
        - Para obligarlo, se añadiría `allow_anon_ssl=YES`, `force_anon_logins_ssl=YES` y `force_anon_data_ssl=YES`.

1. Reiniciamos el servicio y comprobamos que escucha:

       ```bash
       sudo systemctl restart vsftpd
       sudo systemctl status vsftpd
       ```

    !!! tip "Si no arranca, revisar que las rutas del certificado y la clave existen: `ls -l /etc/ssl/certs/vsftpd.crt /etc/ssl/private/vsftpd.key`."

#### 7.2.3 Comprobación con WinSCP

- Con **WinSCP**: *Protocolo FTP*, *Cifrado: FTPS explícito (cifrado TLS/SSL explícito)*, puerto 21. Al conectar, mostrará el certificado: aceptarlo para seguir con la conexión.

- Conexión a `Windows Server IIS` con encriptación TLS/SSL explícito.  
==Realizar captura de pantalla==
![img](./img_6/img-6-75.png){.marco .marginbottom20}
==Realizar captura de pantalla==
![img](./img_6/img-6-78.png){.marco .marginbottom20}
- Conexión a IIs FTP sin encriptación.  
==Realizar captura de pantalla==
![img](./img_6/img-6-76.png){.marco .marginbottom20}
- Conexión a `VSFTPD` con encriptación TLS/SSL explícito.  
==Realizar captura de pantalla==
![img](./img_6/img-6-77.png){.marco .marginbottom20}

### 7.3 Cuotas de entrega, límites de velocidad y espacio de almacenamiento

![img](../../../../assets/wip.jpg)

### 7.4 Entrega de la tareas

!!! warning "Entrega de la tarea"

    - Subir vuestra tarea guardando el archivo como RA3-CEe a la tarea correspondiente de aules.
    - La estrutura de vuestra tarea deberá seguir las [**Normas para la Presentación de Trabajos Escritos**](./0_RedaccionTareas.md). 
    - Realizar las capturas de pantalla mínimas exigidas en los apuntes.
    - Comentar las capturas de pantalla explicando el trabajo realizado para llegar a ese punto y el resultado obtenido.
    - A partir del momento de apertura de la tarea, dispondréis de **2 semanas** para subir vuestros trabajos.
    - Pasado ese tiempo la tarea se cerrará y ya no será posible subir vuestras respuestas.

## 8 - Cierre de la unidad

### 8.1 Resumen de la unidad

- **FTP** (RFC 959) usa **dos conexiones TCP**: control (puerto 21) y datos (puerto 20 en activo o puerto efímero en pasivo). Todo viaja **sin cifrar**.
- En **modo activo** el servidor abre la conexión de datos hacia el cliente (suele ser bloqueada por NAT y cortafuegos).
- En **modo pasivo** es el cliente quien abre ambas conexiones, y es el modo habitual en Internet.
- En servidores detrás de NAT o en la nube hay que configurar **la IP pública, un rango acotado de puertos pasivos y todos los cortafuegos**.
- **FTPS** añade TLS a FTP (explícito con `AUTH TLS` por el puerto 21, implícito en desuso por el 990). **SFTP** es otro protocolo sobre **SSH** y usa solo el puerto 22. **SCP** está desaconsejado como protocolo.
- La administración de un servidor incluye **usuarios y grupos**, **acceso anónimo** (solo lectura), **enjaulado**, **límites**, **bastionado de SSH** y **auditoría de logs**.
- Los clientes deben **verificar la identidad del servidor** (huella SSH o certificado) para evitar ataques de intermediario.

### 8.2 Glosario

| Término | Definición |
|---||
| **ALG** (*Application Layer Gateway*) | Función de un router o cortafuegos que inspecciona un protocolo (por ejemplo, FTP) y modifica los paquetes para que funcione con NAT |
| **NAT / PAT** | Traducción de direcciones (y puertos) privadas a públicas |
| **Canal de control / de datos** | Las dos conexiones de FTP: órdenes y respuestas, frente a ficheros y listados |
| **Modo activo / pasivo** | Quién abre la conexión de datos: el servidor (activo) o el cliente (pasivo) |
| **TLS** | Protocolo de cifrado que sustituye a SSL. Es la base de HTTPS y FTPS |
| **Certificado X.509** | Documento digital que une una clave pública con una identidad y está firmado por una autoridad de certificación |
| **CA** (*Certificate Authority*) | Entidad de confianza que firma certificados |
| **Handshake** | Negociación inicial en la que cliente y servidor acuerdan algoritmos y claves |
| **chroot / enjaulado** | Mecanismo que restringe a un usuario a un directorio, que pasa a ser su raíz |
| **Clave pública / privada** | Pareja de claves asimétricas: la pública se reparte y la privada nunca sale del cliente |
| **Huella (*fingerprint*)** | Resumen corto de una clave, que sirve para comprobar que es la esperada |
| **Hardening / bastionado** | Conjunto de ajustes para reducir la superficie de ataque de un servicio |
| **Elastic IP** | Dirección IP pública fija de AWS que no cambia al reiniciar la instancia |
| **Security Group** | Cortafuegos virtual de AWS asociado a una instancia (*stateful*) |

### 8.3 Resumen de instalación y configuración de instancias

#### 8.3.1 IP cambiantes

!!! warning "IP pública instancia Windows-Server 2025"
    - La IP pública cambia cada vez que se lanza el laboratorio, así que este paso hay que **repetirlo en cada arranque**.
    - La IP se obtiene de los metadatos de la instancia y se configura como IP externa del sitio FTP.
    - Copiar y pegar el siguiente bloque de código dentro de una terminal de `Windows PowerShell` cada vez que se inicie una sesión nueva del laboratory.

    ```powershell
    # Obtener la IP pública de la instancia (IMDSv2)
    $token = Invoke-RestMethod -Method PUT -Uri "http://169.254.169.254/latest/api/token" -Headers @{"X-aws-ec2-metadata-token-ttl-seconds"="21600"}
    $ip = Invoke-RestMethod -Uri "http://169.254.169.254/latest/meta-data/public-ipv4" -Headers @{"X-aws-ec2-metadata-token"=$token}
    Write-Host "IP pública: $ip"

    # Anunciarla como IP externa del sitio FTP
    Set-ItemProperty "IIS:\Sites\FTP-SMX2" -Name ftpServer.firewallSupport.externalIp4Address -Value $ip

    # Reiniciar el servicio FTP para aplicar los cambios
    Restart-Service ftpsvc
    ```

!!! warning "IP pública instancia Ubuntu Server 26.04 LTS"
    - La IP pública cambia cada vez que se lanza el laboratorio, así que este paso hay que **repetirlo en cada arranque**.
    - La IP se obtiene de los metadatos de la instancia y se configura como `pasv_address`:

    ```bash
    # Obtener la IP pública de la instancia (IMDSv2)
    TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
    IP=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/public-ipv4)
    echo "IP pública: $IP"

    # Anunciarla como dirección pasiva (sustituyendo la anterior si existe)
    sudo sed -i '/^pasv_address=/d' /etc/vsftpd.conf
    echo "pasv_address=$IP" | sudo tee -a /etc/vsftpd.conf

    # Reiniciar el servicio para aplicar los cambios
    sudo systemctl restart vsftpd
    ```

#### 8.3.2 Lista de comandos para instalar FTP en Ubuntu Server 26.04 LTS

!!! warning "Configuración para poder realizar la tarea RA3-CEe"

!!! note ""
    :one: - Ruta a archivo de configuración `/etc/vsftpd.conf`  
    :two: - Ruta a lista de usuarios `/etc/vsftpd.userlist`  
    :three: - Estado del servicio `sudo systemctl status vsftpd`  
    :four: - Reiniciar servicio `sudo systemctl restart vsftpd`

1. Instalar el servicio FTP (VSFTPD) y abrir los puertos en el cortafuegos:

       ```bash
       sudo apt update
       sudo apt upgrade -y
       sudo apt install vsftpd -y
       sudo systemctl enable --now vsftpd
       sudo systemctl status vsftpd
       sudo ufw allow 21/tcp
       sudo ufw allow 50000:50100/tcp
       ```

1. Definir las reglas de firewall para el servicio FTP.

       ```bash
       # Abrir el puerto de control 21
       sudo ufw allow 21/tcp
       # Abrir el rango pasivo
       sudo ufw allow 50000:50100/tcp
       # Comprobar las reglas
       sudo ufw status
       ```

1. Eliminar el grupo y el usuario de prácticas anteriores y crear uno nuevo:

       ```bash
       # Eliminar restos de la práctica anterior (ignorar errores si no existen)
       sudo userdel -r alumno_SMX2
       sudo groupdel FTPUsuarios

       # Crear el grupo y el usuario
       sudo groupadd FTPUsuarios
       sudo useradd -M -d /srv/FTP_Usuarios_SMX2/documentos -s /usr/sbin/nologin -G FTPUsuarios alumno_SMX2
       sudo passwd alumno_SMX2
       grep -qx "/usr/sbin/nologin" /etc/shells || echo "/usr/sbin/nologin" | sudo tee -a /etc/shells       
       ```

1. Crear la carpeta del servicio y conceder permisos al grupo `FTPUsuarios`

       ```bash
       # Crea la carpeta contenedora y la subcarpeta de documentos (equivale a C:\FTP_Usuarios_SMX2\documentos).
       # La opción -p crea también las carpetas intermedias si no existen.
       sudo mkdir -p /srv/FTP_Usuarios_SMX2/documentos

       # Carpeta contenedora: propiedad de root y de su grupo root.
       sudo chown root:root /srv/FTP_Usuarios_SMX2
       # Permisos 755: root puede leer, escribir y entrar; el resto (incluido el grupo FTPUsuarios) solo puede leer y entrar, sin escribir.
       sudo chmod 755 /srv/FTP_Usuarios_SMX2

       # Carpeta documentos (raíz de los usuarios locales): propiedad de root, con el grupo FTPUsuarios como grupo propietario.
       sudo chown root:FTPUsuarios /srv/FTP_Usuarios_SMX2/documentos
       # Permisos 775: root y el grupo FTPUsuarios pueden leer, escribir y entrar; el resto solo puede leer y entrar.
       sudo chmod 775 /srv/FTP_Usuarios_SMX2/documentos
       ```

1. Configuración del servicio vsftpd. Escritura del fichero de configuración con la autenticación anónima y la lista de usuarios

       ```bash
       sudo tee /etc/vsftpd.conf > /dev/null <<'EOF'
       listen=YES
       listen_ipv6=NO
       anonymous_enable=NO
       local_enable=YES
       write_enable=YES
       local_umask=022
       chroot_local_user=NO
       local_root=/srv/FTP_Usuarios_SMX2/documentos
       secure_chroot_dir=/var/run/vsftpd/empty
       pam_service_name=vsftpd
       userlist_enable=YES
       userlist_file=/etc/vsftpd.userlist
       userlist_deny=NO
       pasv_enable=YES
       pasv_min_port=50000
       pasv_max_port=50100
       EOF
       ```

1. Configuración de la lista de acceso para los miembros del grupo `FTPUsuarios`

       ```bash
       getent group FTPUsuarios | cut -d: -f4 | tr ',' '\n' | sudo tee /etc/vsftpd.userlist
       sudo systemctl restart vsftpd
       ```

1. Creación del grupo de carpeta para el acceso anónimo

       ```bash
       # Carpeta pública (equivale a C:\FTP_Usuarios_SMX2\Anonimous\Public)
       sudo mkdir -p /srv/FTP_Usuarios_SMX2/Anonimous/Public

       # Carpetas contenedoras: propiedad de root, sin escritura para otros
       sudo chown root:root /srv/FTP_Usuarios_SMX2 /srv/FTP_Usuarios_SMX2/Anonimous
       sudo chmod 755 /srv/FTP_Usuarios_SMX2 /srv/FTP_Usuarios_SMX2/Anonimous
       
       # documentos: el grupo FTPUsuarios lee y escribe
       # el resto solo lee 
       sudo chown root:FTPUsuarios /srv/FTP_Usuarios_SMX2/documentos
       sudo chmod 775 /srv/FTP_Usuarios_SMX2/documentos
       
       # Public: solo lectura para el anónimo (equivale a IUSR con R)
       sudo chown root:root /srv/FTP_Usuarios_SMX2/Anonimous/Public
       sudo chmod 755 /srv/FTP_Usuarios_SMX2/Anonimous/Public
       ```       

1. Eliminar y actualizar directivas del archivo de configuración `/etc/vsfpd.conf`
    1. Eliminar directiva `anonymous_enable=NO`

           ```bash
           sudo sed -i '/^anonymous_enable=/d' /etc/vsftpd.conf
           ```

    1. Definir directivas para el acceso anónimo

           ```bash
           sudo tee -a /etc/vsftpd.conf > /dev/null << 'EOF'
           # Activa el acceso anónimo
           anonymous_enable=YES
           # Carpeta a la que accede el anónimo
           anon_root=/srv/FTP_Usuarios_SMX2/Anonimous/Public
           # No pedir contraseña (opcional)
           no_anon_password=YES
           # NO permitir subir ficheros
           anon_upload_enable=NO
           # NO permitir crear carpetas
           anon_mkdir_write_enable=NO
           # NO permitir borrar ni renombrar
           anon_other_write_enable=NO
           # Límite de 50 KB/s (51200 bytes/s, ver apartado 5.5)
           anon_max_rate=51200
           EOF
           ```

1. Al usar lista blanca de usuarios (userlist_deny=NO), hay que añadir las identidades del anónimo a `/etc/vsftpd.userlist`. Sin esto, vsftpd rechazará el login anónimo.

       ```bash
       echo -e "anonymous\nftp" | sudo tee -a /etc/vsftpd.userlist
       cat /etc/vsftpd.userlist
       ```

1. Para comprobar que todo funciona correctamente crearemos archivos y carpetas de la siguiente manera.

    1. Carpeta `/srv/FTP_Usuarios_SMX2/documentos/carpeta_usuario`
           ```bash
           sudo mkdir /srv/FTP_Usuarios_SMX2/documentos/carpeta_usuario
           ```

    1. Archivos  `documento1.txt` y `documento2.txt`
           ```bash
           sudo nano /srv/FTP_Usuarios_SMX2/documentos/documento1.txt
           ```
           ```bash
           sudo nano /srv/FTP_Usuarios_SMX2/documentos/documento2.txt
           ```

    1. Carpeta `/srv/FTP_Usuarios_SMX2/Anonimous/carpeta_anonima`
           ```bash
           sudo mkdir /srv/FTP_Usuarios_SMX2/Anonimous/Public/carpeta_anonima
           ```

    1. Archivos  `anonimo1.txt` y `anonimo2.txt`
           ```bash
           sudo nano /srv/FTP_Usuarios_SMX2/Anonimous/Public/anonimo1.txt
           ```
           ```bash
           sudo nano /srv/FTP_Usuarios_SMX2/Anonimous/Public/anonimo2.txt
           ```           

1. Reiniciar el servicio para aplicar los cambios

       ```bash
       sudo systemctl restart vsftpd
       sudo systemctl status vsftpd
       ```

#### 8.3.3 Lista de comandos para instalar FTP en Windows Server 2025

1. Instalar el servicio FTP (VSFTPD) y abrir los puertos en el cortafuegos:

       ```bash
       sudo apt update
       sudo apt upgrade -y
       sudo apt install vsftpd -y
       sudo systemctl enable --now vsftpd
       sudo systemctl status vsftpd
       sudo ufw allow 21/tcp
       sudo ufw allow 50000:50100/tcp
       ```

1. Definir las reglas de firewall para el servicio FTP.

       ```bash
       # Abrir el puerto de control 21
       sudo ufw allow 21/tcp
       # Abrir el rango pasivo
       sudo ufw allow 50000:50100/tcp
       # Comprobar las reglas
       sudo ufw status
       ```

1. Eliminar el grupo y el usuario de prácticas anteriores y crear uno nuevo:

       ```bash
       # Eliminar restos de la práctica anterior (ignorar errores si no existen)
       sudo userdel -r alumno_SMX2
       sudo groupdel FTPUsuarios

       # Crear el grupo y el usuario
       sudo groupadd FTPUsuarios
       sudo useradd -M -d /srv/FTP_Usuarios_SMX2/documentos -s /usr/sbin/nologin -G FTPUsuarios alumno_SMX2
       sudo passwd alumno_SMX2
       grep -qx "/usr/sbin/nologin" /etc/shells || echo "/usr/sbin/nologin" | sudo tee -a /etc/shells       
       ```

1. Crear la carpeta del servicio y conceder permisos al grupo `FTPUsuarios`

       ```bash
       # Crea la carpeta contenedora y la subcarpeta de documentos (equivale a C:\FTP_Usuarios_SMX2\documentos).
       # La opción -p crea también las carpetas intermedias si no existen.
       sudo mkdir -p /srv/FTP_Usuarios_SMX2/documentos

       # Carpeta contenedora: propiedad de root y de su grupo root.
       sudo chown root:root /srv/FTP_Usuarios_SMX2
       # Permisos 755: root puede leer, escribir y entrar; el resto (incluido el grupo FTPUsuarios) solo puede leer y entrar, sin escribir.
       sudo chmod 755 /srv/FTP_Usuarios_SMX2

       # Carpeta documentos (raíz de los usuarios locales): propiedad de root, con el grupo FTPUsuarios como grupo propietario.
       sudo chown root:FTPUsuarios /srv/FTP_Usuarios_SMX2/documentos
       # Permisos 775: root y el grupo FTPUsuarios pueden leer, escribir y entrar; el resto solo puede leer y entrar.
       sudo chmod 775 /srv/FTP_Usuarios_SMX2/documentos
       ```

1. Configuración del servicio vsftpd. Escritura del fichero de configuración con la autenticación anónima y la lista de usuarios

       ```bash
       sudo tee /etc/vsftpd.conf > /dev/null <<'EOF'
       listen=YES
       listen_ipv6=NO
       anonymous_enable=NO
       local_enable=YES
       write_enable=YES
       local_umask=022
       chroot_local_user=NO
       local_root=/srv/FTP_Usuarios_SMX2/documentos
       secure_chroot_dir=/var/run/vsftpd/empty
       pam_service_name=vsftpd
       userlist_enable=YES
       userlist_file=/etc/vsftpd.userlist
       userlist_deny=NO
       pasv_enable=YES
       pasv_min_port=50000
       pasv_max_port=50100
       EOF
       ```

1. Configuración de la lista de acceso para los miembros del grupo `FTPUsuarios`

       ```bash
       getent group FTPUsuarios | cut -d: -f4 | tr ',' '\n' | sudo tee /etc/vsftpd.userlist
       sudo systemctl restart vsftpd
       ```

1. Creación del grupo de carpeta para el acceso anónimo

       ```bash
       # Carpeta pública (equivale a C:\FTP_Usuarios_SMX2\Anonimous\Public)
       sudo mkdir -p /srv/FTP_Usuarios_SMX2/Anonimous/Public

       # Carpetas contenedoras: propiedad de root, sin escritura para otros
       sudo chown root:root /srv/FTP_Usuarios_SMX2 /srv/FTP_Usuarios_SMX2/Anonimous
       sudo chmod 755 /srv/FTP_Usuarios_SMX2 /srv/FTP_Usuarios_SMX2/Anonimous
       
       # documentos: el grupo FTPUsuarios lee y escribe
       # el resto solo lee 
       sudo chown root:FTPUsuarios /srv/FTP_Usuarios_SMX2/documentos
       sudo chmod 775 /srv/FTP_Usuarios_SMX2/documentos
       
       # Public: solo lectura para el anónimo (equivale a IUSR con R)
       sudo chown root:root /srv/FTP_Usuarios_SMX2/Anonimous/Public
       sudo chmod 755 /srv/FTP_Usuarios_SMX2/Anonimous/Public
       ```

1. Eliminar y actualizar directivas del archivo de configuración `/etc/vsfpd.conf`
    1. Eliminar directiva `anonymous_enable=NO`

           ```bash
           sudo sed -i '/^anonymous_enable=/d' /etc/vsftpd.conf
           ```

    1. Definir directivas para el acceso anónimo

           ```bash
           sudo tee -a /etc/vsftpd.conf > /dev/null << 'EOF'
           # Activa el acceso anónimo
           anonymous_enable=YES
           # Carpeta a la que accede el anónimo
           anon_root=/srv/FTP_Usuarios_SMX2/Anonimous/Public
           # No pedir contraseña (opcional)
           no_anon_password=YES
           # NO permitir subir ficheros
           anon_upload_enable=NO
           # NO permitir crear carpetas
           anon_mkdir_write_enable=NO
           # NO permitir borrar ni renombrar
           anon_other_write_enable=NO
           # Límite de 50 KB/s (51200 bytes/s, ver apartado 5.5)
           anon_max_rate=51200
           EOF
           ```

1. Al usar lista blanca de usuarios (userlist_deny=NO), hay que añadir las identidades del anónimo a `/etc/vsftpd.userlist`. Sin esto, vsftpd rechazará el login anónimo.

       ```bash
       echo -e "anonymous\nftp" | sudo tee -a /etc/vsftpd.userlist
       cat /etc/vsftpd.userlist
       ```

1. Para comprobar que todo funciona correctamente crearemos archivos y carpetas de la siguiente manera.

    1. Carpeta `/srv/FTP_Usuarios_SMX2/documentos/carpeta_usuario`
           ```bash
           sudo mkdir /srv/FTP_Usuarios_SMX2/documentos/carpeta_usuario
           ```

    1. Archivos  `documento1.txt` y `documento2.txt`
           ```bash
           sudo nano /srv/FTP_Usuarios_SMX2/documentos/documento1.txt
           ```
           ```bash
           sudo nano /srv/FTP_Usuarios_SMX2/documentos/documento2.txt
           ```

    1. Carpeta `/srv/FTP_Usuarios_SMX2/Anonimous/carpeta_anonima`
           ```bash
           sudo mkdir /srv/FTP_Usuarios_SMX2/Anonimous/Public/carpeta_anonima
           ```

    1. Archivos  `anonimo1.txt` y `anonimo2.txt`
           ```bash
           sudo nano /srv/FTP_Usuarios_SMX2/Anonimous/Public/anonimo1.txt
           ```
           ```bash
           sudo nano /srv/FTP_Usuarios_SMX2/Anonimous/Public/anonimo2.txt
           ```

1. Reiniciar el servicio para aplicar los cambios

       ```bash
       sudo systemctl restart vsftpd
       sudo systemctl status vsftpd
       ```
