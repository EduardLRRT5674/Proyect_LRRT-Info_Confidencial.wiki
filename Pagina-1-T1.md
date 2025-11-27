(Documentos de Contexto y Alcance)

1. 📄 Resumen del Diagrama de Proceso de Negocio (BPD)
    Este BPD detalla el flujo de trabajo para la gestión de solicitudes de compra y venta de vehículos, involucrando principalmente a dos actores clave.
    (1) Roles y responsabilidades: https://docs.google.com/spreadsheets/d/1RPlJIs595CBaUFxqahOemB_grul4LI4Wrkq7wAKVKVU/edit?gid=210775760#gid=210775760 
    (2) Flujo General y Decisión Principal:
        - El proceso inicia con la tarea Registrar solicitud por parte del Cliente (Inicio: 🟢).
        - El flujo se dirige a la decisión principal: Compra o venta.
    (3) Proceso de Compra (El Cliente Compra un Vehículo)
        Si la solicitud es de Compra, el flujo es el siguiente:
        - El Administrador realiza la Seleccionar vehículo.
        - Se Verificar disponibilidad.
            * Si está No disponible, el proceso termina inmediatamente (Fin: 🔴).
        - Si está Sí disponible, se procede a Negociar precio.
        - Se realiza el Firmar contrato (superior).
        - La firma del contrato permite la ejecución de dos tareas clave: Procesar pago y Generar contrato de compra.
        - El proceso culmina con la Entregar vehículo al cliente (Fin: 🔴).
    (4) Proceso de Venta (El Cliente Vende su Vehículo al Negocio)
        Si la solicitud es de Venta, el flujo es el siguiente:
        - El Administrador procede a Evaluar vehículo y Mostrar vehículo.
        - Se verifica si el vehículo Cumple requisitos.
            * Si No cumple los requisitos, el proceso termina (Fin: 🔴).
        - Si Sí cumple, se procede a Negociar precio y condiciones.
        - Se Generar contrato de venta y se procede a Firmar contrato (intermedio).
        - El Administrador Procesar pago al cliente.
        - Finalmente, la venta se registra mediante la tarea Actualizar inventario (Fin: 🔴).

2. 🚀 Proyecto: LRRT Motors - Software de Gestión de Compraventa de Vehículos
    El proyecto LRRT Motors es un software desarrollado en el programa Análisis y Desarrollo de Software del SENA , cuyo objetivo es optimizar y automatizar la gestión integral de la compraventa de vehículos.
    (1) Problema y Objetivo Central
        El software surge para abordar los desafíos de la empresa Vehicapital , que enfrenta deficiencias por la falta de herramientas tecnológicas. Esto genera tiempos prolongados en ventas, errores en el inventario, dificultades en la retención de clientes , y una experiencia de compra limitada para el cliente final.
        - Objetivo de la Solución: LRRT Motors busca mejorar la eficiencia operativa, aumentar las ventas y ofrecer una mejor experiencia a los clientes. Está dirigido a concesionarios, lotes de autos y empresas del sector automotriz.
    (2) Alcance y Módulos Principales
        El software ofrece una plataforma centralizada y automatizada, con los siguientes módulos principales:
        - Gestión de Inventario: Permite registrar, actualizar y monitorear el stock de vehículos de forma eficiente, incluyendo clasificación y búsqueda avanzada.
        - Gestión de Ventas y Documentación: Agiliza la generación de cotizaciones, facturación, contratos y documentación legal.
        - CRM (Customer Relationship Management): Integra un sistema para el seguimiento de clientes potenciales y herramientas para fidelización y marketing.
        - Portal Web y Móvil para Clientes: Ofrece un catálogo digital , la solicitud de cotizaciones y test drives , y la gestión de compras en línea.
        - Integración con Servicios Complementarios: Conexión con entidades financieras para opciones de crédito y aseguradoras para cotizaciones de seguros.
        - Reportes y Análisis: Implementa herramientas de análisis para generar informes personalizados y dashboards interactivos para el monitoreo en tiempo real.
    (3) Aspectos de Gestión y Estado del Proyecto: https://docs.google.com/spreadsheets/d/1XD3Zj0f2yG8TTn6TYwxHTXbKCoZjn3woSS6FY0kBaN4/edit?gid=1875906760#gid=1875906760
    (4) Flujo de Proceso (BPMN)
        El flujo de trabajo operativo se modeló en un Diagrama BPMN  que detalla las rutas para la Compra y la Venta de vehículos.
        - Ambos procesos inician con el Registro de solicitud del Cliente.
        - La Compra incluye pasos de verificación de disponibilidad, negociación de precio, firma de contrato y culmina con la Entregar vehículo.
        - La Venta incluye la Evaluar vehículo, verificación de cumplimiento de requisitos, Negociar precio y condiciones, y finaliza con el Actualizar inventario tras procesar el pago al cliente.

3. 💻 Documentación Técnica: Arquitectura y Diseño del Sistema LRRT Motors
    Este documento técnico detalla los modelos de diseño, la estructura lógica y la arquitectura de despliegue del Sistema de Gestión de Compraventa de Vehículos (LRRT Motors). El proyecto se está desarrollando utilizando el Modelo en cascada.
    (1) Modelo de Casos de Uso (Funcionalidad)
        El sistema soporta interacciones clave para tres tipos de actores:
            Cliente:
                - Puede Registrarse.
                - Puede Buscar Vehículo , lo cual puede Extender a Contactar Vendedor.
                - Puede Comprar Vehículo , lo cual Incluye el Procesar Pago.
            Administrador:
                - Puede Gestionar Publicaciones.
            Usuario:
                - El Administrador hereda del actor Usuario.
    (2) Diagrama de Clases (Estructura Lógica)
        El sistema se compone de varias clases principales que modelan las entidades y procesos del negocio, incluyendo:
            - Clases de Usuario: User, Cliente, Administrador, Buyer y Seller.
            - Clases de Negocio: Vehicle, Inventory, Sale, Pay, Sure (Seguros) y Guarantee (Garantías).
            - Clases de Infraestructura: DataBaseManager para gestionar la conexión a las bases de datos.
    (3) Diagrama de Despliegue (Arquitectura Física)
        La arquitectura física propuesta para el sistema es:
            - Cliente: Accede a la Aplicación web mediante una conexión Privado W/N (probablemente Red/Internet privada).
            - Servidor Web (NGINX/Apache): Aloja la Aplicación web y la Pasarela de pago (PayPal).
            - Bases de Datos: Se utilizan bases de datos MongoDB para almacenar la Base de datos general y una Base de datos de compras separada.
            - Servicios Externos: La Pasarela de pago (Stripe/PayPal API) interactúa con el Servidor Web.
    (4) Prototipo y Diseño de Interfaz
            - Prototipo (Dashboard Admin): Muestra un Dashboard con indicadores clave en tiempo real. Los datos destacados incluyen 128 Vehículos, 42 Ventas, 86 Usuarios, y $128,950 en Ingresos.
            - Mockup (Administrador - Publicaciones): El diseño de la interfaz del Administrador para la gestión de publicaciones permite visualizar los datos del vehículo, la imagen, la fecha, el vendedor y el lugar de cada publicación, con opciones para Ver perfil, Editar y Eliminar.

4. 🚗 LRRT Motors: Sistema de Gestión de Compraventa de Vehículos
    El proyecto LRRT Motors es un software especializado en la gestión de compraventa de vehículos , desarrollado por Edward Orlando Larrota Ipuz en el programa Análisis y Desarrollo de Software del SENA.
    (1) Resumen Ejecutivo y Problema Abordado
        - Objetivo: El software busca optimizar y automatizar procesos clave como la gestión de inventarios, ventas, compras y financiación, reduciendo tiempos operativos y costos.
        - Problema Central: La empresa Vehicapital presenta deficiencias en sus operaciones debido a la falta de herramientas tecnológicas adecuadas. Esto genera tiempos prolongados para cerrar ventas y errores en la administración de stock.
        - Público Objetivo: Concesionarios, lotes de autos y empresas del sector automotriz.
        Alcance y Módulos Funcionales
    (2) El software ofrece una plataforma centralizada que aborda la gestión integral de la compraventa de vehículos, con los siguientes módulos principales:
        - Gestión de Inventario: Permite el registro, actualización y monitoreo del stock de vehículos , incluyendo la clasificación avanzada y la generación de alertas automáticas para bajos niveles de inventario.
        - CRM (Customer Relationship Management): Integra funcionalidades para el registro y seguimiento de clientes potenciales y el uso de herramientas de fidelización y marketing.
        - Gestión de Ventas y Documentación: Incluye el desarrollo de funcionalidades para agilizar la generación de cotizaciones, facturación, contratos y documentación legal.
        - Portal Web y Móvil para Clientes: Permite a los clientes explorar el inventario , solicitar cotizaciones y gestionar compras en línea de forma segura.
        - Integración con Servicios Complementarios: Conexión con entidades financieras para opciones de crédito y con aseguradoras para cotizaciones.
        - Reportes y Análisis: Implementación de herramientas para generar reportes personalizados e interactivos.
    (3) Modelo de Desarrollo y Artefactos Técnicos
        - Modelo de Desarrollo: El proyecto se piensa desarrollar bajo el Modelo en cascada.
        - Diagramas: Se han definido artefactos técnicos clave, incluyendo el Diagrama de Casos de Uso, el Diagrama de Clases y el Diagrama de Procesos de Negocio (BPMN).
        - Diseño de Interfaz: Se ha creado un Mockup para la interfaz del Administrador de Publicaciones, que muestra las opciones para ver, editar y eliminar publicaciones.
        - Entregables: Los entregables clave incluyen el software funcional, el portal web y móvil, la documentación técnica y un plan de soporte post-implementación.
    (4) Gestión y Presupuesto
        - Tiempo Estimado: La duración estimada del proyecto es de 8 a 12 meses.
        - Presupuesto: El Costo Total Estimado del proyecto asciende a $418,176,000.00.
        - Distribución del Costo: El mayor rubro son los Servicios Externos, con un costo estimado de $298,000,000.00.

5. 📋 Resumen de Historias de Usuario (LRRT Motors)
    Este documento detalla las 27 Historias de Usuario que definen las funcionalidades y los requisitos del Sistema de Gestión de Compraventa de Vehículos (LRRT Motors), organizadas por los roles que interactuarán con la plataforma.
    (1) Administrador (Historias 1 - 5)
        El rol de Administrador se enfoca en la gestión central del negocio, desde el inventario hasta la integración financiera.
            - Gestión de Inventario: Quiere registrar y actualizar el inventario de vehículos para mantener la información actualizada y precisa. El sistema debe permitir agregar, editar y eliminar vehículos, reflejando los cambios en tiempo real.
            - Reportes y Análisis: Quiere generar reportes de ventas e inventario para analizar el rendimiento del negocio y tomar decisiones informadas. Los reportes deben ser personalizables por filtros (fecha, marca, modelo) y estar disponibles en formatos PDF y Excel.
            - Alertas de Stock: Quiere recibir alertas cuando el stock de vehículos esté por debajo de un nivel mínimo para evitar desabastecimiento. El Administrador debe poder configurar este nivel mínimo para cada vehículo.
            - Gestión de Proveedores: Quiere gestionar los datos de los proveedores para garantizar que sus datos estén siempre disponibles y actualizados.
            - Integración Financiera: Quiere integrar el software con entidades financieras para ofrecer opciones de crédito a los clientes de manera automatizada. El sistema debe conectarse con al menos tres entidades y mostrar sus datos automáticamente en las cotizaciones.
    (2) Vendedor (Historias 6 - 10)
        El rol de Vendedor se centra en las actividades de CRM y agilización del proceso de venta.
            - Gestión de Leads: Quiere acceder a una lista de clientes potenciales para realizar seguimientos y aumentar las ventas.
            - Notificaciones de Interés: Quiere recibir notificaciones cuando un cliente muestre interés en un vehículo (solicite información o test drive) para contactarlo oportunamente.
            - Generación de Cotizaciones: Quiere generar cotizaciones y propuestas comerciales de manera rápida, con el objetivo de agilizar el proceso de venta.
            - Historial de Clientes: Quiere ver el historial de interacciones con cada cliente para ofrecer un servicio personalizado.
            - Registro de Ventas: Quiere poder registrar las ventas realizadas para mantener un control preciso de las transacciones.
    (3) Cliente Final (Historias 11 - 15)
        Las funcionalidades para el Cliente final se centran en la usabilidad del portal web y la toma de decisiones informada.
            - Búsqueda Avanzada: Quiere buscar vehículos por marca, modelo, año y precio para encontrar opciones que se ajusten a sus necesidades. El buscador debe ser avanzado y mostrar resultados en menos de 3 segundos.
            - Detalle de Vehículo: Quiere ver detalles completos de cada vehículo (fotos, especificaciones, estado, etc.) para tomar una decisión informada.
            - Solicitudes Rápidas: Quiere solicitar una cotización o test drive desde la plataforma para agilizar el proceso de compra, recibiendo una confirmación inmediata.
            - Comparación: Quiere comparar varios vehículos en una misma pantalla (hasta 3) para evaluar las mejores opciones.
            - Promociones: Quiere recibir notificaciones sobre promociones o descuentos, con la opción de darse de baja de estos correos.
    (4) Otros Roles: https://docs.google.com/spreadsheets/d/1oOxhmvRhmFlX3ceWVSfi-th5jb35LpzCj-FEYVuYVZ0/edit?gid=1684075258#gid=1684075258

5. ✨ Vision y Concepto: LRRT Motors
    Establece la problemática actual en el sector y propone la solución de software LRRT Motors, detallando sus módulos clave, la pila tecnológica sugerida y los diferenciadores del producto.
    (1) Problemática (El Desafío Operacional)
        La necesidad del proyecto surge de los desafíos operativos que enfrentan empresas como Vehicapital, caracterizados por:
        - Gestión Manual de Inventario: Dificultad para actualizar el stock, precios y estados de los vehículos (nuevos/usados) en tiempo real.
        - Procesos Ineficientes: Registro de clientes y documentación (contratos, historial de mantenimiento) en formatos físicos, y falta de seguimiento a leads.
        - Experiencia del Cliente Limitada: Ausencia de visualización interactiva de vehículos (360°, especificaciones técnicas) y demoras en cotizaciones y financiación.
    (2) Módulos Clave de LRRT Motors
        El software se estructura alrededor de módulos funcionales diseñados para resolver los problemas identificados: https://docs.google.com/spreadsheets/d/1fg3eC2jM1I-XeOf99LyeD-qym4OcPnXrxH8dHvsgKn8/edit?gid=845422813#gid=845422813
    (3) Tecnologías Propuestas
        El proyecto propone una pila tecnológica moderna para garantizar escalabilidad y rendimiento:
        - Frontend: React.js y Vite.
        - Backend: Node.js.
        - Base de Datos: MongoDB.
    (4) Diferenciadores y Beneficios
        LRRT Motors se distingue por:
            - Diferenciadores Clave:
                * Integración con Sistemas Externos: Verificación de historial de vehículos y APIs de bancos.
                * Movilidad: Una aplicación específica para vendedores que les permite registrar ventas desde cualquier lugar.
            - Beneficios del Proyecto:
                * Eficiencia: Automatización de la gestión de inventario y la documentación.
                * Experiencia del Cliente: Cotizaciones rápidas y una experiencia inmersiva con visualización 3D.
                * Toma de Decisiones: Provisión de datos en tiempo real para el diseño de estrategias comerciales.

6. 📝 Resumen de Tareas y Entregables del Proyecto (LRRT Motors)
    Este documento (Lista de tareas LRRT) proporciona la hoja de ruta detallada del proyecto, incluyendo el estado de avance de cada entregable hasta la fecha de corte.
    (1) Avance General del Proyecto
        - Avance Total de Entregas: 39.33%
        - Tareas Completadas: 12 de 30 actividades han sido completadas.
    (2) Entregables Completados (Documentación Técnica)
        Los siguientes entregables de la fase de documentación están marcados como Terminados con un 100% de Avance: https://docs.google.com/spreadsheets/d/1XvfAoaq9yFPDi6sRhSg6vh8P6ADRpPi-CAru_Nk3lD8/edit?gid=200666758#gid=200666758
    (3) Entregables Pendientes (0% Avance)
        La mayoría de los entregables relacionados con el diseño arquitectónico, prototipado, codificación y despliegue están clasificados como "Sin Iniciar" con un 0% de Avance: https://docs.google.com/spreadsheets/d/1Rf5HSBUz6uZHVggfjkYkaleGKdPQovK4iC4wJLIyTxI/edit?gid=1368016586#gid=1368016586

7. 🛠️ Requisitos del Sistema LRRT Motors (Funcionales y No Funcionales)
    El sistema LRRT Motors está diseñado para ser una plataforma robusta y eficiente, cubriendo las necesidades operativas de la compraventa de vehículos y adhiriéndose a estrictos estándares de calidad.
    (1) Requisitos Funcionales (RF)
    Los requisitos funcionales se agrupan en módulos de gestión clave: https://docs.google.com/spreadsheets/d/1e7YhaA-VL_hRMEqarorZO-vA2UMmottX31QN4sVQTEY/edit?gid=453648111#gid=453648111
    (2) Requisitos No Funcionales (RNF)
    El proyecto define estándares de calidad rigurosos en varias áreas técnicas y operacionales: https://docs.google.com/spreadsheets/d/1ym9VPZT0XqizXOtdB7ALZyPV5lnbb0G1nprN4K9ZFM0/edit?gid=681751969#gid=681751969

8. 📋 Requisitos del Sistema LRRT Motors (Funcionales y No Funcionales)
    Este resumen detalla los requisitos fundamentales que definen el comportamiento y los estándares de calidad del software LRRT Motors, estructurados por funcionalidad y criterios técnicos.
    (1) Requisitos Funcionales (RF)
    Los requisitos funcionales describen las tareas que el sistema debe ejecutar, agrupadas por el rol del usuario: https://docs.google.com/spreadsheets/d/1b83jcLR9ng-Qs3LraInLqEnsyOXKILPDWGvpsU-dae4/edit?gid=257698655#gid=257698655
    (2) Requisitos No Funcionales (RNF)
    Los requisitos no funcionales definen los estándares de calidad y las restricciones técnicas del sistema: https://docs.google.com/spreadsheets/d/1gsrVQNhJsRyJ1wE129VeZJrUIwhMKxoJ3EqDMFhvknM/edit?gid=1003519056#gid=1003519056

9. 🖼️ Resumen del Diagrama de Casos de Uso (LRRT Motors)
    El diagrama de Casos de Uso (Use Case Diagram) ilustra las principales funcionalidades del sistema LRRT Motors y las interacciones con sus usuarios clave (actores).
    (1) Actores Principales del Sistema
    El diagrama define los siguientes roles que interactúan con el sistema: https://docs.google.com/spreadsheets/d/1w6ZbOZVhAnSMf0fTRoRu_jm2tDhg8HFkxxLnJUEITjk/edit?gid=557883244#gid=557883244
    (2) Casos de Uso Clave (Funcionalidades)
        Las principales funcionalidades del sistema se dividen según el actor responsable:
            - Funcionalidades del Cliente
                * Registrarse: Proceso inicial para obtener acceso al portal.
                * Comprar Vehículo: Proceso central de la plataforma.
                * Inclusión: Este caso de uso siempre incluye el caso de uso Procesar Pago, lo que indica que el pago es un paso obligatorio en la compra.
                * Buscar Vehículo: El cliente puede utilizar la herramienta de búsqueda.
                * Extensión: Después de la búsqueda, el cliente tiene la opción de Contactar Vendedor (extend).
            - Funcionalidades del Administrador
                * El Administrador tiene la responsabilidad de la gestión interna y operativa del negocio:
                * Gestionar Publicaciones: Controlar la visibilidad y detalles de los vehículos en el portal.
                * Generar Contrato: Crear los documentos legales necesarios para la compraventa.
                * Gestionar Inventario: Controlar el stock de vehículos disponibles.
                * Gestionar Usuarios: Administrar los permisos y la información de los usuarios.
                * Gestionar Reportes: Generar informes de rendimiento y ventas.

Carpeta del 1er trimestre: https://drive.google.com/drive/folders/1KQD9SVgcoKY3XDZMXyIPjqC5LYqUOWRk?hl=es