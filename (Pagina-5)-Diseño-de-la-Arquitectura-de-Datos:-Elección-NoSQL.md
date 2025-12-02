1. Justificación Estratégica de NoSQL para LRRT
La elección de un sistema NoSQL (como MongoDB, Cassandra o similar) se justifica al examinar los requisitos clave del proyecto:

A. Agilidad y Evolución del Inventario
El sistema de gestión de compraventa de vehículos requiere incorporar constantemente nuevos tipos de datos a medida que la empresa se expande (e.g., nuevos campos para vehículos eléctricos, historial de servicios, o nuevas normativas legales).
El esquema flexible de NoSQL permite a los desarrolladores agregar o modificar estos campos sin requerir una migración o tiempo de inactividad (Downtime) costoso, lo cual es vital bajo la metodología Modelo en Cascada para mitigar el riesgo de cambios tardíos en la fase de Diseño.
B. Rendimiento en Operaciones de Lectura (Búsqueda)
La funcionalidad principal para el Cliente Final es la Búsqueda de Vehículos (Caso de Uso principal).
Una base de datos NoSQL basada en documentos o clave-valor a menudo ofrece un rendimiento superior y baja latencia en operaciones de lectura y consulta simples. Esto es crucial para cumplir el Requisito No Funcional (RNF) de Tiempo de carga < 3 segundos en la interfaz del cliente.
C. Soporte para Datos no Estructurados
La necesidad de gestionar grandes volúmenes de datos multimedia (imágenes, modelos 3D, videos) que acompañan a cada vehículo es un argumento sólido a favor de NoSQL. Estos datos, si se almacenan junto con los documentos del vehículo, optimizan la velocidad de consulta.

2. Mitigación de Riesgos (Transacciones)
Aunque NoSQL es menos fuerte en la consistencia ACID (necesaria para Comprar Vehículo y Procesar Pago), el riesgo se mitiga implementando:

Patrones Transaccionales: Usando características transaccionales disponibles en versiones modernas de NoSQL (ej. transacciones multi-documento en MongoDB) o patrones de diseño como el Patrón de Saga a nivel de aplicación para asegurar la integridad de las transacciones financieras y la actualización del inventario.
Separación de Cargas: El sistema NoSQL se usaría principalmente para el Catálogo y CRM (Leads), que valoran la velocidad y la flexibilidad, mientras que una base de datos secundaria (si es necesaria) o el manejo de transacciones se delega a servicios externos de pago y contabilidad, manteniendo la integridad.

https://docs.google.com/document/d/1CaKQG_-54BTu7Aa9hxvM9ShzlSDxVhZT/edit?usp=drive_link&ouid=102662235755700416865&rtpof=true&sd=true