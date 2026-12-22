# Historias de usuario
_Cada historia debe incluir formato clásico, criterios de aceptación y validación INVEST._

---

## HU-01 — Registrar un producto completo con sus variantes

| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero registrar un producto completo (nombre, categoría, marca, precio, temporada y variantes de talle/color/género), para poder venderlo y controlar su stock desde el momento en que lo cargo. |
| Módulo | CAT |
| Requisitos relacionados | RF-CAT-01, RF-CAT-02, RF-CAT-03, RF-CAT-04, RF-CAT-05, RF-CAT-06, RF-CAT-07, RF-CAT-08, RF-CAT-09, RF-CAT-10 |

### Criterios de aceptación

1. Dado que cargo un nuevo producto, puedo asignarle categoría, nombre, marca (opcional), precio vigente y una única temporada.
2. Dado que el producto tiene variantes, puedo definir talle, color y género para cada una.
3. Dado que un atributo no aplica al producto, el sistema permite usar "No aplica" en la variante única.
4. Dado que guardo el producto, el sistema genera automáticamente su código interno único.
5. Dado que intento guardar sin nombre, sin categoría, sin temporada o con un precio que no sea mayor a cero, el sistema no permite confirmar la carga.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Es la base del sistema; no depende de otra historia. |
| Negociable | Sí | El diseño del formulario puede ajustarse en UI. |
| Valiosa | Sí | Al finalizar, el producto ya es vendible y stockeable. |
| Estimable | Sí | Alcance acotado y claro. |
| Pequeña | Sí | Es una única acción de negocio, sin mezclar tareas de otro momento (baja, catálogos). |
| Verificable | Sí | Criterios de aceptación objetivos. |

---

## HU-02 — Cargar el stock inicial mediante una planilla

| Campo | Detalle |
|-------|---------|
| Historia | Como responsable de la implementación, quiero cargar de una sola vez el inventario existente desde una planilla validada, para que la propietaria empiece a usar el sistema con sus productos ya cargados y solo tenga que registrar lo nuevo. |
| Módulo | STK |
| Requisitos relacionados | RF-STK-01, RF-STK-02, RF-STK-10, RF-STK-11, RF-STK-12 |

### Criterios de aceptación

1. Dado que completé la planilla con el formato definido, el sistema valida todos sus datos antes de incorporar alguno.
2. Dado que la planilla tiene errores, el sistema me informa la fila y el motivo de cada uno y no incorpora ningún dato.
3. Dado que la planilla es válida y confirmo la importación, quedan registrados los valores de catálogo, los productos con su código interno, sus variantes y las cantidades.
4. Dado que ya hay productos registrados, el sistema no permite importar, para evitar duplicados.
5. Dado que la planilla no contempla todos los productos, los faltantes se pueden completar después desde la interfaz.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | No requiere que existan productos ni valores de catálogo: la importación los crea. |
| Negociable | Sí | El formato de la planilla ([`11-carga-inicial.md`](./11-carga-inicial.md)) puede ajustarse tras la prueba previa. |
| Valiosa | Sí | Evita una carga manual tediosa; resuelve un dolor real de arranque. |
| Estimable | Sí | Alcance acotado. |
| Pequeña | Sí | Es la carga inicial, separada de la asignación posterior y de la corrección recurrente. |
| Verificable | Sí | Criterios objetivos. |

---

## HU-03 — Asignar stock a un producto o variante nueva en cualquier momento

| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero asignar la cantidad disponible de un producto o variante que no formó parte de la carga inicial, para mantener el stock completo sin depender únicamente de la planilla. |
| Módulo | STK |
| Requisitos relacionados | RF-STK-02, RF-STK-03, RF-STK-12, RF-CAT-28 |

### Criterios de aceptación

1. Dado que doy de alta un producto o variante nueva (fuera de la carga inicial), puedo asignarle una cantidad disponible desde la interfaz.
2. Dado que un producto ya cargado tiene variantes faltantes, puedo agregar la cantidad de esas variantes sin afectar las que ya tienen stock.
3. Dado que asigno una cantidad por primera vez, el sistema no exige un motivo de corrección, porque no estoy modificando un valor anterior, sino creando uno nuevo.
4. Dado que agrego una variante cuya combinación ya existe inactiva en el producto, el sistema me lo informa y me ofrece reactivarla en lugar de crear un duplicado.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Depende de que el producto/variante exista (HU-01), no de HU-02 ni de HU-04. |
| Negociable | Sí | El detalle de la pantalla se define en diseño. |
| Valiosa | Sí | Evita que productos nuevos queden incompletos por depender solo de la planilla inicial. |
| Estimable | Sí | Alcance acotado. |
| Pequeña | Sí | Es un alta de cantidad, no una corrección ni una carga masiva. |
| Verificable | Sí | Criterios objetivos. |

---

## HU-04 — Corregir manualmente el stock con motivo e historial

| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero corregir la cantidad disponible de una variante indicando un motivo, para mantener el stock actualizado cuando detecto diferencias con la mercadería física o cuando llega mercadería de una variante ya cargada, conservando un registro de los cambios. |
| Módulo | STK |
| Requisitos relacionados | RF-STK-06, RF-STK-07, RF-STK-13, RF-STK-14, RF-STK-15, RF-STK-22 |

### Criterios de aceptación

1. Dado que detecto una diferencia física o recibo mercadería, puedo corregir la cantidad disponible de una variante que ya tenía una cantidad cargada.
2. Dado que hago una corrección, el sistema me exige elegir un motivo de una lista de opciones simples.
3. Dado que confirmo la corrección, el sistema no permite que la cantidad resultante sea negativa.
4. Dado que se guarda la corrección, el sistema registra fecha, variante, cantidad anterior, cantidad nueva y motivo en un historial.
5. Dado que corrijo una cantidad, puedo indicarla como cantidad final o como unidades a sumar o restar, y el sistema me muestra la cantidad resultante antes de confirmar.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Requiere que la variante ya tenga una cantidad asignada (HU-03), no depende de otra corrección. |
| Negociable | Sí | La pantalla de historial se diseña aparte (ficha UI-06). |
| Valiosa | Sí | Resuelve el dolor de fondo del proyecto: confiabilidad del stock. |
| Estimable | Sí | Alcance acotado. |
| Pequeña | Sí | Una sola acción correctiva, no mezcla con la carga ni con el alta inicial. |
| Verificable | Sí | Criterios objetivos. |

---

## HU-05 — Buscar productos combinando filtros para responder consultas de clientes

| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero buscar productos combinando criterios como categoría, talle, color y disponibilidad, para responder rápidamente las consultas de mis clientas por WhatsApp o Instagram. |
| Módulo | BUS |
| Requisitos relacionados | RF-BUS-01, RF-BUS-02, RF-BUS-03, RF-BUS-04, RF-BUS-05, RF-BUS-06, RF-BUS-07, RF-BUS-09, RF-BUS-10, RF-BUS-11, RF-BUS-12, RF-BUS-13 |

### Criterios de aceptación

1. Dado que ingreso al menos un criterio de búsqueda, el sistema muestra los productos que cumplen todos los criterios seleccionados.
2. Dado que no completo un filtro, el sistema no lo aplica como restricción.
3. Dado que busco por nombre, el sistema admite coincidencias parciales.
4. Dado que ningún producto cumple los criterios, el sistema me informa que no hay coincidencias.
5. Dado que veo los resultados, el sistema muestra marca, temporada, variantes, cantidad disponible y precio vigente.
6. Dado que no indico lo contrario, el sistema oculta los productos y las variantes inactivos; puedo incluirlos mediante un filtro específico.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Depende de que existan productos cargados (HU-01), no de otra historia de búsqueda. |
| Negociable | Sí | El diseño visual de filtros se resuelve en UI. |
| Valiosa | Sí | Resuelve el dolor principal relevado: responder sin revisar físicamente el local. |
| Estimable | Sí | Alcance acotado. |
| Pequeña | Sí | Un único objetivo: responder consultas, sin mezclar la decisión de reposición. |
| Verificable | Sí | Criterios objetivos. |

---

## HU-06 — Identificar productos con stock bajo o agotado para decidir reposición

| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero ver los productos con menor cantidad disponible o agotados, para decidir qué reponer cuando junto el dinero para comprarle a mis proveedores. |
| Módulo | BUS |
| Requisitos relacionados | RF-BUS-08, RF-BUS-14 |

### Criterios de aceptación

1. Dado que filtro por "Agotados", veo únicamente los productos sin stock disponible.
2. Dado que ordeno los resultados de menor a mayor cantidad, identifico visualmente las variantes con stock bajo.
3. Dado que combino este orden con otros filtros (por ejemplo, categoría), el sistema respeta ambos criterios a la vez.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Usa el mismo motor de búsqueda de HU-05, pero con un objetivo de usuario distinto. |
| Negociable | Sí | El detalle visual (orden, resaltado) se resuelve en UI. |
| Valiosa | Sí | Reemplaza directamente al módulo de reportes descartado; conecta con el criterio real de reposición de Silvia. |
| Estimable | Sí | Alcance acotado. |
| Pequeña | Sí | Un único objetivo: decidir reposición, sin mezclar con responder consultas. |
| Verificable | Sí | Criterios objetivos. |

---

## HU-07 — Registrar una venta cobrada con uno o más medios de pago

| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero registrar una venta indicando productos, cantidades, precio y medio de pago, para llevar un control de lo que vendo y actualizar el stock automáticamente. |
| Módulo | VTA |
| Requisitos relacionados | RF-VTA-01, RF-VTA-02, RF-VTA-03, RF-VTA-04, RF-VTA-05, RF-VTA-06, RF-VTA-07, RF-VTA-08, RF-VTA-09, RF-VTA-11, RF-VTA-12, RF-VTA-14, RF-VTA-15, RF-VTA-16 |

### Criterios de aceptación

1. Dado que selecciono uno o más productos y variantes, indico la cantidad vendida de cada uno.
2. Dado que preparo la venta, el sistema me muestra el precio vigente, permitiéndome modificarlo manualmente si lo decido.
3. Dado que aplico un descuento, lo expreso como porcentaje y veo el subtotal, el descuento y el total final.
4. Dado que confirmo la venta, el sistema registra la fecha y la hora actuales automáticamente y descuenta del stock las cantidades vendidas.
5. Dado que la venta tiene uno o más medios de pago (efectivo, transferencia, débito), el sistema los registra todos.
6. Dado que confirmo la venta, el sistema conserva el detalle completo (productos, variantes, cantidades, precios, descuento, total) sin asociarla a un nombre de cliente.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Depende de que existan productos y stock (HU-01 a HU-04), no de otra historia de ventas. |
| Negociable | Sí | El diseño de pantalla se resuelve en UI. |
| Valiosa | Sí | Es el corazón del sistema: controlar ventas y mantener el stock actualizado. |
| Estimable | Sí | Alcance acotado, aunque amplio en cantidad de RF. |
| Pequeña | Sí | Agrupa varios RF, pero todos pertenecen a un único acto indivisible: cerrar una venta. Separarlos dejaría una venta a medio confirmar, sin valor de uso. |
| Verificable | Sí | Criterios objetivos. |

---

## HU-08 — Confirmar una venta con transferencia pendiente

| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero marcar como confirmada una venta entregada cuyo pago por transferencia estaba pendiente, para registrar el cobro real una vez que se acredita el dinero. |
| Módulo | VTA |
| Requisitos relacionados | RF-VTA-13, RF-VTA-17 |

### Criterios de aceptación

1. Dado que entrego la mercadería y el pago es por transferencia, puedo registrar la venta como "pendiente de confirmación" sin que eso impida descontar el stock.
2. Dado que la transferencia se acredita, puedo marcar esa venta como confirmada.
3. Dado que marco la venta como confirmada, el sistema la considera cobrada a partir de ese momento, sin modificar ningún otro dato de la venta original.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Depende de que exista una venta registrada con transferencia pendiente (HU-07), no de otra historia. |
| Negociable | Sí | Puede resolverse con una simple acción de cambio de estado en la interfaz, sin pantallas adicionales. |
| Valiosa | Sí | Evita que una venta real quede para siempre como "pendiente" sin forma de cerrarse. |
| Estimable | Sí | Es una acción simple (cambio de estado), bajo esfuerzo de implementación. |
| Pequeña | Sí | Una única acción: confirmar un estado ya existente. |
| Verificable | Sí | Criterios objetivos. |

---

## HU-09 — Asociar una venta fiada a una persona (existente o nueva)

| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero asociar una venta fiada a una persona buscando sus datos existentes o registrándola si es nueva, para llevar un registro de quién me debe sin perder tiempo cargando datos repetidos. |
| Módulo | FIA |
| Requisitos relacionados | RF-FIA-01, RF-FIA-02, RF-FIA-03, RF-FIA-07 |

### Criterios de aceptación

1. Dado que registro una venta fiada, puedo buscar una persona ya registrada por nombre, apellido o teléfono.
2. Dado que la persona ya existe, el sistema reutiliza sus datos sin que deba cargarlos de nuevo.
3. Dado que la persona es nueva, puedo registrarla indicando nombre, apellido y teléfono, los tres obligatorios.
4. Dado que la persona ya tiene saldo pendiente, puedo igualmente asociarle una nueva venta fiada.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Se apoya en HU-07 (venta), no en otra historia de FIA. |
| Negociable | Sí | El diseño del buscador/autocompletado se resuelve en UI. |
| Valiosa | Sí | Permite identificar al deudor sin fricción, condición necesaria para la cuenta corriente. |
| Estimable | Sí | Alcance acotado. |
| Pequeña | Sí | Una única acción: asociar persona a la venta, sin incluir consulta de historial. |
| Verificable | Sí | Criterios objetivos. |

---

## HU-10 — Consultar el historial y saldo de la cuenta corriente de una persona

| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero consultar el historial completo de ventas fiadas y pagos de una persona junto con su saldo pendiente, para saber cuánto me debe y decidir cómo proceder. |
| Módulo | FIA |
| Requisitos relacionados | RF-FIA-04, RF-FIA-05, RF-FIA-06, RF-FIA-08, RF-FIA-09 |

### Criterios de aceptación

1. Dado que consulto a una persona, veo el historial completo de sus ventas fiadas y pagos.
2. Dado que una persona tiene varias ventas fiadas pendientes, las veo todas juntas en su cuenta corriente.
3. Dado que se registra una nueva venta fiada o un pago, el saldo mostrado se actualiza automáticamente.
4. Dado que el saldo de una persona llega a cero, su historial sigue disponible para consulta futura.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Depende de que existan personas y ventas fiadas (HU-09), no de los pagos en sí (eso es PAG). |
| Negociable | Sí | El diseño de la vista de cuenta corriente se resuelve en UI. |
| Valiosa | Sí | Resuelve una necesidad de control directamente relevada (saber cuánto le deben). |
| Estimable | Sí | Alcance acotado. |
| Pequeña | Sí | Es una consulta, no registra pagos ni ventas nuevas. |
| Verificable | Sí | Criterios objetivos. |

---

## HU-11 — Modificar los datos personales de una persona fiada

| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero modificar los datos personales de una persona registrada (nombre, apellido o teléfono), para corregir errores o actualizarlos sin alterar su historial de ventas y pagos. |
| Módulo | FIA |
| Requisitos relacionados | RF-FIA-10 |

### Criterios de aceptación

1. Dado que modifico el nombre, apellido o teléfono de una persona, el sistema guarda los nuevos datos.
2. Dado que modifico sus datos, las ventas fiadas y pagos históricos no se alteran.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Solo requiere que la persona exista (HU-09). |
| Negociable | Sí | Detalle de pantalla a definir en UI. |
| Valiosa | Sí | Evita errores de contacto que compliquen reclamar una deuda. |
| Estimable | Sí | Esfuerzo bajo. |
| Pequeña | Sí | Una única acción de edición de datos. |
| Verificable | Sí | Criterios objetivos. |

---

## HU-12 — Registrar un pago de la deuda de una persona

| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero registrar un pago parcial o total de la deuda de una persona, para actualizar su saldo pendiente y llevar un control de lo que efectivamente cobro. |
| Módulo | PAG |
| Requisitos relacionados | RF-PAG-01, RF-PAG-02, RF-PAG-03, RF-PAG-04, RF-PAG-05, RF-PAG-06, RF-PAG-07, RF-PAG-08 |

### Criterios de aceptación

1. Dado que registro un pago, indico el importe y el medio de pago (efectivo, transferencia o débito); el sistema toma la fecha actual automáticamente.
2. Dado que el pago es parcial, el sistema lo aplica a la deuda total comenzando por las ventas fiadas más antiguas.
3. Dado que intento registrar un pago mayor al saldo pendiente, el sistema no lo permite.
4. Dado que registro un pago, el sistema actualiza automáticamente el saldo pendiente de la persona.
5. Dado que los pagos aplicados a una venta fiada alcanzan su importe pendiente, el sistema la considera cancelada.
6. Dado que se calcula lo cobrado, el sistema contabiliza únicamente los importes efectivamente registrados como pagos.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Depende de que exista una persona con saldo (HU-09/HU-10), no de otra historia de pagos. |
| Negociable | Sí | El diseño de la pantalla de pago se resuelve en UI. |
| Valiosa | Sí | Cierra el ciclo de la venta fiada: sin esto, la cuenta corriente nunca bajaría su saldo. |
| Estimable | Sí | Alcance acotado. |
| Pequeña | Sí | Agrupa varios RF, pero todos describen un único acto: registrar un pago. |
| Verificable | Sí | Criterios objetivos. |

---

## HU-13 — Anular una venta

| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero anular una venta registrada indicando un motivo, para corregir errores sin perder la trazabilidad de lo ocurrido. |
| Módulo | ANU |
| Requisitos relacionados | RF-ANU-01, RF-ANU-02, RF-ANU-03, RF-ANU-04, RF-ANU-05, RF-ANU-06, RF-ANU-09 |

### Criterios de aceptación

1. Dado que necesito anular una venta ya confirmada, puedo hacerlo en cualquier momento posterior, sin un plazo límite.
2. Dado que anulo una venta, el sistema me exige elegir un motivo de una lista de opciones simples.
3. Dado que confirmo la anulación, el sistema conserva la venta en el historial junto con su motivo y fecha de anulación.
4. Dado que se anula una venta, el sistema restituye al stock las cantidades de las variantes vendidas.
5. Dado que se anula una venta, el sistema la excluye del total de ventas válidas.
6. Dado que anulo una venta fiada sin pagos registrados, el sistema descuenta su importe de la deuda de la persona.
7. Dado que intento anular una venta ya anulada, el sistema no lo permite.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Depende de que exista una venta (HU-07), no de otra historia de anulación. |
| Negociable | Sí | El diseño de la pantalla de anulación se resuelve en UI. |
| Valiosa | Sí | Permite corregir errores reales sin perder trazabilidad, un principio clave del proyecto. |
| Estimable | Sí | Alcance acotado. |
| Pequeña | Sí | Agrupa varios RF, pero todos describen un único acto: anular una venta en el caso general. |
| Verificable | Sí | Criterios objetivos. |

---

## HU-14 — Anular una venta fiada con pagos parciales mediante un ajuste separado

| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero anular una venta fiada que ya tiene pagos parciales registrados, recibiendo una advertencia y generando un ajuste separado, para corregir el error sin alterar los pagos que ya recibí. |
| Módulo | ANU |
| Requisitos relacionados | RF-ANU-07, RF-ANU-08 |

### Criterios de aceptación

1. Dado que intento anular una venta fiada con pagos parciales, el sistema me advierte antes de confirmar la anulación.
2. Dado que confirmo la anulación, el sistema registra un ajuste separado, sin modificar el importe original de la venta ni los pagos ya recibidos.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Depende de HU-13 (anulación general) y HU-12 (pagos), no de otra historia nueva. |
| Negociable | Sí | El diseño de la advertencia y el registro del ajuste se resuelven en UI. |
| Valiosa | Sí | Protege la integridad del historial de pagos, un punto sensible ya marcado al cerrar los requisitos. |
| Estimable | Sí | Alcance acotado. |
| Pequeña | Sí | Es un caso especial puntual, separado del flujo general de anulación. |
| Verificable | Sí | Criterios objetivos. |

## HU-15 — Consultar el listado y el detalle de ventas
 
| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero consultar el listado de ventas registradas y el detalle de cada una, para revisar lo que vendí y encontrar la venta sobre la que necesito actuar (confirmar una transferencia o anularla). |
| Módulo | VTA |
| Requisitos relacionados | RF-VTA-18, RF-VTA-19, RF-VTA-20, RF-VTA-21 (nuevos), RF-VTA-15, RF-ANU-03 |
 
### Criterios de aceptación
 
1. Dado que ingreso al listado de ventas, veo las ventas ordenadas de la más reciente a la más antigua, con fecha y hora, un resumen de sus productos, importe total, medios de pago y estado.
2. Dado que existen ventas anuladas, las veo en el listado identificadas como anuladas.
3. Dado que filtro por fecha o período, por estado (cobrada, pendiente de confirmación, fiada o anulada) o por medio de pago, veo únicamente las ventas que cumplen todos los criterios seleccionados.
4. Dado que ninguna venta cumple los criterios, el sistema me informa que no se encontraron coincidencias.
5. Dado que selecciono una venta, veo su detalle: productos, variantes, cantidades, precios aplicados, descuento, total, medios de pago, fecha y hora, y estado.
6. Dado que la venta es fiada, el detalle muestra la persona asociada, cuánto se pagó y cuánto falta, y me permite ir a su cuenta corriente; dado que está anulada, muestra el motivo y la fecha de anulación.
7. Dado que veo el detalle de una venta, puedo iniciar desde allí las acciones que correspondan a su estado (confirmar una transferencia pendiente o anularla).
### Validación INVEST
 
| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Depende de que existan ventas registradas (HU-07 y HU-09), no de otra historia de consulta. |
| Negociable | Sí | El diseño del listado, los filtros y el orden se resuelve en UI. |
| Valiosa | Sí | Habilita HU-08, HU-13 y HU-14, que necesitan localizar una venta, y reemplaza la revisión del cuaderno. |
| Estimable | Sí | Es una consulta de solo lectura con alcance acotado. |
| Pequeña | Sí | Agrupa listado y detalle, que forman un único recorrido de consulta; no modifica datos. |
| Verificable | Sí | Criterios objetivos. |
 
---
 
## HU-16 — Consultar y agregar valores de un catálogo
 
| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero consultar y agregar valores a los catálogos de referencia (categorías, grupos, talles, géneros, colores, temporadas y estampados), para poder cargar productos y variantes con las opciones que realmente uso en mi negocio. |
| Módulo | CAT |
| Requisitos relacionados | RF-CAT-13, RF-CAT-15, RF-CAT-16, RF-CAT-17, RF-CAT-18 (nuevos salvo RF-CAT-13) |
 
### Criterios de aceptación
 
1. Dado que ingreso al apartado de catálogos, que está separado de la operación cotidiana, puedo elegir un catálogo y ver sus valores.
2. Dado que agrego un valor indicando su nombre, queda disponible para registrar productos y variantes.
3. Dado que intento agregar un valor sin nombre, el sistema no permite guardarlo.
4. Dado que el nombre ya existe en el mismo catálogo, sin distinguir mayúsculas de minúsculas, el sistema no permite registrarlo.
5. Dado que agrego un talle, puedo ubicarlo en el orden de presentación, y las listas y filtros muestran los talles en ese orden y no alfabéticamente.
6. Dado que intento agregar un valor llamado "No aplica", el sistema no lo permite, porque ese nombre está reservado para talle, género y color (RN49).
### Validación INVEST
 
| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Es previa a HU-01, pero no depende de ninguna historia. |
| Negociable | Sí | Puede resolverse con una lista simple por catálogo; el diseño se define en UI. |
| Valiosa | Sí | Sin valores de referencia no se pueden registrar productos. |
| Estimable | Sí | El comportamiento es el mismo para los siete catálogos. |
| Pequeña | Sí | Cubre consulta y alta; la modificación y la desactivación se separan en HU-17. |
| Verificable | Sí | Criterios objetivos. |
 
---
 
## HU-17 — Modificar o desactivar un valor de catálogo
 
| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero corregir el nombre de un valor de catálogo, cambiar el orden de los talles o desactivar un valor que ya no uso, sin perder los productos y ventas que lo tienen asociado, para mantener las opciones ordenadas sin afectar el historial. |
| Módulo | CAT |
| Requisitos relacionados | RF-CAT-18, RF-CAT-19, RF-CAT-20, RF-CAT-21, RF-CAT-22 (nuevos) |
 
### Criterios de aceptación
 
1. Dado que modifico el nombre de un valor, el nuevo nombre se refleja en los productos, variantes y ventas que lo utilizan.
2. Dado que el nuevo nombre ya existe en el mismo catálogo o es "No aplica", el sistema no permite guardar el cambio.
3. Dado que desactivo un valor, deja de ofrecerse al registrar o editar productos y variantes.
4. Dado que un valor desactivado está asociado a productos, variantes o ventas existentes, estos lo conservan sin cambios y las búsquedas siguen permitiendo filtrar por él.
5. Dado que reactivo un valor desactivado, vuelve a ofrecerse al registrar o editar productos y variantes.
6. Dado que cambio la posición de un talle, las listas y filtros reflejan el nuevo orden.
7. Dado que quiero retirar un valor, esté o no en uso, el sistema no ofrece eliminarlo; solo permite desactivarlo.
### Validación INVEST
 
| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Depende de que el valor exista (HU-16), no de otra historia de mantenimiento. |
| Negociable | Sí | Las acciones pueden presentarse en una misma pantalla de edición; el detalle se define en UI. |
| Valiosa | Sí | Permite corregir errores y retirar opciones sin romper el historial, principio ya aplicado en RN17. |
| Estimable | Sí | Las tres acciones comparten pantalla y reglas de conservación del historial. |
| Pequeña | Sí | Agrupa acciones de mantenimiento sobre un valor ya existente, sin mezclar el alta (HU-16). |
| Verificable | Sí | Criterios objetivos. |
 
---

## HU-18 — Modificar los datos de un producto o inactivarlo
 
| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero modificar los datos de un producto ya cargado (nombre, marca, grupo, temporada y precio vigente) e inactivarlo o reactivarlo, para mantener el catálogo actualizado sin perder el historial de ventas ni de stock. |
| Módulo | CAT |
| Requisitos relacionados | RF-CAT-11, RF-CAT-12, RF-CAT-23, RF-CAT-24 (nuevos), RF-VTA-22 (nuevo), RF-BUS-09, RF-BUS-10, RF-STK-09 |
 
### Criterios de aceptación
 
1. Dado que selecciono un producto, puedo modificar su nombre, marca, grupo, temporada y precio vigente.
2. Dado que modifico el precio vigente, el nuevo precio se ofrece en las ventas posteriores y las ventas ya registradas conservan el precio aplicado.
3. Dado que modifico la temporada, el cambio se aplica a todas las variantes del producto.
4. Dado que intento guardar sin nombre o con un precio que no sea mayor a cero, el sistema no permite confirmar el cambio.
5. Dado que modifico un producto, su código interno no cambia.
6. Dado que inactivo un producto, deja de aparecer en las búsquedas normales y no puede agregarse a nuevas ventas; sus variantes, cantidades y ventas anteriores se conservan.
7. Dado que inactivo un producto que todavía tiene stock disponible, el sistema me advierte antes de confirmar.
8. Dado que encuentro un producto inactivo mediante el filtro específico y lo reactivo, vuelve a aparecer en las búsquedas normales y puede venderse.
### Validación INVEST
 
| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Depende de que el producto exista (HU-01), no de otra historia de mantenimiento. |
| Negociable | Sí | Pantalla de edición y confirmación se resuelven en UI. |
| Valiosa | Sí | Mantiene precios y catálogo al día y permite retirar productos sin perder el historial (RN17). |
| Estimable | Sí | Alcance acotado a los datos del producto. |
| Pequeña | Sí | Agrupa la edición y el cambio de estado de un producto existente, que comparten pantalla y regla de conservación del historial. Si en la estimación resulta grande, puede separarse la inactivación. |
| Verificable | Sí | Criterios objetivos. |
 
---
 
## HU-19 — Consultar el historial de correcciones de stock
 
| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero consultar el historial de correcciones manuales de stock, para entender las diferencias entre lo registrado y la mercadería física y revisar qué cambié y por qué. |
| Módulo | STK |
| Requisitos relacionados | RF-STK-14, RF-STK-15, RF-STK-17, RF-STK-18, RF-STK-19, RF-STK-20 (nuevos salvo RF-STK-14 y 15) |
 
### Criterios de aceptación
 
1. Dado que ingreso al historial, veo las correcciones ordenadas de la más reciente a la más antigua, con fecha, producto, variante, cantidad anterior, cantidad nueva y motivo.
2. Dado que filtro por producto o variante, por fecha o período o por motivo, veo únicamente las correcciones que cumplen todos los criterios seleccionados.
3. Dado que consulto una variante desde la búsqueda de productos, puedo acceder directamente a su historial de correcciones.
4. Dado que no hay correcciones registradas o ninguna cumple los criterios, el sistema me informa la situación.
5. Dado que consulto el historial, no puedo modificar ni eliminar ninguna corrección.
### Validación INVEST
 
| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Depende de que existan correcciones registradas (HU-04), no de otra historia de consulta. |
| Negociable | Sí | El diseño de la pantalla se define en UI (ficha UI-06). |
| Valiosa | Sí | Permite explicar diferencias de stock y hace efectiva la trazabilidad de RN20. |
| Estimable | Sí | Es una consulta de solo lectura con alcance acotado. |
| Pequeña | Sí | Un único objetivo: consultar correcciones, sin registrar ni modificar nada. |
| Verificable | Sí | Criterios objetivos. |
 
---
 
## HU-20 — Inactivar o reactivar una variante
 
| Campo | Detalle |
|-------|---------|
| Historia | Como propietaria, quiero inactivar una variante que cargué por error o que dejé de vender, y poder reactivarla, para que no figure como agotada ni se ofrezca en ventas, sin perder su cantidad ni su historial. |
| Módulo | CAT |
| Requisitos relacionados | RF-CAT-25, RF-CAT-26, RF-CAT-27, RF-STK-21, RF-VTA-23, RF-BUS-09, RF-BUS-10 |
 
### Criterios de aceptación
 
1. Dado que selecciono una variante activa de un producto activo, puedo inactivarla.
2. Dado que la variante tiene stock disponible o es la única variante activa del producto, el sistema me advierte el efecto antes de confirmar.
3. Dado que inactivo una variante, el sistema conserva su cantidad, sus ventas y su historial, y no me permite asignarle ni corregirle stock.
4. Dado que una variante está inactiva, deja de ofrecerse en las ventas nuevas y no aparece en las búsquedas normales; sigue visible en el detalle del producto, identificada como inactiva, y puedo incluirla mediante el filtro de inactivos.
5. Dado que reactivo una variante inactiva, vuelve a ofrecerse en las ventas y en las búsquedas normales con su cantidad conservada.
6. Dado que intento agregar una variante cuya combinación ya existe inactiva, el sistema me lo informa y me ofrece reactivarla (HU-03).
7. Dado que el producto está inactivo, el sistema no me ofrece inactivar ni reactivar sus variantes.
### Validación INVEST
 
| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Depende de que la variante exista (HU-01 o HU-03), no de otra historia de mantenimiento. |
| Negociable | Sí | La acción puede resolverse desde el menú de la variante en el detalle del producto; el diseño se define en UI. |
| Valiosa | Sí | Evita que una variante cargada por error figure como agotada y sugiera reponer algo inexistente (HU-06), sin perder el historial. |
| Estimable | Sí | Es un cambio de estado, análogo a la inactivación de productos (HU-18). |
| Pequeña | Sí | Agrupa inactivar y reactivar, que comparten reglas y pantalla; no mezcla el alta (HU-03) ni la edición del producto (HU-18). |
| Verificable | Sí | Criterios objetivos. |
 
---