1. Diagrama de Procesos de Negocio
Este diagrama muestra el flujo de trabajo detallado para las operaciones de compra y venta de vehículos.

Flujo de Venta (Cliente vende a la Administración)
Registrar Solicitud (Cliente).

El flujo se bifurca en Venta.

Evaluar Vehículo (Administración): Se verifica el estado y la documentación del vehículo.

El flujo verifica la condición: ¿Cumple Requisitos?

No: El proceso finaliza (se rechaza la venta).

Sí:

Mostrar Vehículo (Administración): Se publica para la venta (posiblemente).

Negociar Precio y Condiciones (Administración).

Generar Contrato de Venta (Administración).

Procesar Pago al Cliente (Administración).

Actualizar Inventario (Administración): El vehículo pasa a formar parte del stock.

El proceso de venta finaliza.

Flujo de Compra (Cliente compra a la Administración)
Registrar Solicitud (Cliente).

El flujo se bifurca en Compra.

Seleccionar Vehículo (Cliente/Administración).

Verificar Disponibilidad (Administración).

No Disponible: El proceso finaliza.

Sí Disponible:

Negociar Precio (Administración/Cliente).

Firmar Contrato (Cliente/Administración).

Generar Contrato de Compra (Administración).

Procesar Pago (Cliente).

Entregar Vehículo (Administración).

El proceso de compra finaliza.

2. Diagrama de Casos de Uso (UML)
Este diagrama modela las funcionalidades que el Sistema ofrece a sus diferentes Actores.

👤 Actores del Sistema
Cliente: El usuario final que interactúa para comprar o vender.

Administrador: Encargado de la gestión y operación del sistema (por ejemplo, publicaciones, contratos).

Usuario: El actor base del que hereda el Administrador (la flecha indica que el Administrador es un tipo de Usuario y hereda sus posibles funcionalidades, aunque no se muestren casos de uso directos para Usuario).

⚙️ Funcionalidades (Casos de Uso)
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
Caso de Uso | Actores Principales | Descripción | Relaciones
-- | -- | -- | --
Registrarse | Cliente | Permite a un nuevo cliente crear una cuenta en el sistema. | Ninguna
Buscar Vehículo | Cliente | Permite al cliente buscar vehículos disponibles en la plataforma. | <<Extend>> Contactar Vendedor
Contactar Vendedor | Cliente | Permite al cliente contactar a un vendedor para obtener más detalles. Se activa como una extensión opcional durante o después de la búsqueda. | Es una extensión de Buscar Vehículo
Comprar Vehículo | Cliente | Inicia el proceso de adquisición formal de un vehículo. | <<Include>> Procesar Pago
Procesar Pago | Cliente | Maneja la transacción de pago. Este paso es obligatorio para completar la compra. | Es incluido en Comprar Vehículo
Gestionar Publicaciones | Administrador | Permite al administrador añadir, modificar o eliminar los anuncios de vehículos en la plataforma. | Ninguna

<!--EndFragment-->
</body>
</html>