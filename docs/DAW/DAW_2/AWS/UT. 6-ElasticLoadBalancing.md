---
cicle: CFGS - Desarrollo de aplicaciones web
title: "Introducción a la nube pública"
module number: 
lesson: UD. 6 - Interconexión, balanceo y escalado de infraestruturas  
author: Javier Egea Blasco
year: 25-26  
keywords: DAW, Optativa, AWS
layout: default  
schedule: 96h - 3h/s 
---

![Descripción de la imagen](../AWS/ut6/img-6-1.png){ .sietecinco }

**Resultados de aprendizaje y criterios de evaluacion que se evaluarán en esta unidad.**  

| **Resultados de aprendizaje de la unidad didáctica:** |
||
| **RA. 3:** Diseña y configura redes virtuales y servicios de cómputo en la nube, aplicando buenas prácticas de seguridad, estrategias de balanceo de carga, escalado automático y aprovechando tecnologías serverless, contenedores y máquinas virtuales según casos de uso específicos.|

|**Criterios de evaluación de la unidad didáctica:**|
|-|
|**d)** Se ha realizado la selección de servicios de computación adecuados según casos de uso.|
|**e)** Se ha llevado a cabo la configuración y gestión de balanceo de carga y escalado automático.|

## 1 - Interconexiones de redes, peer connection (peering) y transit gateway

### 1.1 Introducción

- En los entornos de computación en la nube, resulta habitual la necesidad de conectar distintas nubes privadas virtuales (VPC) entre sí o con redes locales.
- AWS ofrece varios mecanismos para lograr esta interconexión, entre los cuales destacan **VPC Peering y Transit Gateway**.
- Ambos servicios cumplen el mismo propósito general (permitir la comunicación entre redes), pero lo hacen a través de enfoques distintos, lo que determina su conveniencia según el tamaño y la complejidad de la infraestructura.

!!! note "VPC Peering"
    - Establece una **conexión directa punto a punto** entre dos VPC, permitiendo que los recursos de ambas se comuniquen mediante direcciones IP privadas.
    - Este método es especialmente útil en entornos pequeños o cuando se requiere una integración sencilla entre dos VPC.  

!!! note "Transit Gateway"
    - Actúa como un concentrador central (hub) que interconecta varias VPC y redes locales (on-premises) a través de un único punto de enlace.
    -  Esta arquitectura simplifica enormemente la gestión de redes complejas, ya que permite establecer una topología de tipo hub-and-spoke, donde todas las conexiones pasan por el mismo punto central.
    - Gracias a ello, Transit Gateway ofrece mayor escalabilidad, flexibilidad y control administrativo, siendo la opción más adecuada para organizaciones que gestionan múltiples entornos en AWS.

!!! success "Resumen"

    |¿Cuándo utilizar VPC Peering?|**¿Cuándo utilizar VPC Peering?**|
    |-|-|
    |- Se requiere comunicación directa entre dos VPC.|- Se gestiona una red extensa y compleja con múltiples VPC.|
    |- La topología de red es pequeña y sencilla.|- Es necesario conectar redes locales y otros servicios de AWS.|
    |- El coste es un factor determinante.|- Se desea centralizar la administración de la red.|
    |- No se requiere una topología compleja ni interconexión transitiva.|- Se priorizan la escalabilidad y la flexibilidad en la arquitectura.|

### 1.2 Peer connection

Para familiarizarnos con el peering en AWS, usaremos el siguiente escenario:

![img](../AWS/ut6/peering2.png){ .cien }

#### 1.2.1 Crear los elementos básicos

En un primer momento crearemos:

1. Las 2 VPC (us-east-1 (N. Virginia) y us.east-2 (Oregon)). 
1. Las subredes (públicas) y sus respectivas tablas de enrutamiento.
1. Las instancias EC2 y sus grupos de seguridad para posibilitar pings y conexiones SSH.

#### 1.2.2 Realizar el peering entre VPC's

Una vez creada la infraestructura (VPC + subred + EC2 + IGW) iniciaremos las interconección desde la región us-east-1 (N. Virginia).

- Desde el menú VPC buscamos **Interconexiones**.
  ![img](../AWS/ut6/peering3.png){ .lefttrescero .marco .margintop10 .marginbottom20}

- En este caso, crearemos la conexión desde la región **us-east-1 / Norte de Virginia**.
  ![img](../AWS/ut6/peering4.png){ .cien .marco .margintop10 .marginbottom20}

- Para completar **la solicitud de conexión** necesitaremos la id de la VPC de la región **us-west-2 / Oregón**
  ![img](../AWS/ut6/peering6.png){ .cien .marco .margintop10 .marginbottom20}

- Petición de conexión creada, pendiente de aceptación.  
  ![img](../AWS/ut6/peering5.png){ .cien .marco .margintop10 .marginbottom20 }

- Hasta que la otra VPC no acepte la conexión, el estado de la misma será "pendiente".
  ![img](../AWS/ut6/peering7.png){ .cien  .marco .margintop10 .marginbottom20 }
  
- En la otra región aceptamos (o rechazamos la petición).
  ![img](../AWS/ut6/peering8.png){ .cien .marco .margintop10 .marginbottom20 }
  ![img](../AWS/ut6/peering9.png){ .leftsietecinco .marco .margintop10 .marginbottom20 }

#### 1.2.3 Configuración de la interconexión

- Para evitar problemas con la resolución de nombres en el servicio de interconexión, en Interconexiones → DNS, habilitaremos la opción de resolver el dns.
  ![img](../AWS/ut6/peering11.png){ .cien .marco .margintop10 .marginbottom20  }
  ![img](../AWS/ut6/peering12.png){ .cien .marco .margintop10 .marginbottom20 }

- Si no deja hacerlo, iremos a la VPC receptora y comprobaremos la configuración de DNS.
  ![img](../AWS/ut6/peering13.png){ .leftochocinco .marco .margintop10 .marginbottom20 }

#### 1.2.4 Configuración de la tablas de enrutamiento

- De la misma manera que para una puerta de enlace de internet (IGW) añadiremos una ruta a las IP's de las VPC's, tanto en la VPC Norte de Virginia como en la VPC Oregón (acordaros de asociar explícitamente la subred a la tabla de enrutamiento).

- **VPC Oregón**
  ![img](../AWS/ut6/peering14.png){ .cien .marco .margintop10 .marginbottom20 }

- **VPC Norte de Virginia**
  ![img](../AWS/ut6/peering15.png){ .cien .marco .margintop10 .marginbottom20 }

#### 1.2.5 Configuración de los grupos de seguridad de las instancias

- **EC2 Oregón**
  ![img](../AWS/ut6/peering16.png){ .cien .marco .margintop10 .marginbottom20 }

- **EC2 Norte de Virginia**
  ![img](../AWS/ut6/peering17.png){ .cien .marco .margintop10 .marginbottom20 }

#### 1.2.6 - Pruebas de conexión

- ping de EC2 Norte de Virginia hacia Oregon  
  ![img](../AWS/ut6/peering18.png){ .leftsietecinco .margintop10 .marginbottom20  }

- ping de EC2 Oregon hacia Norte de Virginia  
  ![img](../AWS/ut6/peering19.png){ .leftsietecinco .margintop10 .marginbottom20   }

### 1.3 Transit Gateway

- Un AWS Transit Gateway (TGW) es un servicio de red de Amazon Web Services diseñado para interconectar de forma centralizada múltiples VPC, conexiones VPN, Direct Connect y redes on-premise dentro de **una misma región**.
- Actúa como **un router regional** de alto rendimiento, simplificando arquitecturas complejas y reduciendo la necesidad de crear múltiples VPC Peering.

#### 1.3.1 Escenario

- Para familiarizarnos con el Transit gateway de AWS, usaremos el siguiente escenario:  
  ![img](../AWS/ut6/TGW1.png){ .sietecinco }

#### 1.3.2 Creación del transit gateway

- Una vez implementada la arquitectura de red, pasaremos a crear y configurar el Transit gateway.  
  ![img](../AWS/ut6/TGW2.png){ .marco .cien .margintop10 .marginbottom20 }
  ![img](../AWS/ut6/TGW3.png){ .marco .cien  .marginbottom20 }

- Nos esperaremos a que su estado pase de **pending** a **available**.
  ![img](../AWS/ut6/TGW4.png){ .marco .cien .margintop10  }

#### 1.3.3 Conexiones del transit gateway

- Como tenemos 3 VPC's necesitaremos crear 3 conexiones.
  ![img](../AWS/ut6/TGW5.png){ .marco .cien .margintop10 .marginbottom20  }

- Repetiremos este paso para las otras 2 VPC's.  
  ![img](../AWS/ut6/TGW6.png){ .marco .cien .margintop10 .marginbottom20  }

- Resultado final con las 3 conexiones creadas.  
  ![img](../AWS/ut6/TGW7.png){ .marco .cien .margintop10 .marginbottom20  }

#### 1.3.4 Modificar las tablas de enrutamiento de las VPC's

- Podemos ver que AWS ha creado una tabla de enrutamiento para el TGW pero, no es aquí donde configuraremos las nuevas rutas sino en la tabla de enrutamiento de cada VPC.
  ![img](../AWS/ut6/TGW8.png){ .marco .cien .margintop10 .marginbottom20 }

- Tabla de enrutamiento de la VPC-1 (no es necesario ser tan restrictivo con las rutas ya que la propia conexión del TGW se ha creado para una VPC y una subred concreta).
  ![img](../AWS/ut6/TGW9.png){ .marco .cien .margintop10}

#### 1.3.5 Pruebas de conexión

- No conectamos a la instancia 1 (por consola o por SSH) y vemos al hacer ping, que hay comunicacion entre instancias a pesar de encontrarse en VPC's distintas (dentro de una misma región).
  ![img](../AWS/ut6/TGW10.png){ .sietecinco .margintop10 .marginbottom20  }

#### 1.3.6 Pruebas adicionales

!!! question "Propargarse a otra instancia y comprobar si esa instancia tiene conexión a internet"
    ¿Qué soluciones podriamos aplicar para que las instancias de la VPC-2 y VPC-3 tengan conexión a internet?

### 1.4 Tarea RA3-CEd

- Montar el siguiente escenario:
  ![img](../AWS/ut6/RA3-CEd.png){ .cien .margintop10 .marginbottom20 }

- Se trabajará en 2 regiones distintas (us-east-1 / N-Virginia y us-west-2 / Oregón).

- En cada región estarán ubicadas dos VPCs con sus correspondientes subredes interconectadas por un Transit Gateway.

- Para interconectar las regiones usaremos un peer connection pero no desde **Interconexiones** sino desde **Conexiones de gateway de tránsito**.
  ![img](../AWS/ut6/TGW11.png){ .marco .lefttrescinco .margintop10 .marginbottom20  }

- Rellenaremos los campos con los datos de nuestros **transit gateways**.
  ![img](../AWS/ut6/TGW12.png){ .marco .cien .margintop10 .marginbottom20  }

- Para que el tráfico entre regiones sea funcional deberemos crear **rutas estáticas** en la tabla de enrutamiento del **gateway de tránsito**.
  ![img](../AWS/ut6/TGW13.png){ .marco .cien .margintop10 .marginbottom20  }

- Introducimos tantas rutas como VPCs queremos interconectar. Repetiremos la configuración en ambas regiones.
  ![img](../AWS/ut6/TGW14.png){ .marco .cien .margintop10 .marginbottom20  }

- Como es habitual, también tendremos que configurar las rutas en las tablas de enrutamiento de las VPCs.
  ![img](../AWS/ut6/TGW15.png){ .marco .cien .margintop10 .marginbottom20  }

!!! warning "Entrega de la tarea"
    - **Realizar capturas de pantalla de los momentos clave de la realización de la tarea**.
    - Comentar las captura de pantalla explicando el trabajo realizado para llegar a ese punto y el resultado obtenido.
    - Guardar el documento con RA3-CEc-NombreApellidos y subirlo a la tarea correspondiente de Aules.
    - A partir de momento de apertura de la tarea, dispondréis de **2 semanas** para subir vuestros trabajos.
    - Pasado ese tiempo la tarea se cerrará y ya no será posible subir vuestras respuestas.

    !!! note "Capturas de pantalla mínimas a adjuntar"
        - Conectarse a la instancia 1 y realizar capturas de pings al resto de instancias (1 captura + 3 pings). 
        - Realizar capturas de la propagación y pings con éxito a todas las instancias del escenario (3 capturas de 3 pings cada una).

## 2 - Equilibrado y escalado de infraestructuras

### 2.1 Introducción

- En entornos de computación en la nube, el equilibrio de carga y el escalado automático son dos componentes esenciales para garantizar la disponibilidad, el rendimiento y la eficiencia de las aplicaciones y servicios. .

    1. **Elastic Load Balancing (ELB)**: Distribuye automáticamente el tráfico entrante entre múltiples instancias de Amazon EC2, contenedores y direcciones IP en una o más zonas de disponibilidad. Esto asegura que ninguna instancia se sobrecargue y que las aplicaciones permanezcan disponibles incluso si una o más instancias fallan.

    1. **Auto Scaling**: Permite ajustar automáticamente la capacidad de las instancias EC2 en función de las condiciones definidas por el usuario. Esto significa que se pueden añadir o eliminar instancias según la demanda del tráfico, lo que ayuda a mantener el rendimiento óptimo y a controlar los costos operativos.

- La combinación de ambos permite crear arquitecturas altamente disponibles, resilientes, rentables y tolerantes a fallos, asegurando que la infraestructura responda adecuadamente a fluctuaciones del tráfico sin intervención manual.

### 2.2 Elastic Load Balancing (ELB)

- Elastic Load Balancing (ELB) es un servicio de AWS que distribuye automáticamente el tráfico entrante entre múltiples instancias de Amazon EC2, contenedores y direcciones IP en una o más zonas de disponibilidad.

- ELB ayuda a mejorar la disponibilidad y la tolerancia a fallos de las aplicaciones al garantizar que el tráfico se dirija solo a las instancias saludables.

- Dentro de ELB existen cuatro tipos de balanceadores, cada uno orientado a distintos casos de uso:

| Tipo de balanceador                 | Capa OSI | Casos de uso principales                                                               |
| | | |
| **Application Load Balancer (ALB)** | Capa 7   | Aplicaciones web HTTP/HTTPS, microservicios, routing basado en URLs o cabeceras        |
| **Network Load Balancer (NLB)**     | Capa 4   | Tráfico TCP/UDP de alto rendimiento, baja latencia, millones de conexiones por segundo |
| **Gateway Load Balancer (GWLB)**    | Capa 3   | Integración con firewalls, IDS/IPS y appliances de red                                 |
| **Classic Load Balancer (CLB)**     | Capa 4/7 | Versión heredada; solo recomendado para aplicaciones antiguas                          |

#### 2.2.1 Escenario propuesto

![img](../AWS/ut6/elb0.png){ .sietezero }

- Antes de implementar el balanceador de carga, implementaremos la infraestructura base.
- Para ello contamos con los siguientes elementos:

    1. VPC denominada VPC-ELB
        - Rango de direcciones (CIDR): 172.31.0.0/16

    1. Subred pública en la zona de disponibilidad “a”.
        - Nombre: SubRed-ELB-AZ-a.
        - Rango de direcciones (CIDR): 172.31.1.0/24
    1. Subred pública en la zona de disponibilidad “c”.
        - Nombre: SubRed-ELB-AZ-c.
        - Rango de direcciones (CIDR): 172.31.2.0/24.
    1. Instancias EC2 disponibles para el balanceo.
        - HelloWorld
        - HelloParadise
        - Ambas instancias:
            - Se encuentran en zonas de disponibilidad distintas (una en a y otra en c).
            - Disponen de IP pública para permitir el acceso externo.

#### 2.2.2 Instancias EC2

A diferencia de las otras prácticas donde solo lanzabamos las instancias sin hacer nada con ellas, en esta instalaremos un servidor web y un archivo index.html para comprobar el correcto funcionamiento del equilibrador de carga.

!!! note "Paso 1 - Detalles avanzados"
    - Durante el lanzado de la instancia EC2 buscar el apartado **Detalles avanzados**.
    ![img](../AWS/ut6/elb1.png){ .cien .marco .margintop10}

!!! note "Paso 2 - Datos de usuario"
    - Al final del apartado **Detalles avanzados** encontraremos el campo **Datos de usuario**.
    ![img](../AWS/ut6/elb2.png){ .cien .marco .margintop10 .marginbottom20}

    - Dentro del campo **Datos de usuario** pondremos un script que se ejecutará al lanzar la instancia.
    - Adaptar el script para cada instancia, cambiando **Instancia 1** por **Instancia 2** y **Hola mundo** por **Hola paraíso**.  
    ```bash
    #!/bin/bash
    yum update -y
    yum install httpd -y
    systemctl enable --now httpd

    sudo tee /var/www/html/index.html > /dev/null <<EOF
    <!DOCTYPE html>
    <html lang="es">
    <head>
    <meta charset="UTF-8">
    <title>Instancia 1</title>
    <style>
    body {
        font-family: Arial;
        background: #283048;
        background: linear-gradient(135deg,#283048,#859398);
        color: white;
        text-align: center;
        padding-top: 80px;
    }
    .card {
        background: rgba(255,255,255,0.12);
        border-radius: 16px;
        padding: 30px;
        display: inline-block;
    }
    </style>
    </head>
    <body>
    <div class="card">
        <h1>¡Hola mundo!</h1>
        <p>Instancia 1</p>
        <p>Hora: <b id="hora"></b></p>
    </div>

    <script>
    const ahora = new Date();
    const hora = String(ahora.getHours()).padStart(2,'0') + ':' +
                 String(ahora.getMinutes()).padStart(2,'0') + ':' +
                 String(ahora.getSeconds()).padStart(2,'0');

    document.getElementById("hora").innerHTML = "<b>" + hora + "</b>";
    </script>

    </body>
    </html>
    EOF
    ```

#### 2.2.3 Creación del balanceador de carga

!!! tip "1. Desde EC2 accedemos a `Balanceadores de carga`"
    ![img](../AWS/ut6/elb3.png){ .cien .marco .margintop10 .marginbottom20 }
  
    - Seleccionamos **Balanceador de carga de aplicaciones**  
    ![img](../AWS/ut6/elb20.png){ .cien .marco .margintop10 .marginbottom20 }

    - **Configuramos los parámetros principales:**
        1. Nombre LB-Instancias
        1. Expuesto a internet
        1. IP tipo: IPv4
      ![img](../AWS/ut6/elb4.png){ .cien .marco .margintop10 .marginbottom20 }

    - **Mapeo de red.**
        1. VPC: VPC-ELB
        1. Seleccionamos SubRed-ELB-AZ-a y SubRed-ELB-AZ-c es decir, las subredes donde se encuentran nuestras instancias.  
      ![img](../AWS/ut6/elb5.png){ .cien .marco .margintop10 }

!!! tip "2. Grupos de seguridad"
    - Creamos un grupo de seguridad para el balanceador de carga y definimos una regla que permita el tráfico HTTP (80) desde cualquier origen.
    ![img](../AWS/ut6/elb6.png){ .cien .marco .margintop10  .marginbottom20}
    ![img](../AWS/ut6/elb7.png){ .cien .marco   .marginbottom20}
    ![img](../AWS/ut6/elb8.png){ .cien .marco  }

!!! tip "3. Agentes de escucha y direccionamiento"
    - En este apartado configuraremos los puertos sobre los cuales el equilibrador de carga aceptará las conexiones entrantes y determinará a qué instancias se redirigirán las consultas.
        1. Protocolo: HTTP / 80
        1. Acción predeterminada: Reenviar el tráfico al grupo de destino (conjunto de instancias que recibirán las peticiones).  
        1. Si todavía no disponemos de ningún grupo de destino creado, seleccionamos la opción **Agregar grupo de destino** y luego **Cree un grupo de destino** y lo configuramos antes de continuar.  
        ![img](../AWS/ut6/elb9.png){ .cien .marco .margintop10 .marginbottom20 }
        ![img](../AWS/ut6/elb10.png){ .cien .marco .marginbottom20}

    - Crear grupo de destino.  
    ![img](../AWS/ut6/elb11.png){ .cien .marco .margintop10  .marginbottom20}
    ![img](../AWS/ut6/elb12.png){ .cien .marco .marginbottom20}

    - Revisamos los datos y creamos el grupo de destino
    ![img](../AWS/ut6/elb13.png){ .cien .marco .margintop10 .marginbottom20}

    - Finalizamos la creación del equilibrador de carga
    ![img](../AWS/ut6/elb14.png){ .cien .marco .margintop10 .marginbottom20 }
    ![img](../AWS/ut6/elb15.png){ .cien .marco  }

#### 2.2.4 Editar los atributos del equilibrador de carga

![img](../AWS/ut6/elb16.png){ .cien .marco .margintop10 .marginbottom20 }

- Una vez creado el equilibrador de carga, revisaremos y ajustaremos sus atributos para optimizar su funcionamiento.
- Estos atributos determinarán el comportamiento del equilibrador de carga y la forma en que gestiona las peticiones de los usuarios.
- Dentro de este apartado se pueden ajustar, entre otros, los siguientes parámetros:
  
    !!! note "Tiempo de inactividad de conexión"
        - **El tiempo de espera de la conexión inactiva** es el período de tiempo que una conexión de cliente o de destino existente puede permanecer inactiva, sin que se envíen ni reciban datos, antes de que el equilibrador de carga cierre la conexión.

    !!! note "Duración del valor keepalive del cliente HTTP"
        - **La duración del valor keepalive del cliente HTTP** es el tiempo máximo durante el que un Equilibrador de carga de aplicación mantiene una conexión HTTP persistente con un cliente.
        - Una vez transcurrido el tiempo del valor keepalive del cliente HTTP configurado, el Equilibrador de carga de aplicación acepta una solicitud más y, a continuación, devuelve una respuesta que cierra la conexión sin problemas.

    !!! note "Protección contra eliminación"
        - Para evitar que el equilibrador de carga se elimine por error, puede habilitar la protección contra eliminación.
        - De forma predeterminada, la protección contra eliminación del equilibrador de carga está deshabilitada.

    !!! note "Modo de mitigación de desincronización"
        - **El modo de mitigación de desincronización** protege a la aplicación de problemas causados por desincronización HTTP.
        - El equilibrador de carga clasifica cada solicitud en función de su nivel de amenaza, permite solicitudes seguras y, además, mitiga el riesgo según lo especificado en el modo de mitigación que determine.

    !!! note "Conservación del encabezado del host"  
        - Cuando habilita el atributo **Conservar encabezado de host**, el Equilibrador de carga de aplicación conserva el encabezado Host de la solicitud HTTP y la envía a los destinos sin ninguna modificación.
        - Si el Equilibrador de carga de aplicación recibe varios encabezados Host, los conserva todos. Las reglas de oyente se aplican solo al primer encabezado Host recibido.

#### 2.2.5 Comprobación del funcionamiento del equilibrador de carga

!!! tip "Acceso al equilibrador de carga"
    - A diferencia de las instancias, el acceso al equilibrador de carga solo se puede realizar a través de su DNS.  
    !!! note "Nota"  
        - Las instancias tienen IP pública, así pues, es posible acceder a ellas por su IP pública.
        - Ese acceso se realiza directamente a la instancia y no a través del balanceador decarga (opción **Nombre de DNS**).
        ![img](../AWS/ut6/elb17.png){ .cien .marco .margintop10 }

!!! tip "Prueba de equilibrado"
    - Si actualizamos repetidamente el navegador para acceder al recurso, observaremos que, en función del balanceo y de la latencia, la respuesta irá alternando entre una instancia y la otra.
    ![img](../AWS/ut6/elb18.png){ .ochozero .margintop10 .marginbottom20 }
    ![img](../AWS/ut6/elb19.png){ .ochozero }

### 2.3 Tarea RA3-CEe

#### 2.3.1 Trabajos a realizar

- Recrear el escenario anterior.

#### 2.3.2 Entrega de la tarea

!!! warning "Entrega de la tarea"
    - **Realizar capturas de pantalla de los momentos clave de la realización de la tarea**.
    - Comentar las captura de pantalla explicando el trabajo realizado para llegar a ese punto y el resultado obtenido.
    - Guardar el documento con RA3-CEe-NombreApellidos y subirlo a la tarea correspondiente de Aules.
    - A partir de momento de apertura de la tarea, dispondréis de **2 semanas** para subir vuestros trabajos.
    - Pasado ese tiempo la tarea se cerrará y ya no será posible subir vuestras respuestas.

    !!! note "Capturas de pantalla mínimas a adjuntar"
        - Estado del balanceador de carga.        
        - Realizar capturas de cada instancia entrando por su IP.  
        - Realizar capturas de cada instancia entrando por el ELB.

### 2.4 Auto Scaling

- Auto Scaling permite adaptar la capacidad de cómputo de la infraestructura a la demanda real del sistema.  

- AWS ofrece dos enfoques principales:

| Tipo                 |Descripción  |
| - | |
| **EC2 Auto Scaling** | Escalado automático exclusivo de instancias EC2 mediante Auto Scaling Groups (ASG)        |
| **AWS Auto Scaling** | Escalado automático de múltiples recursos además de EC2, como DynamoDB, Aurora, ECS, etc. (Recursos no disponibles con LabRole).**|

#### 2.4.1 Escalado automático de instancias EC2 (EC2 ASG)

- El escalado automático de instancias EC2 se gestiona a través de los **Auto Scaling Groups (ASG)**, que permiten definir políticas para añadir o eliminar instancias en función de métricas como la utilización de CPU, el tráfico de red o cualquier otra métrica personalizada.  
- El escalado automático no es exclusivo de las instancias EC2. También se puede aplicar a otros servicios como ECS (Elastic Container Services) y EKS (Elastic Kubernete Service).
- ASG integra diversos servicios como CloudWatch (servivio de monitorización) y también el ELB (Elastic Load Balancing) que acabamos de ver. CloudWatch monitoriza las métricas y, cuando se cumplen las condiciones definidas en las políticas de escalado, ASG ajusta automáticamente el número de instancias EC2 en el grupo. En el caso de que el ASG esté asociado a un ELB, las nuevas instancias se registran automáticamente en el balanceador de carga, asegurando que el tráfico se distribuya adecuadamente entre todas las instancias disponibles.
- En el caso de que una instancia EC2 falle o se vuelva inactiva, ASG puede detectar este estado a través de las comprobaciones de estado (status checks) y reemplazar automáticamente la instancia defectuosa, manteniendo así la capacidad y disponibilidad del grupo según lo definido en la configuración del ASG.

#### 2.4.2 Estrategias de auto escalado

- Las estrategias de auto escalado permiten ajustar automáticamente la cantidad de instancias para mantener la disponibilidad y gestionar la demanda de manera eficiente. El escalado siempre será **horizontal**, lo que significa que el ASG **añade o elimina instancias** en lugar de cambiar el **tamaño de una sola**.

- Dentro del tipo de estrategias encontramos:

    1. **Escalado Dinámico (Dynamic Scaling):**  
    Es la estrategia más común y se basa en la respuesta automática a la demanda real mediante métricas de CloudWatch.  

    1. **Escalado Programado (Scheduled Scaling):**  
    Esta estrategia permite aumentar o disminuir la capacidad basándose en horarios específicos.  

    1. **Escalado Predictivo (Predictive Scaling):**  
    Utiliza modelos de **Machine Learning** para analizar datos históricos y predecir cuándo ocurrirán cambios futuros en la demanda.  

    1. **Escalado Manual:**  
    Consiste en ajustar manualmente el tamaño deseado del grupo de Auto Scaling. 

- Para que estas estrategias funcionen, Auto Scaling utiliza los siguientes elementos:

    1. **Launch Template (Plantilla de Lanzamiento)**:  
    Es el "plano" que define cómo debe ser cada nueva instancia (AMI, tipo de instancia, volúmenes EBS, roles de IAM y scripts de User Data).
    1. **Capacidad Mínima, Máxima y Deseada**:  
    Se definen límites para asegurar que siempre haya un número base de servidores funcionando (mínimo) y que el sistema no exceda un presupuesto determinado (máximo).
    1. **Elasticidad**:  
    Es la capacidad no solo de escalar hacia afuera (scaling out) para añadir recursos, sino también de escalar hacia adentro (scaling in) para eliminar instancias cuando ya no son necesarias y así optimizar costos.
    1. **Health Checks**:  
    Auto Scaling monitorea constantemente el estado de las instancias a través de verificaciones de EC2 (health checks) o del equilibrador de carga (ELB.)

#### 2.4.3 Escenario propuesto

- En este caso solo deberemos definir la VPC, las zonas de disponibilidad y el grupo de seguridad de las EC2. El lanzamiento de las instancias se hará con una plantilla que cargaremos en el ASG.

![img](./ut6/ASG/ASG-1.png){ .sietezero }

#### 2.4.4 Creación de la plantilla de lanzamiento

- Vamos a EC2 → Plantillas de lanzamiento → Crear plantilla de lanzamiento.

    ![img](./ut6/ASG/ASG-3.png){ .cien .marco .marginbottom20}

- Definimos el nombre y la descripción de la plantilla de lanzamiento.

    ![img](./ut6/ASG/ASG-4.png){ .cien .marco .marginbottom20}

- Seleccionamos la AMI que usaremos.

    ![img](./ut6/ASG/ASG-5.png){ .cien .marco .marginbottom20}

- Seleccionamos el tipo de instancia y el par de claves.

    ![img](./ut6/ASG/ASG-6.png){ .cien .marco .marginbottom20}

- Seleccionamos el grupo de seguridad de las instancias que se crearán con el ASG.

    ![img](./ut6/ASG/ASG-7.png){ .cien .marco .marginbottom20}
    ![img](./ut6/ASG/ASG-8.png){ .cien .marco .marginbottom20}

- En detalles avanzados ponemos un script que instalará un servidor web (similar al utilizado en el ELB).

    ![img](./ut6/ASG/ASG-9.png){ .cien .marco .marginbottom20}

- Si todo ha ido bien, tendremos creada nuestra plantilla de lanzamiento.

    ![img](./ut6/ASG/ASG-10.png){ .cien .marco .marginbottom20}

#### 2.4.5 Creación del grupo de escalado automático

- Vamos a grupos de auto scaling.

    ![img](./ut6/ASG/ASG-11.png){ .cien .marco .marginbottom20}

- Damos un nombre a nuestro ASG y seleccionamos la plantilla de lanzamiento.

    ![img](./ut6/ASG/ASG-12.png){ .cien .marco .marginbottom20}

- Elegimos las opciones de lanzamiento.

    ![img](./ut6/ASG/ASG-13.png){ .cien .marco .marginbottom20}

- Integrar en otros servicios: Dejamos todas las opciones por defecto.

    ![img](./ut6/ASG/ASG-14.png){ .cien .marco .marginbottom20}

- Configurar escalamiento y tamaño de grupo:  
Elegimos una capacidad deseada, mínima y máxima de 2, **sin escalamiento automático**.  
En un caso real, será conveniente definir la política de escalamiento.

    ![img](./ut6/ASG/ASG-15.png){ .cien .marco .marginbottom20}

- Añadir notificación: Dejamos en blanco.

    ![img](./ut6/ASG/ASG-16.png){ .cien .marco .marginbottom20}

- Añadir etiquetas: Dejamos en blanco.

    ![img](./ut6/ASG/ASG-17.png){ .cien .marco .marginbottom20 }

- Revisar: Revisamos y creamos el grupo de autoescalado.  

- Si todo ha ido bien, tendremos nuestro primer grupo de autoescalado creado.

    ![img](./ut6/ASG/ASG-18.png){ .cien .marco }

#### 2.4.6 Explorando el grupo de escalado automático

- Vamos a ASG → Administración de instancias veremos que el ASG ha creado 2 instancias. Una en cada zona de disponibilidad.

    ![img](./ut6/ASG/ASG-19.png){ .cien .marco  .marginbottom20}

- En EC2, veremos las 2 instancias creadas por el ASG.

    ![img](./ut6/ASG/ASG-20.png){ .cien .marco .marginbottom20}

- También podemos acceder a ellas.

    ![img](./ut6/ASG/ASG-21.png){ .cien .marco .marginbottom20}

- Si eliminamos una instancia:

    ![img](./ut6/ASG/ASG-22.png){ .cien .marco .marginbottom20}

- Pasado el periodo de carencia, el ASG lanzará un nueva instancia.

    ![img](./ut6/ASG/ASG-23.png){ .cien .marco .marginbottom20}
    ![img](./ut6/ASG/ASG-25.png){ .cien .marco .marginbottom20}
    ![img](./ut6/ASG/ASG-24.png){ .cien .marco .marginbottom20}

#### 2.4.7 - Creación de una AMI a partir de una instancia existente

- Este apartado no tiene que ver directamente con el ASG pero es importante saber cómo crear una **AMI personalizada** a partir de una instancia **EC2 existente**, ya que en muchos casos necesitaremos lanzar instancias con configuraciones específicas.

- Seleccionamos la instancia EC2 que queremos convertir en AMI.

    ![img](./ut6/ASG/ASG-26.png){ .cien .marco .marginbottom20}

- Rellenamos los campos necesarios para la creación de la AMI.

    ![img](./ut6/ASG/ASG-27.png){ .cien .marco .marginbottom20}

- Una vez creada la AMI, podemos verla en el apartado **Imágenes** → **AMIs**.

    ![img](./ut6/ASG/ASG-28.png){ .cien .marco .marginbottom20}

- Si decidimos lanzar una nueva instancia podremos seleccionar la AMI que acabamos de crear. 

    ![img](./ut6/ASG/ASG-29.png){ .cien .marco .marginbottom20}

## Enlaces de interés

Documentación de [AWS](https://docs.aws.amazon.com)  
[Elastic Load Balancing](https://docs.aws.amazon.com/es_es/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)  
[Atributos del Elastic Load Balancing](https://docs.aws.amazon.com/es_es/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html)  
[VPC peering](https://docs.aws.amazon.com/es_es/vpc/latest/peering/what-is-vpc-peering.html)  
[Transit Gateway](https://aws.amazon.com/es/transit-gateway/)  
Grupos de [EC2 autoescalado](https://docs.aws.amazon.com/es_es/autoscaling/ec2/userguide/auto-scaling-groups.html)  
Tutorial de [ASG+ELB](https://docs.aws.amazon.com/es_es/autoscaling/ec2/userguide/tutorial-ec2-auto-scaling-load-balancer.html)  
Documentacion de [AWS autoscaling](https://docs.aws.amazon.com/es_es/autoscaling/)  
