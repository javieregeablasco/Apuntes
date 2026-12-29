---
ciclo: CFGM - Técnico en Sistemas Microinformáticos y Redes
title: Servicios en red
module number: 0227
lesson: UD. 8.0 - Servicio Web
author: Javier Egea Blasco  
layout: default  
year: 26-27  
keywords: SMX, SMR, SX, SR
schedule: 233h - 7h/w
---

![Descripción de la imagen](./img_8/img-8-0.png){ .img2 .marginbottom40}

**Resultados de aprendizaje y criterios de evaluacion que se evaluarán en esta unidad.**  

| **Resultados de aprendizaje de la unidad didáctica:**|
||
| **RA5. Gestiona servidores web identificando requerimientos de utilización y aplicando criterios de configuración.**|

|**Criterios de evaluación de la unidad didáctica:**|
||
|**a)** Se han descrito los fundamentos y protocolos en los que se basa el funcionamiento de un servidor web.|
|**b)** Se ha instalado un servidor web.|
|**c) Se han creado sitios virtuales.**|
|**d)** Se han verificado las posibilidades existentes para discriminar el sitio destino del tráfico entrante al servidor.|
|**e)** Se ha configurado la seguridad del servidor.|
|**f) Se ha comprobando el acceso de los usuarios al servidor.**|
|**g)** Se ha diferenciado y probado la ejecución de código en el servidor y en el cliente.|
|**h)** Se han instalado módulos sobre el servidor.|
|**i)** Se han establecido mecanismos para asegurar las comunicaciones entre el cliente y el servidor.|

!!! warning "Nota:"
    Los criterios de evaluación en negrita será evaluados durante la FCT.

## 1 - ¿Qué es HTTP?

- HTTP (Hypertext Transfer Protocol) es un protocolo de comunicación de tipo que permite intercambiar información entre **un cliente web** y **un servidor web**.

- Se utiliza principalmente para acceder a páginas web, descargar archivos, visualizar imágenes y enviar información a servidores.

!!! example "Ejemplo"
    - Cuando escribimos `https://www.google.es` en el navegador, el navegador se comunica con un servidor web utilizando el protocolo HTTP, protegido mediante HTTPS.
    - Elementos que intervienen
        1. **Cliente**: Dispositivo o programa que solicita información. Normalmente es un navegador web (Firefox, Chrome, Edge...).
        1. **Servidor web**: Equipo que recibe las peticiones y proporciona los recursos solicitados. Puede utilizar programas como **Apache** o **Nginx**.
        1. **Red**: Permite transportar los mensajes entre el cliente y el servidor.
        1. **HTTP**: Establece las reglas para realizar las peticiones y enviar las respuestas.

- **HTTP** Pertenece a la capa de aplicación del modelo TCP/IP.  
![img](./img_8/img-8-2.png){.marco .margintop10 .sietecinco .marginbottom20}

- Puertos ultilizados por el protocolo HTTP:

    |Protocolo|Puerto TCP/UDP|Utilización|
    ||||
    |HTTP|TCP 80|Comunicación web sin cifrar|
    |HTTPS|TCP 443|Comunicación web cifrada mediante TLS|
    |HTTP/3|UDP 443|Comunicación web mediante QUIC|

## 2 - Funcionamiento de HTTP

- Como ya hemos dicho HTTP utiliza el modelo de comunicación **cliente-servidor**.

- El **cliente** realiza **una petición** (request) y el **servidor** devuelve una **respuesta** (response).

!!! example "Ejemplo: Cuando un usuario escribe una dirección web y pulsa Enter:""
    1. El navegador identifica el servidor al que quiere conectarse.
    1. Se establece la comunicación de transporte correspondiente.
    1. El navegador envía una petición HTTP.
    1. El servidor recibe y procesa la petición.
    1. El servidor devuelve una respuesta HTTP.
    1. El navegador interpreta los datos recibidos y muestra la página web.

<!--
!!! example "Ejemplo de comunicación HTTP/1.1 sobre TCP"

    === "Establecimiento TCP"

        === "Paso :one:"

            **El cliente envía SYN**

            ![Cliente envía SYN](./img_8/img-8-3.png){.margintop10}

        === "Paso :two:"

            **El servidor responde con SYN-ACK**

            ![Servidor responde con SYN-ACK](./img_8/img-8-3.png){.margintop10}

        === "Paso :three:"

            **El cliente envía ACK**

            ![Cliente envía ACK](./img_8/img-8-3.png){.margintop10}

    === "Intercambio HTTP"

        === "Paso :one:"

            **El cliente envía la solicitud GET**

            ![Cliente envía GET](./img_8/img-8-4.png){.margintop10}

        === "Paso :two:"

            **El servidor procesa la solicitud GET**

            ![Servidor procesa GET](./img_8/img-8-5.png){.margintop10}

        === "Paso :three:"

            **El servidor envía la respuesta 200 (OK)**

            ![Servidor envía 200 OK](./img_8/img-8-6.png){.margintop10}

    === "Cierre TCP"

        En HTTP/1.1 la conexión es persistente: puede reutilizarse para varias
        solicitudes y cualquiera de las dos partes puede iniciar el cierre.
        En este ejemplo lo inicia el cliente.

        === "Paso :one:"

            **El cliente envía FIN**

            ![Cliente envía FIN](./img_8/img-8-7.png){.margintop10}

        === "Paso :two:"

            **El servidor envía ACK**

            ![Servidor envía ACK](./img_8/img-8-8.png){.margintop10}

        === "Paso :three:"

            **El servidor envía FIN**

            ![Servidor envía FIN](./img_8/img-8-9.png){.margintop10}

        === "Paso :four:"

            **El cliente envía el ACK final**

            ![Cliente envía el ACK final](./img_8/img-8-10.png){.margintop10}
-->

!!! example "Ejemplo de comunicación HTTP/1.1 sobre TCP"

    === "Establecimiento TCP"

        !!! tip "Paso :one:"

            **El cliente envía SYN**

            ![Cliente envía SYN](./img_8/img-8-3.png)

        !!! tip "Paso :two:"

            **El servidor responde con SYN-ACK**

            ![Servidor responde con SYN-ACK](./img_8/img-8-4.png)

        !!! tip "Paso :three:"

            **El cliente envía ACK**

            ![Cliente envía ACK](./img_8/img-8-5.png)

    === "Intercambio HTTP"

        !!! tip "Paso :one:"

            **El cliente envía la solicitud GET**

            ![Cliente envía GET](./img_8/img-8-6.png)

        !!! tip "Paso :two:"

            **El servidor procesa la solicitud GET**

            ![Servidor procesa GET](./img_8/img-8-7.png)

        !!! tip "Paso :three:"

            **El servidor envía la respuesta 200 (OK)**

            ![Servidor envía 200 OK](./img_8/img-8-8.png)

    === "Cierre TCP"

        En HTTP/1.1 la conexión es persistente: puede reutilizarse para varias solicitudes y cualquiera de las dos partes puede iniciar el cierre.<br>En este ejemplo lo inicia el cliente.

        !!! tip "Paso :one:"

            **El cliente envía FIN**

            ![Cliente envía FIN](./img_8/img-8-9.png)

        !!! tip "Paso :two:"

            **El servidor envía ACK**

            ![Servidor envía ACK](./img_8/img-8-10.png)

        !!! tip "Paso :three:"

            **El servidor envía FIN**

            ![Servidor envía FIN](./img_8/img-8-11.png)

        !!! tip "Paso :four:"

            **El cliente envía el ACK final**

            ![Cliente envía el ACK final](./img_8/img-8-10.png)

## 3 - Resumen de características de HTTP

- Protocolo cliente-servidor: el cliente solicita información y el servidor responde.
- Sin estado (stateless): cada petición es independiente. El protocolo no recuerda automáticamente las peticiones anteriores.
- Extensible: permite añadir cabeceras para proporcionar información adicional.
- Independiente del contenido: puede transportar diferentes tipos de información, como HTML, imágenes, vídeos, documentos PDF o datos JSON.

!!! tip "¿Qué significa que HTTP no tiene estado?"
    - Imaginemos que un usuario accede a una tienda online:
        1. Consulta un producto.
        1. Añade el producto al carrito.
        1. Accede a otro producto.
    - HTTP no recuerda automáticamente que el usuario había añadido un producto al carrito.
    - Para mantener esa información, las aplicaciones web utilizan mecanismos como las **cookies** y las **sesiones**.

## 4 - Comunicación HTTP: Peticiones y respuestas

- Una comunicación HTTP está formada por dos tipos de mensajes:
    1. **Petición HTTP**: mensaje que envía el cliente al servidor.
    1. **Respuesta HTTP**: mensaje que envía el servidor al cliente.

### 4.1 Petición HTTP

- Una petición HTTP/1.1 contiene:
    1. Una línea inicial que indica el método, el recurso solicitado y la versión HTTP.
    1. Una serie de cabeceras con información adicional.
    1. Una línea en blanco que separa las cabeceras del contenido.
    1. Un cuerpo (o body) opcional.

    !!! example "Ejemplo:"
        ```http
        GET /index.html HTTP/1.1
        Host: `www.aules.edu.gva.es`
        Accept: text/html
        Accept-Language: es-ES
        ```

        !!! info "Dónde"
            |Elemento|Significado|
            |||
            |GET|Método utilizado para solicitar información.|
            |/index.html|Recurso que queremos obtener.|
            |HTTP/1.1|Versión del protocolo.|
            |Host|Nombre del servidor al que se dirige la petición.|
            |Accept|Tipo de contenido que acepta el cliente.|
            |Accept-Language|Idioma preferido por el cliente.|
        
        - La cabecera Host es especialmente importante porque permite que un mismo servidor web aloje diferentes sitios web utilizando una misma dirección IP.

### 4.2 Respuesta HTTP

- Cuando el servidor recibe una petición, devuelve una respuesta.

    !!! example "Ejemplo:"
        ```http
        HTTP/1.1 200 OK
        Content-Type: text/html; charset=UTF-8
        Content-Length: 1250
        Server: Apache

        <!DOCTYPE html>
        <html>
          <head>
            <title>Mi página</title>
          </head>
          <body>
            <h1>Hola mundo</h1>
          </body>
        </html>
        ```

        !!! info "Dónde"
            |Elemento|Significado|
            |||
            |HTTP/1.1|Versión del protocolo.|
            |200 OK|Resultado de la petición.|
            |Content-Type|Tipo de contenido enviado.|
            |Content-Length|Tamaño del contenido en bytes.|
            |Server|Información sobre el servidor web.|
            |Body|Contenido que ha solicitado el cliente.|

        - En este ejemplo, el servidor ha encontrado el documento solicitado y lo ha enviado al navegador en formato HTML.

## 5 - Cabeceras HTTP

- Las cabeceras (headers) son campos que permiten intercambiar información adicional entre el cliente y el servidor.

- Se utilizan para indicar características del contenido, preferencias del cliente, información de la conexión y otras opciones de comunicación.

- Se pueden clasificar según dónde aparecen.

!!! tip "Cabeceras de petición"
    |Cabecera|Función|
    |||
    |Host|Indica el nombre del servidor al que nos dirigimos.|
    |User-Agent|Identifica el navegador o programa cliente.|
    |Accept|Indica los formatos de contenido que acepta el cliente.|
    |Accept-Language|Indica los idiomas preferidos.|
    |Content-Type|Indica el formato de los datos enviados en el cuerpo de la petición.|
    |Content-Length|Indica el tamaño del cuerpo enviado.|

!!! tip "Cabeceras de respuesta"
    |Cabecera|Función|
    |||
    |Content-Type|Indica el formato de los datos devueltos.|
    |Content-Length|Indica el tamaño del contenido enviado.|
    |Content-Language|Indica el idioma del contenido.|
    |Cache-Control|Establece instrucciones para almacenar información en caché.|
    |Server|Puede identificar el software del servidor web.|
    |Location|Indica una dirección de destino, por ejemplo, en una redirección.|

!!! tip "Tipos de contenido (MIME)"
    - La cabecera Content-Type permite indicar qué tipo de información se está enviando.

        |Tipo MIME|Contenido|
        |||
        |text/html|Página HTML|
        |text/css|Hoja de estilos CSS|
        |text/plain|Texto sin formato|
        |image/jpeg|Imagen JPEG|
        |image/png|Imagen PNG|
        |application/pdf|Documento PDF|
        |application/json|Datos JSON|

    - Ejemplo:  
    `Content-Type: image/png`  
    → Indica que el contenido que devuelve el servidor es una imagen en formato `PNG`.

## 6 - Códigos de estado HTTP

- Cuando el servidor devuelve una respuesta, incluye un código numérico que indica el resultado de la petición.

- Los códigos se agrupan en **cinco categorías**:

    |Código|Significado|
    |||
    |1xx|Información: la petición continúa procesándose.|
    |2xx|Éxito: la petición se ha realizado correctamente.|
    |3xx|Redirección: se necesita realizar otra acción para obtener el recurso.|
    |4xx|Error del cliente: existe un problema en la petición.|
    |5xx|Error del servidor: el servidor no ha podido completar la petición.|

- **Códigos más habituales**

    |Código|Nombre|Significado|
    ||||
    |200|OK|La petición se ha realizado correctamente.|
    |201|Created|Se ha creado un recurso.|
    |301|Moved Permanently|El recurso se ha trasladado permanentemente.|
    |302|Found|Redirección temporal.|
    |304|Not Modified|El recurso no ha cambiado y puede utilizarse la copia almacenada.|
    |400|Bad Request|La petición contiene errores.|
    |401|Unauthorized|Se necesita autenticación.|
    |403|Forbidden|El servidor deniega el acceso.|
    |404|Not Found|El recurso solicitado no existe o no está disponible.|
    |500|Internal Server Error|Error interno del servidor.|
    |502|Bad Gateway|Un servidor intermediario ha recibido una respuesta no válida.|
    |503|Service Unavailable|El servicio no está disponible temporalmente.|

!!! example "Ejemplos de diagnóstico"
    - **Error 404**: el servidor funciona, pero no encuentra el recurso solicitado.
    - **Error 403**: el servidor ha recibido la petición, pero no permite acceder al recurso.
    - **Error 500**: el servidor ha encontrado un problema al procesar la petición.
    - **Error 503**: el servicio web está temporalmente indisponible.
    !!! tip ""
        Desde el punto de vista de un técnico de sistemas, interpretar estos códigos ayuda a localizar dónde puede estar el problema.

## 7 - Métodos HTTP

- Los **métodos HTTP** indican qué operación **quiere realizar el cliente** sobre un recurso del servidor.

- Los más habituales son:

    |Método|Función|Ejemplo|
    ||||
    |GET|Obtener información.|Descargar una página web.|
    |POST|Enviar información al servidor.|Enviar un formulario.|
    |PUT|Crear o sustituir un recurso en una dirección determinada.|Actualizar un recurso.|
    |DELETE|Eliminar un recurso.|Consultar las opciones de comunicación admitidas.|Consultar los métodos permitidos.|

!!! warning ""
    En la mayoría de los casos, el método más utilizado es **GET**, ya que normalmente solicitamos información al servidor.

## 8 - HTTP y HTTPS

<!-- https://robertheaton.com/2014/03/27/how-does-https-actually-work/ -->
<!-- https://www.geeksforgeeks.org/html/explain-working-of-https/ -->
<!-- https://certcontrol.pro/blog/https-explained.html -->
<!-- https://anushadasari.medium.com/the-https-protocol-explained-under-the-hood-c7bd9f9aaa7b -->

- **HTTP** permite intercambiar información entre un cliente y un servidor, pero resulta tremedamente inseguro al no cifrar los datos transmitidos.

- Para solucionar este problema se utiliza **HTTPS**.

- El protocolo **HTTPS** combina el sistema HTTP tradicional con una capa de cifrado **TLS** para garantizar la **confidencialidad**, la **integridad** de los datos en tránsito y la **identidad** del servidor mediante **certificados digitales**.

- Por este motivo, la mayoría de los sitios web utilizan HTTPS y los propios navegadores alertan sobre los servidores que no aceptan conexiones HTTPS.

    !!! warning ""
        Aunque la información mostrada por navegador asegure que **la conexión es segura**, eso no implica que el sitio web sea legítimo, carezca de programas maliciosos o maneje la información de forma segura en sus servidores.  
        ![img](./img_8/img-8-17.png){.sietecinco .marco .margintop10}

### 8.1 Conceptos clave de HTTPS

!!! tip "Conceptos Clave de HTTPS"
    1. **HTTPS** (**HyperText Transfer Protocol Secure**) es la **versión segura** del protocolo HTTP tradicional, la cual transmite la información cifrada mediante el protocolo **TLS** (Transport Layer Security, el sucesor de SSL).
    1. A diferencia de HTTP, que envía los datos en texto plano mediante el **puerto 80**, HTTPS opera a través del **puerto 443** protegiendo la comunicación entre el navegador y el servidor.

!!! abstract "Funcionamiento de HTTPS"
    ![img](./img_8/img-8-18.png){.cien .marco .margintop10 .marginbottom20}

    !!! tip ":one: - Conexión TCP:"
        - Cliente y servidor abren la conexión mediante el intercambio **SYN, SYN + ACK y ACK**. En esta fase todavía no hay cifrado.

    !!! tip ":two: - Saludo y acuerdo de claves:"
        - El cliente envía un **ClientHello** con las versiones de TLS y los conjuntos de cifrado (*cipher suites*) que admite, un número aleatorio y su **clave pública efímera**.
        - El servidor responde con un **ServerHello**, en el que elige la versión y el conjunto de cifrado, y aporta su propio número aleatorio y su **clave pública efímera**.
        - Mediante **(EC)DHE**, cada parte calcula por separado el mismo secreto compartido y deriva de él las claves de sesión. Estas claves **nunca viajan por la red**.

    !!! tip ":three: - Autenticación del servidor:"
        - El servidor envía, ya cifrados, su **certificado digital**, que contiene el dominio, su **clave pública** y la firma de una Autoridad de Certificación (CA).
        - Con **CertificateVerify**, el servidor firma los datos de la negociación y demuestra que posee la **clave privada** correspondiente.
        - El navegador comprueba la cadena de confianza hasta una CA reconocida, el dominio, las fechas de validez y las firmas.
        - Ambas partes envían un mensaje **Finished** para confirmar que la negociación no ha sido alterada.

    !!! tip ":four: - Transferencia de datos:"
        - HTTPS combina criptografía **asimétrica** (para autenticar y acordar claves) y cifrado **simétrico** (para proteger los datos).
        - Las peticiones y respuestas HTTP viajan cifradas con algoritmos como **AES-GCM** o **ChaCha20-Poly1305**, que además detectan cualquier modificación.

### 8.2 Ejemplo de conexión sobre TLSv1.3

!!! example "Ejemplo de conexión sobre TLSv1.3"
    - Si ejecutamos el comando:
    ```powershell
    & "C:\Program Files\Git\usr\bin\openssl.exe" s_client -connect www.google.com:443 -tls1_3 -brief
    ```
    - Veremos lo siguiente:
    ![img](./img_8/img-8-19.png){.cien .marginbottom20 .margintop10}
    - La conexión ha funcionado: se ha negociado TLS 1.3 y el certificado es válido.

        |Línea|Qué significa|Paso de la imagen|
        |||:-:|
        |Protocol version: **TLSv1.3**|La versión usada|2|
        |Negotiated TLS1.3 group:<br>**X25519MLKEM768**|Cómo se ha acordado el secreto compartido|2|
        |Peer certificate: **CN=www.google.com**|El certificado que presenta el servidor|3|
        |Signature type:<br>**ecdsa_secp256r1_sha256**|La firma de CertificateVerify, con la que el servidor demuestra que tiene la clave privada|3|
        |Verification: OK|La cadena de confianza se ha validado|3|
        |Ciphersuite:<br>**TLS_AES_256_GCM_SHA384**|AES-256-GCM cifra los datos y SHA-384 se usa al derivar las claves|4|

### 8.3 Resumen: Diferencias rápidas entre HTTP y HTTPS

| Propiedad                  | HTTP                            | HTTPS                                |
| -------------------------- | ------------------------------- |  |
| **Puerto predeterminado**  | 80                         | 443                             |
| **Cifrado**                | Ninguno (texto plano) | TLS / SSL                       |
| **Alteración de datos**    | Posible sin detección      | Detectada inmediatamente        |
| **Identidad del servidor** | No verificada         | Verificada mediante certificado |

### 8.4 Lo que HTTPS NO garantiza

- El icono del candado en la barra de direcciones suele malinterpretarse:

- **No garantiza la honestidad del sitio:** Un sitio de *phishing* o estafa puede obtener y utilizar un certificado HTTPS totalmente válido.
- **No garantiza la seguridad del servidor:** HTTPS protege el transporte de datos, pero no evita fallos de seguridad internos como inyección SQL o contraseñas débiles en el servidor.
- **No garantiza la ausencia de malware:** Se pueden descargar archivos maliciosos de forma totalmente cifrada a través de HTTPS.
- **No protege los datos tras su llegada al servidor:** Solo asegura la información en tránsito, no la forma en que el servidor almacena o gestiona la información después.

## 9 - Herramientas para analizar HTTP

- Podemos utilizar distintas herramientas.

### 9.1 Navegador web

- Los navegadores incluyen herramientas para desarrolladores que permiten observar las peticiones HTTP.

- Se accede a la herramienta pulsando **F12** y accediendo a **Red**

    ![img](./img_8/img-8-13.png){.marco}

### 9.2 cURL

- curl es una herramienta de línea de comandos que permite realizar peticiones HTTP y HTTPS.

!!! example "Ejemplo: Consultar una página web:"
    ```powershell
    curl "http://portal.edu.gva.es/aules/"
    ```
    ![img](./img_8/img-8-14.png)

!!! example "Ejemplo: Mostrar las cabeceras de respuesta:"
    ```powershell
    curl.exe -I "http://portal.edu.gva.es/aules/"
    ```
    ![img](./img_8/img-8-15.png){.leftsietecinco}
    !!! abstract "Explicación de la respuesta"
        - **HTTP/1.1 307 Temporary Redirect**: El servidor no atiende la petición en texto plano por HTTP, sino que redirige al navegador/cliente de forma temporal.
        - **Location**: [https://portal.edu.gva.es/aules/](https://portal.edu.gva.es/aules/): Le indica que vuelva a hacer exactamente la misma petición, pero usando HTTPS (conexión cifrada).
        - **Cache-Control: no-cache y Pragma: no-cache**: Indican que no se guarde esta redirección en caché.
        - **Connection: close**: Cierra esa conexión HTTP inmediatamente después de enviar la redirección.

!!! example "Ejemplo: Mostrar información detallada de la comunicación:"
    ```powershell
    curl.exe -v "http://portal.edu.gva.es/aules/"
    ```
    ![img](./img_8/img-8-16.png){.leftsietecinco}
    !!! abstract "Explicación de la respuesta"
        - **Resolución y conexión**: portal.edu.gva.es resolvió a 195.77.20.100 (sin IPv6) y se abrió la conexión en el puerto 80 (HTTP) desde tu IP local 192.168.1.193.
        - **Petición enviada (>)**: Un GET /aules/ HTTP/1.1 con cabecera Host: portal.edu.gva.es y curl/8.23.0.
        - **Respuesta recibida (<)**: HTTP/1.1 307 Temporary Redirect apuntando con Location: a [https://portal.edu.gva.es/aules/](https://portal.edu.gva.es/aules/), y cierre inmediato de la conexión.

### 9.3 Wireshark

- Wireshark permite capturar y analizar los paquetes que circulan por una interfaz de red.

- Podemos utilizarlo para estudiar las comunicaciones HTTP.

- En una comunicación HTTPS, el contenido HTTP está cifrado mediante TLS, por lo que normalmente no podremos leer directamente las peticiones y respuestas sin disponer de mecanismos específicos de descifrado.

## 10 - Servidor HTTP Apache 2.4

- [**Apache HTTP Server**](https://httpd.apache.org/docs/2.4/), conocido como `Apache` o `httpd`, es un servidor web de código abierto mantenido por la **Apache Software Foundation**.
- Nació en 1995 y es una de las piezas clásicas de Internet, incluida la pila LAMP (Linux, Apache, MySQL y PHP).
- Su función básica es recibir peticiones HTTP o HTTPS de los clientes, como un navegador, y devolver una respuesta.
-  Puede ser un archivo estático (HTML, imágenes, CSS) o contenido generado por una aplicación.
- Sus principales características son:
    1. **Arquitectura modular**: se activan solo las funciones necesarias, como mod_ssl, mod_rewrite o mod_proxy.
    1. **Multiplataforma**: funciona en Linux, otros sistemas tipo Unix y Windows.
    1. **Sitios virtuales**: un mismo servidor puede alojar varios sitios web.
    1. **Seguridad**: admite HTTPS con TLS, autenticación y control de acceso.

### 10.1  Qué es un servidor web

- Un servidor web es **un programa** que espera peticiones de los clientes y les responde con recursos: páginas, imágenes, datos u otros archivos.
- El término también se usa para la máquina que ejecuta ese programa.
- El modelo es **cliente-servidor**: el cliente (normalmente un navegador) inicia la comunicación y el servidor contesta. 
- Por defecto se usa el puerto 80 para HTTP y el 443 para HTTPS.


1.  Funcionamiento de un servidor web y del protocolo HTTP
2.  Instalación en Linux y Windows
3.  Estructura de archivos y configuración básica
4.  Módulos y MPM
5.  Sitios virtuales
6.  HTTPS y certificados TLS
7.  Control de acceso y autenticación
8.  Proxy inverso y rendimiento
9.  Registros, diagnóstico y seguridad


<!-- https://chatgpt.com/c/6b2b8ddf-9e80-83eb-b4d5-b91e232bf4ee -->

<!-- https://www.youtube.com/watch?v=s6n5Izpw1OI

https://claude.ai/chat/dffbeaea-79ff-3a4a-8f88-8f1251a4f1c2 


https://www.youtube.com/watch?v=UFSaK7Pv-aA

https://raul-profesor.github.io/SXI/section/P4.2/#combinacio-de-lautenticacio-basica-amb-la-restriccio-dacces-per-ip

Sesión	Contenido
1 (2 h)	Introducción mínima a AWS: región, instancia EC2, par de claves, grupo de seguridad (puertos 22/80/443) y conexión por SSH. Lanzar una Ubuntu e instalar Apache.
2 (2 h)	Estructura de Apache, logs y systemctl. Ver la página desde el navegador con la IP pública.
3 (2 h)	Virtual hosts. Sin dominio propio, cada alumno apunta nombres falsos a la IP pública con su /etc/hosts.
4 (2 h)	Control de acceso, htpasswd y .htaccess.
5 (2 h)	HTTPS con certificado autofirmado y redirección.
6 (2 h)	Práctica integrada con documentación.
7 (2 h)	Repaso, evaluación y cierre con la mención a Nginx.
-->
