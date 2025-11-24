1. Definición de Requisitos y Historias de Usuario
Esta sección establece el alcance y las funcionalidades clave del sistema.
- Requerimientos Funcionales (RF): Autenticación y Perfil: Registro, inicio de sesión, recuperación de contraseña, y gestión de perfil de usuario (ver/editar datos personales y contraseña). Gestión de Vehículos: Publicar, editar y eliminar vehículos en venta, además de ver el catálogo, buscar y filtrar por criterios como marca, modelo, precio, tipo y ubicación. Comunicación: Sistema de Chat directo entre comprador y vendedor, y envío de Notificaciones push/en la app para mensajes nuevos u ofertas. Otras Funciones: Gestión de Favoritos, Agendamiento de Citas, Calificación de Usuarios tras una transacción y Panel de Administración.

- Requerimientos No Funcionales (RNF): Rendimiento: Las búsquedas deben completarse en menos de 2 segundos y las respuestas del backend no deben superar los 1.5 segundos. Seguridad: Las contraseñas se deben almacenar encriptadas y se debe proteger la información del usuario (e.g., doble autenticación, cumplimiento con normativas de datos). Disponibilidad y Compatibilidad: La aplicación debe estar disponible el 99.9% del tiempo y ser compatible con Android 10+ e iOS 13+. Historias de Usuario (HU) y Pruebas: Las historias detallan el perfil, necesidad y propósito (ej. garantizar el acceso seguro a los servicios). Cada historia cuenta con un Caso de Prueba (PRU) definido para su validación (ej. PRU_001: Validar ingreso con credenciales correctas e incorrectas).

2. Decisión sobre Base de Datos
- El sistema LRRT Motors utiliza un enfoque de base de datos Relacional (SQL).
- Motivación de la Elección: La base de datos relacional se eligió por su estructura clara, su capacidad para garantizar la integridad de los datos (modelo ACID) y la facilidad para ejecutar consultas complejas.
- Modelo vs. Esquema: Se prefirió su esquema fijo (estructurado) sobre el esquema flexible de las bases de datos NoSQL, considerando que el sistema no requiere escalabilidad horizontal extrema y valora la consistencia de los datos.

3. Modelado de Datos (Diccionarios y Entidades)
- Esta sección resume la arquitectura de la base de datos a través de sus Diccionarios de Datos y Plantillas.
- Entidades Principales: Vehicles, User, Admin, Clients (compradores/vendedores), Profile, Role, y User_status.
- Definición de Atributos: Para cada entidad, se definen atributos con: Tipo de Dato: Ej. INT, VARCHAR(30), BOOLEAN, YEAR. Restricciones: Uso de PRIMARY KEY, FOREIGN KEY (ej. User_FK en Admin, Clients, Profile), UNIQUE, y AUTO INCREMENT para asegurar la integridad y unicidad de los registros. Descripción Detallada: Se incluye la descripción del atributo en español (ej. Vehicles_ID: Identificación del vehículo, User_Password: Contraseña del usuario).

4. Definición de Endpoints (API)
- Esta es la documentación de la API del sistema, detallando las rutas y métodos para interactuar con los datos.
- Estructura CRUD: La mayoría de las entidades (User, Admin, Buyer, Seller, Vehicles, Profile, Role, User_status) exponen las Operaciones CRUD (Create, Read, Update, Delete).
- Ejemplos de Endpoints: Creación: POST a rutas como vehicles/add, user/add, auth/register.
- Lectura/Consulta: GET a rutas como vehicles/showAll (muestra todos) o user/show/(:id) (muestra por ID).
- Actualización: PUT/PATCH a rutas como user/update/(:id).
- Eliminación: DELETE a rutas como vehicles/destroid/(:segment).
- Consultas SQL de Muestra: Para cada operación se especifica la consulta SQL correspondiente (ej. INSERT INTO my_project.vehicles (...) o UPDATE my_project.users SET name='...' WHERE id=1;).

5. Modelos de Calidad y Evaluación
- Esta sección documenta el modelo de calidad adoptado y los resultados de la evaluación del software.
- Modelo de Calidad Elegido: ISO/IEC 25000 (SQuaRE). Este estándar se centra en la calidad del producto de software y mide ocho características clave, incluyendo adecuación funcional, fiabilidad, usabilidad, eficiencia, mantenibilidad y portabilidad.
- Nota: El documento también diferencia entre Calidad a nivel de Proceso (ej. CMMI), Calidad a nivel de Producto (ej. McCall) y Calidad en Uso (ej. experiencia del usuario).
- Evaluación de Calidad (ISO/IEC 25010): Objetivo: Determinar el nivel de calidad de la versión 1.0.0 de LRRT Motors y verificar el cumplimiento con la norma ISO/IEC 25010, con el fin de decidir si está lista para el despliegue en producción. Método: Se realizaron Revisión de código, Pruebas Funcionales, Pruebas de Rendimiento (50 usuarios concurrentes), Encuestas de Usabilidad (a 10 usuarios) y Pruebas de Seguridad.
- Resultados Clave (Ejemplo): Calidad General: 8.0/10. Completitud Funcional: 90% (45/50 requisitos implementados). Disponibilidad: 99.2%. Satisfacción del Usuario (CSAT): 8.2/10.
- Lista de Chequeo ISO 25010: Una herramienta de verificación para evaluar las subcategorías de calidad, incluyendo la Adecuación Funcional (completitud, corrección), Rendimiento (comportamiento temporal, capacidad), Seguridad (confidencialidad, integridad), Usabilidad, Mantenibilidad y Portabilidad.

Carpeta del 4to trimestre: https://drive.google.com/drive/folders/1C_gHE9UUjxQtJOQCmAB52SQ7zVpqkipd?hl=es