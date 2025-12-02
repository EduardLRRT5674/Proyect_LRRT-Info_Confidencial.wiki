1. Requisitos Funcionales y No Funcionales
Estos documentos definen qué debe hacer el sistema y cómo debe funcionar en términos de calidad y rendimiento.
A. Requisitos Funcionales (RF)
Análisis Clave:
- Alcance del Sistema: Identifican funcionalidades centrales como la gestión de usuarios (registro, login), el catálogo de vehículos (búsqueda, visualización) y el flujo transaccional (compra, pago).
- Coherencia: Deben ser la base para validar si las Historias de Usuario cubren todas las funciones necesarias y si los Casos de Uso (de los diagramas anteriores) se alinean con lo que el cliente espera.
- Traceabilidad: Cada RF es un punto de control para la prueba y desarrollo.

B. Requisitos No Funcionales (RNF)
Análisis Clave:
- Calidad y Rendimiento: Son cruciales para determinar la arquitectura y las tecnologías de backend (e.g., el requisito de seguridad se relaciona con el uso de middleware como NGINX/Apache y conexiones seguras vistas en el Diagrama de Despliegue).
- Métricas de Éxito: Establecen los límites para las pruebas de rendimiento y estrés. Por ejemplo, si se requiere una alta disponibilidad, esto justifica la elección de la infraestructura.
- Usabilidad: Guían el diseño de la interfaz de usuario, asegurando que sea intuitiva y eficiente para el Cliente y el Administrador.

https://docs.google.com/spreadsheets/d/1UnqFA0erx1B4CK3pl1FOdqKwwHiDwV_R/edit?usp=drive_link&ouid=102662235755700416865&rtpof=true&sd=true
https://docs.google.com/document/d/1S8HmZ2nq0D0dysc9e04Z_W57xUahikP1/edit?usp=drive_link&ouid=102662235755700416865&rtpof=true&sd=true

2. Historias de Usuario (User Stories)
Las Historias de Usuario capturan la funcionalidad desde la perspectiva del actor y su valor.

Análisis Clave:
- Foco en el Valor: Permiten priorizar el desarrollo basándose en el valor que entregan al usuario (e.g., "Como Cliente, quiero filtrar vehículos para encontrar rápidamente el que se ajusta a mi presupuesto").
- Relación con RF y Casos de Uso: Cada Historia de Usuario debería estar vinculada a uno o más Requisitos Funcionales. Por ejemplo, la historia de "Buscar Vehículo" se descompone en varios RF de filtrado, paginación, etc. y se mapea directamente al Caso de Uso Buscar Vehículo.
- Estimación y Planificación: Son las unidades de trabajo más comunes en metodologías ágiles, facilitando la estimación de esfuerzo (puntos de historia).

https://docs.google.com/spreadsheets/d/18kNped_urFSIL0UxCmvTTvsKUE81tySR/edit?usp=drive_link&ouid=102662235755700416865&rtpof=true&sd=true

3. Lista de Tareas y Entregables
Este documento traduce los requisitos y las historias en pasos concretos y medibles para la ejecución del proyecto.

Análisis Clave:
- Estructura de Desglose del Trabajo (WBS): Muestra cómo el proyecto está dividido en componentes gestionables (e.g., Diseño UI/UX, Desarrollo de Backend, Configuración de Bases de Datos).
- Cronograma y Responsabilidad: (Asumiendo que incluye fechas y asignaciones) Es vital para establecer el roadmap del proyecto y definir quién es responsable de cada parte.
- Integración con Arquitectura: Los entregables relacionados con "Configuración de Base de Datos (MySQL/PostgreSQL)" y "Despliegue en Servidor web (NGINX/Apache)" validan la infraestructura propuesta en el Diagrama de Despliegue.

https://docs.google.com/spreadsheets/d/1faYEx7p1LtEyHjcchKKOrSh54O_EiUtu/edit?usp=drive_link&ouid=102662235755700416865&rtpof=true&sd=true