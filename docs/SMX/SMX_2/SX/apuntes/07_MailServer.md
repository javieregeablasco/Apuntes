---
ciclo: CFGM - Técnico en Sistemas Microinformáticos y Redes
title: Servicios en red
module number: 0227
lesson: UD. 7.0 - Servicio de correo electrónico
author: Javier Egea Blasco  
layout: default  
year: 26-27  
keywords: SMX, SMR, SX, SR
schedule: 233h - 7h/w
---

![Descripción de la imagen](./img_7/img-7-3.jpg){ .cien .marginbottom40}

**Resultados de aprendizaje y criterios de evaluacion que se evaluarán en esta unidad.**  

| **Resultados de aprendizaje de la unidad didáctica:**|
||
| **RA4. Gestiona servidores de correo electrónico identificando requerimientos de utilización y aplicando criterios de configuración.**|

|**Criterios de evaluación de la unidad didáctica:**|
||
|a) Se han descrito los diferentes protocolos que intervienen en el envío y recogida del correo electrónico.|
|**b) Se ha instalado un servidor de correo electrónico.**|
|**c) Se han creado cuentas de usuario y verificado el acceso de las mismas.**|
|**d) Se han definido alias para las cuentas de correo.**|
|e) Se han aplicado métodos para impedir usos indebidos del servidor de correo electrónico.|
|f) Se han instalado servicios para permitir la recogida remota del correo existente en los buzones de usuario.|
|g) Se han usado clientes de correo electrónico para enviar y recibir correo.|

!!! warning "Nota:"
    Los criterios de evaluación en negrita será evaluados durante la FCT.

## 1 - Un poco de historia

- Fue durante una profunda reforma del servicio de correos británico, impulsada por Rowland Hill y James Chalmers, cuando, en 1840, se emitió el primer sello postal (Penny Black).
- Hasta entonces, el destinatario era quien pagaba el envío.
- Hill propuso que el precio se calculara según el peso y que lo pagara el remitente, y el sello adhesivo sirvió como comprobante de ese pago previo.
- Aunque los sellos se implantaron a mediados del siglo XIX, el formato carta es mucho más antiguo (hacia el 3200 a. C.).
- Entre las cartas antiguas más célebres se encuentra la del faraón Pepi II (hacia el 2200 a. C.) dirigida al gobernador Harkhuf, cuyo texto se conserva inscrito en la tumba de este en Asuán.
- Con todo, el uso privado de la carta y de los sellos fue perdiendo terreno de forma progresiva con la aparición del correo electrónico por la facilidad y la inmediatez con que permiten enviar y recibir mensajes.

## 2 - El correo electrónico

- Inicialmente, el correo electrónico, nació como herramienta de comunicación interna entre organismos oficiales estadounidenses.
- En 1971, el ingeniero informático **Ray Tomlinson** envió el primer mensaje de correo electrónico entre dos ordenadores conectados en red.
- Para ello adaptó dos programas que ya había desarrollado: **SNDMSG**, que permitía dejar mensajes a otros usuarios de una misma máquina, y **CPYNET**, un programa de transferencia de archivos entre equipos.
- Tomlinson trabajaba en la empresa Bolt Beranek and Newman (BBN), contratada por el Departamento de Defensa de Estados Unidos para desarrollar una red de comunicación entre ordenadores para la Agencia de Proyectos de Investigación Avanzada (ARPA, Advanced Research Projects Agency, hoy DARPA).
- Esa red se llamó ARPANET y muchos la consideran el origen de la actual Internet.
- Hasta entonces, la comunicación entre usuarios de una misma máquina consistía en depositar en un directorio predeterminado el archivo con el mensaje; el destinatario, cuando quería saber si tenía correo, accedía a ese directorio y miraba su contenido.
- La creación de Tomlinson no solo permitió enviar mensajes entre ordenadores distintos, sino que planteó una nueva cuestión: la necesidad de identificar la máquina emisora y la receptora.
- Para separar el nombre del usuario del de la máquina desde la que se enviaba o recibía el correo, Tomlinson eligió el símbolo de la arroba (@), un carácter que no aparecía en los nombres propios de las personas y que en inglés se lee `at`.
- El esquema de las direcciones de correo electrónico es **usuario@servidor** (p.e. `serviciosenred@edu.gva.es`).

## 3 - Protocolos de correo electrónico

![img](./img_7/img-7-1.png){.marco .cien}

- Años después, se creó **el protocolo simple de transferencia de correo (SMTP, Simple Mail Transfer Protocol)**, un protocolo estándar (RFC 821, de 1982) para intercambiar mensajes entre servidores mediante conexiones punto a punto.
- Los usuarios que querían consultar su correo debían conectarse desde su ordenador a un servidor y solicitar la descarga de los mensajes recibidos.
- Durante los años 80, ante el notable aumento de usuarios con acceso a las redes, surgió la necesidad de un protocolo que permitiera a los usuarios recuperar su correo desde un servidor de forma sencilla.
- Así nació **el protocolo de oficina de correos (POP, Post Office Protocol)**, dedicado a la recepción del correo electrónico (e-mail, electronic mail).
- Este protocolo evolucionó con versiones mejoradas, como **POP2** (1985) y **POP3** (1988), que ofrecían una mejor gestión de los mensajes.
- Con SMTP y POP quedó resuelta la transmisión de correos por Internet, aunque estos protocolos solo permitían enviar mensajes en texto ASCII.
- Durante un tiempo se usaron programas que codificaban y descodificaban los archivos adjuntos, hasta que a principios de los años 90 aparecieron las **extensiones multipropósito de correo de Internet (MIME, Multipurpose Internet Mail Extensions)**, que permiten enviar **caracteres no ASCII, imágenes, audio, documentos y otros archivos adjuntos**.
- Por último, a mediados de los años 90 se difundió el protocolo de acceso a **mensajes de Internet (IMAP, Internet Message Access Protocol)**, que ofrecía muchas más funciones que POP: los mensajes permanecen en el servidor, se pueden organizar en carpetas y se sincronizan entre varios dispositivos. **Esto lo hizo especialmente adecuado para el webmail y para quienes consultan su correo desde varios equipos**.
- En la actualidad, **SMTP se usa para el envío de correos electrónicos**. Para la **recepción se emplean POP3 (que normalmente descarga los mensajes al equipo) e IMAP (el más habitual hoy, por su sincronización entre dispositivos)**. Las comunicaciones suelen protegerse con **cifrado TLS**, y los servidores usan **mecanismos de autenticación como SPF, DKIM y DMARC** para combatir la suplantación y el spam.

## 4 - Funcionamiento del servicio de correo electrónico

![img](./img_7/img-7-2.png){.marco .cien}

- Como hemos visto, el servidio de correo electrónico requiere de **más de un protocolo de aplicación** y, por tanto, de **más de un tipo de servidor**.
- Esta separación se debe a que la comunicación por correo electrónico entre dos usuarios **no es un proceso cliente-servidor síncrono**. Es decir, cuando un usuario envía un correo no tiene la certeza de que el destinatario esté conectado, por lo que el mensaje debe almacenarse para poder leerse más adelante (es un sistema de almacenamiento y reenvío, store-and-forward).

- En esta comunicación asíncrona intervienen varios componentes bien diferenciados: **el agente de transferencia de correo (MTA, Mail Transfer Agent), el agente de entrega de correo (MDA, Mail Delivery Agent) y el agente de usuario de correo (MUA, Mail User Agent)**. A ellos se suma **el servidor de acceso al buzón (POP3 o IMAP)**, con el que el usuario consulta sus mensajes.

- **Los agentes de transferencia de correo (MTA)** utilizan **el protocolo simple de transferencia de correo (SMTP, Simple Mail Transfer Protocol)** para comunicarse con otros MTA y para recibir los mensajes de los clientes de correo. Se los conoce habitualmente como «servidores de correo», ya que se encargan de recibir el correo y de hacerlo llegar a donde corresponda.

- **Los agentes de entrega de correo (MDA)** son los encargados de depositar los mensajes recibidos por el MTA en el buzón del usuario destinatario (por ejemplo, Dovecot LDA o procmail), y pueden aplicar filtros, reglas o análisis antispam. Los protocolos POP3 e IMAP no son agentes MDA: son protocolos de acceso al buzón, que permiten a los clientes de correo recoger los mensajes almacenados en un servidor remoto. Los servidores que los implementan (como Dovecot o Cyrus) a veces se denominan «servidores de recogida de correo».

- **Por último, los agentes de usuario de correo (MUA)** son los programas que el usuario emplea para leer el correo entrante y para redactar y enviar mensajes. Para enviar, el MUA se comunica con el MTA mediante SMTP (en el puerto de envío o submission, con autenticación y cifrado) y, para recibir, mediante IMAP o POP3. Estos programas, llamados clientes de correo, ofrecen una interfaz que facilita la redacción, la recepción y el envío de mensajes. Algunos ejemplos actuales son Outlook, Thunderbird y Apple Mail, así como las aplicaciones móviles y los clientes web (webmail) como Gmail o Outlook.com. Clientes más antiguos, como Pegasus o Eudora, han caído en desuso.

## 5 - Cuentas de correo electrónico

- Las cuentas de correo más populares pertenecen a servicios web de empresas privadas que ofrecen espacio en sus servidores para que cualquiera pueda crear una cuenta y almacenar sus mensajes.
- Compañías como Microsoft, Google o Yahoo, y también otras centradas en la privacidad, como Proton, ofrecen almacenamiento y gestionan el envío y la recepción sin coste directo para el usuario. **Financian este servicio principalmente con publicidad y análisis de datos**, con planes de pago que amplían el espacio y las funciones, y con servicios para empresas.
- Esta práctica ha sido muy criticada por motivos de privacidad. Google, por ejemplo, dejó de analizar el contenido de los correos de Gmail para personalizar anuncios en 2017.
- Otros proveedores aplican políticas distintas, por lo que conviene revisar su **política de privacidad**. En cualquier caso, el objetivo de estas acciones es ofrecer a los anunciantes una segmentación más precisa de los usuarios.

## 6 - Instalación de un servicio de correo electrónico

1. Antes de instalar un servidor de correo conviene entender cómo se organizan las direcciones y cómo viaja un mensaje, porque de ello depende qué hay que configurar.

1. **Conceptos previos**

    - Una dirección de correo electrónico consta de **dos partes fundamentales, el usuario y el dominio**, separadas por el símbolo `@` (por ejemplo, `alumno@alu.edu.gva.es`).
    - **La parte del usuario** identifica el buzón en el servidor, por lo que habrá que crear una cuenta o un buzón por cada usuario.
    - **El dominio** identifica el servidor o conjunto de servidores que gestionan el correo de esos usuarios. Se localiza mediante los **registros MX del DNS**, así que es necesario configurarlos para que otros servidores sepan dónde entregar el correo destinado al dominio.
    - Cuando un usuario envía un mensaje, este queda almacenado en el servidor donde está el buzón del destinatario. Más tarde, el destinatario se conecta a ese servidor y lee los mensajes desde el navegador o los descarga a su equipo con un cliente de correo. Por eso el servicio debe estar siempre disponible, aunque emisor y receptor no coincidan ni en el espacio ni en el tiempo.

1. **Componentes que hay que instalar y configurar**

    - **Un servidor SMTP (MTA)**, como Postfix o Exim, para enviar y recibir correo entre servidores y aceptar los mensajes de los clientes.
    - **Un servidor de acceso al buzón (IMAP y/o POP3)**, como Dovecot, para que los usuarios consulten sus mensajes. Hoy se suele preferir IMAP porque sincroniza los mensajes entre dispositivos.
    - **El MDA**, que deposita los mensajes recibidos en el buzón de cada usuario (Dovecot incluye uno).
    - **Los buzones y cuentas de usuario**, con sus contraseñas y, si procede, sus límites de espacio.

1. **Pasos básicos de la instalación**

    1. Elegir el dominio y configurar su DNS: registro MX, y registros SPF, DKIM y DMARC contra la suplantación y el *spam*.
    1. Instalar y configurar el MTA, y limitar el envío a usuarios autenticados para evitar que se use como relé de *spam*.
    1. Instalar y configurar el servidor IMAP/POP3 y el MDA.
    1. Activar el cifrado TLS y la autenticación en todos los servicios.
    1. Crear los buzones de los usuarios.
    1. Configurar un cliente de correo y probar el envío y la recepción.

1. Con todo esto en marcha, el sistema de correo gestionará principalmente SMTP para el envío y IMAP o POP3 para el acceso a los buzones.

## 7 - Seguridad y vulnerabilidades

- En la transmisión de correo electrónico entre usuarios **no hay ninguna garantía de que se realice con éxito y de forma segura**: puede ocurrir que el destinatario no sea quien pretendíamos, que otros usuarios lean el mensaje antes de que llegue a su destino, que junto con el mensaje viaje algún tipo de software malicioso (virus, *ransomware*, etc.) o que el remitente no sea quien dice ser.

- Para responder a estas necesidades han surgido sistemas que permiten cifrar y descifrar mensajes, crear firmas digitales, etc., de forma rápida, sencilla y segura. Uno de ellos es **PGP** (*Pretty Good Privacy*), que ofrece confidencialidad, autenticación e integridad del correo electrónico. Es independiente del cliente de correo que se utilice, aunque normalmente se integra mediante complementos, y existen versiones para Windows, Linux y macOS. Su estándar abierto, **OpenPGP**, cuenta con implementaciones libres y gratuitas como **GnuPG**. Otra alternativa muy extendida, sobre todo en entornos corporativos, es **S/MIME**, basado en certificados digitales.

- Además, la conexión entre el cliente y el servidor, y entre servidores, suele protegerse con **TLS**. Conviene saber que TLS protege el mensaje durante el trayecto, pero no impide que los servidores intermedios lo almacenen o lo lean. **Solo el cifrado de extremo a extremo (PGP, S/MIME) protege el contenido frente a ellos**.

### 7.1 Correo basura (`spam`)

- Otro de los problemas habituales en el uso diario del correo electrónico es el correo basura (*spam*): correo no solicitado, normalmente publicitario, que llega a nuestra bandeja sin que lo hayamos pedido. En ocasiones es además un vehículo para fraudes (*phishing*) o para distribuir *malware*.

- Por tanto, al elegir un cliente o un proveedor de correo conviene informarse sobre los filtros antispam que ofrece y sobre cómo protege la privacidad de sus usuarios.

- Hoy en día, la mayoría de los clientes y servicios de correo incorporan estas opciones para garantizar la seguridad y la confidencialidad del correo. Los servidores, por su parte, usan mecanismos de autenticación como **SPF, DKIM y DMARC** para detectar remitentes falsificados.

### 7.2 Suplantación de identidad (`Phishing`)

- El *phishing*, es un término informático que designa un tipo de fraude que se comete mediante **ingeniería social** y que consiste en intentar obtener información confidencial de forma fraudulenta (contraseñas, datos de tarjetas de crédito u otra información bancaria).

- El ciberdelincuente, llamado *phisher*, se hace pasar por una persona o empresa de confianza en una aparente comunicación oficial, habitualmente un correo electrónico, aunque también puede usar **mensajes de texto (SMS)**, **aplicaciones de mensajería instantánea**, **redes sociales o incluso llamadas telefónicas (`vishing`)**.

- Existen variantes dirigidas a una persona u organización concreta (*spear phishing*), en las que el mensaje está muy personalizado y resulta más creíble. Para protegerse conviene desconfiar de los mensajes que generan urgencia, no abrir enlaces ni archivos adjuntos sospechosos, comprobar la dirección real del remitente y activar la verificación en dos pasos en las cuentas importantes.

### 7.3 Bulos (`hoax`) y cadenas

- Un bulo es un mensaje de correo electrónico con un contenido falso o engañoso, pero llamativo.

- Suele difundirse en cadena entre sus sucesivos receptores, bien porque su contenido impactante parece proceder de una fuente seria y fiable, bien porque el propio mensaje pide ser reenviado. Hoy este tipo de contenido circula sobre todo por aplicaciones de mensajería y redes sociales, además de por correo.

- Quienes crean estas falsas noticias suelen perseguir alguno de estos objetivos: recopilar direcciones de correo electrónico (para enviar correo masivo, virus, mensajes de suplantación de identidad o más rumores a gran escala), engañar al destinatario para que revele su contraseña o abra un archivo malicioso, o confundir y manipular a la opinión pública.

- Los bulos más habituales son alertas sobre virus incurables, falsedades sobre personas, instituciones o empresas, mensajes de temática religiosa, cadenas solidarias, cadenas de la suerte, métodos para hacerse millonario, supuestos regalos de grandes compañías, leyendas urbanas y otras cadenas similares.

## 8 - Tarea RA4 - Servicio de correo electrónico

### 8.1 - Visión general

- En esta práctica seguiremos un mensaje desde que `alumno@edu.gva.es` lo envía hasta que `serenred@mre.es` lo lee.
- El escenario de la práctica se instalará con una pila (stack) de **CloudFormation**.
- La plantilla se puede descargar desde **Aules**.
- El procedimiento para lanzar una pila se puede consultar [aquí](https://javieregeablasco.github.io/Apuntes/SMX/SMX_2/SX/apuntes/0_Plantillas/) .
- El escenario se compone de **5 instancias** que representan cada paso visto anteriormente.
- No hay que configurar nada: se trata de observar (registros, ficheros y protocolos) y explicar lo que ocurre.
- Todo sucede en una red aislada, así que el correo no sale a Internet.

!!! note "Tabla resumen"
    |Paso|Instancia|Función|Agente|Protocolo|
    ||||||
    |1|1-cliente-emisor|Redacta y envía el mensaje|MUA|SMTP 587, hacia la instancia 2|
    |2|2-servidor-origen|Servidor de edu.gva.es|MTA|SMTP 25, hacia la instancia 3|
    |3|3-servidor-destino|Servidor de mre.es|MTA|LMTP 24, hacia la instancia 4|
    |4|4-buzon|Guarda el mensaje y da acceso a él|MDA + IMAP/POP3|IMAP 993 y POP3 995|
    |5|5-cliente-receptor|Lee el correo|MUA|IMAP 993, hacia la instancia 4|

!!! tip "Recorrido del mensaje"
    - `alumno@edu.gva.es` → (1) → SMTP 587 → (2) → SMTP 25 → (3) → LMTP 24 → (4) → IMAP 993 → (5) → `serenred@mre.es`.
    - Observar que el envío es **un empuje** (cada servidor entrega al siguiente) y la lectura es una consulta: el cliente receptor va a buscar el mensaje al buzón.

!!! tip "Conceptos clave"
    | Concepto | Descripción |
    |----------|-------------|
    | MUA      | Agente de usuario: el cliente de correo que escribe y lee mensajes |
    | MTA      | Agente de transferencia: el servidor que recibe y reenvía mensajes (Postfix) |
    | MDA      | Agente de entrega: deposita el mensaje en el buzón (aquí, Dovecot por LMTP) |
    | Registro MX | Registro del DNS que indica qué servidor recibe el correo de un dominio |
    | SMTP, puerto 25 | Transferencia entre servidores, sin autenticar a los usuarios |
    | Submission, puerto 587 | Envío de los usuarios a su servidor, con TLS y autenticación obligatorios |
    | LMTP, puerto 24 | Variante de SMTP para entregar un mensaje en un buzón |
    | IMAP y POP3 | Protocolos de acceso al buzón; IMAP mantiene los mensajes en el servidor|
    | Maildir | Formato de buzón: un fichero por mensaje, en las carpetas new, cur y tmp |
    | Identificador de cola | Número que Postfix da al mensaje en cada servidor; cambia en cada salto |
    | Message-ID | Identificador del mensaje; es el mismo en todos los servidores |

### 8.2 Desarrollo de la práctica

- Para la recopilación de logs, nos conectaremos a cada instancia desde la consola de AWS.
- Mantendremos tantas pestañas abiertas como instancias tengamos.
- En las instancias 2, 3 y 4 los registros están en `/var/log/mail.log`.
- Para consultar los últimos eventos registrados en el log usaremos `sudo tail -f /var/log/mail.log`.

### 8.2.1 Paso 1 - El cliente emisor (instancia 1)

- Un cliente de correo (MUA) entrega el mensaje a su servidor, no al del destinatario. Lo hace por el puerto 587, con cifrado y autenticándose.

- El correo se envía ejecutando, **desde la instancia 1**, el siguiente script.
       ```bash
       ./enviar-correo.sh
       ```

- El script ejecuta **swaks**, popular programa utilizado en entornos de pruebas y depuración para enviar correos desde la línea de comandos.
- Contenido del script:

      ```bash
      swaks --to serenred@mre.es \
      --from alumno@edu.gva.es \
      --server mail.edu.gva.es --port 587 --tls \
      --auth LOGIN --auth-user alumno --auth-password <'TU_CONTRASEÑA'>
      --header "Subject: Prueba de la practica" \
      --body "Hola, este es un mensaje de prueba."
      ```

    !!! note "Qué observar"
        - Después de ejecutar el script buscaremos:
        :one: `->` es lo que envía el cliente y `<-` lo que responde el servidor.  
        :two: **EHLO**: el cliente se presenta y el servidor lista sus capacidades.  
        :three: **STARTTLS**: la conexión pasa a ir cifrada.  
        :four: **AUTH LOGIN** y la respuesta 235 ... Authentication successful.  
        :five: **MAIL FROM** (remitente), RCPT TO (destinatario) y DATA (el mensaje).  
        :six: La línea final 250 2.0.0 Ok: queued as `XXXXXXXX`: el servidor ha aceptado el mensaje y lo ha puesto en cola. **Anotar ese identificador** ya que lo necesitaremos en los siguientes pasos.

!!! tip "Tareas a realizar"

    !!! abstract "Entender el protocolo:"
        1. **Observar la conversación** entre cliente y servidor, y anotar el identificador de cola que devuelve el servidor.
        1. **Quitar** `--tls`: → **Observar y documentar** qué ocurre entonces.
        1. **Quitar** las tres opciones `--auth...`: → **Observar y documentar** qué ocurre entonces.
        1. **Detener la instancia 2** → **Observar y documentar** qué ocurre entonces.
    
    !!! abstract "Modificar el script de la siguiente manera"
        !!! info "Prueba 1"
            ```ini
            swaks --to serenred@mre.es \
                  --from alumno@edu.gva.es \
                  --server mail.edu.gva.es --port 587 --tls \
                  --auth LOGIN --auth-user alumno --auth-password <'TU_CONTRASEÑA'>
                  --header "From: Sistemas <bulkmail@edu.gva.es>" \
                  --header "Subject: Prueba de la practica" \
                  --body "Hola, este es un mensaje de prueba."
            ```               
            - ==Pregunta a responder== ¿Qué diferencia hay entre `MAIL FROM` y la cabecera `From` del mensaje? Comparar con el log anterior.

        !!! info "Prueba 2"
            ```ini
            swaks --to serenred@mre.es \
                  --from javier@edu.gva.es \
                  --server mail.edu.gva.es --port 587 --tls \
                  --auth LOGIN --auth-user alumno --auth-password <'TU_CONTRASEÑA'>
                  --header "From: Sistemas <bulkmail@edu.gva.es>" \
                  --header "Subject: Prueba de la practica" \
                  --body "Hola, este es un mensaje de prueba."
            ```               
            - ==Pregunta a responder== ¿El correo se ha enviado correctamente?
            - ==Pregunta a responder== ¿Qué mecanismo usa el servidor `MTA` para aceptar el correo?

    !!! question "Preguntas a responder"
        1. ¿Qué significa que el mensaje esté «en cola»? ¿Ha llegado ya al destinatario?
        1. ¿Por qué el cliente se conecta a mail.edu.gva.es y no a mre.es?

#### 8.2.2 Paso 2 - El servidor de origen (instancia 2)

!!! note "Idea principal"
    - El servidor del dominio de origen autentica al usuario, guarda el mensaje en una cola, **busca en el DNS el servidor de destino** y se lo entrega.
    - En el servidor de origen entre en juego 2 aplicaciones:
        - **Postfix**, que recibe el mensaje del cliente y lo entrega al siguiente servidor.
        - **Dovecot**, que autentica al usuario y deposita el mensaje en su buzón.  

!!! success "Como funciona la autenticación"
    1. **swaks** se identifica con **AUTH LOGIN** usando el **usuario** `alumno` (sin dominio) y la contraseña.
    1. **Postfix**, que no tiene lista de usuarios, pregunta a Dovecot por un socket interno (/var/spool/postfix/private/auth).
    1. **Dovecot** comprueba esas credenciales con el sistema operativo (PAM). En la instancia 2 existe un usuario Linux llamado alumno que se creó durante el lanzamiento de la plantilla de AWS en CloudFormation.
    1. **Si coincide**, Dovecot responde que es válido y Postfix contesta `235 2.7.0 Authentication successful`.
    1. El cliente ya ha terminado su trabajo: a partir de aquí, es **Postfix** quien se encarga de que el mensaje llegue a su destino, aunque el cliente se desconecte.

!!! tip "Lo que hace Postfix, en orden:"
    1. Recibe el mensaje del cliente por el puerto 587 y comprueba que el usuario está autenticado.
    1. Le asigna un identificador de cola y lo guarda en la cola.
    1. **Consulta el DNS**: busca el registro **MX** del dominio de destino (`mre.es`) para saber a qué servidor debe entregarlo.
    1. Se conecta a ese servidor por el puerto 25 y le entrega el mensaje.
    1. Si la entrega tiene éxito, borra el mensaje de la cola. Si no, lo deja en cola y lo reintentará más tarde.

!!! tip "Comando para consultar el log del servidor"
    ```bash
    sudo tail -f /var/log/mail.log
    ```

!!! tip "Seguir un mensaje por su identificador"
    ```bash
    sudo grep ID /var/log/mail.log
    ```
    - Sustituir `<ID>` por el identificador de cola que anotaste en el paso 1, por ejemplo `4A1B2C3D4E`.

!!! tip "Tareas a realizar"
    !!! abstract "Entender el protocolo:"
        - **Enviar** un correo desde la instancia 1 y **anotar** su identificador de cola.
        - **Acceder** al tratamiento de un mensaje por su identificador o leyendo el `log` de **Postfix**.  
        - **Seguir** ese mensaje en el log de la instancia 2. Se debería ver, en este orden:
        :one: `postfix/submission/smtpd[PID]: ID:...`: Se ha establecido la conexión con el cliente y se ha recibido el mensaje.  
        :two: `postfix/cleanup[PID]: ID:...`: Se ha procesado el mensaje y se ha puesto en cola.  
        :three: `postfix/qmgr[PID]: ID:...`: Se ha sacado de la cola y se ha enviado al servidor de destino.  
        :four: `postfix/smtp[PID]: ID:...`: Se ha establecido la conexión con el servidor de destino y se ha entregado el mensaje.  
        :five: `postfix/qmgr[PID]`: Se ha eliminado el mensaje de la cola.  

        - **Buscar** `sasl_username` y `sasl_method`     
        :one: → **sasl_username=alumno**: el servidor sabe quién envía porque se ha autenticado.  
        :two: → **sasl_method=LOGIN**: el método de autenticación que ha usado.

    !!! abstract "Experimento: La cola permite que el envío del correo sea asíncrono"
        1.  En la instancia 3, detener el servicio postfix con `sudo systemctl stop postfix`.
        2.  En la instancia 1, ejecutar `./enviar-correo.sh`. El cliente recibe un éxito igualmente.
        3.  En la instancia 2, ==Realizar captura de pantalla== del mensaje retenido (encola) con `postqueue -p`. El registro muestra el motivo (`Connection refused`) y `status=deferred`.
        4.  En la instancia 3, **lanzar de nuevo el servicio postfix** con `sudo systemctl start postfix`.
        5.  En la instancia 2, ==Realizar captura de pantalla== del envío del correo con `sudo postqueue -f` y comprobar que la cola se ha vaciado y que el mensaje se ha entregado.

        **Nota:**
        - `postqueue -p` muestra los mensajes que están en cola.
        - `postqueue -f` fuerza a Postfix a reintentar la entrega inmediatamente, sin esperar al siguiente intento automático.

    !!! question "Preguntas a responder"
        1.  ¿Qué diferencia hay entre el puerto 25 y el 587 en este servidor?
        2.  ¿Cómo sabe el servidor a qué máquina entregar el mensaje?
        3.  En el experimento, ¿qué vió el usuario en el cliente? ¿Por qué?

<!-- 
Cómo ha encontrado el destino (DNS):
dig +short MX mre.es
dig +short A mail.mre.es
Los puertos y la configuración:
sudo ss -tlnp | grep -E ':(25|587)'
postconf -n | grep -E 'myhostname|mydestination|mynetworks|smtpd_relay'
postconf -M submission/inet
El mismo programa escucha en dos puertos con reglas distintas: el 587 exige TLS y autenticación; el 25, no. 
-->

#### 8.2.3 Paso 3 - El servidor de destino (instancia 3)

!!! note "Idea principal"
    - El servidor de destino `mre.es` recibe el correo de otros servidores **sin autenticarlos**, pero comprueba que el destinatario existe y **solo acepta correo para su propio dominio**.
    - Después se lo entrega al buzón por LMTP.
    - En el servidor de destino entre en juego 2 aplicaciones:
        - **Postfix**, que recibe el mensaje de otros servidores y lo entrega al buzón.
        - **Dovecot**, que deposita el mensaje en el buzón del destinatario.

!!! tip "Tareas a realizar"
    !!! abstract "Entender el protocolo:"
        - Recuperar el registro del mensaje (con el identificador generado en la instancia 2) con `sudo grep OTRO_ID /var/log/mail.log`.
        - **Observar que:**
            1. **No hay sasl_username**: entre servidores no hay autenticación.
            1. **El identificador de cola es distinto**, pero el message-id es el mismo que en el servidor anterior.
            1. **postfix/lmtp y relay=buzon.mre.es[10.20.1.14]:24:** muestra que la entrega al buzón es por LMTP y a otra máquina.
            1. **status=sent y Saved**: el buzón ha confirmado que lo guardó.
        - Observar la tabla de buzones válidos con:
            ```bash
            cat /etc/postfix/vmailbox
            postconf -n | grep -E 'virtual|mydestination'
            ```
            En este caso `mre.es` no está en mydestination: se gestiona como dominio virtual, con una lista de buzones y entrega por LMTP a otra máquina.
    !!! abstract "Experimento :one:: Destinatario inexistente."
        - Desde la instancia 1 enviar un correo al destinatario `TU-NOMBRE@mre.es` con `--server mail.mre.es --port 25`
        - Buscar la línea donde aparece el rechazo en la instancia 3 y ==realizar captura de pantalla==.

    !!! abstract "Experimento :two: El servidor no es un relé abierto, solo acepta correos para su dominio"
        - Lanzar un script con:  
        ```bash
        swaks --to alumno@gmail.com \
        --from alumno@edu.gva.es \
        --server mail.mre.es --port 25
        ...
        ```
        - Observar y ==Realizar captura de pantalla== de como el servidor responde `Relay access denied`: Solo acepta correo para su dominio.

    !!! abstract "Experimento :three: Suplantación del remitente:"
        - Lanzar un script con
        ```bash
        swaks --to serenred@mre.es --from director@edu.gva.es \
        --server mail.mre.es --port 25
        ...
        ```
        - Comprobar y ==Realizar captura de pantalla== de como el servidor lo acepta, aunque **ese remitente no exista** y nadie ha demostrado ser él. 
        - Esto es el spoofing, y el motivo de que existan **SPF**, **DKIM** y **DMARC** (aquí no están configurados).

    !!! question "Preguntas a responder"
        1. ¿Por qué este servidor no pide contraseña y el de la instancia 2 sí?
        1. ¿Qué diferencia hay entre el identificador de cola y el message-id?
        1. ¿Qué riesgo tiene que un servidor acepte cualquier remitente?

#### 8.2.4 Paso 4 - El buzón (instancia 4)

!!! note "Idea principal"
    - Es la única máquina donde el mensaje se queda. Dovecot lo recibe por LMTP, lo guarda como un fichero y da acceso a él por IMAP y POP3.
    - En el buzón de destino entre en juego **Dovecot** que realiza 2 funciones:
        - **Dovecot**, recibe el mensaje por LMTP y lo guarda en el buzón.
        - **Dovecot**, permite a los clientes de correo leerlo por IMAP o POP3.

!!! success "Cómo funciona la entrega"
    - Observar con `sudo tail -n 20 /var/log/mail.log` la cola de entrega por LMTP desde **Dovecot** de la instancia 3.
    - El msgid es el mismo message-id de las otras máquinas.

!!! success "Lo que hace Postfix:"
    - El mensaje es un fichero de texto que se guarda en la carpeta `new` del buzón del usuario.
    - El buzón está en `/home/serenred/Maildir/` y tiene tres carpetas: `new` (mensajes sin leer), `cur` (mensajes leídos) y `tmp` (mensajes en entrega).

!!! tip "Tareas a realizar"
    !!! abstract "Ficheros de correo en Maildir"
        - Abrir un fichero y ==Realizar captura de pantalla de su contenido==.
        - Observar la estructura del fichero:
            1. **Las cabeceras Received**: Una por cada servidor. Se leen de abajo arriba y cuentan el recorrido.
            1. **Return-Path y Delivered-To**, que añade el último eslabón.
            1. Si miramos la estructura del nombre del nombre del fichero, veremos que termina en `:2,S` (leído) o `:2,` (sin leer). El estado se guarda en el propio nombre del fichero.

    !!! abstract "Lectura por IMAP, a mano:"
        - Utiliza `openssl s_client` para conectarte al servidor IMAP:
          ```bash
          openssl s_client -connect localhost:993 -quiet
          ```
        - Realiza el login:
          ```bash
          a1 LOGIN serenred TU_CONTRASEÑA
          ```
        - Lista las carpetas:
          ```bash
          a2 LIST "" "*"
          ```
        - Selecciona el buzón de entrada:
          ```bash
          a3 SELECT INBOX
          ```
        - Recupera el contenido del primer mensaje:
          ```bash
          a4 FETCH 1 BODY[]
          ```
        - Salir de la aplicación:
          ```bash
          a5 LOGOUT
          ```
        - Después, comprueba:
          ```bash
          sudo ls /home/serenred/Maildir/new/ /home/serenred/Maildir/cur/
          ```
          El mensaje ha pasado de new a cur y su nombre termina en :2,S (leído). El estado se guarda en el propio nombre del fichero.
        - IMAP frente a POP3:
          ```bash
          openssl s_client -connect localhost:995 -quiet
          ```
          ```bash
          USER serenred
          PASS TU_CONTRASEÑA
          ```

    !!! question "Preguntas a responder"
        1. ¿Cuántas líneas Received: hay? ¿Por qué esa cantidad?
        1. ¿Por qué cambia el fichero de new a cur?
        1.  Si leyeras el correo desde el móvil y el ordenador, ¿qué protocolo mantendría ambos al día?
        1. ¿Necesita serenred estar conectado para recibir el mensaje?

#### 8.2.5 Paso 5 - El cliente (instancia 5)

!!! note "Idea principal"
    - El mensaje no llega al cliente, es el cliente quien va a buscarlo al buzón, por IMAP y con TLS.
    - Los clientes no guardan registros. La prueba de lo que hacen está en la instancia 4.

!!! success "Leer el correo"
    - Para leer el correo ejecutaremos el siguiente script.
    ```bash
    /leer-correo.sh
    ```

!!! tip "¿Qué vamos a ver?"
    - Veremos las carpetas del buzón y el mensaje completo.
    - Localizar la línea **Received** y las cabeceras **From**, **To**, **Subject**, **Date** y **Message-ID**.

!!! tip "Ver la conversación IMAP""
    - Para evidenciar el mecanismo de consulta, podemos usar `curl` para hablar IMAP con el servidor.
    ```bash
    curl -v -k -u serenred:TU_CONTRASEÑA "imaps://buzon.mre.es/INBOX;UID=1"
    ´´´

    !!! abstract "Explicación de la línea de comandos"
        - Con -v aparece el diálogo: líneas > (lo que envía el cliente) y < (lo que responde el servidor).
        - Buscar **LOGIN**, **SELECT** y **FETCH**, los mismos comandos que escribiste a mano en el paso 4. 
    - El cliente de correo es, en esencia, un programa que habla IMAP.
    
Cómo encuentra el servidor:
dig +short A buzon.mre.es
dig +short MX mre.es
El cliente usa el registro A del buzón; el MX solo lo usan los servidores para decidir a dónde enviar.
Experimentos:
• Contraseña incorrecta: curl -sk -u serenred:mala "imaps://buzon.mre.es/"; echo $? termina con el código 67 (acceso denegado). En la instancia 4, busca auth failed en el registro.
• Sin cifrar: curl -s -u serenred:TU_CONTRASEÑA "imap://buzon.mre.es/" es rechazado, porque el servidor exige TLS.
• POP3 con el mismo cliente: curl -sk -u serenred:TU_CONTRASEÑA "pop3s://buzon.mre.es/" lista los mensajes. Compáralo con IMAP.
• La prueba de la lectura, en la instancia 4: sudo grep -E 'imap-login|Logged out' /var/log/mail.log | tail. Aparece quién entró, desde qué IP y con TLS.
Preguntas:
1.  ¿Qué dos máquinas «empujan» el mensaje y cuál lo «consulta»?
2.  ¿Por qué el cliente receptor no usa el registro MX?
3.  ¿Dónde estuvo guardado el mensaje hasta que se leyó?
8. Síntesis e informe
Rellena la tabla con los datos de tu propio envío:
Máquina
Programa
Identificador
Protocolo y puerto
¿Autenticación?
1
swaks

SMTP 587

2
Postfix



3
Postfix



4
Dovecot



5
curl / openssl -->

#### 8.2.6 Resumen de comandos

|Función|Comando|
|-------|-------|
|Enviar el correo de prueba|./enviar-correo.sh (instancia 1)|
|Leer el correo de prueba|./leer-correo.sh (instancia 5)|
|Seguir los registros|sudo tail -f /var/log/mail.log|
|Seguir un mensaje por su identificador|sudo grep ID /var/log/mail.log|
|Ver la cola de Postfix|postqueue -p|
|Forzar el reintento de la cola|sudo postqueue -f|
|Ver puertos a la escucha|sudo ss -tlnp|
|Ver la configuración de Postfix|postconf -n|
|Consultar el DNS|dig +short MX mre.es|
|Hablar IMAP a mano|openssl s_client -connect localhost:993 -quiet|

#### 8.2.7 Limpieza del laboratorio: OBLIGATORIO

- Esta práctica requiere del **servicio DNS Route 53 de AWS** que tiene un coste importante.
- Al terminar la práctica, eliminar la pila desde CloudFormation.
- Se borrarán las cinco instancias, la red, el DNS privado y los grupos de seguridad.

<!--

Texto original

Apuntes de la práctica: el servicio de correo electrónico en cinco pasos
Servicios en red · práctica de 7 horas · cinco instancias EC2 en una red aislada
1. Visión general
En esta práctica seguirás un mensaje desde que alumno@edu.gva.es lo envía hasta que serenred@mre.es lo lee. Cada paso corresponde a una instancia. No hay que configurar nada: se trata de observar (registros, ficheros y protocolos) y explicar lo que ocurre. Todo sucede en una red aislada, así que el correo no sale a Internet.
Paso
Instancia
Función
Agente
Protocolo
1
1-cliente-emisor
Redacta y envía el mensaje
MUA
SMTP 587, hacia la instancia 2
2
2-servidor-origen
Servidor de edu.gva.es
MTA
SMTP 25, hacia la instancia 3
3
3-servidor-destino
Servidor de mre.es
MTA
LMTP 24, hacia la instancia 4
4
4-buzon
Guarda el mensaje y da acceso a él
MDA + IMAP/POP3
IMAP 993 y POP3 995
5
5-cliente-receptor
Lee el correo
MUA
IMAP 993, hacia la instancia 4
Recorrido: alumno@edu.gva.es → (1) → SMTP 587 → (2) → SMTP 25 → (3) → LMTP 24 → (4) ← IMAP 993 ← (5) serenred@mre.es.
Observa que el envío es un empuje (cada servidor entrega al siguiente) y la lectura es una consulta: el cliente receptor va a buscar el mensaje al buzón.
Conceptos clave
Concepto
Qué es
MUA
Agente de usuario: el cliente de correo que escribe y lee mensajes
MTA
Agente de transferencia: el servidor que recibe y reenvía mensajes (Postfix)
MDA
Agente de entrega: deposita el mensaje en el buzón (aquí, Dovecot por LMTP)
Registro MX
Registro del DNS que indica qué servidor recibe el correo de un dominio
SMTP, puerto 25
Transferencia entre servidores, sin autenticar a los usuarios
Submission, puerto 587
Envío de los usuarios a su servidor, con TLS y autenticación obligatorios
LMTP, puerto 24
Variante de SMTP para entregar un mensaje en un buzón
IMAP y POP3
Protocolos de acceso al buzón; IMAP mantiene los mensajes en el servidor
Maildir
Formato de buzón: un fichero por mensaje, en las carpetas new, cur y tmp
Identificador de cola
Número que Postfix da al mensaje en cada servidor; cambia en cada salto
Message-ID
Identificador del mensaje; es el mismo en todos los servidores
2. Planificación de las 7 horas
Bloque
Duración
Contenido
Introducción y despliegue
40 min
Repaso del esquema y de los conceptos mientras se instala la pila
Paso 1: cliente emisor
45 min
Enviar el correo y leer la conversación SMTP
Paso 2: servidor de origen
70 min
Registro, autenticación, DNS y cola
Descanso
15 min

Paso 3: servidor de destino
60 min
Dominio virtual, usuario inexistente, relé y suplantación
Paso 4: buzón
60 min
LMTP, Maildir, IMAP y POP3
Paso 5: cliente receptor
45 min
Lectura por IMAP y consulta al DNS
Síntesis e informe
50 min
Diagrama del recorrido, tabla y preguntas finales
Limpieza
10 min
Eliminar la pila
Margen
25 min
Imprevistos y repetición de pruebas
Cómo trabajar: conéctate a cada instancia desde la consola de AWS (EC2, instancia, Conectar). Mantén abiertas varias pestañas, una por instancia. En las instancias 2, 3 y 4 los registros están en /var/log/mail.log; puedes seguirlos en directo con sudo tail -f /var/log/mail.log. En los comandos, sustituye TU_CONTRASEÑA por la contraseña de clase.
Regla de oro: si un experimento detiene un servicio, vuelve a arrancarlo al terminar.
3. Paso 1: el cliente emisor (instancia 1)
Idea principal: un cliente de correo (MUA) entrega el mensaje a su servidor, no al del destinatario. Lo hace por el puerto 587, con cifrado y autenticándose.
Cómo se envía:
./enviar-correo.sh
El script ejecuta swaks, un cliente de línea de comandos. El mismo envío escrito a mano:
swaks --to serenred@mre.es --from alumno@edu.gva.es \
  --server mail.edu.gva.es --port 587 --tls \
  --auth LOGIN --auth-user alumno --auth-password 'TU_CONTRASEÑA'
Qué observar (-> es lo que envía el cliente y <- lo que responde el servidor):
• EHLO: el cliente se presenta y el servidor lista sus capacidades.
• STARTTLS: la conexión pasa a ir cifrada.
• AUTH LOGIN y la respuesta 235 ... Authentication successful.
• MAIL FROM (remitente), RCPT TO (destinatario) y DATA (el mensaje).
• La línea final 250 2.0.0 Ok: queued as XXXXXXXX: el servidor ha aceptado el mensaje y lo ha puesto en cola. Anota ese identificador, lo necesitarás en el paso 2.
Variantes para entender el protocolo:
• Quita --tls: el servidor no permite autenticarse sin cifrado.
• Quita las tres opciones --auth...: el servidor rechaza el envío.
Preguntas:
1.  ¿Qué significa que el mensaje esté «en cola»? ¿Ha llegado ya al destinatario?
2.  ¿Por qué el cliente se conecta a mail.edu.gva.es y no a mre.es?
3.  ¿Qué diferencia hay entre MAIL FROM y la cabecera From del mensaje?
4. Paso 2: el servidor de origen (instancia 2)
Idea principal: el servidor del dominio de origen autentica al usuario, guarda el mensaje en una cola, busca en el DNS el servidor de destino y se lo entrega. Es la máquina donde más cosas ocurren.
El registro del mensaje:
sudo grep ID_DE_COLA /var/log/mail.log
Verás varias líneas con el mismo identificador. Fíjate en:
• sasl_username=alumno: el servidor sabe quién envía porque se autenticó.
• La secuencia de programas smtpd, cleanup, qmgr y smtp: recepción, procesado, cola y reenvío.
• relay=mail.mre.es[10.20.1.13]:25: el servidor de destino que ha elegido.
• delays=a/b/c/d: los cuatro tiempos (espera antes de la cola, tiempo en cola, conexión y transmisión).
• status=sent (250 ... queued as OTRO_ID): el servidor 3 ha aceptado el mensaje y le ha dado su propio identificador. Anótalo para el paso 3.
• removed: el mensaje ya no está en esta cola.
Cómo ha encontrado el destino (DNS):
dig +short MX mre.es
dig +short A mail.mre.es
Los puertos y la configuración:
sudo ss -tlnp | grep -E ':(25|587)'
postconf -n | grep -E 'myhostname|mydestination|mynetworks|smtpd_relay'
postconf -M submission/inet
El mismo programa escucha en dos puertos con reglas distintas: el 587 exige TLS y autenticación; el 25, no.
Experimento 1: rechazo de quien no se autentica (desde la instancia 1):
swaks --to serenred@mre.es --from alumno@edu.gva.es \
  --server mail.edu.gva.es --port 25
El servidor responde Relay access denied. En la instancia 2, busca la línea NOQUEUE: reject del registro. Un servidor que reenviara correo a cualquiera sería un relé abierto, y lo usarían los emisores de spam.
Experimento 2: contraseña incorrecta. Repite el envío del paso 1 con una contraseña errónea. El servidor responde 535 authentication failed y en el registro aparece SASL LOGIN authentication failed.
Experimento 3: el correo es asíncrono (la cola):
1.  En la instancia 3: sudo systemctl stop postfix.
2.  En la instancia 1: ./enviar-correo.sh. El cliente recibe un éxito igualmente.
3.  En la instancia 2: postqueue -p. El mensaje está en cola; el registro muestra el motivo (Connection refused) y status=deferred.
4.  En la instancia 3: sudo systemctl start postfix.
5.  En la instancia 2: sudo postqueue -f y comprueba que la cola se vacía y el mensaje se entrega.
Preguntas:
1.  ¿Qué diferencia hay entre el puerto 25 y el 587 en este servidor?
2.  ¿Cómo sabe el servidor a qué máquina entregar el mensaje?
3.  En el experimento 3, ¿qué vio el usuario en el cliente? ¿Por qué?
5. Paso 3: el servidor de destino (instancia 3)
Idea principal: el servidor de mre.es recibe el correo de otros servidores sin autenticarlos, pero comprueba que el destinatario existe y solo acepta correo para su propio dominio. Después se lo entrega al buzón por LMTP.
El registro del mensaje (con el identificador que te dio la instancia 2):
sudo grep OTRO_ID /var/log/mail.log
Fíjate en:
• No hay sasl_username: entre servidores no hay autenticación.
• El identificador de cola es distinto, pero el message-id es el mismo que en el servidor anterior.
• postfix/lmtp y relay=buzon.mre.es[10.20.1.14]:24: la entrega al buzón es por LMTP y a otra máquina.
• status=sent y Saved: el buzón ha confirmado que lo guardó.
La tabla de buzones válidos:
cat /etc/postfix/vmailbox
postconf -n | grep -E 'virtual|mydestination'
mre.es no está en mydestination: se gestiona como dominio virtual, con una lista de buzones y entrega por LMTP a otra máquina.
Experimento 1: destinatario inexistente (desde la instancia 1, hablando directamente con el servidor 3):
swaks --to nadie@mre.es --from alumno@edu.gva.es \
  --server mail.mre.es --port 25
El rechazo llega en el momento del RCPT TO (User unknown in virtual mailbox table). Es mejor rechazar en el acto que aceptar y devolver un rebote después.
Experimento 2: este servidor no es un relé abierto:
swaks --to alguien@gmail.com --from alumno@edu.gva.es \
  --server mail.mre.es --port 25
El servidor responde Relay access denied: solo acepta correo para su dominio.
Experimento 3: suplantación del remitente (solo dentro del laboratorio):
swaks --to serenred@mre.es --from director@edu.gva.es \
  --server mail.mre.es --port 25
El servidor lo acepta, aunque ese remitente no existe y nadie ha demostrado ser él. Más adelante podrás leer ese mensaje en la instancia 5. Esto es el spoofing, y el motivo de que existan SPF, DKIM y DMARC (aquí no están configurados).
Experimento 4: la cola, un salto más adelante. En la instancia 4, sudo systemctl stop dovecot; en la 1, envía un correo; en la 3, postqueue -p muestra el mensaje retenido con status=deferred, mientras la cola de la instancia 2 está vacía. Después, sudo systemctl start dovecot en la 4 y sudo postqueue -f en la 3.
Preguntas:
1.  ¿Por qué este servidor no pide contraseña y el de la instancia 2 sí?
2.  ¿Qué diferencia hay entre el identificador de cola y el message-id?
3.  En el experimento 4, ¿qué máquina es responsable del mensaje y cuál ya no?
4.  ¿Qué riesgo tiene que un servidor acepte cualquier remitente?
6. Paso 4: el buzón (instancia 4)
Idea principal: es la única máquina donde el mensaje se queda. Dovecot lo recibe por LMTP, lo guarda como un fichero y da acceso a él por IMAP y POP3.
La entrega, en el registro:
sudo tail -n 20 /var/log/mail.log
Busca lmtp(serenred)... msgid=<...>: saved mail to INBOX. El msgid es el mismo message-id de las otras máquinas.
El mensaje es un fichero:
sudo ls -l /home/serenred/Maildir/new/
sudo cat /home/serenred/Maildir/new/*
Fíjate en:
• Maildir tiene las carpetas new (sin leer), cur (leídos) y tmp (en entrega). Un mensaje es un fichero de texto.
• Las cabeceras Received:, una por cada servidor. Se leen de abajo arriba y cuentan el recorrido.
• Return-Path y Delivered-To, que añade el último eslabón.
Lectura por IMAP, a mano:
openssl s_client -connect localhost:993 -quiet
a1 LOGIN serenred TU_CONTRASEÑA
a2 LIST "" "*"
a3 SELECT INBOX
a4 FETCH 1 BODY[]
a5 LOGOUT
Después, comprueba sudo ls /home/serenred/Maildir/new/ /home/serenred/Maildir/cur/: el mensaje ha pasado de new a cur y su nombre termina en :2,S (leído). El estado se guarda en el propio nombre del fichero.
IMAP frente a POP3:
openssl s_client -connect localhost:995 -quiet
USER serenred
PASS TU_CONTRASEÑA
STAT
LIST
RETR 1
QUIT
POP3 es más simple: lista y descarga, sin carpetas ni marcas de leído. No uses DELE, para no borrar el mensaje.
Qué escucha este servidor:
sudo ss -tlnp | grep dovecot
Puertos 24 (LMTP), 143 y 993 (IMAP), 110 y 995 (POP3). El 24 no pide autenticación: solo es seguro porque la red lo limita al tráfico interno.
Experimento: cifrado obligatorio:
printf 'a1 LOGIN serenred x\r\na2 LOGOUT\r\n' | nc localhost 143
El servidor responde que la autenticación en claro no está permitida: no deja ni probar la contraseña sin cifrado.
Preguntas:
1.  ¿Cuántas líneas Received: hay? ¿Por qué esa cantidad?
2.  ¿Por qué cambia el fichero de new a cur?
3.  Si leyeras el correo desde el móvil y el ordenador, ¿qué protocolo mantendría ambos al día?
4.  ¿Necesita serenred estar conectado para recibir el mensaje?
7. Paso 5: el cliente receptor (instancia 5)
Idea principal: el mensaje no llega al cliente: es el cliente quien va a buscarlo al buzón, por IMAP y con TLS. Los clientes no guardan registros; la prueba de lo que hacen está en la instancia 4.
Leer el correo:
./leer-correo.sh
Verás las carpetas del buzón y el mensaje completo. Localiza las tres líneas Received: y las cabeceras From, To, Subject, Date y Message-ID.
Ver la conversación IMAP:
curl -v -k -u serenred:TU_CONTRASEÑA "imaps://buzon.mre.es/INBOX;UID=1"
Con -v aparece el diálogo: líneas > (lo que envía el cliente) y < (lo que responde el servidor). Reconocerás LOGIN, SELECT y FETCH, los mismos comandos que escribiste a mano en el paso 4. Un cliente de correo es, en esencia, un programa que habla IMAP.
Cómo encuentra el servidor:
dig +short A buzon.mre.es
dig +short MX mre.es
El cliente usa el registro A del buzón; el MX solo lo usan los servidores para decidir a dónde enviar.
Experimentos:
• Contraseña incorrecta: curl -sk -u serenred:mala "imaps://buzon.mre.es/"; echo $? termina con el código 67 (acceso denegado). En la instancia 4, busca auth failed en el registro.
• Sin cifrar: curl -s -u serenred:TU_CONTRASEÑA "imap://buzon.mre.es/" es rechazado, porque el servidor exige TLS.
• POP3 con el mismo cliente: curl -sk -u serenred:TU_CONTRASEÑA "pop3s://buzon.mre.es/" lista los mensajes. Compáralo con IMAP.
• La prueba de la lectura, en la instancia 4: sudo grep -E 'imap-login|Logged out' /var/log/mail.log | tail. Aparece quién entró, desde qué IP y con TLS.
Preguntas:
1.  ¿Qué dos máquinas «empujan» el mensaje y cuál lo «consulta»?
2.  ¿Por qué el cliente receptor no usa el registro MX?
3.  ¿Dónde estuvo guardado el mensaje hasta que se leyó?
8. Síntesis e informe
Rellena la tabla con los datos de tu propio envío:
Máquina
Programa
Identificador
Protocolo y puerto
¿Autenticación?
1
swaks

SMTP 587

2
Postfix



3
Postfix



4
Dovecot



5
curl / openssl



Entrega:
1.  Un diagrama del recorrido, con el programa, el protocolo y el puerto en cada flecha.
2.  La tabla anterior rellena.
3.  Una captura de cada paso (la salida de swaks, los registros de las instancias 2, 3 y 4, el mensaje en el buzón y la lectura en la instancia 5).
4.  Las respuestas a las preguntas de cada paso.
5.  Respuestas a estas preguntas de síntesis:
    ◦ ¿Por qué decimos que el correo es asíncrono? Usa lo que has visto en la cola y en el buzón.
    ◦ ¿Qué diferencia hay entre SMTP, LMTP, IMAP y POP3?
    ◦ ¿Qué has visto que demuestre que el correo, por sí solo, no garantiza quién envía?
    ◦ ¿Qué falta para tener este servicio en producción? (cifrado entre servidores, SPF, DKIM y DMARC, antispam, copias de seguridad...)
9. Resumen de comandos
Para...
Comando
Enviar el correo de prueba
./enviar-correo.sh (instancia 1)
Leer el correo de prueba
./leer-correo.sh (instancia 5)
Seguir los registros
sudo tail -f /var/log/mail.log
Seguir un mensaje por su identificador
sudo grep ID /var/log/mail.log
Ver la cola de Postfix
postqueue -p
Forzar el reintento de la cola
sudo postqueue -f
Ver puertos a la escucha
sudo ss -tlnp
Ver la configuración de Postfix
postconf -n
Consultar el DNS
dig +short MX mre.es
Hablar IMAP a mano
openssl s_client -connect localhost:993 -quiet
10. Limpieza
Al terminar, elimina la pila desde CloudFormation. Se borrarán las cinco instancias, la red, el DNS privado y los grupos de seguridad.

-->
