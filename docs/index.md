# Introducción a AHORA Connect

AHORA Connect es un desarrollo basado en la plataforma Flexygo, diseñado para actuar como un conector universal entre aplicaciones externas y el ecosistema AHORA 5 ERP. 

Su función principal es exponer, a través de su WebAPI, los métodos que se implementan en Fábrica, permitiendo así gestionar los objetos nativos de AHORA 5 mediante operaciones CRUD (Create, Read, Update, Delete). Gracias a esta arquitectura, cualquier aplicación externa puede interactuar de manera sencilla, segura y estandarizada con los datos y procesos del ERP, sin necesidad de integraciones personalizadas complejas.

## Alcance Funcional

La versión actual de AHORA Connect se centra en la gestión de maestros y facturación, actuando como un punto de entrada homologado para la recepción y registro de documentos fiscales externos, garantizando el cumplimiento de normativas como VeriFactu.

### Maestros
Permite gestionar objetos como **Empresas** (incluyendo RECC, OSS, IOSS, Ejercicios, Delegaciones, Empleados), **Impuestos** (Indirectos, Regímenes, IVAs, Retenciones), **Series de facturación**, **Países**, y **Clientes** junto con sus contactos.

### Facturación
Facilita el registro de facturas de deudor, contemplando líneas de factura, desgloses de impuestos y facturas rectificativas.

[Leer más sobre el Alcance Funcional](Alcance%20Funcional/AHORA%20Connect%20-%20Alcance%20Funcional.md)

## Instalación y Entorno

AHORA Connect proporciona una interfaz completa (Dashboard) para la gestión, monitorización y personalización de la API.

### Instalación
La instalación se realiza fácilmente obteniendo el producto desde el Portal de Canal. Tras configurar las conexiones a la base de datos de configuración y al modelo de datos de AHORA 5, el sistema estará listo para operar y podrá configurarse el acceso de los administradores.

[Ver Guía de Instalación](Instalaci%C3%B3n/AHORA%20Connect%20%20-%20Instalaci%C3%B3n.md)

### Entorno y Dashboard
El entorno cuenta con un Dashboard principal que ofrece una visión global del estado de la API, módulos de analítica para llamadas agrupadas, registro de errores recientes interconectados y accesos directos a la gestión de objetos y procesos.

[Conocer el Entorno](Funcionalidad/AHORA%20Connect%20-%20Entorno.md)

## Funcionalidad y Uso de la API

Desde el entorno de AHORA Connect, accesible mediante el menú "Connect", los administradores y desarrolladores pueden configurar los parámetros técnicos, publicar servicios y probar los endpoints.

### Integración y Swagger
La plataforma incluye un **Swagger** totalmente funcional que se actualiza en tiempo real según la configuración de los objetos. Permite consultar la estructura de la API, visualizar parámetros y realizar pruebas directas (GET, POST, PUT, DELETE) para confirmar el funcionamiento.

### Gestión de Objetos y Procesos
El administrador puede definir objetos a exponer, gestionar procesos SQL/DLL asociados a cada CRUD y definir vistas que sirven como fuente de los endpoints de lectura. Esto garantiza que las operaciones mantengan coherencia con las reglas de negocio de AHORA ERP.

[Detalles sobre el Uso de la API](Funcionalidad/AHORA%20Connect%20-%20Uso%20de%20la%20API.md)

### Compras
Permite registrar proveedores, monedas, series de facturación, facturas de acreedor (cabecera, líneas y desglose) y facturas rectificativas de proveedor.

[Ver Compras](Funcionalidad/AHORA%20Connect%20-%20Compras.md)

### Funcionalidades disponibles
Resumen completo de lo que expone AHORA Connect: circuitos de venta y compra (ofertas, pedidos, albaranes, facturas y cartera), facturas de deudor y acreedor, almacén y artículos, listas de precios, contabilidad y maestros. Incluye también el uso desde asistentes de IA (MCP) y un resumen técnico de procesos y vistas.

[Ver Funcionalidades disponibles](Funcionalidad/AHORA%20Connect%20-%20Funcionalidades%20disponibles.md)

## Versiones y Novedades

AHORA Connect se actualiza continuamente para incorporar nuevos objetos gestionables y adaptarse a normativas emergentes. Consulte el registro de actualizaciones e implementaciones para mantenerse informado sobre las nuevas capacidades del conector.

[Histórico de Versiones y Novedades](Versiones/AHORA%20Connect%20-%20Novedades.md)
