1. Diagrama de Casos de Uso (Use Case Diagram LRRT) Este diagrama modela la funcionalidad del sistema desde la perspectiva del usuario.
Actores: 
- Cliente: El actor principal que interactúa con el sistema para buscar y comprar vehículos.
- Usuario: Un actor base que es la generalización de Administrador. Implica que un Administrador es un tipo de Usuario.
- Administrador: Encargado de las tareas de gestión, como Gestionar Publicaciones.

Casos de Uso Principales:
- Registrarse: Permite al Cliente obtener acceso al sistema.
- Buscar Vehículo: La función central para que el Cliente encuentre vehículos.
- Comprar Vehículo: Proceso para adquirir un vehículo.
- Gestionar Publicaciones: Tarea administrativa realizada por el Administrador.

Relaciones Importantes:
- <<Extend>>: La relación entre Buscar Vehículo y Contactar Vendedor (con el punto de extensión marcado) indica que la opción de Contactar Vendedor es un comportamiento opcional que puede ser invocado en un punto específico del caso de uso base (Buscar Vehículo).
- <<Include>>: La relación entre Comprar Vehículo y Procesar Pago indica que Procesar Pago es un comportamiento mandatorio que se ejecuta como parte del caso de uso base (Comprar Vehículo).

https://drive.google.com/file/d/1GORUNdKfSoWIDcf7yvdVxmJrUm-L_nkJ/view?usp=drive_link

2. Diagrama de Proceso de Negocio (Business Process Diagram LRRT) Este diagrama detalla los pasos y el flujo de trabajo involucrados en la compra/venta de vehículos, separando las responsabilidades entre los actores.

Pools/Carriles (Lanes):
- Cliente: Realiza la solicitud inicial y participa en las decisiones de compra.
- Administrador/Agendamiento de Compra/Venta de Vehículos: Maneja los procesos internos de evaluación, negociación, contratación y actualización de inventario.
- Flujo de Venta (Iniciado por Cliente con 'Venta'): Registrar solicitud. Evaluar vehículo (por el Administrador). Si Cumple requisitos, se procede a Mostrar vehículo y luego a Negociar precio y condiciones. Se Genera contrato de venta. Se Procesa pago al cliente. Finalmente, se Actualiza inventario (fin del proceso de venta interna).
- Flujo de Compra (Iniciado por Cliente con 'Compra'):Registrar solicitud. Seleccionar vehículo. Verificar disponibilidad. Si está Disponible (Sí): Negociar precio, Generar contrato de compra, Procesar pago, y Entregar Vehículo. Si No Disponible (No): El proceso termina. Nota: Hay una inconsistencia en el diagrama donde Firmar Contrato aparece dos veces sin una clara distinción de si es de compra o venta en el camino, y parece ser omitido en el camino de la venta. Se recomienda clarificar la función exacta y ubicación de cada actividad.

https://drive.google.com/file/d/1k876BRhTXXNzpWT5fmsaw6Zc5G2WRQEB/view?usp=drive_link

3. Diagrama de Clases (Class Diagram LRRT) Este diagrama es el plano estructural del sistema, mostrando las entidades de datos y sus relaciones.
Clases Clave y sus Responsabilidades:
- User/Usuario: La clase central (abstracta o base) con atributos comunes (Name, Surname, ID, Email, Password, Role) y métodos para registro, edición y consulta de usuarios.
- Client, Administrator, Buyer, Seller: Heredan de la clase User, añadiendo atributos y métodos específicos para su rol (e.g., Client tiene RegisterCustomer(), Seller tiene Commission, Buyer tiene PaymentMethodPref).
- Vehicle: Representa los vehículos con detalles como Make, Model, Year, Price, y Availability.
- Inventory: Gestiona la cantidad y estado de los vehículos (VehicleId, Quantity).
- Sale/Pay: Clases que modelan las transacciones y pagos, incluyendo el método de pago y el monto.
- Guarantee/Sure: Clases relacionadas con la gestión de garantías y seguros para los vehículos.

Relaciones:
- Herencia: Client, Administrator, Buyer, y Seller heredan de User (indicado por la flecha abierta $\triangle$).
- Asociación: Las líneas simples o con navegabilidad (no mostrada explícitamente en todas) indican cómo las clases están relacionadas (e.g., un Seller puede tener una Commission, o una Sale está asociada a un Buyer).

https://drive.google.com/file/d/1P0G9qQeCq6JHv7g5Gjfkk81wnp1wStnr/view?usp=drive_link

4. Diagrama de Despliegue (Deployment Diagram LRRT) Este diagrama muestra la arquitectura física de hardware y software del sistema.

Nodos de Hardware:
- Cliente: Representa el dispositivo del usuario final.
- Servidor web (Node.js): El hardware donde reside la lógica de la aplicación.
- Bases de datos (MongoDB): El servidor donde se almacenan los datos.
- Pasarela de pago (Stripe/PayPal API): Un servicio externo.

Artifacts de Software:
- Aplicación web: Reside en el nodo Cliente (la interfaz de usuario) y en el Servidor web (la lógica de backend).
- Pasarela de pago (PayPal): Reside en el Servidor web para interactuar con la Pasarela de pago (Stripe/PayPal API).
- Base de datos / Base de datos de compras: Los archivos de datos almacenados en el nodo Bases de datos.

Asociaciones:
- Privado W/N (Red Privada): Conecta al Cliente con el Servidor web, implicando una comunicación segura o interna.
- Conexiones no etiquetadas: Conectan el Servidor web con las Bases de datos y la Pasarela de pago externa, mostrando las dependencias de software.

https://drive.google.com/file/d/1nsOrF4DYR1rNCnyrglnP39lMNccJH5mP/view?usp=drive_link