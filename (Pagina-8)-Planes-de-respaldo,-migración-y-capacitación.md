1. Plan de Respaldo y Recuperación (DRP)
El Plan de Respaldo y Recuperación ante Desastres es el mecanismo de seguro del proyecto y atiende directamente al Requisito No Funcional (RNF) de Disponibilidad ("99.9% uptime").

Este plan define dos métricas críticas para el negocio:

RTO (Recovery Time Objective): Es el Tiempo Objetivo de Recuperación, que establece el tiempo máximo que el sistema puede estar inactivo después de un desastre. Un valor bajo (ejemplo: 4 horas) significa que el equipo de soporte debe ser capaz de restaurar las operaciones en ese período, lo cual es vital para una plataforma de ventas en tiempo real como LRRT Motors.

RPO (Recovery Point Objective): Es el Punto Objetivo de Recuperación, que define la cantidad máxima de datos que el negocio está dispuesto a perder (ejemplo: 15 minutos). Este valor determina la frecuencia con la que se deben realizar las copias de seguridad de la Base de Datos NoSQL, asegurando que las transacciones de ventas y el inventario estén protegidos.

El plan exige la realización de simulacros de restauración con una frecuencia definida (ejemplo: trimestralmente). Esto valida la Mantenibilidad del sistema, asegurando que el proceso de recuperación funcione en la práctica y no solo en el papel.

2. Plan de Migración de Software
El Plan de Migración detalla la estrategia de transición desde el entorno de desarrollo o pruebas (staging) hacia el entorno de producción final. Su objetivo primordial es minimizar el tiempo de inactividad de la plataforma durante el proceso de despliegue.

El criterio de éxito más importante de este plan es la integridad y consistencia del 100% de los datos migrados, especialmente para la Base de Datos NoSQL y la información de Inventario y Clientes. La migración debe incluir el movimiento de la API Backend, el Frontend y la configuración de servicios críticos como NGINX.

Un componente esencial es el Procedimiento de Reversión (Rollback). Este plan de contingencia define los pasos claros para volver al entorno original en caso de que las pruebas post-migración (como las pruebas de rendimiento o de funcionalidad) detecten un fallo crítico. Este protocolo es crucial para proteger la Fiabilidad del sistema ante fallos inesperados.

3. Plan de Capacitación y Formación
Este plan se centra en el factor humano, asegurando que los usuarios internos (Administradores, Vendedores, Soporte) puedan utilizar el sistema de manera efectiva, lo cual es vital para cumplir con el RNF de Usabilidad.

Los Objetivos de Aprendizaje deben ser medibles. Por ejemplo, se espera que el usuario final pueda ejecutar todos los flujos de trabajo clave (como crear cotizaciones o registrar ventas) al finalizar la formación. Esto también está directamente relacionado con la métrica de Curva de aprendizaje no mayor a 2 horas para los usuarios básicos, según la documentación de Requisitos No Funcionales.

La capacitación debe estar segmentada por roles para enfocarse en los permisos y funcionalidades específicos de cada usuario. Finalmente, el plan requiere una medición del impacto después del despliegue, como evaluar la reducción de errores de entrada de datos o la disminución de llamadas a la mesa de ayuda. Un resultado positivo en esta medición valida la calidad de la interfaz de usuario y la efectividad del Manual de Usuario.

https://docs.google.com/document/d/1kr0Sb433JOLpMf6oMI3SCIRKOn4typgR/edit?usp=drive_link&ouid=102662235755700416865&rtpof=true&sd=true
https://docs.google.com/document/d/1Qi_-JwJjfHbG3rJbWdQ6PmUFrwIPKmH4/edit?usp=drive_link&ouid=102662235755700416865&rtpof=true&sd=true
https://docs.google.com/document/d/1wElnDz-eFP9MydrzBBlFkEv9_5ZNZY9-/edit?usp=drive_link&ouid=102662235755700416865&rtpof=true&sd=true