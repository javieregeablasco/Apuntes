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

### 4.1. Petición HTTP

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

### 4.2. Respuesta HTTP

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
<!-- https://www.youtube.com/watch?v=s6n5Izpw1OI

https://claude.ai/chat/dffbeaea-79ff-3a4a-8f88-8f1251a4f1c2 

https://chatgpt.com/c/6b2b8ddf-9e80-83eb-b4d5-b91e232bf4ee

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
