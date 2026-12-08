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

<!-- https://www.youtube.com/watch?v=BPL2slvnTEw -->


Práctica: servidor de correo electrónico en AWS con Postfix, Dovecot y Amazon SES
Servicios en red · duración orientativa: 4-6 horas · trabajo individual o por parejas
1. Enunciado
Escenario
La empresa ficticia TuDominio necesita su propio servicio de correo. Tendrás que desplegar en AWS un servidor que reciba el correo del dominio directamente y lo entregue a los buzones de los usuarios, y que envíe el correo saliente a través de Amazon SES (relé), porque AWS bloquea por defecto el puerto 25 saliente de las instancias EC2 y las IP de la nube tienen mala reputación.
Objetivos
• Identificar y configurar los agentes del servicio: MTA (Postfix), MDA y acceso al buzón (Dovecot) y MUA (cliente de correo).
• Configurar el DNS necesario (A, MX, SPF, DKIM, DMARC).
• Proteger las comunicaciones con TLS y exigir autenticación.
• Comprobar el recorrido de un mensaje analizando logs y cabeceras.
Requisitos previos
• Cuenta de AWS (o AWS Academy / Learner Lab, si tu centro lo ofrece; algunas funciones, como SES, pueden estar limitadas allí).
• Un dominio propio con su DNS gestionado en Route 53 (en esta guía, tudominio.es). Sustituye tudominio.es y mail.tudominio.es por los tuyos en todos los pasos.
• Cliente SSH y un cliente de correo (Thunderbird).
• Conocimientos básicos de Linux y de DNS.
Entregables
1.  Diagrama de la arquitectura.
2.  Capturas de cada fase (grupo de seguridad, registros DNS, estado de los servicios, pruebas).
3.  Ficheros de configuración (main.cf, master.cf, ficheros de Dovecot) comentados.
4.  Cabeceras completas de un correo enviado y otro recibido, con el análisis del recorrido (campos Received, SPF, DKIM, DMARC).
5.  Breve informe con los problemas encontrados y su solución, y una estimación del coste.
Rúbrica orientativa (10 puntos)
• Infraestructura AWS y DNS correctos: 2 puntos.
• Postfix y Dovecot funcionando (envío, recepción y lectura): 3 puntos.
• TLS y autenticación: 1,5 puntos.
• Envío mediante SES y SPF/DKIM/DMARC: 1,5 puntos.
• Análisis de logs y cabeceras: 1 punto.
• Documentación y limpieza de recursos: 1 punto.
2. Arquitectura
Correo entrante: servidor externo → registro MX de tudominio.es → EC2 (Postfix, puerto 25) → MDA/buzón Maildir → Dovecot (IMAP, puerto 993) → cliente de correo.
Correo saliente: cliente de correo → EC2 (Postfix, puerto 587, con autenticación) → Amazon SES (SMTP, puerto 587) → servidor del destinatario.
Componente
Función
Puerto
Postfix
MTA: recibe correo de otros servidores
25
Postfix (submission)
Recibe el correo de nuestros usuarios
587
Dovecot
Acceso al buzón por IMAP con TLS y autenticación SASL para Postfix
993
Amazon SES
Relé de salida
587 (saliente)
Route 53
DNS del dominio
-
3. Fase 0: preparación y costes
• Elige una región (en esta guía, eu-west-1, Irlanda) y úsala siempre la misma, sobre todo para EC2 y SES.
• Para minimizar costes, usa una instancia pequeña (t3.small es razonable; t3.micro puede ir justo si activas antivirus o antispam) y destruye todo al terminar (fase 10). Una Elastic IP sin asociar a una instancia en ejecución genera cargos.
• Los precios y los menús de la consola cambian con el tiempo: consulta la documentación actual de AWS si algún paso no coincide con lo que ves.
4. Fase 1: instancia EC2 y red
1.  En EC2, lanza una instancia con Ubuntu Server 24.04 LTS, tipo t3.small, con un par de claves nuevo y 10-20 GB de disco.
2.  Crea un grupo de seguridad con estas reglas de entrada:
Puerto
Protocolo
Origen
Para qué
22
SSH
Tu IP
Administración
25
SMTP
0.0.0.0/0
Recibir correo de otros servidores
587
SMTP submission
0.0.0.0/0
Envío de tus usuarios
993
IMAPS
0.0.0.0/0
Lectura del correo
80
HTTP
0.0.0.0/0
Solo para emitir el certificado; ciérralo después
3.  Reserva una Elastic IP y asóciala a la instancia. Anota la IP: la usarás en el DNS y en el SPF.
4.  Conéctate por SSH y actualiza el sistema:
ssh -i clave.pem ubuntu@IP_ELASTICA
sudo apt update && sudo apt upgrade -y
sudo hostnamectl set-hostname mail.tudominio.es
5. Fase 2: DNS en Route 53
En la zona alojada de tudominio.es crea:
Nombre
Tipo
Valor
mail.tudominio.es
A
IP elástica
tudominio.es
MX
10 mail.tudominio.es
Comprueba la propagación:
dig +short A mail.tudominio.es
dig +short MX tudominio.es
El registro inverso (PTR) no es imprescindible en esta práctica, porque el envío sale por SES. Si quieres estudiarlo, se configura desde las Elastic IP de EC2 (acción Update reverse DNS) y requiere un registro A previo; en algunos casos hay que abrir un caso de soporte.
6. Fase 3: certificado TLS
Emite un certificado con Let's Encrypt (el puerto 80 debe estar abierto temporalmente y la instancia no debe tener ningún servicio en él):
sudo apt install -y certbot
sudo certbot certonly --standalone -d mail.tudominio.es \
  --deploy-hook "systemctl reload postfix dovecot"
sudo ls /etc/letsencrypt/live/mail.tudominio.es/
Cuando termines, cierra el puerto 80 en el grupo de seguridad (la renovación automática vuelve a necesitarlo; para la práctica basta con comprobarla con sudo certbot renew --dry-run abriéndolo un momento).
7. Fase 4: Postfix (MTA)
sudo DEBIAN_FRONTEND=noninteractive apt install -y postfix mailutils swaks
Edita /etc/postfix/main.cf y deja estas líneas (sustituye las que ya existan con el mismo nombre):
myhostname = mail.tudominio.es
mydomain = tudominio.es
myorigin = $mydomain
inet_interfaces = all
inet_protocols = ipv4
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
mynetworks = 127.0.0.0/8
home_mailbox = Maildir/

# TLS
smtpd_tls_cert_file = /etc/letsencrypt/live/mail.tudominio.es/fullchain.pem
smtpd_tls_key_file = /etc/letsencrypt/live/mail.tudominio.es/privkey.pem
smtpd_tls_security_level = may

# Autenticación a través de Dovecot
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes

# Nadie puede usar el servidor como relé sin autenticarse
smtpd_relay_restrictions = permit_mynetworks, permit_sasl_authenticated, defer_unauth_destination
Activa el puerto de envío 587 (submission) descomentando y ajustando en /etc/postfix/master.cf:
submission inet n       -       y       -       -       smtpd
  -o syslog_name=postfix/submission
  -o smtpd_tls_security_level=encrypt
  -o smtpd_tls_auth_only=yes
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
Verifica la sintaxis y reinicia:
sudo postfix check
sudo systemctl restart postfix
sudo ss -tlnp | grep -E ':(25|587)'
8. Fase 5: Dovecot (acceso al buzón) y usuarios
sudo apt install -y dovecot-imapd
Modifica estos ficheros (en /etc/dovecot/conf.d/):
10-mail.conf
mail_location = maildir:~/Maildir
10-auth.conf
disable_plaintext_auth = yes
auth_mechanisms = plain login
10-master.conf (dentro del bloque service auth, para que Postfix use Dovecot para autenticar):
service auth {
  unix_listener /var/spool/postfix/private/auth {
    mode = 0660
    user = postfix
    group = postfix
  }
}
10-ssl.conf
ssl = required
ssl_cert = </etc/letsencrypt/live/mail.tudominio.es/fullchain.pem
ssl_key = </etc/letsencrypt/live/mail.tudominio.es/privkey.pem
Reinicia y crea dos usuarios de prueba (cada uno tendrá su buzón en ~/Maildir):
sudo systemctl restart dovecot
sudo adduser bernat
sudo adduser mar
En esta práctica, los usuarios del sistema operativo son los usuarios de correo (bernat@tudominio.es y mar@tudominio.es). En un entorno real se usarían buzones virtuales, y puedes proponerlo como ampliación.
9. Fase 6: Amazon SES como relé de salida
1.  En la consola de SES (misma región), ve a Identidades verificadas → Crear identidad → Dominio → tudominio.es. Activa Easy DKIM. SES te dará tres registros CNAME; si el dominio está en Route 53, puede publicarlos automáticamente. Espera a que el estado sea Verificada.
2.  En Configuración SMTP, anota el punto de enlace (por ejemplo, email-smtp.eu-west-1.amazonaws.com) y pulsa Crear credenciales SMTP. Se crea un usuario de IAM y se muestran un nombre de usuario y una contraseña SMTP. Guárdalos: la contraseña solo se muestra una vez. Son distintas de las claves de acceso de AWS.
3.  Las cuentas nuevas de SES están en modo de pruebas (sandbox): solo puedes enviar a direcciones o dominios verificados y con un límite de volumen. Para la práctica, verifica en SES como identidad la dirección de correo externa a la que enviarás las pruebas (por ejemplo, tu Gmail). Solicitar el acceso a producción es opcional y requiere la aprobación de AWS.
4.  Crea el fichero de credenciales de Postfix:
sudo nano /etc/postfix/sasl_passwd
[email-smtp.eu-west-1.amazonaws.com]:587 USUARIO_SMTP:CONTRASEÑA_SMTP
sudo postmap /etc/postfix/sasl_passwd
sudo chmod 600 /etc/postfix/sasl_passwd /etc/postfix/sasl_passwd.db
5.  Añade a /etc/postfix/main.cf:
relayhost = [email-smtp.eu-west-1.amazonaws.com]:587
smtp_sasl_auth_enable = yes
smtp_sasl_security_options = noanonymous
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_tls_security_level = encrypt
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
sudo systemctl reload postfix
Con esta configuración, todo el correo que Postfix envíe a dominios externos sale por SES; el correo dirigido a tudominio.es se entrega localmente.
10. Fase 7: SPF, DKIM y DMARC
Añade en Route 53 estos registros TXT:
Nombre
Tipo
Valor
tudominio.es
TXT
"v=spf1 ip4:IP_ELASTICA include:amazonses.com ~all"
_dmarc.tudominio.es
TXT
"v=DMARC1; p=none; rua=mailto:dmarc@tudominio.es"
• DKIM ya está resuelto: SES firma los mensajes con los CNAME de Easy DKIM (fase 6).
• Empieza con p=none (solo informes). Como ampliación, sube la política a quarantine cuando verifiques que todo pasa.
• Con el envío por SES, la alineación de DMARC se apoya sobre todo en DKIM.
11. Fase 8: cliente de correo y pruebas
Configuración de Thunderbird (para bernat@tudominio.es)
• Entrada: IMAP, mail.tudominio.es, puerto 993, SSL/TLS, contraseña normal.
• Salida: SMTP, mail.tudominio.es, puerto 587, STARTTLS, contraseña normal.
Pruebas por línea de comandos
# TLS de IMAP y de submission
openssl s_client -connect mail.tudominio.es:993 -quiet
openssl s_client -starttls smtp -connect mail.tudominio.es:587 -quiet

# Envío autenticado de bernat a mar (mismo dominio, entrega local)
swaks --to mar@tudominio.es --from bernat@tudominio.es \
  --server mail.tudominio.es --port 587 --tls \
  --auth LOGIN --auth-user bernat --auth-password 'CONTRASEÑA'

# Envío a un buzón externo verificado en SES (sale por el relé)
swaks --to tuusuario@gmail.com --from bernat@tudominio.es \
  --server mail.tudominio.es --port 587 --tls \
  --auth LOGIN --auth-user bernat --auth-password 'CONTRASEÑA'
Pruebas de recepción y análisis
1.  Desde tu cuenta externa, envía un correo a mar@tudominio.es y léelo en Thunderbird.
2.  Revisa los registros:
sudo journalctl -u postfix -u dovecot -f
sudo tail -f /var/log/mail.log   # si existe rsyslog
sudo postqueue -p                 # cola de correo
3.  En el correo recibido, abre el código fuente y analiza las cabeceras Received (de abajo arriba), Authentication-Results (SPF, DKIM y DMARC) y Return-Path.
4.  Opcional: comprueba la configuración con herramientas públicas como mail-tester.com y MXToolbox.
5.  Comprueba que no eres un relé abierto: desde una máquina externa, intenta enviar un correo sin autenticarte a un dominio ajeno; debe ser rechazado.
12. Problemas frecuentes
Síntoma
Causas habituales
No llega correo de fuera
Registro MX o A mal puesto, puerto 25 cerrado en el grupo de seguridad, Postfix escuchando solo en localhost
Dovecot no autentica
Socket private/auth sin permisos, disable_plaintext_auth sin TLS, usuario sin contraseña
El envío a Gmail falla
SES en modo sandbox y destinatario no verificado; credenciales SMTP incorrectas (hay que usar las de SES, no las claves de AWS)
Error de certificado
El certificado no coincide con el nombre del servidor, o Postfix/Dovecot no se reiniciaron tras emitirlo
Correo recibido en spam
Faltan SPF, DKIM o DMARC, o dominio nuevo sin reputación
Correos duplicados o en bucle
Dominio mal configurado en mydestination
13. Ampliaciones opcionales
• Buzones virtuales y alias.
• Antispam (Rspamd o SpamAssassin) y antivirus (ClamAV).
• fail2ban para proteger SMTP e IMAP.
• Recibir también por SES (reglas de recepción con S3) y comparar con la recepción directa.
• Automatizar el despliegue con CloudFormation, Terraform o un script de user data.
• Registrar el DNS inverso (PTR) de la Elastic IP y estudiar cómo afecta a la reputación.
14. Limpieza de recursos (obligatoria)
Para evitar cargos, al terminar elimina:
1.  La instancia EC2 (terminar) y su volumen.
2.  La Elastic IP (liberar).
3.  El usuario de IAM de las credenciales SMTP y las identidades de SES.
4.  Los registros y la zona de Route 53 que ya no necesites.
5.  El grupo de seguridad y el par de claves.