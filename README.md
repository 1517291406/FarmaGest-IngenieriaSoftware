 FarmaGest — Sistema de Gestión de Inventario y Ventas para Farmacia Comunitaria

Asignatura: Ingeniería de Software I
Universidad: Universidad Abierta para Adultos (UAPA)
Facilitadora: Yasnalla Rivero Peña
Metodología: Marco de trabajo ágil SCRUM

Descripción del Proyecto

FarmaGest es una solución de software diseñada para optimizar el control operativo de una farmacia comunitaria, resolviendo problemáticas como el descontrol de inventario, pérdidas por medicamentos vencidos, lentitud en la facturación manual y falta de trazabilidad por usuario.

Módulos Principales Implementados

1. Gestión de Usuarios: Autenticación segura, control de acceso basado en roles (Administrador y Cajero/Farmacéutico) y administración CRUD de cuentas.
2. Gestión de Medicamentos e Inventario: Registro, consulta, modificación y control de existencias (stock), precios y fechas de vencimiento.
3. Registro de Ventas y Facturación: Emisión rápida de comprobantes de venta con descuento automático de inventario en la base de datos mediante disparadores (triggers).

Tecnologías y Herramientas Utilizadas

• Lenguaje y Framework: C# (.NET / Windows Forms)
• Base de Datos: Microsoft SQL Server (ADO.NET, Procedimientos Almacenados y Triggers)
• Modelado UML y Arquitectura: Visual Paradigm Online
• Gestión Ágil y Control de Versiones: Git, GitHub y GitHub Projects (Scrum)

Arquitectura del Sistema

El sistema implementa una Arquitectura Cliente-Servidor en Capas:
• Capa de Presentación: Interfaces gráficas de escritorio (Windows Forms).
• Capa de Lógica de Negocio y Entidades: Clases orientadas a objetos (Usuario, Medicamento, Venta, DetalleVenta) con reglas de validación.
• Capa de Acceso a Datos: Comunicación desacoplada hacia SQL Server mediante ADO.NET y procedimientos almacenados.

Gestión del Proyecto (Scrum)

El desarrollo se planificó en Sprints gestionados mediante GitHub Projects e Issues, priorizando el valor funcional desde el levantamiento de requisitos hasta la entrega de los módulos operativos.
