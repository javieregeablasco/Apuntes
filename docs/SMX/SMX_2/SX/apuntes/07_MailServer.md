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

![Descripción de la imagen](./img_6/img_6_1.png){ .img2 .marginbottom40}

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

- Fue durante una profunda reforma del servicio de correos británico, impulsada por Rowland Hill (y en la que también se menciona a James Chalmers, a quien algunos atribuyen la idea del sello adhesivo), cuando en 1840 se emitió el primer sello postal, el famoso Penny Black.
- Hasta entonces, era el destinatario quien pagaba el envío, y la tarifa dependía de la distancia recorrida y no del peso.
- Hill propuso que el precio se calculara según el peso y que lo pagara el remitente, y el sello adhesivo sirvió como comprobante de ese pago previo.
- Aunque los sellos se implantaron a mediados del siglo XIX, el formato carta es mucho más antiguo y surgió poco después de la invención de la escritura (hacia el 3200 a. C.).
- Entre las cartas antiguas más célebres se encuentra la del faraón Pepi II (hacia el 2200 a. C.) dirigida al gobernador Harkhuf, cuyo texto se conserva inscrito en la tumba de este en Asuán.
- Con todo, el uso privado de la carta y de los sellos fue perdiendo terreno de forma progresiva con la aparición del correo electrónico y, más tarde, de los servicios de correo web gratuitos, gracias a la facilidad y la inmediatez con que permiten enviar y recibir mensajes.

Pedestal de Pepi II. Iry-Hor. (Own work) [CC BY-SA 3.0], via Wikimedia Commons.

- Hoy en día, muchas empresas de servicios, con la justificación de proteger el medio ambiente, optan por enviar los documentos de carácter oficial (facturas, informes, avisos, etc.) por correo electrónico en lugar de por correo ordinario.

## 2 - El correo electrónico

- Conviene destacar que la aparición de los servicios de correo web gratuitos facilitó el acceso a las cuentas de correo desde cualquier navegador.
- Sin embargo, el elemento fundamental de estas comunicaciones en la red es el correo electrónico, que nació como herramienta de comunicación interna entre organismos oficiales estadounidenses.
- En 1971, el ingeniero informático Ray Tomlinson envió el primer mensaje de correo electrónico entre dos ordenadores conectados en red.
- Para ello adaptó dos programas que ya había desarrollado: **SNDMSG**, que permitía dejar mensajes a otros usuarios de una misma máquina, y **CPYNET**, un programa de transferencia de archivos entre equipos.
- Tomlinson trabajaba en la empresa Bolt Beranek and Newman (BBN), contratada por el Departamento de Defensa de Estados Unidos para desarrollar una red de comunicación entre ordenadores para la Agencia de Proyectos de Investigación Avanzada (ARPA, Advanced Research Projects Agency, hoy DARPA).
- Esa red se llamó ARPANET y muchos la consideran el origen de la actual Internet.
- Hasta entonces, la comunicación entre usuarios de una misma máquina consistía en depositar en un directorio predeterminado el archivo con el mensaje; el destinatario, cuando quería saber si tenía correo, accedía a ese directorio y miraba su contenido.
- La creación de Tomlinson no solo permitió enviar mensajes entre ordenadores distintos, sino que planteó una nueva cuestión: la necesidad de identificar la máquina emisora y la receptora.
- Para separar el nombre del usuario del de la máquina desde la que se enviaba o recibía el correo, Tomlinson eligió el símbolo de la arroba (@), un carácter que no aparecía en los nombres propios de las personas y que en inglés se lee at («en»).
- El esquema de las direcciones de correo electrónico es **usuario@servidor** (p.e. `serviciosenred@gmail.com`).
- Años después se creó **el protocolo simple de transferencia de correo (SMTP, Simple Mail Transfer Protocol)**, un protocolo estándar (RFC 821, de 1982) para intercambiar mensajes entre servidores mediante conexiones punto a punto. Los usuarios que querían consultar su correo debían conectarse desde su ordenador a un servidor y solicitar la descarga de los mensajes recibidos.
- Durante los años 80, ante el notable aumento de usuarios con acceso a las redes, surgió la necesidad de un protocolo que permitiera a los usuarios recuperar su correo desde un servidor de forma sencilla.
- Así nació **el protocolo de oficina de correos (POP, Post Office Protocol)**, dedicado a la recepción del correo electrónico (e-mail, electronic mail).
- Este protocolo evolucionó con versiones mejoradas, como **POP2** (1985) y **POP3** (1988), que ofrecían una mejor gestión de los mensajes.
- Con SMTP y POP quedó resuelta la transmisión de correos por Internet, aunque estos protocolos solo permitían enviar mensajes en texto ASCII. Durante un tiempo se usaron programas que codificaban y descodificaban los archivos adjuntos, hasta que a principios de los años 90 aparecieron las extensiones multipropósito de correo de Internet (MIME, Multipurpose Internet Mail Extensions), que permiten enviar caracteres no ASCII, imágenes, audio, documentos y otros archivos adjuntos.
- Por último, a mediados de los años 90 se difundió el protocolo de acceso a mensajes de Internet (IMAP, Internet Message Access Protocol), que ofrecía muchas más funciones que POP: los mensajes permanecen en el servidor, se pueden organizar en carpetas y se sincronizan entre varios dispositivos. Esto lo hizo especialmente adecuado para el webmail y para quienes consultan su correo desde varios equipos.
- En la actualidad, **SMTP se usa para el envío de correos electrónicos**. Para la recepción se emplean POP3 (que normalmente descarga los mensajes al equipo) e IMAP (el más habitual hoy, por su sincronización entre dispositivos). Las comunicaciones suelen protegerse con cifrado TLS, y los servidores usan mecanismos de autenticación como SPF, DKIM y DMARC para combatir la suplantación y el spam.

## 3 - Funcionamiento del servicio

- El envío y la recepción de correos electrónicos requieren **la intervención de más de un protocolo de aplicación** y, por tanto, de más de un tipo de servidor.
- Esta separación se debe a que la comunicación por correo electrónico entre dos usuarios **no es un proceso cliente-servidor síncrono**. Es decir, cuando un usuario envía un correo no tiene la certeza de que el destinatario esté conectado, por lo que el mensaje debe almacenarse para poder leerse más adelante (es un sistema de almacenamiento y reenvío, store-and-forward).

- En esta comunicación asíncrona intervienen varios componentes bien diferenciados: **el agente de transferencia de correo (MTA, Mail Transfer Agent), el agente de entrega de correo (MDA, Mail Delivery Agent) y el agente de usuario de correo (MUA, Mail User Agent)**. A ellos se suma **el servidor de acceso al buzón (POP3 o IMAP)**, con el que el usuario consulta sus mensajes.

- **Los agentes de transferencia de correo (MTA)** utilizan **el protocolo simple de transferencia de correo (SMTP, Simple Mail Transfer Protocol)** para comunicarse con otros MTA y para recibir los mensajes de los clientes de correo. Se los conoce habitualmente como «servidores de correo», ya que se encargan de recibir el correo y de hacerlo llegar a donde corresponda. Ejemplos de MTA son Postfix, Exim, Sendmail y Microsoft Exchange.

- **Los agentes de entrega de correo (MDA)** son los encargados de depositar los mensajes recibidos por el MTA en el buzón del usuario destinatario (por ejemplo, Dovecot LDA o procmail), y pueden aplicar filtros, reglas o análisis antispam. Los protocolos POP3 e IMAP no son agentes MDA: son protocolos de acceso al buzón, que permiten a los clientes de correo recoger los mensajes almacenados en un servidor remoto. Los servidores que los implementan (como Dovecot o Cyrus) a veces se denominan «servidores de recogida de correo».

- **Por último, los agentes de usuario de correo (MUA)** son los programas que el usuario emplea para leer el correo entrante y para redactar y enviar mensajes. Para enviar, el MUA se comunica con el MTA mediante SMTP (en el puerto de envío o submission, con autenticación y cifrado) y, para recibir, mediante IMAP o POP3. Estos programas, llamados clientes de correo, ofrecen una interfaz que facilita la redacción, la recepción y el envío de mensajes. Algunos ejemplos actuales son Outlook, Thunderbird y Apple Mail, así como las aplicaciones móviles y los clientes web (webmail) como Gmail o Outlook.com. Clientes más antiguos, como Pegasus o Eudora, han caído en desuso.

## 4 - Cuentas de correo electrónico

- El correo electrónico (e-mail, electronic mail) es el sistema que permite redactar, enviar y recibir mensajes mediante sistemas de comunicación electrónica.
- Dado que Internet es la red de comunicaciones universal, es lógico que los sistemas de correo la utilicen.
- Además, el correo electrónico se ha convertido en un elemento imprescindible en el día a día y en uno de los más relevantes de la evolución tecnológica reciente.

- La mayoría de los correos se transmiten mediante servidores que trabajan con el protocolo SMTP, y estos pueden ser de carácter privado, empresarial o institucional.

- Las cuentas de correo más populares pertenecen a servicios web de empresas privadas que ofrecen espacio en sus servidores para que cualquiera pueda crear una cuenta y almacenar sus mensajes.
- Compañías como Microsoft, Google o Yahoo, y también otras centradas en la privacidad, como Proton, ofrecen almacenamiento y gestionan el envío y la recepción sin coste directo para el usuario. Financian este servicio principalmente con publicidad mostrada en la interfaz, con planes de pago que amplían el espacio y las funciones, y con servicios para empresas.

- Durante años fue habitual que la publicidad mostrada dependiera del contenido o del asunto de los correos: si se hablaba de una acampada, aparecían anuncios de material de montaña, tiendas de campaña o hornillos. Esta práctica ha sido muy criticada por motivos de privacidad. Google, por ejemplo, dejó de analizar el contenido de los correos de Gmail para personalizar anuncios en 2017. Otros proveedores aplican políticas distintas, por lo que conviene revisar su política de privacidad. En cualquier caso, el objetivo de estas acciones es ofrecer a los anunciantes una segmentación más precisa de los usuarios.

## 5 - Instalación de un servicio de correo electrónico

- Una dirección de correo electrónico consta de **dos partes fundamentales, el usuario y el dominio**, separadas por el símbolo de la arroba (@ / `usuario@dominio.ejemplo`).
- **La parte del usuario** corresponde al nombre de usuario con el que se identifica el buzón en el servidor.
- **El dominio** identifica el servidor o conjunto de servidores encargados de gestionar y distribuir el correo de esos usuarios, y se localiza mediante los registros MX del DNS. 
- En la práctica, cuando un usuario envía un mensaje, este queda almacenado en el servidor de correo donde se encuentra el buzón del destinatario. Cuando el destinatario quiere consultar su correo, se conecta a su servidor y puede leer los mensajes desde el navegador o descargarlos a su equipo con un programa de correo.
- Así, en un servicio de correo no es necesario que emisor y receptor coincidan ni en el espacio ni en el tiempo.


<!-- https://www.youtube.com/watch?v=BPL2slvnTEw -->

