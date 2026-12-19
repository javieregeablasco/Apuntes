---
cicle: CFGS - Desarrollo de aplicaciones web
title: "Introducción a la nube pública"
module number: 
lesson: UD. 7 - Dockers e introducción a Cloud Formation  
author: Javier Egea Blasco  
year: 25-26  
keywords: DAW, Optativa, AWS
layout: default  
schedule: 96h - 3h/s 
---

![Descripción de la imagen](./ut7/docker/dock-25.jpg){ .sietezero }

**Resultados de aprendizaje y criterios de evaluacion que se evaluarán en esta unidad.**  

| **Resultados de aprendizaje de la unidad didáctica:** |
||
| **RA. 4:** Gestiona servicios de almacenamiento y bases de datos en la nube, seleccionando tecnologías adecuadas para casos específicos, y diseña arquitecturas escalables y resilientes utilizando herramientas de monitoreo y optimización para mejorar el rendimiento.|

|**Criterios de evaluación de la unidad didáctica:**|
|-|
|**d)** Se ha diseñado arquitecturas escalables y resilientes basadas en las mejores prácticas.|
|**e)** Se ha hecho uso de herramientas de monitoreo y recomendaciones de optimización.|

## 1 - Docker

### 1.1 Introducción

![Descripción de la imagen](../AWS/ut7/docker/dock-2-3.jpeg){ .original }

- Docker es una plataforma que permite crear, empaquetar y ejecutar aplicaciones dentro de **contenedores**.  
- **Un contenedor** es un entorno aislado que contiene todo lo necesario para ejecutar una aplicación: código, librerías, configuraciones y dependencias.
- El punto de partida es el **Dockerfile**, documento de texto, sobre el cual docker crea un imagen. El contenedor resultante es una imagen en ejecución.  
- El flujo habitual parte de un **Dockerfile** (archivo de texto con instrucciones), a partir del cual Docker construye una **imagen**. Un **contenedor** es una instancia en ejecución de esa imagen.

### 1.2 ¿Cómo Funciona Docker?

- Docker funciona mediante **imágenes**, **contenedores** y **mecanismos de aislamiento a nivel de sistema operativo** gestionados por el motor de ejecución **Docker engine**.

### 1.3 - Conceptos clave de docker

<!-- ![Descripción de la imagen](../AWS/ut7/doc-2.png){ .original } -->
<!-- ![Descripción de la imagen](../AWS/ut7/docker/dock-2-2.jpeg){ .original } -->
![Descripción de la imagen](../AWS/ut7/docker/dock-2-4.jpeg){ .original }

!!! tip "Docker Engine"
    - Docker Engine es el motor de contenedores de Docker.
    - Utiliza funciones del kernel de Linux (**namespaces** para el aislamiento y **cgroups** para limitar recursos) para crear entornos aislados llamados contenedores.

    !!! abstract "Docker Engine está compuesto por:"
        - **Docker Daemon (`dockerd`)**: proceso en segundo plano que construye imágenes, ejecuta y supervisa contenedores, gestiona redes, volúmenes y almacenamiento, y descarga imágenes desde registros (Docker Hub, Amazon ECR, etc.).
        - **API REST**: interfaz por la que los clientes se comunican con el daemon.
        - **Docker CLI (`docker`)**: cliente de línea de comandos que envía órdenes al daemon a través de la API.

!!! tip "Imagen:"  

    - **La imagen** es **una plantilla de solo lectura** que se utiliza para **crear contenedores**. A partir de una misma imagen pueden crearse **múltiples contenedores**.
    - **Las imágenes**, además de tener su sistema de ficheros predefinido, tienen una serie de parámetros predefinidos (comandos, de variables de entorno, etc.) con valores por defecto y que se pueden personalizar en el momento de crear el contenedor.
    - **Una imagen** está formada por **capas** (layers). Al construir **una nueva imagen**, Docker reutiliza las capas de la imagen original y añade **únicamente las capas modificadas**.  
    - **Las imágenes** pueden descargarse desde **registros públicos** (Docker Hub) o **privados** (Amazon ECR, GitHub Container Registry, etc.).
    - **Docker Engine** permite crear nuevas imágenes basándose en imágenes existentes, normalmente mediante un **Dockerfile**.

!!! tip "Contenedor (container):"  
    - Un contenedor es un paquete ejecutable independiente que incluye todo lo necesario para ejecutar una aplicación: código, tiempo de ejecución, herramientas del sistema, librerías y configuración.
    - Los contenedores comparten el kernel del sistema anfitrión, lo que los hace ligeros y eficientes.  
    !!! abstract "Características de un contenedor"
        - Son instancias ejecutables de una imagen.  
        - Pueden ser creados, arrancados, detenidos, reiniciados y eliminados.
        - Cada contenedor Docker posee un identificador único (ID) de 64 caracteres (normalmente se utiliza la versión corta de 12 caracteres).
        - Los comandos de Docker aceptan tanto el ID completo como el reducido.
        - Es posible referirse a un contenedor usando solo los primeros caracteres de su ID, siempre que dicho prefijo sea único.  

!!! tip "Dockerfile:"  
    - **El Dockerfile** es un archivo de texto plano **sin extensión** que contiene instrucciones para construir **una imagen**, incluyendo **la imagen base**, los paquetes necesarios y la configuración del entorno.
    !!! abstract "Ejemplo de Dockerfile"
        ```dockerfile
        # Elige la imagen base
        FROM node:20-alpine

        # Fija el directorio de trabajo dentro del contenedor
        WORKDIR /app

        # Copia los archivos de dependencias
        COPY package*.json ./

        # Instala solo las dependencias de producción
        RUN npm ci --omit=dev

        # Copia el resto del código
        COPY . .

        # Documenta el puerto que usa la aplicación
        EXPOSE 3000

        # Comando que se ejecuta al iniciar el contenedor
        CMD ["node", "server.js"]
        ``` 

!!! tip "Registro (registry):"
    - **Las imágenes Docker se almacenan en registros**, que actúan como repositorios de imágenes de contenedores.
    - [**Docker Hub**](https://hub.docker.com/) es el registro público más conocido, aunque las organizaciones suelen emplear registros privados como **AWS ECR**.  

!!! tip "Contenerización:"
    - El proceso de empaquetar una aplicación y todas sus dependencias en un contenedor se conoce como contenerización.
    - Gracias a ello, los contenedores pueden ejecutarse de forma uniforme en cualquier sistema que disponga de Docker.

!!! tip "Resiliencia y escalabilidad"
    - Los contenedores son ligeros y portátiles, lo que permite **escalar aplicaciones** fácilmente creando múltiples instancias de un mismo contenedor. Para gestionar esas réplicas y repartir la carga se utilizan orquestadores (Docker Compose, Docker Swarm, Kubernetes, Amazon ECS...).
    - Los contenedores pueden reiniciarse automáticamente si fallan, siempre que se configure una **política de reinicio** (`--restart`) o los gestione un orquestador. Esto contribuye a la **resiliencia** de las aplicaciones.

!!! tip "Contenedores efímeros y persistencia de datos"
    - Los contenedores son **efímeros**: los cambios que se realizan en su sistema de ficheros se guardan en una capa de escritura que **se pierde cuando el contenedor se elimina** (`docker rm`). Al detenerlo y volver a arrancarlo, los datos se conservan.
    - Por eso, las aplicaciones en contenedores deberían ser **sin estado (stateless)** y guardar los datos importantes fuera del contenedor.

    !!! abstract "Formas de conseguir persistencia"
        - **Volúmenes (volumes):** almacenamiento gestionado por Docker, independiente del ciclo de vida del contenedor. Es la opción recomendada.
        - **Bind mounts:** montan en el contenedor una carpeta concreta del sistema anfitrión. Útiles en desarrollo.
        - **tmpfs:** almacenamiento en memoria RAM, **no persistente**. Se usa para datos temporales o sensibles.

    !!! example "Ejemplos"
        ```bash
        # Volumen gestionado por Docker
        docker volume create datos
        docker run -d -v datos:/var/lib/mysql mysql:8

        # Bind mount (carpeta del host)
        docker run -d -v /home/usuario/web:/usr/share/nginx/html nginx
        ```
### 1.2 ¿Cómo Funciona Docker?

- Docker funciona mediante **imágenes**, **contenedores** y **mecanismos de aislamiento a nivel de sistema operativo** gestionados por el motor de ejecución **Docker engine**.

### 1.3 - Conceptos clave de docker

<!-- ![Descripción de la imagen](../AWS/ut7/doc-2.png){ .original } -->
![Descripción de la imagen](../AWS/ut7/docker/dock-2-2.jpeg){ .original }

!!! tip "Docker Engine"
    - Docker Engine es el motor de contenedores de Docker.
    - Utiliza funciones del kernel de Linux (**namespaces** para el aislamiento y **cgroups** para limitar recursos) para crear entornos aislados llamados contenedores.

    !!! abstract "Docker Engine está compuesto por:"
        - **Docker Daemon (`dockerd`)**: proceso en segundo plano que construye imágenes, ejecuta y supervisa contenedores, gestiona redes, volúmenes y almacenamiento, y descarga imágenes desde registros (Docker Hub, Amazon ECR, etc.).
        - **API REST**: interfaz por la que los clientes se comunican con el daemon.
        - **Docker CLI (`docker`)**: cliente de línea de comandos que envía órdenes al daemon a través de la API.

!!! tip "Imagen:"  

    - **La imagen** es **una plantilla de solo lectura** que se utiliza para **crear contenedores**. A partir de una misma imagen pueden crearse **múltiples contenedores**.
    - **Las imágenes**, además de tener su sistema de ficheros predefinido, tienen una serie de parámetros predefinidos (comandos, de variables de entorno, etc.) con valores por defecto y que se pueden personalizar en el momento de crear el contenedor.
    - **Una imagen** está formada por **capas** (layers). Al construir **una nueva imagen**, Docker reutiliza las capas de la imagen original y añade **únicamente las capas modificadas**.  
    - **Las imágenes** pueden descargarse desde **registros públicos** (Docker Hub) o **privados** (Amazon ECR, GitHub Container Registry, etc.).
    - **Docker Engine** permite crear nuevas imágenes basándose en imágenes existentes, normalmente mediante un **Dockerfile**.

!!! tip "Contenedor (container):"  
    - Un contenedor es un paquete ejecutable independiente que incluye todo lo necesario para ejecutar una aplicación: código, tiempo de ejecución, herramientas del sistema, librerías y configuración.
    - Los contenedores comparten el kernel del sistema anfitrión, lo que los hace ligeros y eficientes.  
    !!! abstract "Características de un contenedor"
        - Son instancias ejecutables de una imagen.  
        - Pueden ser creados, arrancados, detenidos, reiniciados y eliminados.
        - Cada contenedor Docker posee un identificador único (ID) de 64 caracteres (normalmente se utiliza la versión corta de 12 caracteres).
        - Los comandos de Docker aceptan tanto el ID completo como el reducido.
        - Es posible referirse a un contenedor usando solo los primeros caracteres de su ID, siempre que dicho prefijo sea único.  

!!! tip "Dockerfile:"  
    - **El Dockerfile** es un archivo de texto plano **sin extensión** que contiene instrucciones para construir **una imagen**, incluyendo **la imagen base**, los paquetes necesarios y la configuración del entorno.
    !!! abstract "Ejemplo de Dockerfile"
        ```dockerfile
        # Elige la imagen base
        FROM node:20-alpine

        # Fija el directorio de trabajo dentro del contenedor
        WORKDIR /app

        # Copia los archivos de dependencias
        COPY package*.json ./

        # Instala solo las dependencias de producción
        RUN npm ci --omit=dev

        # Copia el resto del código
        COPY . .

        # Documenta el puerto que usa la aplicación
        EXPOSE 3000

        # Comando que se ejecuta al iniciar el contenedor
        CMD ["node", "server.js"]
        ``` 

!!! tip "Registro (registry):"
    - **Las imágenes Docker se almacenan en registros**, que actúan como repositorios de imágenes de contenedores.
    - [**Docker Hub**](https://hub.docker.com/) es el registro público más conocido, aunque las organizaciones suelen emplear registros privados como **AWS ECR**.  

!!! tip "Contenerización:"
    - El proceso de empaquetar una aplicación y todas sus dependencias en un contenedor se conoce como contenerización.
    - Gracias a ello, los contenedores pueden ejecutarse de forma uniforme en cualquier sistema que disponga de Docker.

!!! tip "Resiliencia y escalabilidad"
    - Los contenedores son ligeros y portátiles, lo que permite **escalar aplicaciones** fácilmente creando múltiples instancias de un mismo contenedor. Para gestionar esas réplicas y repartir la carga se utilizan orquestadores (Docker Compose, Docker Swarm, Kubernetes, Amazon ECS...).
    - Los contenedores pueden reiniciarse automáticamente si fallan, siempre que se configure una **política de reinicio** (`--restart`) o los gestione un orquestador. Esto contribuye a la **resiliencia** de las aplicaciones.

!!! tip "Contenedores efímeros y persistencia de datos"
    - Los contenedores son **efímeros**: los cambios que se realizan en su sistema de ficheros se guardan en una capa de escritura que **se pierde cuando el contenedor se elimina** (`docker rm`). Al detenerlo y volver a arrancarlo, los datos se conservan.
    - Por eso, las aplicaciones en contenedores deberían ser **sin estado (stateless)** y guardar los datos importantes fuera del contenedor.

    !!! abstract "Formas de conseguir persistencia"
        - **Volúmenes (volumes):** almacenamiento gestionado por Docker, independiente del ciclo de vida del contenedor. Es la opción recomendada.
        - **Bind mounts:** montan en el contenedor una carpeta concreta del sistema anfitrión. Útiles en desarrollo.
        - **tmpfs:** almacenamiento en memoria RAM, **no persistente**. Se usa para datos temporales o sensibles.

    !!! example "Ejemplos"
        ```bash
        # Volumen gestionado por Docker
        docker volume create datos
        docker run -d -v datos:/var/lib/mysql mysql:8

        # Bind mount (carpeta del host)
        docker run -d -v /home/usuario/web:/usr/share/nginx/html nginx
        ```

### 1.4 Kubernetes

- Kubernetes es un sistema que gestiona clusters de servidores y se encarga de ejecutar contenedores (normalmente Docker o cualquier imagen compatible con el estándar OCI) de forma:

    1. Distribuida
    1. Resiliente
    1. Escalable
    1. Automatizada

- Fue desarrollado por Google basándose en más de 10 años de experiencia gestionando contenedores internamente (Borg), y actualmente lo mantiene la Cloud Native Computing Foundation (CNCF).  

#### 1.4.1 ¿Para qué sirve Kubernetes?

- Kubernetes ayuda a:

    1. Ejecutar aplicaciones distribuidas en muchos contenedores.
    1. Escalar de forma automática cuando aumenta la carga.
    1. Reiniciar contenedores si fallan.
    1. Distribuir la carga entre múltiples nodos.
    1. Actualizar versiones de la aplicación sin interrupciones (rolling updates).
    1. Programar contenedores en nodos disponibles.
    1. Gestionar redes y almacenamiento persistente para contenedores.

- Es decir, permite ejecutar aplicaciones complejas en producción sin preocuparte de la infraestructura paso a paso.

#### 1.4.2 Conceptos básicos de Kubernetes

Principio fundamental: el usuario declara el **estado deseado** y Kubernetes trabaja continuamente para que el **estado actual** coincida con él.

**Recursos más importantes de un cluster:**

1. **Nodo (Node)**: máquina física o virtual donde se ejecutan los Pods. Hay dos tipos:
    - **Control plane node** (antes *master*): gestiona el cluster (API Server, etcd, Scheduler, Controller Manager).
    - **Worker node**: ejecuta las aplicaciones (kubelet, kube-proxy y container runtime).

1. **Pod**: unidad mínima de despliegue. Contiene uno o varios contenedores que **comparten red (misma IP) y almacenamiento**. Los Pods son **efímeros**: si uno muere, se crea otro con distinta IP.

1. **Deployment**: define cuántas réplicas de un Pod se necesitan, cómo se actualizan (rolling updates) y cómo se mantienen en ejecución. Gestiona los Pods mediante un **ReplicaSet**.

1. **Service**: abstracción de red que da una IP y un nombre DNS estables a un conjunto de Pods y reparte el tráfico entre ellos. Tipos comunes:
    - **ClusterIP**: accesible solo dentro del cluster (por defecto).
    - **NodePort**: abre un puerto en todos los nodos para acceder desde fuera.
    - **LoadBalancer**: crea un balanceador externo en proveedores cloud (por ejemplo, AWS).

1. **Namespace**: organiza y aísla recursos dentro del cluster (útil con varios equipos o proyectos).

1. **Volúmenes**: almacenamiento para los Pods. Algunos (`emptyDir`) se borran con el Pod; para datos persistentes se usan **PersistentVolume (PV)** y **PersistentVolumeClaim (PVC)**.



## **2 - ¿Cómo desplegar contenedores en AWS?**

- Los pasos básicos para desplegar un contenedor en AWS son los siguientes.
- A continuación, los veremos más en detalle.

![img](./ut7/img-7-1.png)

- AWS proporciona varias herramientas para trabajar con contenedores que permiten:
    1. Almacenar imágenes de contenedores.
    1. Orquestar y escalar aplicaciones.
    1. Ejecutar contenedores con o sin gestión directa de servidores, según el servicio utilizado.

- En el caso de **Amazon ECS (Elastic Container Service)**, el proceso general de despliegue es el siguiente:

    !!! tip "Pasos generales para desplegar un contenedor en AWS (ECS)"
        - Crear **la imagen del contenedor** (Dockerfile y docker build).
        - Crear **un repositorio en Amazon ECR**, autenticar Docker, etiquetar y subir la imagen (docker push).
        - Crear **los roles IAM** necesarios (task execution role y, si hace falta, task role) (no disponible en las cuentas de laboratorio).
        - Definir **la Task Definition** (imagen, CPU, memoria, puertos, variables de entorno, logs, roles).
        - Preparar la red (VPC, subredes y grupos de seguridad), si no se usa la VPC por defecto.
        - Crear un **clúster ECS** y elegir el tipo de capacidad (Fargate o EC2).
        - Crear un **servicio ECS**, que lanza y mantiene las tareas, gestiona el escalado y la disponibilidad, y opcionalmente se integra con un balanceador de carga.

### 2.1 Amazon ECR (Elastic Container Registry)

- Amazon ECR es un registro de contenedores donde almacenar las imágenes Docker.  

    !!! tip "Funciones principales:"
        - Almacenar imágenes Docker a nivel empresarial.
        - Integración nativa con ECS, EKS, Lambda y CodePipeline.
        - Control de acceso mediante IAM.
        - Alta disponibilidad y cifrado en reposo.

- ECR es el punto de partida para desplegar contenedores en AWS, ya que las imágenes deben estar accesibles desde los servicios que las ejecutan.

### 2.2 Amazon ECS (Elastic Container Service)

- Amazon ECS es la plataforma de orquestación de contenedores de AWS. Permite ejecutar contenedores Docker en dos modos: **EC2** y **Fargate**.

#### 2.2.1 ECS sobre EC2

- Los contenedores se ejecutan en instancias EC2 administradas (parcial o totalmente) por el usuario.
- El usuario decide el tamaño, tipo y cantidad de máquinas.
- Dependiendo de la opción elegida, puede requerir aplicar parches, gestionar capacidad y asegurar servidores.

#### 2.2.2 ECS con Fargate

- Es un servicio **serverless**: no requiere gestionar máquinas.
- Ejecuta contenedores sin preocuparte por **servidores ni escalado**.
- Pago por uso de cada contenedor.
- Ideal para aplicaciones basadas en microservicios o arquitecturas distribuidas.

### 2.3 - Amazon EKS (Elastic Kubernetes Service)

- Amazon EKS permite desplegar contenedores utilizando Kubernetes, el estándar de facto de orquestación de contenedores.

    1. AWS gestiona el plano de control (control plane).
    1. Los nodos de trabajo pueden ser instancias EC2 (las gestionamos nosostros, o con managed node groups) o Fargate (AWS gestiona la infraestructura).
    1. Es totalmente compatible con imágenes Docker y con cualquier imagen que cumpla el estándar OCI.
    1. Es ideal si se necesita mantener la compatibilidad con Kubernetes o trabajar en un entorno multicloud.

### 2.4 - AWS Lambda

- AWS Lambda permite empaquetar funciones en imágenes Docker de hasta 10 GB.

- Esto ofrece ventajas como:

    1. Usar dependencias complejas no soportadas en Lambda tradicional.
    1. Migrar aplicaciones que ya se ejecutan en contenedores.
    1. Unificar pipelines de CI/CD basados en Docker.
    1. Lambda ejecuta el contenedor como una función serverless, sin servidores.

### 2.5 - AWS App Runner

- AWS App Runner es un servicio de alto nivel para desplegar aplicaciones web y APIs directamente desde:  

    1. Un repositorio de código
    1. Una imagen Docker en ECR

- Es ideal para desarrolladores que quieren centrarse en el código y dejar toda la infraestructura a AWS.

## 3 - ECR

- Cuando se desarrollan aplicaciones con Docker, resulta imprescindible disponer de un repositorio adecuado para almacenar las imágenes generadas.
- **Docker Hub** resulta ser una opción idónea para la distribución de **imágenes públicas** pero, el **código propietario** requiere un entorno privado, seguro y con alta disponibilidad.
- Para este último caso, AWS propone **Amazon Elastic Container Registry (ECR)**.  
- **ECR** es el servicio de registro de contenedores Docker totalmente gestionado por AWS, diseñado para integrarse con otros servicios, como ECS, EKS y Fargate.
- Este servicio asume la gestión de funciones esenciales, entre ellas el análisis de vulnerabilidades, el control de acceso, el cifrado y la aplicación de políticas de ciclo de vida, todo ello accesible a través de una API.

### 3.1 Creación de un repositorio privado ECR

#### 3.1.1 Acceder a ECR

- Primero accederemos al servicio tecleando ECR en la barra de búsqueda.

    ![Descripción de la imagen](../AWS/ut7/ECR-1.png){ .cien .marco }  

#### 3.1.2 - Crear repositorio

- Creamos nuestro repositorio privado. Indicamos la ruta y en configuración de las etiquetas de imagen seleccionamos immutable.

    ![Descripción de la imagen](../AWS/ut7/ECR-2.png){ .cien .marco .marginbottom20}

- Motivos por los cuales se recomienda seleccionar immutable:

    1. Evita sobrescrituras accidentales o malintencionadas.  
    Una vez publicada una imagen con una etiqueta (v1.0.0, latest...), ya no puede ser reemplazada por otra imagen posterior.

    1. Garantiza la trazabilidad de versiones.  
    La inmutabilidad asegura que cada etiqueta corresponde siempre a la misma imagen.

    1. Mejora la seguridad y aporta estabilidad a los despliegues.
    Si las etiquetas cambian su contenido, se pueden generar despliegues impredecibles. La inmutabilidad contribuye a que cada despliegue sea reproducible y consistente.

#### 3.1.3 Descargar una imagen

- Para la práctica, descargaremos **el servidor web nginx**.

- Desde la CLI de AWS hacemos pull sobre la imagen de nginx:

    ![Descripción de la imagen](../AWS/ut7/ECR-3.png){ .leftsietecero }

    !!! note "Nota:"  
        - Si no especificamos ninguna etiqueta, Docker asume automáticamente **latest**. Cualquier versión distinta debe indicarse de forma explícita con el formato **imagen:tag**.  
        - Por ejemplo, si queremos descargar una imagen especifica de `nginx`, simplemente especificaremos la versión o su nombre.
            ```bash
            docker pull nginx:1.25.3
            ```

            ```bash
            docker pull nginx:alpine
            ```

#### 3.1.4 Subir la imagen al repositorio

- Para ello deberemos consultar los comandos de envío en nuestro repositorio → imágenes → ver comandos de envío.  

    ![Descripción de la imagen](../AWS/ut7/ECR-4.png){ .cien .marco }

    ![Descripción de la imagen](../AWS/ut7/ECR-5.png){ .leftochozero .margintop10 .marco .marginbottom20 }

- Copiamos la primera línea de comando. Al ejecutar el comando desde la CLI de la interfaz de AWS, no debemos modificar nada.  

- Al ya disponer de la imagen, tampoco es necesario ejecutar el segundo comando.

    ![Descripción de la imagen](../AWS/ut7/ECR-6.png){ .cien .marginbottom20 }

- Ejecutamos el comando 3 con el que etiquetaremos la imagen que subiremos al repositorio.  
- Cambiaremos el nombre de la imagen así como la versión para poder modificarla.  

    ![Descripción de la imagen](../AWS/ut7/ECR-7.png){ .cien }

    ![Descripción de la imagen](../AWS/ut7/ECR-8.png){ .cien .margintop10 .marginbottom20}

- Finalmente, subimos la imagen (tener en cuenta que hay que cambiar la versión **latest → 1**).

    ![Descripción de la imagen](../AWS/ut7/ECR-9.png){ .cien .marginbottom20}

- Si todo ha ido bien, la imagen aparecerá disponible en nuestro repositorio.

    ![Descripción de la imagen](../AWS/ut7/ECR-10.png){ .cien .marco }  

## 4 - Amazon ECS

### 4.1 Introducción

- Después de crear el repositorio y subir nuestra imagen, deberemos levantar nuestro contenedor.
- En la siguiente infografía se pueden ver los pasos a seguir.

![ecs](./ut7/img-7-2.png)

- **Amazon ECS** (Elastic Container Service) es el servicio de AWS para ejecutar y orquestar contenedores Docker de forma gestionada.

- **ECS** permite desplegar aplicaciones en contenedores y se encarga de tareas como el arranque, la supervisión, el escalado y la recuperación de los contenedores. Con **Fargate** no es necesario administrar servidores y con **EC2** sí se desea administrar las instancias.

- Las aplicaciones se ejecutan dentro de **clústeres**, utilizando **infraestructura EC2** (con mayor control) o **Fargate (modelo serverless)**.

### 4.2 Acceder a ECS

- Nos dirigimos a **ECS**, pero primero deberemos crear **un clúster**.
- En Amazon ECS (Elastic Container Service), **un clúster** es la **agrupación lógica** donde AWS organiza y gestiona **los recursos de cómputo** que van a ejecutar contenedores Docker.

    ![Pantalla inicial de Amazon ECS](../AWS/ut7/ECS-1.png){ .cien .marco }

### 4.3 Crear un clúster

- Creamos nuestro clúster usando la opción **Solo Fargate**, que suele ser la más sencilla y adecuada para la mayoría de los servicios.

    ![Creación de un clúster con Fargate](../AWS/ut7/ECS-2.png){ .cien .marco .marginbottom20 }

- A los pocos instantes tendremos nuestro clúster disponible.

    ![Clúster creado y disponible](../AWS/ut7/ECS-3.png){ .cien .marco .marginbottom20 }

### 4.4 Crear una tarea a partir de una definición de tarea

- Una **tarea (Task)** es una **instancia en ejecución** de una **definición de tarea (Task Definition)**, que actúa como plantilla.

- La definición de tarea especifica:

    1. La imagen del contenedor a ejecutar.
    2. Los recursos asignados (CPU y memoria).
    3. Los puertos, las variables de entorno y otros parámetros (tipo de lanzamiento, roles IAM, configuración de logs, etc.).

- Cuando una tarea se lanza:

    1. Se ejecuta en un **clúster ECS**.
    2. Pone en funcionamiento **uno o varios contenedores** según lo definido.

- Las tareas permiten ejecutar aplicaciones como **microservicios**, **aplicaciones web** o procesos puntuales.

- Una tarea puede lanzarse:

    1. De forma **puntual** (por ejemplo, una tarea batch), o
    2. Ser gestionada por un **servicio ECS**, que se encarga de mantener el número deseado de tareas en ejecución y de escalarlas.

!!! tip "Crear una nueva definición de tarea"

    - Creamos una nueva definición de tarea.

    ![Botón para crear una nueva definición de tarea](../AWS/ut7/ECS-4.png){ .cien .marco .marginbottom20 .margintop10 }

    - Nos desplazamos hacia abajo.

    ![Configuración de la definición de tarea](../AWS/ut7/ECS-5.png){ .cien .marco .marginbottom20 .margintop10 }

    - Seguimos hacia abajo y buscamos la imagen que hemos subido a nuestro repositorio.

    ![Selección de la imagen del contenedor](../AWS/ut7/ECS-6.png){ .cien .marco .margintop10 }

### 4.5 Desplegar un servicio nuevo

- Para que la tarea se mantenga en ejecución, creamos un servicio nuevo.

- Vamos a Clústeres → (nuestro clúster) → Servicios → Crear.

    ![Creación de un servicio en el clúster](../AWS/ut7/ECS-7.png){ .cien .marco .marginbottom20 }

- Seleccionamos la definición de tarea, el número de tareas, la VPC, las subredes y el grupo de seguridad sobre los que se desplegará el servicio, y activamos la **IP pública**.

    ![Configuración de red del servicio](../AWS/ut7/ECS-8.png){ .cien .marco .marginbottom20 }

- Al cabo de varios minutos ya tendremos nuestro servicio desplegado.

    ![Servicio desplegado y en ejecución](../AWS/ut7/ECS-9.png){ .cien .marco }

### 4.6 Comprobación del servicio

- Si vamos a Clústeres → (nuestro clúster) → Tareas → (nuestra tarea) → Redes, veremos la IP pública de la tarea.

- Accedemos desde el navegador con `http://IP_PUBLICA:PUERTO`.

- Esta IP **cambia cada vez que la tarea se reemplaza**.

    ![Pestaña Redes de la tarea con la IP pública](../AWS/ut7/ECS-10.png){ .cien .marco .marginbottom20 }

    ![Aplicación accesible desde el navegador](../AWS/ut7/ECS-11.png){ .cien .marco }

### 4.7 Solución de problemas: grupo de seguridad

- Si el servicio se ha levantado correctamente **pero** no es posible acceder a él, una causa habitual es un **problema de configuración del grupo de seguridad asociado al servicio**.

- Otras causas posibles: la tarea no tiene IP pública, la aplicación escucha en un puerto distinto al configurado o la subred no tiene salida a internet.

!!! tip "Acceder al grupo de seguridad de la tarea"

    ![Acceso al grupo de seguridad desde la tarea](../AWS/ut7/docker/dock-23.png){ .original .marco }

!!! tip "Comprobar que los puertos necesarios para acceder al servicio están abiertos"

    ![Reglas de entrada del grupo de seguridad](../AWS/ut7/docker/dock-24.png){ .original .marco }

### 4.8 Tarea RA4-CEd

!!! warning "Entrega de la tarea"
    - Montar el ejemplo anterior.
    - **Realizar capturas de pantalla de los momentos clave de la realización de la tarea**.
    - Comentar las captura de pantalla explicando el trabajo realizado para llegar a ese punto y el resultado obtenido.
    - Guardar el documento con RA3-CEc-NombreApellidos y subirlo a la tarea correspondiente de Aules.
    - A partir de momento de apertura de la tarea, dispondréis de **2 semanas** para subir vuestros trabajos.
    - Pasado ese tiempo la tarea se cerrará y ya no será posible subir vuestras respuestas.

    !!! note "Capturas de pantalla mínimas a adjuntar"
        - Realizar capturas de la imagen subida al repositorio.
        - Realizar capturas del cluster y del servicio.
        - Realizar capturas del cluster y de la tarea.
        - Realizar capturas de los detalles de la tarea.
        - Realizar capturas del servicio levantado.
        
### 4.9 Creación de una nueva revisión de la definición de tarea

- En este apartado se creará una **nueva revisión de la definición de tarea**, utilizando una versión modificada del contenedor **nginx** empleado anteriormente.

- Para ello, se partirá de un **Dockerfile actualizado**, se generará una nueva imagen del contenedor y se publicará en el repositorio correspondiente.

- A continuación, se registrará una nueva revisión de la Task Definition que referencie dicha imagen, la cual podrá utilizarse para lanzar una nueva tarea o actualizar un servicio existente.

#### 4.9.1 Crear y subir el Dockerfile

- Para crear el Dockerfile usaremos un archivo [index.html](./ut7/docker/index.html) específico que subiremos a la consola de AWS.  

!!! tip "Ejemplo de Dockerfile"
    ```bash
    FROM nginx:latest

    COPY index.html /usr/share/nginx/html
    ```

!!! success "Resultado después de subir el Dockerfile y el index.html a la consola de AWS"

    ![Descripción de la imagen](../AWS/ut7/docker/dock-1.png){ .leftcuatrocero   }

#### 4.9.2 Subir la imagen a ECR

!!! tip "Obtener un token de autenticación"
    - Para ello vamos **ECR → Registro privado → Repositorios → Imágenes → Ver comandos de envío** y ejecutamos la primera linea de comando.

!!! tip "Crear la imagen"
    - Esta vez, si que ejecutaremos la segunda línea de comando ya que, deseamos construir una imagen.  

        ![Descripción de la imagen](../AWS/ut7/docker/dock-2-1.png){ .leftoriginal   }

!!! tip "Etiquetar la imagen y subir la imagen al ECR"
    - Cambiamos la etiqueta de la imagen que hemos creado.

        ![Descripción de la imagen](../AWS/ut7/docker/dock-3.png){ .leftoriginal .marginbottom20  }
    
    - Subimos la imagen creada a nuestro repositorio. 

        ![Descripción de la imagen](../AWS/ut7/docker/dock-4.png){ .original .marginbottom20  }

!!! warning "Nota IMPORTANTE"
    - Es posible que no sea posible subir más de una imagen al repositorio por limitaciones del **labrole**.  
    - Si es el caso y, para seguir con la práctica, **borrar la imagen anterior**.
    - ECR con la nueva imagen subida.  
        ![Descripción de la imagen](../AWS/ut7/docker/dock-4-1.png){ .cien .marco .margintop10}

#### 4.9.2 Crear una revisión de nuestra tarea

- Accedemos a ECS → Definiciones de tareas y creamos una nueva revisión de nuestra definición de tarea.

- En ECS, cualquier modificación de una definición genera automáticamente una nueva revisión.

- El servicio no se ve afectado hasta que se actualiza para utilizar dicha revisión.

- Una vez actualizamos el servicio, ECS reemplaza progresivamente las tareas que usan la revisión anterior por las nuevas, según la estrategia de despliegue configurada.

    ![Descripción de la imagen](../AWS/ut7/docker/dock-5.png){ .cien .marco .marginbottom20 }

- Una vez hemos pinchado en el enlace, revisamos que las opciones son las correctas:  

    1. Tipo de infraestructura (Fargate)

        ![Descripción de la imagen](../AWS/ut7/docker/dock-6.png){ .cien .marco .marginbottom20 }

    1. Imagen utilizada para la revisión  

        ![Descripción de la imagen](../AWS/ut7/docker/dock-7.png){ .cien .marco .marginbottom20 }

    1. Revisión creada

        ![Descripción de la imagen](../AWS/ut7/docker/dock-8.png){ .cien .marco }

#### 4.9.3 Actualizar el servicio

- Actualizaremos el servicio para que use la nueva revisión de nuestra tarea.

    ![Descripción de la imagen](../AWS/ut7/docker/dock-9.png){ .cien .marco  .marginbottom20 }

- Seleccionamos la nueva definición de tarea.

    ![Descripción de la imagen](../AWS/ut7/docker/dock-10.png){ .cien .marco .marginbottom20   }

#### 4.9.4 Comprobar el estado de las tareas

- Si vamos a **cluster → Tareas** veremos como la nueva tarea se va creando y una vez levantada, la anterior tarea se detiene.

    ![Descripción de la imagen](../AWS/ut7/docker/dock-11.png){ .cien .marco .marginbottom20   }
    ![Descripción de la imagen](../AWS/ut7/docker/dock-12.png){ .cien .marco .marginbottom20  }
    ![Descripción de la imagen](../AWS/ut7/docker/dock-13.png){ .cien .marco   }  

#### 4.9.5 Estado del servicio

- Una vez que el servicion está levantado, vamos **Redes**, recuperamos la IP del contenedor y comprobamos el resultado.  

    ![Descripción de la imagen](../AWS/ut7/docker/dock-14.png){ .cien .marco .marginbottom20  }

    ![Descripción de la imagen](../AWS/ut7/docker/dock-15.png){ .cien   }

#### 4.9.6 Registros del contenedor

- En la pestaña **Registros** podremos supervisar todo el tráfico de red desde y hacia nuestro contenedor.

    ![Descripción de la imagen](../AWS/ut7/docker/dock-16.png){ .original .cien .marco}

#### 4.9.7 Pilas

- Como podemos ver el despliegue del servicio ha generado una **pila (stack)** que veremos en el siguiente capítulo.

- Una pila de **CloudFormation** es una unidad lógica de despliegue que agrupa un conjunto de recursos de AWS (EC2, VPC, subredes, IAM, RDS, etc.) que se crean, actualizan y eliminan conjuntamente a partir de **una plantilla (template)** de CloudFormation.

- Dicho de otra manera: una pila es **la instanciación de una plantilla de CloudFormation**.

    ![Descripción de la imagen](../AWS/ut7/docker/dock-17.png){ .original .marco .marginbottom20  }

- Si eliminamos la pila, **eliminaremos el servicio**.

    ![Descripción de la imagen](../AWS/ut7/docker/dock-18.png){ .original .marco .marginbottom20 }

- El archivo de la plantilla con la que se ha creado la pila, puede cargarse y descargarse y tiene 2 formatos: **YAML o JSON**

    ![Descripción de la imagen](../AWS/ut7/docker/dock-19.png){ .original .marco .marginbottom20 }

- JSON

    ![Descripción de la imagen](../AWS/ut7/docker/dock-20.png){ .original .marco .marginbottom20 }

- YAML

    ![Descripción de la imagen](../AWS/ut7/docker/dock-21.png){ .original .marco .marginbottom20 }

- También se puede crear una plantilla nueva o modificar una existente con **Infraestructure Composer**

    ![Descripción de la imagen](../AWS/ut7/docker/dock-21-1.png){ .original .marco  }

## 5 - AWS CloudFormation

- **CloudFormation** es un servicio de AWS que permite definir, desplegar y administrar infraestructuras en la nube mediante el enfoque de **Infraestructura como Código (IaC)**.
- A través de este servicio es posible automatizar la creación y gestión de recursos de AWS utilizando **plantillas**.

### 5.1 Como usar CloudFormation

- Para trabajar con CloudFormation es necesario comprender tres conceptos clave:

!!! tip "Plantilla (Template):"
    - Es un archivo en formato **JSON** o **YAML** en el que se describen los recursos de AWS que se desean crear, así como sus propiedades, configuraciones y relaciones.

!!! tip "Stack (Pila):"
    - Es la unidad básica de gestión en CloudFormation.
    - A partir de la plantilla, el servicio crea un Stack que agrupa todos los recursos definidos en ella.
    - Al eliminar un Stack, CloudFormation elimina automáticamente todos los recursos asociados, salvo que se haya indicado explícitamente una política de retención.

!!! tip "Servicio CloudFormation:"
    - Es el encargado de interpretar la plantilla, analizar las dependencias entre los distintos recursos y realizar las llamadas necesarias a las APIs de AWS para crear, actualizar o eliminar la infraestructura de forma ordenada y controlada.

### 5.2 Secciones de una plantilla

- Una plantilla de CloudFormation está compuesta por secciones bien diferenciadas.
- Cada una de ellas cumple una función específica dentro del proceso de definición y despliegue de la infraestructura como código (IaC).

!!! tip"Resources"  
    - **Es la sección obligatoria de la plantilla**.
    - En ella se definen todos los recursos de AWS que se van a crear, modificar o eliminar durante el despliegue del stack.
Cada recurso se identifica mediante un nombre lógico y especifica su tipo (Type) y sus propiedades (Properties).

!!! tip "Parameters"
    - Permite definir valores de entrada que el usuario puede proporcionar en el momento de **crear o actualizar el stack**.
    - Los parámetros facilitan la reutilización y flexibilidad de la plantilla, ya que permiten personalizar aspectos como tipos de instancia, rangos de direcciones IP, nombres de recursos o claves SSH sin modificar **el código de la plantilla**.

!!! tip "Outputs"
    - Se utiliza para declarar valores de salida que CloudFormation muestra una vez finalizado el despliegue.
    - Estos valores pueden ser, por ejemplo, la dirección IP pública de una instancia o el ID de una VPC.

!!! tip "Mappings"
    - Contiene tablas de correspondencia estáticas que permiten asociar valores según determinadas claves, como regiones, entornos o tipos de instancia.

!!! tip "Metadata"
    - Proporciona información adicional sobre la plantilla.

!!! tip "Rules"
    - Permite definir **reglas de validación** sobre los parámetros introducidos por el usuario.
    - Estas reglas se evalúan antes de crear o actualizar el stack y permiten asegurar que los valores proporcionados cumplen determinadas condiciones lógicas, evitando errores de configuración.

!!! tip "Conditions"
    - Se utiliza para definir condiciones lógicas que determinan si ciertos recursos o propiedades deben crearse o aplicarse.
    - Gracias a esta sección, una misma plantilla puede adaptarse a distintos escenarios, como entornos de desarrollo y producción, sin duplicar código.

!!! tip "Transform"
    - Permite declarar macros o transformaciones que CloudFormation debe aplicar antes de procesar la plantilla.

!!! tip "Versión del formato"
    - Indica la versión del formato de la plantilla, normalmente mediante la clave AWSTemplateFormatVersion.
    - Aunque actualmente existe **una única versión válida**, su inclusión es recomendable por motivos de compatibilidad y claridad.

!!! tip "Description"
    - Es un campo textual opcional. Es muy recomendable, ya que facilita la comprensión, el mantenimiento y la reutilización de la plantilla por otros usuarios o equipos de trabajo.

!!! example "Ejemplo de plantilla (formatos YAML y JSON)"  
    === "YAML"
        ```yaml
        AWSTemplateFormatVersion: "2010-09-09"
        Description: >
            Plantilla de ejemplo que despliega una instancia EC2 básica
            y muestra su IP pública como salida.

        Parameters:
            InstanceType:
                Type: String
                Default: t2.micro
                Description: Tipo de instancia EC2
                AllowedValues:
                  - t2.micro
                  - t2.small

        Mappings:
          RegionMap:
            eu-west-1:
              AMI: ami-0a8e758f5e873d1c1
            us-east-1:
              AMI: ami-0c02fb55956c7d316

        Resources:
          WebServer:
            Type: AWS::EC2::Instance
            Properties:
              InstanceType: !Ref InstanceType
              ImageId: !FindInMap
                - RegionMap
                - !Ref "AWS::Region"
                - AMI
              Tags:
                - Key: Name
                  Value: ServidorWebEjemplo

        Outputs:
          InstanceId:
            Description: ID de la instancia EC2
            Value: !Ref WebServer

          PublicIP:
            Description: Dirección IP pública de la instancia
            Value: !GetAtt WebServer.PublicIp
        ```

    === "JSON"  
        ```json
        {
          "AWSTemplateFormatVersion": "2010-09-09",
          "Description": "Plantilla de ejemplo que despliega una instancia EC2 básica y muestra su IP pública como salida.",

          "Parameters": {
            "InstanceType": {
              "Type": "String",
              "Default": "t2.micro",
              "Description": "Tipo de instancia EC2",
              "AllowedValues": [
                "t2.micro",
                "t2.small"
              ]
            }
          },

          "Mappings": {
            "RegionMap": {
              "eu-west-1": {
                "AMI": "ami-0a8e758f5e873d1c1"
              },
              "us-east-1": {
                "AMI": "ami-0c02fb55956c7d316"
              }
            }
          },

          "Resources": {
            "WebServer": {
              "Type": "AWS::EC2::Instance",
              "Properties": {
                "InstanceType": {
                  "Ref": "InstanceType"
                },
                "ImageId": {
                  "Fn::FindInMap": [
                    "RegionMap",
                    {
                      "Ref": "AWS::Region"
                    },
                    "AMI"
                  ]
                },
                "Tags": [
                  {
                    "Key": "Name",
                    "Value": "ServidorWebEjemplo"
                  }
                ]
              }
            }
          },

          "Outputs": {
            "InstanceId": {
              "Description": "ID de la instancia EC2",
              "Value": {
                "Ref": "WebServer"
              }
            },
            "PublicIP": {
              "Description": "Dirección IP pública de la instancia",
              "Value": {
                "Fn::GetAtt": [
                  "WebServer",
                  "PublicIp"
                ]
              }
            }
          }
        }  
        ```

### 5.3 Ciclo de vida de una pila

- Una pila (stack) es un conjunto de recursos que se crean, actualizan y eliminan de forma conjunta a partir de una plantilla.
- A lo largo de su existencia, una pila pasa por distintas fases:

!!! tip "Creación (CREATE)"
    - Creación de los recursos **definidos en la plantilla**, en el orden correcto según las dependencias.

!!! tip "Actualización (UPDATE)"
    - Permite modificar una pila existente cambiando la plantilla o los parámetros, sin necesidad de recrear todos los recursos desde cero.

!!! tip "Eliminación (DELETE)"
    - Eliminación de la pila y de todos los **recursos creados con ella**.

!!! tip "Reversión (ROLLBACK)"
    - Si ocurre un error durante la creación o actualización, CloudFormation deshace los cambios realizados para evitar configuraciones inconsistentes.

### 5.4 Lanzar una pila (stack)

- El proceso básico para desplegar una infraestructura con CloudFormation es el siguiente:  

!!! tip ":one: - Acceder a la consola de AWS CloudFormation:"
    ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-2.png){ .cien     }

!!! tip ":two: - Subir la plantilla:"  
    - La plantilla puede **cargarse directamente** desde la consola de CloudFormation o almacenarse previamente en un bucket de Amazon S3.  
        ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-3.png){ .cien   .marco .margintop10 }

!!! tip ":three: - Crear la pila stack:"  
    - Se asigna un nombre a la pila y se introducen los parámetros necesarios definidos en la plantilla.  
        ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-4.png){ .cien  .marco .margintop10   }

!!! tip ":four: - Configurar opciones de pila:"  
    - En esta etapa se definen opciones de control, seguridad y supervisión de la pila.  
        ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-5.png){ .cien  .marco .margintop10  }

!!! tip ":five: - Revisar y crear:"  
    - Revisamos y, si todo está correcto, creamos la pila.  
        ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-6.png){ .cien .marco .margintop10  }

!!! tip ":six: - Supervisar el despliegue:"  
    - Desde la consola se puede seguir el progreso de la creación y ver el estado de cada recurso.  
        ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-7.png){ .cien .marco .marginbottom20 .margintop10 }
        ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-8.png){ .cien .marco   }

!!! tip ":seven: - Verificar la creación:"  
    - Una vez completado el proceso, se revisan los recursos creados y las salidas (Outputs) de la pila.
        ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-9.png){ .cien .marco .marginbottom20 .margintop10 }
        ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-10.png){ .cien .marco .margimarginbottom20 .margintop10}
        ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-11.png){ .cien .marco   }

### 5.5 Tarea RA4-CEe: Actualizar una pila

- En esta tarea actualizaremos la plantilla anterior con **Infraestructure Composer** y añadiremos:

    1. Creación de una VPC + Subred Pública + IGW
    1. Configuración del grupo de seguridad de la EC2.
    1. Añadir el par de claves de nuestra cuenta a la EC2.
    1. Instalación de Nginx en la EC2.
    1. Configuración de los outputs para visualizar: IP's pública, VPC CIDR...

!!! warning "Importante"
    1. Para editar la plantilla, principalmente, tendremos que **ampliar** los apartados **recursos** y **parámetros** de la misma.  
    1. La documentación referente a lo que debemos hacer se encuentra [aquí](https://docs.aws.amazon.com/es_es/AWSCloudFormation/latest/TemplateReference/aws-template-resource-type-ref.html).

#### 5.5.1 Edición de la sección 'Recursos/Resources'

!!! tip "Edición de los recursos"
    - La sección **Resources** contiene el código para la declaración de todos los recursos que formarán parte del stack.  

    - Cada recurso representa un servicio concreto: EC2, VPC, subredes, grupos de seguridad, RDS, IAM, etc.  

    - Es la única sección obligatoria de una plantilla de CloudFormation.

##### 5.5.1.1 Añadir la VPC

- Accedemos a **Infraestructure Composer**  

    ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-1.png){ .cien .marco .marginbottom20 }

- Añadimos la VPC al lienzo:

    ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-2.png){ .leftsietecinco .marco .marginbottom20}

- Editamos y cambiamos la configuración de las propiedades del recurso:  
  
    !!! tip "Esta operación se puede hacer entrando por `detalles` o por `plantilla`."

        !!! abstract "Detalles:"
            ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-3.png){ .cien .marco   }

        !!! abstract "Plantilla:"
            ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-4.png){ .leftcincocero .marco   }

        !!! note "Nota:"
            - La Función intrínseca **!Ref:** conecta el valor que escribió el usuario con la propiedad del recurso.  
            - Deberemos configurar los valores por defecto dentro del apartado **parametros** de la plantilla. 

##### 5.5.1.2 Añadir y configurar el IGW

- Añadimos el IGW al lienzo.  
    ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-5.png){ .leftsietecero .marco .margintop10 .marginbottom20  }

- Configuración del IGW.
    ![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-6.png){ .leftcincocero .marco .margintop10  }

##### 5.5.1.3 Añadir y configurar el IGW

- Conectar el IGW a nuestra VPC.  
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-7.png){ .leftseiscero .marco .marginbottom20 .margintop10  }

- Configuración.
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-8.png){ .leftseiscero .marco .margintop10  }

##### 5.5.1.4 Añadir subredes públicas y privadas

- Crear la subredes públicas y privadas.
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-9.png){ .leftoriginal .marco  .marginbottom20 .margintop10  }

- Configuración de las subredes.
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-10.png){ .leftcincocero .marco .margintop10    }

##### 5.5.1.5 Añadir la tabla de enrutamiento de la subred pública

- Crear el recurso.
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-11.png){ .leftoriginal .marco .marginbottom20 .margintop10  }

- Asociar el recurso a la VPC.  
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-12.png){ .leftcincocero .marco .marginbottom20 .margintop10  }

- Crear las asociaciones a la subred pública.
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-13.png){ .leftcincocero .marco .margintop10 .marginbottom20   }

- Asociar el IGW a la subred pública.  
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-14.png){ .leftcincocero .marco .margintop10 .marginbottom20   }

- Repetiremos lo mismo con la subred privada a diferencia de que no haremos la declaración **AWS::EC2::Route** al no poder hacer declaración vacías (sin valores).
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-14-1.png){ .leftcincocero .marco .margintop10 .marginbottom20   }

##### 5.5.1.6 Definir un grupo de seguridad para la instancia EC2

- Crear el recurso.
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-15.png){ .cien .marco   .margintop10 .marginbottom20 }

- Configurar el recurso.  
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-16.png){ .leftcincocero  .marco .margintop10 .marginbottom20   }

!!! tip "Nota"
    Tenemos creado el SG pero la asociación con la EC2 se hará desde la misma EC2.

##### 5.5.1.7 Instancia EC2

- Asociar la instancia EC2 a la subred pública y asociarle el grupo de seguridad anterior.  
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-17.png){ .leftcincocero .marco .margintop10 .marginbottom20  }

##### 5.5.1.8 - Aspecto final del lienzo

- Si todo ha ido bien, este debería ser el aspecto final del lienzo de la plantilla.  
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-18.png){ .cien .marco .margintop10   }  

#### 5.5.2 Edición de la sección 'Parámetros/Parameters'

!!! tip "Parámetros de una plantilla"
    1. Los parámetros son las **variables de entrada** definidas en la plantilla que permiten personalizar el despliegue sin modificar el código de la plantilla.
    1. Permite introducir valores dinámicos en el momento de crear o actualizar una pila (stack), evitando que la plantilla quede **acoplada a valores fijos**.

- Para esta primera modificación, parametrizaremos los rangos CIDR de la VPC así de las subredes asociadas.  
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-19.png){ .leftcincocero .marco .margintop10   }  

#### 5.5.3 Validar la plantilla

- Antes de poder seguir deberemos validar la plantilla.
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-19-1.png){ .cien .marco .margintop10 .marginbottom20   }

- Si la plantilla es válida nos aparecerá lo siguiente:
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-19-2.png){ .cien .marco .margintop10  .marginbottom20  }

- Si hay errores, nos aparecerán en la parte de abajo de la interfaz.
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-19-3.png){ .cien .marco .margintop20   }

- Una vez que la plantilla ha sido validada pulsamos **actualizar plantilla**. En la siguiente pantalla, confirmamos los cambios.
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-19-4.png){ .cien .marco .margintop10 .marginbottom20   }
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-20.png){ .leftsietecero .marco .marginbottom20   }

- Si todo ha ido bien volveremos al paso 1 y le daremos a siguiente.
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-21.png){ .cien .marco .margintop10  .marginbottom20 }

- En el paso 2, especificamos los cambios que queremos realizar a nuestro despliegue.
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-22.png){ .cien .marco .margintop10  .marginbottom20  }

- En el paso 3, podemos modificar los permisos (opcional).
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-23.png){ .cien .marco .margintop10 .marginbottom20   }

- En el paso 4, revisamos los cambios
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-24.png){ .cien .marco .margintop10 .marginbottom20  }

- Al final tendremos los cambios subidos al bucket listos para ser ejecutados.
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-26.png){ .cien .marco .margintop10    }

#### 5.5.4 Ejecutar el conjunto de cambios e iniciar el despliegue

- Ejecutamos el conjunto de cambios para aplicar las modificaciones definidas en la plantilla sobre la pila existente.
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-28.png){ .cien .marco .margintop10 .marginbottom20   }
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-29.png){ .leftsietecero .marco  .marginbottom20    }

- Desde la interfaz disponemos de diferentes vistas que permiten supervisar el estado del despliegue.
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-27.png){ .cien .marco .margintop10 }
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-30.png){ .cien .marco .margintop10   }
![Descripción de la imagen](../AWS/ut7/cloudformation/cf-ra4cee-31.png){ .cien .marco .margintop10   }

!!! warning "Errores durante el despliegue"
    1. Que la plantilla sea válida no significa necesariamente que el despliegue se realice correctamente.
    1. En caso de producirse errores durante el despliegue, CloudFormation realizará automáticamente un rollback, eliminando los recursos creados y devolviendo la infraestructura a su estado anterior.
    1. Los errores aparecerán en las distintas vistas de supervisión del despliegue y deberán ser analizados y corregidos para completar correctamente el proceso.  

#### 5.5.5 Definir un rol de IAM para la instancia EC2

- Actualmente, la EC2 que hemos creado no tiene ningún perfil IAM definido.  
- Esto implica que las aplicaciones que se ejecuten sobre la instancia no podrán acceder a otros servicios de AWS de forma segura, viéndose obligadas a integrar claves de acceso, lo cual no es una buena práctica.
- En esta actividad se definirá y asociará un rol de IAM a la instancia EC2 mediante un **Instance Profile**.

- Documentación a consultar para crear el recurso de perfil de instancia : [AWS::IAM::InstanceProfile](https://docs.aws.amazon.com/es_es/AWSCloudFormation/latest/TemplateReference/aws-resource-iam-instanceprofile.html).
- Documentación a consultar para asociar ese recurso a una instancia: [AWS::EC2::Instance](https://docs.aws.amazon.com/es_es/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-instance.html#cfn-ec2-instance-iaminstanceprofile).

??? tip "Crear el Instance Profile"
    ```yaml
    LabInstanceProfile:
      Type: AWS::IAM::InstanceProfile
      Properties:
        Roles:
          - LabRole
    ```

??? tip "Asociar el rol a la instancia"
    ```yaml
    WebServer:
      ...
      Properties:
        ...
        IamInstanceProfile: !Ref LabInstanceProfile
        ...
    ```

#### 5.5.6 Definir la clave con la que se podrá acceder a la instancia EC2

- Del mismo modo que en el punto anterior, actualmente no existe ningún par de claves definido para poder acceder a la instancia mediante SSH.

- En esta actividad se definirá y asociará el par de claves a la instancia EC2.

- Documentación a consultar para crear el recurso de par de claves : [AWS::EC2::KeyPair](https://docs.aws.amazon.com/es_es/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-keypair.html).
- Documentación a consultar para asociar ese recurso a una instancia: [AWS::EC2::Instance](https://docs.aws.amazon.com/es_es/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-instance.html#cfn-ec2-instance-keyname).

??? tip "Definir el recurso"
    ```yaml
    Parameters:
      KeyPairName:
        Type: AWS::EC2::KeyPair::KeyName
        Description: Nombre del par de claves SSH
        Default: vockey
    ```

??? tip "Propiedad de la instancia"
    ```yaml
    WebServer:
      ...
      Properties:
        ...
        KeyName: !Ref KeyPairName
        ...
    ```

#### 5.5.7 Instalar Nginx sobre la instancia EC2

- Para terminar, durante el despliegue de la instancia, también instalaremos el servidor web Nginx.  

- Documentación a consultar para añadir esa propiedad a la instancia: [AWS::EC2::Instance](https://docs.aws.amazon.com/es_es/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-instance.html#cfn-ec2-instance-userdata).

??? tip "Script a añadir"
    ```bash
    #!/bin/bash
    yum update -y
    yum install -y nginx
    systemctl enable nginx
    systemctl start nginx
    ```

??? tip "Propiedad de la instancia WebServer"
    ```bash
    ...
    Properties:
      ...
      UserData: !Base64 |
        #!/bin/bash
        yum update -y
        yum install -y nginx
        systemctl enable nginx
        systemctl start nginx
      ...
    ```

#### 5.5.8 Condiciones de entrega de la tarea RA4-CEe

!!! warning "Entrega de la tarea"
    - Montar el ejemplo anterior.
    - Adjuntar a la tarea la plantilla final (tarea guiada + rol IAM + Instalación automática de Nginx).
    - **Realizar capturas de pantalla de los momentos clave de la realización de la tarea**.
    - Comentar las captura de pantalla explicando el trabajo realizado para llegar a ese punto y el resultado obtenido.
    - Guardar el documento con RA3-CEc-NombreApellidos y subirlo a la tarea correspondiente de Aules.
    - A partir de momento de apertura de la tarea, dispondréis de **2 semanas** para subir vuestros trabajos.
    - Pasado ese tiempo la tarea se cerrará y ya no será posible subir vuestras respuestas.

    !!! note "Capturas de pantalla mínimas a adjuntar"
        - Realizar capturas de pantalla del mapa de recursos de la VPC desplegada.
        - Realizar capturas de pantalla del servidor Nginx desplegado.
        
### 5.6 IaC generator

- El **IaC Generator** es una funcionalidad de AWS **CloudFormation** diseñada para generar **código de Infraestructura (IaC)** a partir de recursos ya existentes.  
- Su objetivo principal es facilitar la transición desde infraestructuras creadas manualmente hacia un enfoque declarativo y versionable.

!!! warning "Principales limitaciones de IaC generator"
    - No genera plantillas “perfectas” ni optimizadas
    - Puede requerir refactorización manual
    - No cubre todos los servicios
    - No sustituye el diseño IaC desde cero

#### 5.6.1 Acceder al servicio IaC generator

- Vamos al servicio de **CloudFormation**, seleccionamos **Generador de IaC** e iniciamos un análisis de lo recursos de nuestra cuenta.
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-1.png){ .cien .marco .margintop10 .marginbottom20  }
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-2.png){ .cien .marco .marginbottom20}

- Una vez que el análisis haya terminado, veremos una página similar a la siguiente.  
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-3.png){ .cien .marco .margintop10 .marginbottom20 }

- Podremos ver un resumen de los servicios escaneados.  
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-4.png){ .cien .marco  .margintop10 .marginbottom20  }

- Así como el detalle de los servicios.  
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-5.png){ .leftcincocero .marco   .margintop10   }

#### 5.6.2 Crear una plantilla con IaC generator

- Seleccionamos **Crear plantilla** y completamos los pasos previos a la creación de la plantilla.
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-6.png){ .cien .marco .margintop20   }

- Como podemos ver, hay infinidad de recursos. Tendremos que seleccionarlos uno a uno.
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-7.png){ .cien .marco .margintop10 .marginbottom20}
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-8.png){ .cien .marco  .marginbottom20}

- Una vez seleccionados los recursos, nos apareceran los recursos relacionados. Tendremos que seleccionarlos...
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-9.png){ .cien .marco .margintop10 .marginbottom20  }
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-10.png){ .cien .marco  .marginbottom20   }

- Revisamos y creamos la plantilla.  
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-11.png){ .cien .marco .margintop10 .marginbottom20 }

- Si salen errores es probable que hayamos seleccionado recursos huérfanos y decir recursos que por si solos no pueden crearse.
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-12.png){ .cien .marco  .margintop10 .marginbottom20  }
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-13.png){ .cien .marco     .marginbottom20}

- Podemos eliminarlos o ampliar los recursos para la creación de la plantilla.  
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-14.png){ .cien .marco .margintop10 .marginbottom20  }

#### 5.6.3 Explorar la plantilla creada

- Una vez creada la plantilla podremos explorarla, modificarla y guardarla.
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-15.png){ .cien .marco   .margintop10 .marginbottom20  }
![Descripción de la imagen](../AWS/ut7/IACgen/IAC-16.png){ .cien .marco     }

!!! warning "Nota importante"
    IaC generator no guarda el contenido de las instancias EC2. Para ello tendremos que crear **una AMI a partir de una instancia existente** como hemos visto en la UT6.  

### 5.7 CloudFormation + IaC + CDK

![Descripción de la imagen](../AWS/ut7/cloudformation/WIP.avif){ .sietecinco }

## Enlaces de interés

Documentación de [AWS](https://docs.aws.amazon.com)  
[Repositorio privado](https://docs.aws.amazon.com/es_es/AmazonECR/latest/userguide/repository-create.html) de Amazon  
Documentation de [Elastic Container Registry](https://docs.aws.amazon.com/es_es/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)  
Documentacion de [CloudFormation](https://docs.aws.amazon.com/es_es/cloudformation/)  
¿Qué es [AWS CDK](https://docs.aws.amazon.com/es_es/cdk/v2/guide/home.html)?  
Fragmentos de [plantillas de CloudFormation](https://docs.aws.amazon.com/es_es/AWSCloudFormation/latest/UserGuide/template-snippets.html)  
Tipos de [recursos y propiedades](https://docs.aws.amazon.com/es_es/AWSCloudFormation/latest/TemplateReference/aws-template-resource-type-ref.html) de CloudFormation
