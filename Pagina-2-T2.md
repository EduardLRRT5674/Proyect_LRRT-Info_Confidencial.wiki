(Documentos de Metodología y Arquitectura)

1. 🏛️ Resumen del Diagrama de Clases (LRRT Motors)
        El Diagrama de Clases (Class Diagram) define la estructura lógica y estática del software LRRT Motors, mostrando las entidades clave del negocio y las relaciones que las conectan.
        (1) Clases de Infraestructura y Base
            - El diagrama establece una arquitectura de clases modular:
                * Usuario (User): Es la clase base, de la cual heredan todos los actores del sistema. Esto garantiza que todos los usuarios compartan atributos comunes (como credenciales de acceso).
                * Clases Heredadas: Cliente, Administrador, Buyer (Comprador) y Seller (Vendedor) son especializaciones de User.
                * DataBaseManager: Clase de infraestructura dedicada a la persistencia de datos, con operaciones explícitas como Connect(), Disconnect(), Query() y Commit().
        (2) Clases de Negocio Centrales (Entidades)
            - Las entidades clave que modelan la compraventa de vehículos son: https://docs.google.com/spreadsheets/d/1R3cuh1wnTy_XCc4Rb8sVvigCM8dMzBcOvtT1A1HHTkI/edit?gid=1912694003#gid=1912694003
        (3) Principales Asociaciones y Flujo
            - Las relaciones entre las clases definen el flujo de datos del sistema:
                * El Administrador interactúa con el Inventario, gestionando la lista de Vehicles.
                * Un Vehicle puede ser asociado a varios Users (o a la clase base, para seguimiento).
                * El evento central es la Sale, que requiere de un Buyer (Cliente) y un Seller (Vendedor), está ligada a un Vehicle específico y culmina con un Pay.

2. 🌐 Resumen del Diagrama de Despliegue (LRRT Motors)
        El Diagrama de Despliegue (Deployment Diagram) describe la arquitectura física del sistema LRRT Motors, mostrando cómo los componentes del software se distribuyen a través de los nodos de hardware y software en el entorno de producción.
        El sistema adopta una arquitectura de tres o más capas, separando la presentación, la lógica del negocio y la persistencia de datos:
        (1) Nodos de la Arquitectura: https://docs.google.com/spreadsheets/d/1NKttTOEAK2_hf0YjVNmcncIMobI63EWxioCZdabrdAc/edit?gid=411313802#gid=411313802
        (2) Flujo de Comunicación
            - Acceso del Cliente: El Cliente accede a la Aplicación web alojada en el Servidor Web a través de una conexión identificada como Privado W/N (Red/Internet privada o controlada).
            - Persistencia de Datos: El Servidor Web se comunica directamente con el nodo de Base de Datos para leer y escribir información del inventario, ventas y usuarios.
            - Transacciones Financieras: El Servidor Web es el encargado de interactuar con el nodo externo de Pasarela de Pago (Stripe/PayPal API) para procesar las transacciones de compra de vehículos, asegurando que los datos sensibles sean manejados por la API.
        
3. 💰 Resumen del Presupuesto del Proyecto (LRRT Motors)
        Este documento detalla el plan financiero del proyecto LRRT Motors, incluyendo la información general, el desglose de costos y la proyección de riesgos financieros.
        (1) Datos Generales del Proyecto: https://docs.google.com/spreadsheets/d/1aNqtbD8TaTpR61aHms59Sm5-OwmAjotnIfwu7RO7G9I/edit?gid=1126701899#gid=1126701899
        (2) Presupuesto Inicial Estimado
            El Costo Estimado Inicial Total para el desarrollo del proyecto LRRT Motors es de $418,176,000.00.
            Desglose de Costos por Categoría: https://docs.google.com/spreadsheets/d/1cProlOp0taAN96CbLkSBmg-oYYD8Q0TJUqATvm2I-cs/edit?gid=444227653#gid=444227653 Nota: La categoría de Servicios Externos representa la mayor parte del presupuesto (más del 71%), lo que sugiere una alta dependencia en la subcontratación o consultoría especializada.
        (3) Análisis de Riesgos Financieros
            El documento identifica varios riesgos financieros, operativos y de mercado. Las principales estrategias de mitigación son:
            - Riesgos Financieros Comunes: Establecer reservas presupuestarias para cubrir sobrecostos inesperados.
            - Riesgos Operativos: Implementar un Sistema de Monitoreo y Pruebas de Calidad (QA) exhaustivas para reducir errores y bugs en el desarrollo.
            - Riesgos de Integración: Mantener una Comunicación constante con los proveedores externos (entidades financieras/Pasarelas de Pago) y probar las APIs antes de la implementación.
            - Riesgos de Mercado: Realizar Investigación de Mercado continua para ajustar los precios y la oferta de servicios a la demanda del sector automotriz.

4. 🌊 Modelo en Cascada (Waterfall Model)
        El Modelo en Cascada es un enfoque metodológico de desarrollo de software que organiza rigurosamente el proceso en etapas secuenciales. Es el modelo original del ciclo de vida del software y la base de muchos otros modelos.
        (1) Concepto y Origen
            - Definición: Ordena las etapas de manera estricta; el inicio de cada etapa debe esperar la finalización de la etapa anterior. Al concluir cada fase, se realiza una revisión final para determinar si el proyecto está listo para avanzar.
            - Metáfora: La palabra "cascada" sugiere, mediante la fuerza de la gravedad, el gran esfuerzo necesario para introducir un cambio en las fases más avanzadas de un proyecto.
            - Historia: Fue propuesto originalmente por Winston W. Royce en 1970 y posteriormente revisado por Barry Boehm e Ian Sommerville.
        (2) Fases Secuenciales Típicas
            El modelo sigue un flujo lineal estricto, donde el resultado de una fase es el insumo de la siguiente. Un ejemplo de estas fases es:
            - Análisis de requisitos
            - Diseño del sistema
            - Diseño del programa
            - Codificación
            - Pruebas
            - Despliegue del programa
            - Mantenimiento
        (3) Ventajas (Por qué usarlo): https://docs.google.com/spreadsheets/d/1RCAJdOhuQY5RQmhWGqfmEWei5XWrGIrcsViT3IdTiLc/edit?gid=1490835482#gid=1490835482
        (4) Desventajas y Riesgos
            El modelo presenta riesgos significativos debido a su rigidez:
            - No linealidad: Rara vez un proyecto sigue una secuencia lineal en la vida real, lo que puede llevar a una mala implementación y, potencialmente, al fracaso.
            - Retrasos en la Operación: El proceso de creación tarda mucho tiempo, ya que el software no se opera hasta que está completo y pasa por el proceso de prueba.
            - Aumento de Costos: Cualquier error (especialmente de diseño) detectado en la fase de Pruebas conduce necesariamente al rediseño y nueva programación del código afectado, aumentando los costos del desarrollo.
            - Restricción de Flujo: Una etapa determinada no se puede llevar a cabo a menos que la etapa anterior se haya culminado por completo.
        (5) Variantes
            Existen variantes del Modelo en Cascada que buscan mitigar sus desventajas, como:
            - Cascada que hace uso de prototipos.
            - Cascada con fases solapadas.
            - Cascada con reducción de riesgos.

5. 💰 Resumen Financiero: Presupuesto Anual (LRRT Motors)
        Este resumen consolida la información financiera de los documentos de presupuesto, detallando la estimación oficial del proyecto y el pronóstico anual de ingresos y gastos.
        (1) Presupuesto Estimado Oficial del Proyecto
            - El costo total estimado para la implementación del proyecto LRRT Motors es de $418,176,000.00.
            - Desglose de Costos por Categoría: https://docs.google.com/spreadsheets/d/1sHKq-eXIzSdTdkIe3aRzEEeouFRSRM29BJlBOOGTr0Y/edit?gid=1513218967#gid=1513218967
        (2) Detalle de Recursos Humanos (HR)
            Aunque la categoría "Recursos Humanos" está presupuestada inicialmente en $28 millones, el detalle por rol indica una inversión mucho mayor, sugiriendo un costo total estimado del Equipo de Desarrollo de $883,584,000 anualmente (a razón de $73,632,000 mensuales, incluyendo roles Senior, Junior, Arquitecto y Director de Proyecto).
        (3) Resumen Anual de Gastos e Inversión (Forecast)
            El análisis detallado de la hoja de cálculo proyecta una gran inversión y un alto gasto en recursos de desarrollo a lo largo de 12 meses: https://docs.google.com/spreadsheets/d/1hM886-xizJm30kNCU7I7VHZqNuR_FDAEbIwiW1XR0EY/edit?gid=1994397116#gid=1994397116
        

Carpeta del 2do trimestre: https://drive.google.com/drive/folders/1KKXVdzMfJYMZtn5f9LTxNGzbQxwNIM8E?hl=es