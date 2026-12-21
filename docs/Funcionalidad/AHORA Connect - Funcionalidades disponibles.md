# AHORA Connect - Funcionalidades disponibles

## 1. Descripción general

AHORA Connect es la API de **AHORA 5 ERP**. Permite que aplicaciones externas consulten y registren información del ERP sin entrar en él: gestión comercial de clientes y proveedores (ofertas, pedidos, albaranes y facturas), cartera de cobros y pagos, almacén (artículos, stock, lotes y números de serie), maestros y contabilidad.

Todas las operaciones se exponen a través de la WebAPI de Flexygo, de dos formas:

* **Operaciones CRUD sobre los objetos**: consultar, dar de alta, modificar y borrar registros.
* **Procesos (menús):** reproducen las acciones del ERP, como generar un albarán desde un pedido, actualizar una factura o cobrar un efecto.

## 2. Alcance

### 2.1. Circuitos de negocio

En los dos circuitos, el punto de entrada es el **pedido**. Los albaranes y las facturas de venta y de compra no se dan de alta directamente: se generan a partir de las líneas del pedido.

* **Circuito de venta**: oferta → pedido de cliente → albarán → factura de venta → efectos (vencimientos) → cobro.
* **Circuito de compra**: pedido de proveedor → albarán de proveedor → factura de compra → efectos → pago.
* **Facturas** sin pedido ni albarán: facturas de **deudor** (emitidas a clientes) y de **acreedor** (recibidas de proveedores), para servicios, gastos e ingresos varios, con líneas por tipo de IVA y desglose contable.

### 2.2. Estados que conviene conocer

* **Pedido**: PENDIENTE mientras le quedan líneas por servir o recibir; COMPLETADO cuando no; ANULADO.
* **Albarán**: Albarán (sin actualizar), Actualizado (ya ha movido el stock), Facturado (ya está en una factura) y No facturable.
* **Factura**: no actualizada (se puede modificar o borrar) o actualizada (contabilizada, con asiento y con sus efectos generados).
* **Efecto de cliente**: está pendiente de cobro mientras no esté Cobrado, Sustituido ni sea Incobrable. Solo se puede cobrar en los estados Generado, Recibido/Aceptado, Remesado, Impagado y los estados 7 y 8. Un efecto Asignado a remesa hay que pasarlo antes a Remesado.
* **Efecto de proveedor**: solo se puede pagar en estado Generado o Aceptado.

### 2.3. Consultas preparadas

Además de los objetos, AHORA Connect incluye tres consultas ya resueltas:

* **Cobros pendientes de un cliente**: efectos pendientes de cobro, los vencidos primero, con el total pendiente y el vencido.
* **Pedidos pendientes de servir**: pedidos de cliente con líneas sin albaranear o sin facturar, con lo que falta de cada uno.
* **Resumen de facturación de un periodo**: total facturado a clientes y recibido de proveedores, y facturas sin actualizar.

## 3. Circuito de ventas

### 3.1. Ofertas de cliente

Alta, modificación y borrado de **ofertas** (presupuestos) y de sus **líneas**. Cada oferta se identifica por su número y su **revisión**.

* **Estados de la oferta**: Rechazada, Generada, Aceptada, Formalizada, No facturable y Certificada.
* **Estados de la línea**: Anulado, Oferta, Marcar para pedido y Pedido (ya pasada a un pedido).

Acciones sobre la oferta:

* **Generar Pedido**: convierte la oferta en un pedido de cliente.

### 3.2. Pedidos de cliente

**Cabecera del pedido**: alta, modificación y borrado. Los datos principales son:

* **Empresa, serie del pedido** (Normal, Rectificativa, Recuperación de IVA o Verificable) y **fecha**. La empresa y la serie son obligatorias al dar de alta.
* **Cliente**, contacto del pedido, contacto del albarán y contacto de la factura.
* **Moneda** y cambio a euros, descuento, pronto pago, forma de pago, tipo de cliente y recargo de equivalencia.
* **Lista de precios de cliente**. Si no se indica, se usa la 0 (por defecto). Un pedido sin lista no se ve en el ERP.
* **Representante**, número de pedido del cliente, observaciones, y bloqueo con su motivo.

**Líneas del pedido**: artículo, almacén, cantidad, precio (en euros y en moneda), descuento, IVA, descripción, operación fiscal, bienes o servicios, sujeto pasivo, retención, lote, número de serie y propiedades (P1 a P10).

Acciones sobre las **líneas** del pedido:

* **Marcar para Albarán / Desmarcar de Albarán**: indica qué líneas entrarán en el próximo albarán.
* **Agregar a Albarán**: añade la línea a un albarán existente (se indica el albarán).
* **Eliminar del Albarán**: quita la línea del albarán en el que está.
* **Marcar para Factura / Desmarcar de Factura**: indica qué líneas entrarán en la próxima factura.
* **Eliminar Línea de Factura**: quita la línea de la factura en la que está.
* **Anular Línea / Reactivar** Línea: anula una línea pendiente o la recupera.

Acciones sobre la **cabecera** del pedido:

* **Generar Albaranes**: genera el albarán del pedido. El albarán queda sin actualizar (todavía no descuenta stock) y el pedido pasa a COMPLETADO si no le quedan líneas.
* **Actualizar Albaranes**: actualiza los albaranes del pedido y mueve el stock. Se puede indicar la fecha de actualización y un albarán concreto.
* **Desactualizar Albaranes**: deshace la actualización. Se puede indicar un albarán concreto.
* **Eliminar Albaranes No Actualizados**: se puede indicar un albarán concreto.
* **Generar Facturas**: genera la factura del pedido. Se puede indicar la fecha de factura.
* **Actualizar Facturas**: se puede indicar la fecha y una factura concreta.
* **Eliminar Facturas No Actualizadas**: se puede indicar una factura concreta.

### 3.3. Albaranes de cliente

Los albaranes de venta se generan desde el pedido; **no se crean ni se borran directamente** por la API. Se pueden **modificar** sus datos de cabecera.

Acciones sobre el albarán:

* Actualizar Albarán / Desactualizar Albarán.
* Eliminar Albarán.
* Facturar Albarán: genera la factura de venta del albarán. Se puede indicar la fecha de factura.

### 3.4. Facturas de venta

Las facturas de venta se generan desde el pedido o desde el albarán, y se pueden **modificar** mientras no estén actualizadas.

Acciones sobre la factura:

* **Actualizar Factura de Venta**: la contabiliza y genera sus efectos. Se indica la fecha de actualización.
* **Eliminar Factura**: solo si la factura no está actualizada.

Consultas disponibles: totales de las facturas de venta, sus vencimientos y su estado de envío a Hacienda (VERI\*FACTU).

### 3.5. Facturas rectificativas de cliente

* **Rectificada registrada**: relaciona una factura rectificativa con la factura del ERP que rectifica.
* **Rectificada sin registro**: asocia a la rectificativa una factura que no está en el ERP (por ejemplo, anterior a su implantación), identificada por su número, serie y fecha.

### 3.6. Cartera de cobros

Los **efectos** (vencimientos) de cliente se generan al actualizar una factura de venta o de deudor, según su forma de pago. Se pueden **modificar**, pero no crear ni borrar.

Acciones sobre el efecto:

* **Cobrar Efecto**: se indica la fecha de cobro y si se cobra al vencimiento. Opcionalmente, cuenta de ajuste, importe y cuenta de gastos, y cambio a euros de los gastos.
* **Deshacer Cobro**.

## 4. Circuito de compras

### 4.1. Pedidos de proveedor

**Cabecera del pedido**: alta, modificación y borrado. Los datos son equivalentes a los del pedido de cliente, con estas particularidades:

* **Serie del pedido**: Normal, Rectificativa, Autofactura intracomunitaria, Autofactura sujeto pasivo o Factura de aduanas.
* **Lista de precios de proveedor**, tipo de proveedor, transportista, número de pedido del proveedor y fecha de entrega.

**Líneas del pedido** y acciones sobre las líneas: las mismas que en el pedido de cliente (marcar y desmarcar para albarán y para factura, agregar a albarán, eliminar de albarán y de factura, anular y reactivar).

Acciones sobre la **cabecera del pedido**:

* **Generar Albaranes**: opcionalmente, con el número de albarán del proveedor.
* Actualizar Albaranes / Desactualizar Albaranes / Eliminar Albaranes No Actualizados.
* **Generar Facturas**: se indica el número de factura del proveedor (obligatorio) y, opcionalmente, la fecha.
* Actualizar Facturas / Eliminar Facturas No Actualizadas.

### 4.2. Albaranes de proveedor

Se generan desde el pedido; **no se crean ni se borran directamente**. Se pueden modificar sus datos de cabecera.

Acciones sobre el albarán:

* Actualizar Albarán / Desactualizar Albarán.
* Eliminar Albarán.
* **Facturar Albarán:** se indica el número de factura del proveedor y, opcionalmente, la fecha.

### 4.3. Facturas de compra

Se generan desde el pedido o desde el albarán y se pueden modificar mientras no estén actualizadas.

Acciones sobre la factura:

* **Actualizar Factura de Compra**: se indica la fecha de actualización.
* **Eliminar Factura**: solo si no está actualizada.

Consultas disponibles: totales de las facturas de compra y sus vencimientos.

### 4.4. Facturas rectificativas de proveedor

Igual que en ventas: relación con la factura rectificada registrada en el ERP, o con una factura sin registro identificada por número, serie y fecha.

### 4.5. Cartera de pagos

Los efectos de proveedor se generan al actualizar una factura de compra o de acreedor. Se pueden modificar, pero no crear ni borrar.

Acciones sobre el efecto:

* **Pagar Efecto**: se indica la fecha de pago y si se paga al vencimiento. Opcionalmente, cuenta de ajuste, importe y cuenta de gastos, y cambio a euros de los gastos.
* **Deshacer Pago**.

## 5. Facturas de deudor y de acreedor

Facturas **sin pedido ni albarán**. Se dan de alta, se modifican y se borran directamente, con sus líneas y su desglose:

* **Cabecera** de la factura.
* **Líneas**: base imponible por tipo de IVA y retención, con su operación fiscal (bienes o servicios).
* **Desglose contable**: reparto de la base por subcuentas de ingreso o de gasto (y centro de coste) para el asiento. En las de deudor, el desglose debe cuadrar con las líneas.

Acciones:

* **Actualizar Facturas Emitidas** (deudor)
* **Actualizar Facturas Recibidas** (acreedor): se indican la factura y la fecha de actualización.

Consultas disponibles: totales y vencimientos de ambos tipos de factura, y estado de envío a Hacienda de las facturas de deudor.

## 6. Almacén y artículos

* **Artículos**: alta, modificación y borrado, con su familia, precios, IVA y si llevan control de lotes, números de serie o propiedades (tallas, colores). Estados: Activo y Anulado.
* **Familias de artículos**: clasificación del catálogo y, según configuración, sus cuentas contables y si sus artículos llevan lotes o series.
* **Definición de producto** y **valores de propiedad**: campos P1 a P10 que describen los artículos configurables, con su tipo de dato, y sus valores posibles (por ejemplo, la talla 42).
* Combinaciones de **propiedades** de un artículo que se controlan en stock.
* **Lotes**: con su caducidad. Los lotes liquidados o bloqueados no admiten movimientos.
* **Números de serie**: estados Creado, Circulación, Reservado, Liquidado, Bloqueado y Pedido.
* **Almacenes**: tipos Tránsito, Propio, Externo, Intermedio, Ficticio, Envases y Muelles.
* **Movimientos manuales de almacén**: entradas, salidas y regularizaciones de stock, con lote, serie o propiedades. Solo se pueden crear; no se modifican ni se borran.

Consultas de stock:

* Stock de un almacén por artículo.
* Stock de un artículo por almacén, lotes, series y propiedades.
* Stock por combinación de propiedades, por lote y por número de serie.

## 7. Listas de precios

* **Listas de precios de cliente**: alta, modificación y borrado de listas (la 0 es la de defecto y no se puede borrar) y de los precios de sus artículos, por tramo de cantidad, fecha de inicio y tipo de unidad, con hasta cinco descuentos. Tipos de lista: Normal, Delegación y Cliente. La lista se indica en el cliente, en las ofertas y en los pedidos de cliente.
* **Listas de precios de proveedor**: alta, modificación y borrado de listas y de sus precios por artículo y tramo de cantidad. La lista se indica en el pedido de proveedor.

## 8. Contabilidad

* **Ejercicios contables** de cada empresa, con su fecha de inicio y de fin.
* **Cuentas y subcuentas** del plan contable de cada ejercicio.
* **Asientos**: se consultan y se modifican apunte a apunte (subcuenta, debe o haber, importe y concepto).

Acciones:

* **Introducir Asiento**: asiento manual. Se indican la fecha y el diario y, opcionalmente, el documento, su fecha, las líneas, el contador del diario y el número de documento del diario.
* **Eliminar Asiento**: elimina un asiento completo.

## 9. Maestros

Todos se pueden dar de alta, modificar y borrar.

* **Clientes** (las plantas o direcciones de un cliente llevan su código más un sufijo, por ejemplo 00005001), con sus **contactos** de facturación (se crea uno automáticamente al dar de alta el cliente) y sus **domiciliaciones** bancarias.
* **Proveedores y acreedores**, con sus contactos de facturación y sus domiciliaciones bancarias.
* **Empresas**, con su tipo de certificación fiscal (VERI\*FACTU, TBAI, NO VERI\*FACTU, SII, SII+TBAI o NO ACOGIDO RRSIF), sus delegaciones, sus domiciliaciones bancarias y sus periodos de alta en los regímenes OSS, IOSS y RECC (criterio de caja).
* **Empleados** (estados Activo y Baja) y **departamentos**.
* **Formas de pago** y sus **vencimientos** (días, porcentaje y tipo de efecto). La forma de pago 0 no se puede borrar.
* Tipos de IVA, impuestos indirectos (IVA, IGIC, IPSI) y **retenciones**.
* **Series** de ventas y de compras, y sus series **rectificativas**. Una serie de ventas ** verificable** envía sus facturas a Hacienda; su serie rectificativa también debe serlo.
* **Monedas** y su cambio.
* **Bancos** y **sucursales**.
* **Países**, **provincias** y **poblaciones**. El tipo del país decide el régimen de IVA de clientes y proveedores.

## 10. Consideraciones

* **Seguridad**: la API trabaja con los permisos del usuario que inicia sesión. Además, el ERP comprueba los ** permisos de su empleado** al ejecutar cada acción. Aunque un objeto o proceso esté disponible en la API, el ERP puede rechazarlo con el mensaje «El empleado no tiene acceso a la opción del ERP».
* **Una sesión por empleado**: si otro usuario entra con el mismo empleado (por ejemplo, desde la web), la sesión anterior se cierra. Las consultas devuelven entonces «La sesión del ERP se ha cerrado porque otro usuario ha entrado con el mismo empleado» o «Sentencia SQL en blanco no válida», y hay que volver a iniciar sesión.
* **Precios de las líneas**: al dar de alta una línea de pedido por la API, conviene indicar el precio y el descuento, tomados de la lista de precios del cliente o del proveedor.
* **Albaranes y stock**: generar un albarán no mueve el stock; lo mueve ** actualizarlo**.
* **Importes**: van en euros, salvo los campos que terminan en Moneda.
* **Usuarios**: la API no gestiona usuarios ni roles de la aplicación. Para que un empleado nuevo pueda entrar, hay que crearle un usuario desde la propia aplicación y enlazarlo a su empleado.

## 11. Uso desde asistentes de IA (MCP)

AHORA Connect publica un **servidor MCP** (Model Context Protocol), el estándar con el que los asistentes de IA se conectan a aplicaciones externas. Con él, un asistente compatible (por ejemplo, Claude) puede hacer todo lo descrito en este artículo a partir de peticiones en lenguaje natural, como «¿qué pedidos de proveedor tengo pendientes sin albarán?» o «crea un pedido de venta al cliente nacional con 4 collares de perlas». Para obtener más información acerca de la configuración de este punto, consultar el artículo [Pruébalo: un asistente de IA trabajando con tu aplicación (MCP)](https://ayuda.ahora.es/Flexygo/10.x/Help/AIAssistants/1TryIt/).

### 11.1. Qué puede hacer el asistente

* **Saber con quién trabaja**: el usuario conectado, su rol y la fecha y hora de la aplicación, para interpretar bien expresiones como «hoy» o «este mes».
* **Conocer la aplicación**: los objetos y procesos disponibles, con las descripciones de negocio que se recogen en este artículo, y los campos de cada objeto.
* **Consultar**: buscar, listar y leer registros con filtros, y calcular totales, recuentos y medias sobre todos los registros que cumplen un criterio.
* **Usar las consultas preparadas** y las vistas de consulta (stock, totales y vencimientos de facturas, estado de envío a Hacienda).
* **Registrar**: dar de alta, modificar y borrar registros.
* **Ejecutar procesos**: generar y actualizar albaranes y facturas, cobrar y pagar efectos, introducir asientos, etc.
* **Atender decisiones pendientes** del usuario, como aprobaciones. Una decisión tomada se puede deshacer durante el minuto siguiente.

### 11.2. Seguridad

* El asistente trabaja con la **misma seguridad que el usuario** que ha iniciado sesión: solo ve y hace lo que ese usuario puede ver y hacer, y el ERP sigue comprobando los permisos de su empleado.
* **Antes de modificar datos** o ejecutar un proceso, el asistente indica qué registro y qué cambio va a hacer, y **espera la confirmación del usuario**. Después vuelve a leer el registro para informar de cómo ha quedado.
* Según la configuración, la aplicación puede mostrar además su **propia ventana de confirmación** al ejecutar un proceso.
* Si el usuario no tiene acceso a un objeto o proceso, el asistente recibe una negativa y lo comunica, sin reintentarlo.
* La sesión del asistente **ocupa la sesión del empleado**: si el mismo usuario entra a la vez desde la web, una de las dos sesiones se cierra (ver el apartado 10).

## 12. Arquitectura técnica (resumen)

* **Plataforma base**: Flexygo
* **Interfaz de integración**: WebAPI REST
* **Autenticación**: OAuth 2.0 (código de autorización con PKCE), con ámbitos de lectura y de escritura
* **Operaciones soportadas**: CRUD sobre los objetos y procesos (menús) para las acciones de negocio
* **Formato de intercambio**: JSON

Objetos de **solo modificación** (se generan desde otros documentos):

* Albaranes de cliente y de proveedor.
* Facturas de venta y de compra.
* Efectos de cliente y de proveedor.
* Apuntes contables.

Objetos de **solo alta**:

* Movimientos manuales de almacén.

Procesos por objeto:

* **Oferta de cliente**: pACO\_Ofertas\_Cliente\_GenerarPed.
* **Cabecera de pedido de cliente**: pACO\_Pedidos\_Cliente\_Albaranear, pACO\_Pedidos\_Cliente\_Albaranes\_Actualizar, pACO\_Pedidos\_Cliente\_Albaranes\_DesActualizar, pACO\_Pedidos\_Cliente\_EliminarAlbaran, pACO\_Pedidos\_Cliente\_Facturar, pACO\_Pedidos\_Cliente\_Facturas\_Actualizar, pACO\_Pedidos\_Cliente\_EliminarFactura.
* **Líneas de pedido de cliente**: pACO\_Pedidos\_Cliente\_Lineas\_MarcarAlbaran, pACO\_Pedidos\_Cliente\_Lineas\_DesMarcarAlbaran, pACO\_Pedidos\_Cliente\_Lineas\_AgregarAlbaran, pLineaPedido\_EliminarAlbaran, pACO\_Pedidos\_Cliente\_Lineas\_MarcarFactura, pACO\_Pedidos\_Cliente\_Lineas\_DesMarcarFactura, pACO\_Pedidos\_Cliente\_Lineas\_EliminarLineaFactura, pLineaPedido\_Anular, pLineaPedido\_Recuperar.
* **Albarán de cliente**: pACO\_Albaranes\_Cliente\_Actualizar, pACO\_Albaranes\_Cliente\_DesActualizar, pACO\_Albaranes\_Cliente\_EliminarAlbaran, pACO\_Albaranes\_Cliente\_Facturar.
* **Factura de venta**: pACO\_Facturas\_Venta\_Actualizar, pACO\_Facturas\_Venta\_Cliente\_EliminarFactura.
* **Efecto de cliente**: pACO\_Factura\_Cliente\_Efecto\_Cobrar, pACO\_Factura\_Cliente\_Efecto\_CobrarDeshacer.
* **Cabecera de pedido de proveedor**: pACO\_Pedidos\_Proveedor\_Albaranear, pACO\_Pedidos\_Proveedor\_Albaranes\_Actualizar, pACO\_Pedidos\_Proveedor\_Albaranes\_DesActualizar, pACO\_Pedidos\_Proveedor\_EliminarAlbaran, pACO\_Pedidos\_Proveedor\_Facturar, pACO\_Pedidos\_Proveedor\_Facturas\_Actualizar, pACO\_Pedidos\_Proveedor\_EliminarFactura.
* **Líneas de pedido de proveedor**: pACO\_Pedidos\_Proveedor\_Lineas\_MarcarAlbaran, pACO\_Pedidos\_Proveedor\_Lineas\_DesMarcarAlbaran, pACO\_Pedidos\_Proveedor\_Lineas\_AgregarAlbaran, pLineaPedidoP\_EliminarAlbaran, pACO\_Pedidos\_Proveedor\_Lineas\_MarcarFactura, pACO\_Pedidos\_Proveedor\_Lineas\_DesMarcarFactura, pACO\_Pedidos\_Proveedor\_Lineas\_EliminarLineaFactura, pLineaPedidoP\_Anular, pLineaPedidoP\_Recuperar.
* **Albarán de proveedor**: pACO\_Albaranes\_Proveedor\_Actualizar, pACO\_Albaranes\_Proveedor\_DesActualizar, pACO\_Albaranes\_Proveedor\_EliminarAlbaran, pACO\_Albaranes\_Proveedor\_Facturar.
* **Factura de compra**: pACO\_Facturas\_Compra\_Actualizar, pACO\_Facturas\_Compra\_Proveedor\_EliminarFactura.
* **Efecto de proveedor**: pACO\_Factura\_Proveedor\_Efecto\_Pagar, pACO\_Factura\_Proveedor\_Efecto\_PagarDeshacer.
* **Factura de deudor**: pACO\_Facturas\_Emitidas\_Actualizar.
* **Factura de acreedor**: pACO\_Facturas\_Recibidas\_Actualizar.
* **Asientos contables**: pACO\_Asientos\_Contabilidad\_Introducir, pACO\_Asientos\_Contabilidad\_Eliminar.

Vistas de consulta:

* **Stock**: VACO\_Almacenes\_Stock, VACO\_Articulos\_Stock, VACO\_Articulos\_Propiedades\_Stock, VACO\_Lotes\_Stock, VACO\_Articulos\_NSeries\_Stock.
* **Facturas de venta**: VACO\_Facturas\_Venta\_Totales, VACO\_Facturas\_Venta\_Vencimientos, VACO\_Facturas\_Estados\_Envios\_Venta.
* **Facturas de compra**: VACO\_Facturas\_Compra\_Totales, VACO\_Facturas\_Compra\_Vencimientos.
* **Facturas de deudor**: VACO\_Facturas\_Deudor\_Totales, VACO\_Facturas\_Deudor\_Vencimientos, VACO\_Facturas\_Estados\_Envios.
* **Facturas de acreedor**: VACO\_Facturas\_Acreedor\_Totales, VACO\_Facturas\_Acreedor\_Vencimientos.
