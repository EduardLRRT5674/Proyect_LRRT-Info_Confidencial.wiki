1. Estructura Arquitectónica y Estilo
La arquitectura del sistema se define como un conjunto de componentes desacoplados, lo que facilita el mantenimiento, la escalabilidad y las actualizaciones sin downtime.
Capa de Presentación (Frontend): Se compone de dos clientes distintos:
- Portal Web: Desarrollado con React, CSS3, JavaScript y Vite. Esto garantiza que la interfaz de usuario sea responsive y cumpla con los Requisitos No Funcionales (RNF) de Usabilidad y Compatibilidad con múltiples navegadores.
- Aplicación Móvil: Desarrollada con React Native (enfocada en Android). Esto asegura que los vendedores puedan registrar ventas o acceder al inventario desde cualquier lugar, alineándose con las Historias de Usuario de movilidad.
- Capa de Lógica de Negocio (Backend): Toda la lógica central (gestión de inventario, registro de ventas, autenticación) reside en una API RESTful construida con Node.js y Express. Este enfoque permite que tanto el portal web como la aplicación móvil consuman los mismos servicios de manera eficiente.

2. Pila Tecnológica (Tech Stack)
La selección de tecnologías se orienta a un ecosistema JavaScript moderno, facilitando el desarrollo y la integración.
- Backend: Node.js con el framework Express. Esta elección es ideal para una API REST que requiere operaciones de entrada/salida rápidas, como la gestión de inventario y las consultas de leads.
- Librerías Críticas: Se listan componentes esenciales para la seguridad y funcionalidad, como bcryptjs para el cifrado seguro de contraseñas, jsonwebtoken (JWT) para la autenticación sin estado, y Multer para la gestión de la subida de archivos (ej. fotos de vehículos).
- Base de Datos (Capa de Datos): Se confirma el uso de MongoDB como motor de la base de datos NoSQL. Para la gestión se utilizará MongoDB Compass / Atlas. 
- La herramienta Mongoose es el Object Data Modeling (ODM) elegido para Node.js, lo que facilita la interacción con MongoDB y la aplicación de esquemas a pesar de la naturaleza schema-less de la base de datos.
- Pruebas: Se utilizará Jest para pruebas unitarias y Postman para las pruebas de integración de la API, un proceso clave para la fase de Verificación y Validación del Modelo en Cascada.

3. Estrategia de Despliegue e Infraestructura
El documento establece los requisitos mínimos de hardware y la estrategia para la puesta en marcha del sistema.
- Entorno de Despliegue: Se utilizará un servidor cloud (AWS) ejecutando un sistema operativo Ubuntu 22.04 LTS.
- Hardware Mínimo: Se requieren recursos modestos inicialmente (4 GB RAM y 2 vCPU para el servidor de aplicaciones), lo cual es coherente con un despliegue en la nube que permite la escalabilidad horizontal a medida que la carga aumenta.
- Proxy Inverso y Seguridad: Se utilizará NGINX como servidor web y proxy inverso. Esto es fundamental para la seguridad, ya que NGINX puede manejar la terminación SSL (HTTP) y proteger la API de Node.js de la exposición directa.

4. Consideraciones Clave para la Operación
El DAS incluye consideraciones para la operación a largo plazo, reforzando los planes de continuidad ya definidos:
- Se recomienda un mantenimiento trimestral para la actualización de dependencias, crucial para mantener la Seguridad y la Mantenibilidad del código.
- Se exige la implementación de copias de seguridad automáticas en MongoDB Atlas, lo que se alinea perfectamente con los Objetivos RPO definidos en el Plan de Respaldo y Recuperación (DRP).

https://docs.google.com/document/d/1_1gXYee_j-qjyQwr5Wt8ZcBK9MLU_-jA/edit?usp=drive_link&ouid=102662235755700416865&rtpof=true&sd=true