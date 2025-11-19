# Descripción General del Proyecto

El proyecto Bookstore consiste en el desarrollo de una tienda de libros virtual implementada como una aplicación web basada en una arquitectura de microservicios.
Cada microservicio fue diseñado para cumplir una funcionalidad específica del sistema, dockerizado y con su propia imagen publicada en DockerHub.

La aplicación permite que los usuarios realicen las siguientes acciones:

* Explorar el catálogo de libros disponibles.

* Agregar libros al carrito de compras.

* Efectuar compras mediante una pasarela de pagos simulada.

El objetivo principal del proyecto era construir una arquitectura modular, escalable y de alta disponibilidad, desplegada en un cluster de Kubernetes sobre AWS EKS (Elastic Kubernetes Service).

## Componentes del proyecto

* **Servicio de Catálogo:** Administra libros, autores, géneros y metadatos. Proporciona capacidades de búsqueda y filtrado para los usuarios.

* **Servicio de Carrito:** Gestiona el carrito de compras de cada usuario, permitiendo agregar, actualizar y eliminar artículos antes del pago.

* **Servicio de Pedidos:** Procesa los pedidos de los clientes, rastrea su estado (creado, pagado, enviado, entregado) y coordina el cumplimiento.

* **Servicio de Pagos:** Se integra con pasarelas de pago para procesar transacciones de forma segura y gestionar confirmaciones o fallos.

* **Servicio de Usuarios:** Administra cuentas de clientes, autenticación, perfiles y control de acceso.

* **Servicio de Reseñas:** Almacena y recupera reseñas y calificaciones de los usuarios para mejorar la experiencia y el compromiso.

* **Frontend:** Muestra cada uno de los microservicios funcionales e integrados.

* **Gateway:** Intermediario de la comunicación entre el frontend y los microservicios de norte a sur, con una comunicación REST.

Los microservicios fueron hechos con Java y Springboot, y con Python y Flask y FastAPI.

## Componentes del Cluster de Kubernetes (EKS)

El sistema se encuentra desplegado sobre un cluster de Kubernetes (EKS) que integra los siguientes componentes principales:

### Plano de Control (Control Plane / Nodo Maestro)

* **Kube-apiserver**: Expone la API de Kubernetes y gestiona las solicitudes provenientes de kubectl o de clientes REST.

* **Etcd**: Base de datos distribuida que almacena el estado del cluster y su configuración.

* **Kube-scheduler**: Asigna los pods a los nodos adecuados en función de los recursos disponibles y las políticas definidas.

* **Kube-controller-manager**: Supervisa el estado de los recursos y garantiza que el estado deseado del cluster coincida con el estado actual.

* **Cloud-controller-manager**: Permite la integración de Kubernetes con los servicios de AWS (como EC2, EBS, y ELB).

### Plano de Datos (Worker Nodes / Nodos Esclavos)

* **kubelet**: Agente encargado de ejecutar los contenedores y reportar su estado al kube-apiserver.

* **kube-proxy**: Administra las reglas de red y el balanceo de carga entre los pods.

* **Container Runtime**: Motor encargado de ejecutar los contenedores (Docker o containerd).

* **Pods**: Unidades básicas de ejecución en Kubernetes, que contienen los contenedores correspondientes a los microservicios.

## Arquitectura del Sistema

![WhatsApp Image 2025-11-09 at 10 30 23 PM](https://github.com/user-attachments/assets/30891191-f02c-43cd-816a-53481731a3cd)

## Comunicación entre Microservicios

**gRPC (sincrónica, este-oeste):**

* Order Service ↔ Catalog Service

* Order Service ↔ Cart Service

**RabbitMQ (asíncrona, este-oeste):**

Comunicación entre Payment Service, Review Service y User Service.

### Persistencia de Datos

Todos los microservicios se conectan a una base de datos MySQL, desplegada en el cluster de Kubernetes, para la persistencia de datos.

### Despliegue en AWS EKS

Los microservicios, el API Gateway y el Frontend se encuentran dockerizados y desplegados en instancias EC2 dentro de un cluster de Kubernetes (EKS).
Cada componente cuenta con sus propios archivos de configuración (Deployment.yaml y Service.yaml), lo que facilita la orquestación y el escalado independiente de los servicios.