1. Plantilla para el Manual de Instalación LRRT Motors
Este manual se enfoca en la audiencia técnica (SysAdmins/DevOps) y detalla el proceso para poner en funcionamiento el sistema en el entorno de producción.

Propósito y Alcance: Define claramente que el manual cubre la instalación del Backend (Node.js/Express API), la Base de Datos (MongoDB Atlas), el Frontend Web y la configuración del Proxy Inverso (NGINX) para seguridad y exposición.

Nota Clave: Esto confirma la arquitectura de despliegue de 3 capas con NGINX actuando como proxy para proteger el backend y gestionar el acceso a la aplicación.

Requisitos Técnicos: Establece la necesidad de conocimientos en Linux (Ubuntu), Línea de Comandos, y Node.js. Esto define el perfil del personal de IT requerido para el soporte.

Procedimiento de Instalación: Debe incluir pasos detallados como:
- Clonación del repositorio.
- Configuración del archivo .env (donde reside la clave MONGO_URI).
- Instalación de dependencias (npm install).
- Configuración del servicio (ej. usando pm2 para Node.js).
- Configuración del proxy NGINX (bloque location /api/).

Validación y Pruebas Post-Instalación: Proporciona un criterio de aceptación técnica al proponer pruebas esenciales:
- Verificación de endpoints de salud (/health).
- Acceso al Frontend.
- Prueba de funcionalidad básica (Registro de Usuarios) en la DB.
- Solución de Problemas (Troubleshooting): La sección de Errores Comunes es crítica. Muestra los problemas típicos (Error 502 Bad Gateway, MongooseServerSelectionError) y proporciona soluciones, lo que acelera la respuesta ante incidentes y cumple con el RNF de Mantenibilidad.

2. Plantilla Manual de Usuario LRRT Motors
Este manual se enfoca en la audiencia funcional (Clientes/Administradores/Vendedores), ayudándolos a interactuar con el software y a cumplir con el RNF de Usabilidad ("Curva de aprendizaje no mayor a 2 horas").
- Alcance: El contenido está diseñado para guiar al usuario a través de las funcionalidades del sistema (aunque la plantilla muestra un ejemplo genérico de validación de certificados, la estructura es aplicable).
- Estructura Orientada a Tareas: Los manuales de usuario deben desglosar las funcionalidades del sistema (definidas en los Requisitos Funcionales y 

Historias de Usuario) en pasos fáciles de seguir:
- Ejemplo de tarea esperada: "Pasos para Registrar un Vehículo en el Inventario" o "Pasos para Generar una Cotización".
- Requisitos de Uso: Define los requisitos básicos del cliente (acceso a internet, navegador web), alineándose con el RNF de Compatibilidad y Portabilidad.
- Soporte Técnico: La inclusión de una sección de soporte es fundamental para la fase de Mantenimiento y para la Fiabilidad del sistema, ofreciendo canales de ayuda claros.

https://docs.google.com/document/d/1GTZlTuz5vCmLUgmFaPyDrSkEjbFdCWYg/edit?usp=drive_link&ouid=102662235755700416865&rtpof=true&sd=true
https://docs.google.com/document/d/1CembwWvgCM_Jmdzis7680YT89wz2F6Kb/edit?usp=drive_link&ouid=102662235755700416865&rtpof=true&sd=true