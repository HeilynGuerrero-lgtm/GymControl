# GymControl
  GymControl es una plataforma web administrativa, diseñada bajo un enfoque mobile-first, orientada a la gestión integral de gimnasios pequeños y medianos. El sistema tiene como finalidad digitalizar y centralizar procesos operativos que tradicionalmente se gestionan de forma manual (cuadernos, hojas de cálculo), proporcionando control, trazabilidad de la información y apoyo a la toma de decisiones.
  GymControl se concibe como una solución modular, orientada a resolver necesidades operativas reales del sector fitness, priorizando usabilidad, control administrativo y facilidad de adopción tecnológica.

# Objetivo del proyecto
Desarrollar una solución tecnológica ligera, adaptable y escalable que permita a los gimnasios:
  - Gestionar afiliados y controlar su estado de suscripción.
  - Registrar y auditar ingresos diarios derivados de mensualidades y ventas.
  - Administrar inventario básico de productos.
  - Implementar control de acceso mediante roles y permisos.
  - Facilitar la cotización de productos y servicios mediante integración con WhatsApp.

# Público objetivo
  - Gimnasios pequeños y medianos.
  - Centros de acondicionamiento físico.
  -  Boxes de entrenamiento y estudios fitness que no cuentan con sistemas administrativos especializados.

# Funcionalidades principales
# 1. Módulo público
  - Visualización de información general del gimnasio (ubicación, dirección, galería fotográfica).
  - Catálogo de productos y servicios.
  - Carrito temporal de cotización.
  - Redirección a WhatsApp con mensaje predefinido para solicitud de información.

# 2. Admin Panel
> Modulo de Gestión de afiliados
  - Registro, consulta y actualización de afiliados mediante número de identificación.
  - Control de estados de afiliación: activo, próximo a vencimiento y vencido.
  - Gestión de fechas de pago y vencimiento.
  - Historial de pagos asociado a cada afiliado
    
> Modulo de Gestion de ventas y caja
  - Registro de pagos por mensualidad y pagos diarios.
  - Registro de ventas de productos.
  - Consolidación de ingresos en caja diaria global.
  - Gestión de caja individual por moderador.
  - Restricción de edición y eliminación de movimientos exclusivamente al rol administrador.
    
> Modulo de Gestion de inventario
  - Registro y administración de productos.
  - Control de stock.
  - Actualización automática de existencias tras cada venta.

> Administración y seguridad
  - Sistema de autenticación.
  - Gestión de usuarios y roles (administrador y moderador).
  - CRUD de productos y servicios.
  - Exportación de información relevante a formato Excel.

# Arquitectura del sistema
  - Tipo de aplicación: Plataforma web responsiva (mobile‑first).
  - Frontend: Aplicación web optimizada para dispositivos móviles. (HTML + CSS)
  - Backend: control de acceso, validaciones y reglas de negocio. (PHP)
  - Base de datos: Sistema de gestión de base de datos relacional (SQL)
  - Integraciones externas: Enlace a WhatsApp con mensajes parametrizados.

# Estado del proyecto
  - Fase actual: Etapa de análisis, diseño y documentación (pre‑desarrollo).

# Roadmap
  - MVP: Gestión de afiliados, pagos, caja diaria, roles y cotización por WhatsApp.
  - Fase 2: Inventario avanzado y reportes administrativos.
  - Fase 3: Escalabilidad, configuraciones avanzadas y soporte multi‑gimnasio.

# Documentación
La documentación técnica y funcional del proyecto se encuentra disponible en la carpeta /docs del repositorio.
