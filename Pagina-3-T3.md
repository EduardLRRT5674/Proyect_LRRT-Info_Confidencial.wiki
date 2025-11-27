(API/Rutas)

1. 💾 Resumen: Bases de Datos Relacionales (SQL) vs. No Relacionales (NoSQL)
Este documento compara las dos arquitecturas principales de bases de datos y justifica la elección de la tecnología relacional para el proyecto LRRT Motors.
    (1) Comparativa de Arquitecturas
        La siguiente tabla resume las diferencias clave entre los modelos SQL y NoSQL: https://docs.google.com/spreadsheets/d/1RewIYxz_mQkQLK3G1MZUxYO0esFchga7CrNkvj--FU8/edit?gid=1964215591#gid=1964215591
    (2) Decisión para LRRT Motors
        Para el proyecto LRRT Motors, la arquitectura de datos se basará en MongoDB, una base de datos NoSQL orientada a documentos, debido a la necesidad de flexibilidad, escalabilidad horizontal y una mejor integración con nuestro stack tecnológico moderno.
        Esta elección se justifica por las siguientes razones, priorizando la agilidad y el crecimiento del portal web:
            - Gestión Flexible del Inventario (Vehicle / Inventory)
                * Esquema Flexible (Documentos): El inventario de vehículos (Vehicle) es la entidad central y más cambiante. Al usar el modelo de documentos de MongoDB, podemos agregar, modificar o eliminar atributos (ej. una nueva promoción, un accesorio o un campo de historial) en un vehículo sin necesidad de modificar el esquema de toda la base de datos (lo que sería costoso y lento en SQL).
                * Adaptación a Datos Variables: Permite almacenar de forma eficiente las especificaciones de vehículos nuevos y usados dentro de la misma colección, incluso cuando tienen estructuras de datos completamente diferentes.
            - Escalabilidad para el Cliente Final
                * Escalabilidad Horizontal: Dado que el sistema incluye un Portal Web y un CRM con potencial de alto tráfico y crecimiento de clientes (Cliente), MongoDB ofrece una escalabilidad horizontal superior. Esto significa que podemos aumentar la capacidad de la base de datos simplemente añadiendo más servidores (sharding), en lugar de depender de servidores más potentes (escalabilidad vertical de SQL).
                * Alta Disponibilidad (Modelo BASE): Se prioriza la Disponibilidad y la Tolerancia a Particiones (Modelo BASE) sobre la consistencia inmediata. Aunque las ventas (transacciones financieras) requieren alta consistencia, la mayor parte del sistema (inventario, búsquedas, leads) se beneficia de una alta disponibilidad para el usuario final.
            - Integración con el Stack Tecnológico
                * Nativo con JSON: MongoDB almacena datos en formato BSON (similar a JSON), lo que se integra naturalmente con el stack Node.js/React.js (mencionado en las ideas del proyecto), simplificando la capa de acceso a datos y reduciendo la necesidad de mapeo objeto-relacional (ORM).
                * Desarrollo Ágil: El esquema flexible es crucial para las iteraciones rápidas que se requieren en un proyecto de desarrollo continuo, permitiendo al equipo implementar cambios de funcionalidad sin demoras en la capa de persistencia.

2. Definición de Endpoints (API/Rutas)
    https://docs.google.com/spreadsheets/d/1aBAWpapqnhE8KOhbqg9rXekOGjPCbzOLhBB3XL2WaOE/edit?gid=1647885374#gid=1647885374

3. Diccionarios y Plantillas de Datos (Modelos de BD)
    https://docs.google.com/spreadsheets/d/1AVgMW6l-1pXfBZjmKCQzeQGYJTnK_Vcn_LHgw1DJwFE/edit?gid=1464622995#gid=1464622995

Carpeta del 3er trimestre: https://drive.google.com/drive/folders/1PapDVuC3iYb2KAEinOivZ5nOMV85Zz17?hl=es
