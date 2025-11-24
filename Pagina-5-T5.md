1. Documento de Arquitectura del Sistema (DAS) LRRT Motors
Este documento detalla la estructura y los componentes del sistema LRRT Motors, una plataforma de compraventa de vehículos diseñada para digitalizar los procesos tradicionales y ofrecer una solución web y móvil segura.
- Problema Resuelto: Falta de control, verificación de usuarios y seguridad en la compraventa de vehículos a través de redes sociales o sitios no especializados.
- Solución Propuesta: Una plataforma centralizada que integra una API RESTful, un frontend web y una aplicación móvil sincronizados en tiempo real.
- Estilo Arquitectónico: Arquitectura en Capas (3 niveles) y patrón MVC (Modelo-Vista-Controlador).
- Tecnologías Clave: Backend: Node.js + Express. Base de Datos: MongoDB. Móvil: React Native (Android). Frontend: React.js + Vite.js
- Librerías Destacadas: bcryptjs (cifrado), jsonwebtoken (autenticación JWT), y Multer (subida de imágenes).

2. Plan de pruebas LRRT Motors
El Plan de Pruebas Unitarias tiene como objetivo verificar el correcto funcionamiento de cada módulo individual del sistema LRRT Motors (Frontend web, Aplicación móvil y Backend API REST) antes de la integración final.
- Objetivos Principales: Garantizar que los componentes cumplan con los requisitos, detectar errores en etapas tempranas y asegurar la calidad del código mediante pruebas automatizadas y manuales.
- Alcance: Cubre pruebas unitarias para formularios/vistas del Frontend, flujos de usuario de la Aplicación Móvil, y validaciones/controladores/rutas del Backend (Node.js/Express/MongoDB).
- Casos de Prueba: Incluye tablas detalladas de casos para: Frontend (Web) y Móvil: Flujos de Login, Registro, creación/edición/eliminación de Vehículos, Transacciones, Mensajes y Reportes. Backend (API REST): Validación de endpoints de autenticación (generación de Token JWT), operaciones CRUD de Usuarios y Vehículos, y gestión de Reportes, con sus códigos de error esperados (ej., 401, 404).

3. Plantilla para el Plan de Respaldo y Recuperación (DRP)
Esta plantilla define la estrategia y los procedimientos para la copia de seguridad (backup) de los datos y la restauración (recovery) del sistema ante un desastre, asegurando la continuidad del negocio.
- Métricas Clave: Establece el RTO (Recovery Time Objective - tiempo máximo para restablecer el servicio, ej: 4 horas) y el RPO (Recovery Point Objective - máxima pérdida de datos aceptable, ej: 15 minutos).
- Estrategia de Respaldo: Define la frecuencia y el contenido de los respaldos: Completo (Semanal), Incremental/Diferencial (Diario), y Transaccional (Cada 15 minutos).
- Ubicación: Aplica la regla 3-2-1 (3 copias, 2 medios diferentes, 1 copia off-site).
- Procedimiento de Recuperación: Protocolo detallado que incluye pasos para la evaluación del fallo, la preparación del entorno, la restauración de la Base de Datos y la Aplicación, las pruebas de verificación y la puesta en producción.

4. Plantilla para el Plan de Migración de Software
Esta plantilla documenta los pasos necesarios para migrar el sistema de un Entorno de Origen a un Entorno de Destino (ej., de un servidor local a la Nube AWS).
- Metas: Minimizar el tiempo de inactividad, garantizar la integridad y consistencia del 100% de los datos migrados, y retirar el entorno de origen (decommissioning).
- Análisis de Componentes: Inventario de los componentes críticos a migrar (Base de Datos, Aplicación Backend, Almacenamiento), especificando su estado actual (AS-IS) y futuro (TO-BE).
- Estrategia: Define el Tipo de Migración (Lift & Shift, Replatforming), el mecanismo de datos (ej., Snapshot, replicación en vivo) y la estrategia de despliegue (Cutover).
- Plan de Contingencia (Rollback): Describe los criterios de fallo y el procedimiento de reversión para volver al entorno de Origen si la migración no es exitosa.

5. Plantilla para el Plan de Capacitación y Formación
Esta plantilla está diseñada para definir la estrategia y la logística de la capacitación de los Usuarios y Equipos de Soporte en el uso del sistema LRRT Motors.
- Audiencia Objetivo: Clasifica los grupos (Usuarios Finales, Supervisores, Personal de Soporte, Administradores de DB) y define el nivel de capacitación requerido para cada uno (Básico, Intermedio, Experto).
- Objetivos de Aprendizaje: Establece metas medibles (ej., el usuario final podrá ejecutar el 100% de los flujos de trabajo clave).
- Contenido: Estructura la capacitación en Módulos/Sesiones, con duración estimada, temas clave y material de soporte (Guía Rápida, Video Tutorial).
- Evaluación: Describe mecanismos de evaluación del aprendizaje (cuestionarios/exámenes), de la eficacia (encuestas de satisfacción) y de la medición del impacto (seguimiento del uso del sistema y reducción de errores).

6. Plantilla para el Manual de Instalación
Este manual es una guía para la instalación y configuración inicial del software en el servidor o estación de trabajo, dirigido a personal técnico y administradores de sistemas.
- Requisitos Previos: Detalla los requisitos mínimos y recomendados de Hardware (CPU, RAM, Espacio en Disco) y Software (SO Compatible, Motor de Base de Datos como MySQL, Entorno de Ejecución como JRE).
- Procedimiento de Instalación: Cubre la preparación del entorno, la ejecución del instalador y los pasos de configuración posterior, como la verificación de servicios y la configuración de puertos de red (ej: Puerto 8080) en el firewall.
- Solución de Problemas: Incluye una sección de Troubleshooting con errores comunes (ej., Problema de conexión a DB, Puerto Ocupado) y su solución, así como los pasos para verificar que la instalación haya sido exitosa.

7. Plantilla Manuales de Usuario LRRT Motors
A pesar de llevar el nombre de "LRRT Motors", el contenido de este documento es un manual de usuario para una Aplicación de Certificados que permite a los usuarios validar su identidad y descargar certificados PDF de cursos realizados con SINAPSIS TECHNOLOGIES.
- Propósito del Contenido: Validar la identidad y descargar certificados con detalles del curso, datos del participante y un código único de verificación.
- Requisitos: Dispositivo con acceso a internet, navegador web actualizado y el documento de identidad utilizado en el curso.
- Pasos Principales: Acceso a la plataforma web, validación de identidad con el número de documento y descarga automática del certificado en formato PDF.

Carpeta del 5to trimestre: https://drive.google.com/drive/folders/1UtsAJB_qRUZ_y249xoXQL85PHoxpni_9?hl=es