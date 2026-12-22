# Requisitos del sistema

## 1. Descripción del sistema

Dulce Espera necesita una herramienta interna para administrar y consultar el
stock de indumentaria y accesorios infantiles. El sistema permitirá a la
propietaria consultar rápidamente la disponibilidad desde el celular, tanto
dentro como fuera del local, responder consultas de clientes y verificar la
existencia de productos antes de decidir nuevas compras.

La solución será utilizada inicialmente por una única usuaria y requerirá
conexión a internet. No será una tienda online ni incluirá integración
automática con WhatsApp o Instagram.

Este documento utiliza una adaptación de la estructura de una SRS basada en
IEEE 830. El alcance, el relevamiento y las reglas de negocio se mantienen en
documentos separados; aquí se especifica el comportamiento que deberá ofrecer
el sistema.

### 1.1. Referencias

- [`01-alcance.md`](./01-alcance.md): límites, objetivos y funcionalidades del MVP.
- [`03-relevamiento.md`](./03-relevamiento.md): necesidades y contexto operativo.
- [`05-reglas-de-negocio.md`](./05-reglas-de-negocio.md): reglas que condicionan estos requisitos.

## 2. Requisitos funcionales

Los requisitos se expresan con la fórmula "El sistema deberá" para que puedan
ser verificados posteriormente mediante casos de prueba o casos de uso.

### Módulo CAT — Catálogo y productos

| ID | Requisito |
|----|-----------|
| RF-CAT-01 | El sistema deberá permitir registrar un producto asociado a una categoría. |
| RF-CAT-02 | El sistema deberá permitir registrar, de forma opcional, la marca del producto como texto libre. |
| RF-CAT-03 | El sistema deberá generar automáticamente un código interno único para cada producto. |
| RF-CAT-04 | El sistema deberá permitir registrar el nombre del producto. |
| RF-CAT-05 | El sistema deberá requerir que cada producto tenga asociada una única temporada. |
| RF-CAT-06 | El sistema deberá permitir asociar un grupo comercial al producto cuando corresponda. |
| RF-CAT-07 | El sistema deberá permitir registrar un precio vigente para el producto, que deberá ser un número mayor a cero. |
| RF-CAT-08 | El sistema deberá permitir crear múltiples variantes para un mismo producto. |
| RF-CAT-09 | El sistema deberá permitir definir para cada variante los atributos aplicables de talle, color, género y estampado. |
| RF-CAT-10 | Cuando un atributo no corresponda a una categoría, el sistema deberá permitir registrarlo como "No aplica" dentro de la variante única del producto. |
| RF-CAT-11 | El sistema deberá permitir modificar los datos actuales de un producto, incluido su precio vigente. |
| RF-CAT-12 | El sistema deberá permitir marcar un producto como inactivo sin eliminarlo ni alterar su historial. |
| RF-CAT-13 | El sistema deberá permitir administrar categorías, grupos, talles, géneros, colores, temporadas y estampados desde un apartado específico. |
| RF-CAT-14 | El sistema deberá permitir buscar productos por nombre, código interno, marca y categoría. |
| RF-CAT-15 | El sistema deberá permitir consultar los valores de cada catálogo: categorías, grupos, talles, géneros, colores, temporadas y estampados. |
| RF-CAT-16 | El sistema deberá permitir agregar un valor a un catálogo indicando su nombre. |
| RF-CAT-17 | El sistema deberá impedir registrar un valor cuyo nombre ya exista en el mismo catálogo. |
| RF-CAT-18 | El sistema deberá permitir definir y modificar el orden de presentación de los talles. |
| RF-CAT-19 | El sistema deberá permitir modificar el nombre de un valor de catálogo. |
| RF-CAT-20 | El sistema deberá permitir desactivar un valor de catálogo sin eliminarlo. |
| RF-CAT-21 | El sistema no deberá ofrecer valores desactivados al registrar o editar productos y variantes, pero deberá conservarlos en los registros que ya los utilizan y mantenerlos disponibles como filtro de búsqueda. |
| RF-CAT-22 | El sistema deberá permitir reactivar un valor de catálogo desactivado. |
| RF-CAT-23 | El sistema deberá permitir reactivar un producto inactivo. |
| RF-CAT-24 | El sistema deberá advertir antes de inactivar un producto que todavía tenga stock disponible. |
| RF-CAT-25 | El sistema deberá permitir marcar una variante como inactiva sin eliminarla ni alterar su cantidad, sus ventas ni su historial. |
| RF-CAT-26 | El sistema deberá advertir antes de inactivar una variante que todavía tenga stock disponible o que sea la única variante activa del producto. |
| RF-CAT-27 | El sistema deberá permitir reactivar una variante inactiva. |
| RF-CAT-28 | El sistema deberá informar, al agregar una variante cuya combinación de atributos coincide con una variante inactiva del mismo producto, que esa variante existe inactiva y ofrecer reactivarla. |

### Módulo STK — Stock y variantes

| ID | Requisito |
|----|-----------|
| RF-STK-01 | El sistema deberá permitir cargar el stock inicial de los productos y sus variantes. |
| RF-STK-02 | El sistema deberá permitir completar posteriormente la carga de productos o variantes que no hayan sido registrados inicialmente. |
| RF-STK-03 | El sistema deberá permitir registrar una cantidad disponible para cada variante. |
| RF-STK-04 | El sistema deberá identificar una variante mediante la combinación de los atributos aplicables a su producto: talle, color, género y estampado. |
| RF-STK-05 | El sistema deberá conservar una variante con cantidad cero para que pueda ser consultada como agotada. |
| RF-STK-06 | El sistema deberá permitir corregir manualmente la cantidad disponible de una variante cuando existan diferencias con el stock físico, incluida la llegada de mercadería de una variante ya cargada. |
| RF-STK-07 | El sistema deberá impedir que la cantidad disponible de una variante sea inferior a cero. |
| RF-STK-08 | El sistema deberá mostrar la cantidad disponible junto con la identificación del producto y de la variante. |
| RF-STK-09 | El sistema deberá mantener asociada la temporada del producto a todas sus variantes, sin permitir temporadas diferentes dentro del mismo producto. |
| RF-STK-10 | El sistema deberá permitir importar el stock inicial mediante una planilla con formato definido. |
| RF-STK-11 | El sistema deberá validar la planilla de carga inicial e informar los errores antes de incorporar sus datos al inventario. |
| RF-STK-12 | El sistema deberá permitir completar o corregir productos y variantes posteriormente desde la interfaz. |
| RF-STK-13 | El sistema deberá solicitar un motivo obligatorio al realizar una corrección manual de stock mediante opciones simples. |
| RF-STK-14 | El sistema deberá conservar un historial de las correcciones manuales de stock. |
| RF-STK-15 | El historial de correcciones deberá registrar como mínimo la fecha, la variante, la cantidad anterior, la cantidad nueva y el motivo seleccionado. |
| RF-STK-16 | El sistema no deberá permitir confirmar una venta cuando la cantidad solicitada de una variante sea superior a su cantidad disponible. |
| RF-STK-17 | El sistema deberá permitir consultar el historial de correcciones manuales de stock, ordenado de la más reciente a la más antigua. |
| RF-STK-18 | El sistema deberá permitir filtrar el historial de correcciones por producto o variante, por fecha o período y por motivo, combinando los criterios seleccionados. |
| RF-STK-19 | El sistema deberá permitir acceder al historial de correcciones de una variante desde su consulta de stock. |
| RF-STK-20 | El sistema no deberá permitir modificar ni eliminar registros del historial de correcciones. |
| RF-STK-21 | El sistema no deberá permitir asignar ni corregir la cantidad de una variante inactiva. |
| RF-STK-22 | Al corregir la cantidad de una variante, el sistema deberá permitir indicarla como cantidad final o como unidades a sumar o restar a la cantidad actual, y deberá mostrar el resultado antes de confirmar. |

### Módulo BUS — Búsqueda y consulta

| ID | Requisito |
|----|-----------|
| RF-BUS-01 | El sistema deberá permitir buscar productos utilizando al menos un criterio de búsqueda. |
| RF-BUS-02 | El sistema deberá permitir buscar por nombre, código interno, marca, categoría y características de la variante. |
| RF-BUS-03 | El sistema deberá permitir iniciar una búsqueda utilizando únicamente una categoría, únicamente un nombre o una combinación de ambos. |
| RF-BUS-04 | El sistema deberá permitir combinar los filtros de categoría, grupo, género, talle, color, temporada y disponibilidad. |
| RF-BUS-05 | El sistema deberá aplicar únicamente los filtros que la propietaria haya completado o seleccionado. |
| RF-BUS-06 | El sistema deberá combinar los filtros seleccionados mediante una condición que exija cumplir todos los criterios ingresados. |
| RF-BUS-07 | El sistema deberá informar que no se encontraron coincidencias cuando ningún producto cumpla los criterios seleccionados. |
| RF-BUS-08 | El sistema deberá permitir filtrar los resultados por `Disponibles`, `Agotados` y `Todos`. |
| RF-BUS-09 | El sistema deberá ocultar los productos y las variantes inactivos en las búsquedas normales. |
| RF-BUS-10 | El sistema deberá permitir incluir productos y variantes inactivos mediante un filtro específico. |
| RF-BUS-11 | El sistema deberá admitir coincidencias parciales al buscar por nombre. |
| RF-BUS-12 | El sistema deberá mostrar el precio vigente junto con la información del producto. |
| RF-BUS-13 | El sistema deberá mostrar la marca, temporada, variantes y cantidad disponible de los productos encontrados. |
| RF-BUS-14 | El sistema deberá permitir ordenar los resultados de búsqueda de menor a mayor cantidad disponible, para apoyar la decisión de reposición de mercadería. |

### Módulo VTA — Registro de ventas

| ID | Requisito |
|----|-----------|
| RF-VTA-01 | El sistema deberá permitir registrar una venta seleccionando uno o más productos y sus variantes. |
| RF-VTA-02 | El sistema deberá permitir indicar la cantidad vendida para cada variante seleccionada. |
| RF-VTA-03 | El sistema deberá mostrar el precio vigente del producto al preparar la venta. |
| RF-VTA-04 | El sistema deberá permitir modificar manualmente el precio aplicado a un producto durante la venta cuando la propietaria lo decida. |
| RF-VTA-05 | El sistema deberá conservar en la venta el precio aplicado al momento de confirmarla, aunque luego se modifique el precio vigente del producto. |
| RF-VTA-06 | El sistema deberá calcular el importe total a partir de los productos, cantidades y precios aplicados. |
| RF-VTA-07 | El sistema deberá permitir aplicar un descuento expresado como porcentaje antes de confirmar la venta. |
| RF-VTA-08 | El sistema deberá mostrar el subtotal, el porcentaje de descuento aplicado y el total final. |
| RF-VTA-09 | El sistema deberá registrar la venta utilizando automáticamente la fecha actual. |
| RF-VTA-10 | El sistema deberá permitir registrar una venta cobrada o una venta fiada. |
| RF-VTA-11 | El sistema deberá permitir registrar pagos mediante efectivo, transferencia o tarjeta de débito. |
| RF-VTA-12 | El sistema deberá permitir registrar una venta utilizando más de un medio de pago. |
| RF-VTA-13 | El sistema deberá permitir registrar una venta entregada cuyo pago por transferencia se encuentre pendiente de confirmación. |
| RF-VTA-14 | El sistema deberá descontar automáticamente del stock las cantidades vendidas al confirmar la entrega de la mercadería. |
| RF-VTA-15 | El sistema deberá conservar el detalle de productos, variantes, cantidades, precios, descuento e importe total de cada venta. |
| RF-VTA-16 | El sistema no deberá registrar el nombre de un cliente en las ventas normales en el MVP. |
| RF-VTA-17 | El sistema deberá permitir marcar como confirmada una venta con transferencia pendiente, una vez acreditado el pago, sin modificar el resto de los datos de la venta. |
| RF-VTA-18 | El sistema deberá permitir consultar el listado de ventas registradas, ordenadas de la más reciente a la más antigua. |
| RF-VTA-19 | El sistema deberá mostrar en el listado la fecha, el importe total, los medios de pago y el estado de cada venta, identificando las ventas anuladas. |
| RF-VTA-20 | El sistema deberá permitir filtrar el listado de ventas por fecha o período, estado y medio de pago, combinando los criterios seleccionados. |
| RF-VTA-21 | El sistema deberá permitir consultar el detalle de una venta: productos, variantes, cantidades, precios aplicados, descuento, total, medios de pago, fecha, estado y, según corresponda, la persona asociada y el motivo y fecha de anulación. |
| RF-VTA-22 | El sistema no deberá permitir agregar productos inactivos a una venta nueva. |
| RF-VTA-23 | El sistema no deberá permitir agregar variantes inactivas a una venta nueva. |

### Módulo FIA — Ventas fiadas y cuenta corriente

| ID | Requisito |
|----|-----------|
| RF-FIA-01 | El sistema deberá permitir asociar cada venta fiada a una persona identificable. |
| RF-FIA-02 | El sistema deberá permitir buscar y reutilizar una persona registrada mediante nombre, apellido o número de teléfono. |
| RF-FIA-03 | El sistema deberá permitir registrar una nueva persona para una venta fiada indicando nombre, apellido y número de teléfono. |
| RF-FIA-04 | El sistema deberá permitir que una persona tenga varias ventas fiadas pendientes. |
| RF-FIA-05 | El sistema deberá mostrar el historial completo de ventas fiadas y pagos de una persona. |
| RF-FIA-06 | El sistema deberá calcular y mostrar el saldo pendiente acumulado de una persona. |
| RF-FIA-07 | El sistema deberá permitir registrar nuevas ventas fiadas para una persona aunque tenga saldo pendiente. |
| RF-FIA-08 | El sistema deberá actualizar automáticamente el saldo después de registrar una nueva venta fiada o un pago. |
| RF-FIA-09 | El sistema deberá conservar el historial completo de una persona aunque su saldo pendiente llegue a cero. |
| RF-FIA-10 | El sistema deberá permitir modificar los datos personales de una persona sin alterar sus ventas ni pagos históricos. |

### Módulo PAG — Pagos de ventas fiadas

| ID | Requisito |
|----|-----------|
| RF-PAG-01 | El sistema deberá permitir registrar pagos parciales o totales de la deuda de una persona. |
| RF-PAG-02 | El sistema deberá registrar la fecha actual, el importe y el medio de pago de cada pago. |
| RF-PAG-03 | El sistema deberá permitir registrar pagos mediante efectivo, transferencia o tarjeta de débito. |
| RF-PAG-04 | El sistema deberá aplicar cada pago a la deuda total de la persona comenzando por las ventas fiadas más antiguas. |
| RF-PAG-05 | El sistema deberá actualizar automáticamente el saldo pendiente después de registrar un pago. |
| RF-PAG-06 | El sistema no deberá permitir registrar un pago superior al saldo pendiente de la persona. |
| RF-PAG-07 | El sistema deberá considerar una venta fiada como cancelada cuando el total de sus pagos aplicados alcance su importe pendiente. |
| RF-PAG-08 | El sistema deberá contabilizar como cobrado únicamente el importe efectivamente registrado mediante pagos. |

### Módulo ANU — Anulación de ventas

| ID | Requisito |
|----|-----------|
| RF-ANU-01 | El sistema deberá permitir solicitar la anulación de una venta registrada, en cualquier momento posterior a su confirmación. |
| RF-ANU-02 | El sistema deberá solicitar un motivo obligatorio, seleccionado de una lista de opciones simples, antes de confirmar una anulación. |
| RF-ANU-03 | El sistema deberá conservar la venta anulada en el historial junto con su motivo y fecha de anulación. |
| RF-ANU-04 | El sistema deberá restituir al stock las cantidades de las variantes correspondientes a una venta anulada. |
| RF-ANU-05 | El sistema deberá excluir las ventas anuladas del total de ventas válidas. |
| RF-ANU-06 | El sistema deberá descontar de la deuda de la persona el importe de una venta fiada anulada que no tenga pagos registrados. |
| RF-ANU-07 | El sistema deberá advertir antes de anular una venta fiada que tenga pagos parciales registrados. |
| RF-ANU-08 | El sistema deberá permitir anular una venta fiada con pagos parciales registrando un ajuste separado, sin modificar el importe original de la venta ni de los pagos ya recibidos. |
| RF-ANU-09 | El sistema no deberá permitir anular una venta que ya se encuentre anulada. |

## 3. Requisitos no funcionales

Los siguientes requisitos surgen del alcance aprobado y del contexto de uso.
Los valores cuantitativos de rendimiento podrán precisarse durante el diseño o
la validación del MVP.

### 3.1. Disponibilidad y conectividad

| ID | Requisito |
|----|-----------|
| RNF-01 | El sistema deberá poder utilizarse desde un celular con conexión a internet mediante wifi o datos móviles. |
| RNF-02 | El sistema no deberá requerir funcionamiento sin conexión para el MVP. |

### 3.2. Usabilidad

| ID | Requisito |
|----|-----------|
| RNF-03 | La interfaz deberá permitir administrar el catálogo y el stock desde un celular. |
| RNF-04 | El mantenimiento de categorías, grupos, talles, géneros, colores, temporadas y estampados (consultar, renombrar, ordenar, desactivar y reactivar) deberá encontrarse en un apartado separado de la operación cotidiana. El alta de un valor nuevo podrá realizarse también desde el formulario de producto, para no interrumpir la carga. |
| RNF-05 | La información de producto, variante y cantidad deberá presentarse de forma clara para facilitar una consulta rápida. |

### 3.3. Integridad y conservación de la información

| ID | Requisito |
|----|-----------|
| RNF-06 | El sistema deberá conservar los productos inactivos y sus datos históricos. |
| RNF-07 | El sistema deberá conservar el precio aplicado en una venta aunque posteriormente se modifique el precio vigente del producto. |

### 3.4. Seguridad de acceso y resguardo de la información

| ID | Requisito |
|----|-----------|
| RNF-08 | El sistema deberá restringir el acceso mediante la autenticación de la cuenta de Google de la propietaria, sin pantalla de acceso propia, recomendándose activar la verificación en dos pasos en esa cuenta. |
| RNF-09 | El sistema deberá generar copias de seguridad periódicas y automáticas de la información almacenada, independientes del historial de versiones nativo de la herramienta utilizada. |

## 4. Decisiones confirmadas

### 4.1. Decisiones confirmadas

- El precio pertenece al producto y es común a sus variantes.
- La marca es opcional y se registra como texto libre.
- El precio vigente de un producto debe ser un número mayor a cero.
- La temporada es obligatoria, pertenece al producto completo y es común a sus variantes.
- Los productos sin talle, género o color tendrán una variante única con esos atributos como "No aplica".
- Los productos se marcarán como inactivos en lugar de eliminarse.
- La carga inicial del stock se realizará mediante una planilla validada, una única vez y desde la planilla de Google Sheets, sin pantalla en la aplicación (DEC-012, [`11-carga-inicial.md`](./11-carga-inicial.md)).
- Las correcciones manuales de stock requerirán un motivo seleccionado de una lista de opciones simples.
- Se conservará un historial de las correcciones manuales de stock.
- El historial de correcciones se consulta desde el menú de Administración y desde cada variante (DEC-013).
- No se confirmarán ventas cuya cantidad supere el stock disponible.
- La búsqueda deberá aceptar al menos un criterio y permitirá combinar criterios opcionales.
- Los criterios seleccionados se aplicarán conjuntamente y los no seleccionados no restringirán los resultados.
- Los productos inactivos estarán ocultos en la búsqueda normal y podrán incluirse mediante un filtro específico.
- La disponibilidad podrá filtrarse como `Disponibles`, `Agotados` o `Todos`.
- La búsqueda por nombre admitirá coincidencias parciales.
- Los resultados mostrarán el precio vigente del producto.
- El descuento de una venta se registrará como porcentaje.
- El precio aplicado podrá modificarse manualmente durante una venta si la propietaria lo decide y ese valor quedará conservado en el historial.
- Las ventas normales no se asociarán a una persona en el MVP.
- Una venta podrá utilizar uno o más medios de pago.
- Una venta entregada con transferencia pendiente podrá registrarse como pendiente de confirmación.
- Una venta con transferencia pendiente podrá marcarse como confirmada una vez acreditado el pago, sin alterar el resto de sus datos.
- El precio aplicado en una venta debe ser mayor a cero; el descuento, si se aplica, es un porcentaje mayor a 0 y menor a 100, redondeado al peso entero (DEC-015).
- En una venta cobrada, los importes de los medios de pago deben sumar exactamente el total; el sistema no registra vuelto (DEC-015).
- Una venta nueva se inicia solo desde Ventas. Si una prenda que está en el local figura sin stock suficiente, el stock se puede corregir desde la venta sin perder lo cargado (DEC-015).
- Una venta fiada deja pendiente su total completo; si la persona paga una parte en el momento, se registra como un pago después de la venta (DEC-015).
- El teléfono de una persona con ventas fiadas se registra con 10 dígitos, sin 0 ni 15, y los tres datos de la persona son obligatorios (DEC-015).
- Las ventas fiadas se administrarán mediante una cuenta corriente única por persona.
- Los pagos parciales se aplicarán a la deuda total comenzando por las ventas fiadas más antiguas.
- Una persona podrá generar nuevas ventas fiadas aunque mantenga deuda activa.
- La fecha de ventas y pagos será la fecha actual del sistema; las ventas registran además la hora (DEC-016).
- El listado de ventas muestra un resumen de los productos de cada una y su estado con uno de estos textos: Cobrada, Pendiente de confirmación, Fiada, Fiada pagada o Anulada. Se puede filtrar por período, por estado (incluida Cobrada) y por medio de pago. No incluye totales de ventas (DEC-016).
- El detalle de una venta fiada indica cuánto se pagó y cuánto falta de esa venta, y da acceso a la cuenta corriente de la persona (DEC-016).
- El motivo obligatorio de stock aplica únicamente a la corrección de una cantidad ya existente; la asignación de cantidad a un producto o variante nueva no requiere motivo.
- La llegada de mercadería de una variante que ya tiene cantidad se registra como una corrección: se indican las unidades a sumar, el resultado nunca puede ser inferior a cero (RF-STK-07) y el motivo propuesto es "Reposición de mercadería" (DEC-011). Así queda en el historial y no hay un segundo mecanismo para modificar cantidades.
- Las variantes no se eliminan: una variante cargada por error o que se deja de vender se inactiva, conserva su cantidad e historial y puede reactivarse (DEC-009).
- Un producto que no requiere alguno de los atributos talle, género o color se registra con una única variante y ese atributo toma el valor "No aplica" (RN16). Si hay que distinguir colores, se registran productos distintos (DEC-010).
- Los valores de catálogo no se eliminan, aunque no estén en uso: se desactivan. "No aplica" no puede usarse como nombre de un valor. Los talles conservan el orden definido por la propietaria, que se fija al agregarlos y puede cambiarse indicando después de qué talle van (DEC-014).
