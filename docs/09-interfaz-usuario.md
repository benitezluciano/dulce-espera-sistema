# Diseño de interfaz de usuario

Este documento organiza las pantallas y la navegación del MVP antes de elaborar
los wireframes. Las pantallas agrupan uno o más casos de uso cuando comparten
una misma tarea; por eso, la cantidad de pantallas no coincide necesariamente
con la cantidad de CU.

Los wireframes se guardarán en `diagramas/wireframes/`. Las fichas detalladas de
cada interfaz se completarán después de validar este inventario y el mapa.

## 1. Objetivo de diseño

La tarea crítica es que Silvia pueda responder una consulta de disponibilidad
mientras conversa con una clienta, usando el celular. El buscador será la
pantalla de inicio y deberá mostrar con claridad producto, variante, cantidad y
precio, con pocos pasos entre iniciar la consulta y obtener la respuesta.

## 2. Criterios globales de interfaz

- Priorizar el uso desde celular y mantener una adaptación responsive para
  otros tamaños.
- Usar una navegación principal inferior con cuatro destinos: **Buscar**,
  **Ventas**, **Fiados** y **Administración**.
- Mantener la administración de catálogos separada de las tareas cotidianas,
  según RNF-04.
- Mostrar el estado del stock con texto además de cualquier señal de color
  (por ejemplo, "Agotado" o "Quedan 2").
- Usar controles táctiles amplios, de aproximadamente 44–48 px, y ubicar las
  acciones frecuentes al alcance del pulgar.
- Evitar listas desplegables extensas. Considerar chips o paneles inferiores
  para filtros y autocompletado para productos y clientes.
- Usar un control de cantidad con incremento/decremento y teclado numérico
  cuando corresponda.
- Separar los datos generales del producto de la lista de variantes y
  considerar una generación rápida de combinaciones de talles y colores.
- Mostrar el código interno como dato de solo lectura y permitir marcar un
  atributo como "No aplica", lo que pasa el producto a una variante única, de
  acuerdo con RF-CAT-03, RN16 y DEC-010.
- En correcciones de stock, pagos y anulaciones, mostrar un resumen antes de
  confirmar. Las advertencias deben explicar el efecto de la acción.
- Al guardar, mostrar un indicador de carga y desactivar temporalmente la
  confirmación para evitar envíos duplicados; luego informar el resultado.
- Usar textos de error que expliquen el problema y la acción disponible.
- Mantener el término **Cliente** en las etiquetas visibles de la interfaz para
  las personas asociadas a ventas fiadas.
- Mantener interacciones sencillas de implementar en una aplicación web
  responsive con Google Apps Script: formularios, listas, paneles y diálogos.

## 3. Mapa de navegación

La pantalla de búsqueda es el inicio. La navegación principal da acceso a
Buscar, Ventas, Fiados y Administración. Desde los resultados se accede al
detalle del producto y a las acciones de stock. Una venta nueva se inicia solo
desde Ventas, y desde el detalle de una venta se inician las acciones permitidas
por su estado.

```mermaid
flowchart TD
    A[Acceso con cuenta de Google] --> B[Buscar: inicio]
    B --> C[Resultados y filtros]
    C --> D[Detalle de producto y variantes]
    D --> E[Asignar, corregir o reponer stock]
    D --> F[Historial de correcciones]
    D --> G[Editar o inactivar producto]
    D --> AO[Inactivar o reactivar variante]
    G --> AK[Formulario de producto: alta, edición y variantes]
    V[Ventas] --> W[Listado y filtros]
    W --> H[Nueva venta]
    H --> I[Seleccionar productos y variantes]
    I -->|Prenda sin stock suficiente| E
    I --> J[Revisar venta y total]
    J --> K{Tipo de venta}
    K --> L[Cobro]
    K --> M[Fiado: buscar o registrar Cliente]
    L --> N[Venta registrada]
    M --> N
    W --> X[Detalle de venta]
    N -->|Ver venta| X
    X --> Y[Confirmar transferencia]
    X --> Z[Anular venta]
    X -->|Venta fiada| AF
    Z --> AA{¿Venta fiada con pagos?}
    AA -->|No| AB[Motivo y resumen de anulación]
    AA -->|Sí| AC[Advertencia y ajuste separado]
    AD[Fiados] --> AE[Buscar Cliente]
    AE --> AF[Cuenta corriente e historial]
    AF --> AG[Registrar pago]
    AF --> AH[Editar datos del Cliente]
    AI[Administración: menú] --> AJ[Nuevo producto]
    AJ --> AK
    AK -->|Asignar cantidades ahora| E
    AI --> AL[Catálogos]
    AL --> AM[Consultar y mantener valores]
    AI --> F
    F -->|Tocar un registro| D
```

El sistema no tiene pantalla de inicio de sesión propia (DEC-006, RNF-08): el
acceso lo resuelve la autenticación de Google, que en el celular de Silvia ya
tiene la sesión abierta, por lo que se entra directo a Buscar. El nodo de acceso
del mapa representa ese paso previo. El rechazo de una cuenta no autorizada es un
estado transversal.

## 4. Inventario de pantallas y flujos

| ID | Pantalla o flujo | HU asociadas | CU cubiertos | Alcance inicial |
|----|------------------|--------------|--------------|-----------------|
| UI-01 | Buscar: inicio, filtros y resultados | HU-05, HU-06 | CU-05, CU-06 | Pantalla inicial; filtros y orden de stock bajo reutilizan el buscador. |
| UI-02 | Detalle de producto y variantes | HU-03, HU-04, HU-18, HU-19, HU-20 | CU-03, CU-04, CU-18, CU-19, CU-20 | Acceso desde resultados; muestra cantidades y acciones disponibles, incluida la inactivación de variantes. |
| UI-03 | Alta y edición de producto | HU-01, HU-03, HU-18 | CU-01, CU-03, CU-18 | Datos generales y variantes en secciones diferenciadas; también agrega variantes a un producto existente. |
| UI-04 | Carga inicial de stock (no es una pantalla) | HU-02 | CU-02 | Se hace una única vez desde la planilla, con un menú de Apps Script ([11-carga-inicial.md](./11-carga-inicial.md), DEC-012). El ID se conserva para no renumerar. |
| UI-05 | Asignación, corrección y reposición de stock | HU-03, HU-04 | CU-03, CU-04 | Una pantalla con dos modos: asignar cantidades a varias variantes sin cantidad (sin motivo) y corregir o reponer una variante (con motivo y resumen antes/después). |
| UI-06 | Historial de correcciones | HU-19 | CU-19 | Consulta de solo lectura, ordenada y filtrable por producto o variante, período y motivo; incluye las reposiciones. Se abre desde Administración y desde una variante en UI-02. |
| UI-07 | Administración de catálogos | HU-16, HU-17 | CU-16, CU-17 | Lista de catálogos y de sus valores, dentro de Administración: agregar, renombrar, ubicar talles, desactivar y reactivar. Los valores no se eliminan. |
| UI-08 | Nueva venta | HU-07, HU-09 | CU-07, CU-09 | Se abre solo desde Ventas. Dos pasos: productos y total, y pago, que termina en cobro o en asociación a un Cliente. |
| UI-09 | Listado y detalle de ventas | HU-15 | CU-15 | Listado con filtros por período, estado y medio de pago, y detalle con las acciones disponibles según el estado y el acceso a la cuenta corriente de una venta fiada. El listado tiene el botón "Nueva venta" (UI-08). |
| UI-10 | Confirmar transferencia o anular venta | HU-08, HU-13, HU-14 | CU-08, CU-13, CU-14 | Acciones desde el detalle; CU-14 muestra una advertencia específica. |
| UI-11 | Cuenta corriente del Cliente | HU-10 | CU-10 | Búsqueda, saldo e historial de ventas fiadas y pagos. |
| UI-12 | Datos del Cliente | HU-11 | CU-11 | Edición accesible desde la cuenta corriente. |
| UI-13 | Registrar pago | HU-12 | CU-12 | Formulario desde la cuenta corriente y resumen antes de confirmar. |
| UI-14 | Administración: menú | — | — | Menú de tres entradas: Nuevo producto (UI-03), Catálogos (UI-07) e Historial de correcciones (UI-06). No resuelve ningún CU por sí misma; solo da acceso. Los productos existentes se editan desde UI-01 y UI-02. |

Las pantallas de carga, acceso no autorizado, estado vacío, ausencia de resultados, error de
conexión, confirmación y éxito son estados transversales; no se consideran
pantallas independientes salvo que el wireframe muestre que requieren un flujo
propio. La decisión final se documentará en las fichas detalladas.

## 5. Estados transversales

Para cada pantalla se evaluarán, cuando correspondan, estos estados:

- Cargando o guardando.
- Acceso no autorizado, cuando la cuenta de Google no es la de la propietaria.
- Vacío, cuando todavía no hay información cargada.
- Sin resultados para los filtros seleccionados.
- Error de conexión con opción de reintentar.
- Éxito después de una consulta o una operación.
- Confirmación previa a operaciones que modifican datos o no pueden deshacerse.

## 6. Consideraciones de accesibilidad

- Los estados "Agotado", "Quedan 2", "Pendiente" y "Anulada" deben comunicarse
  mediante texto y no depender solo del color.
- Los botones y controles frecuentes deben tener un área táctil amplia para el
  uso desde el celular.
- Los campos de texto deben usar un tamaño legible (al menos 16 px en móvil) y
  las acciones solo con icono deben tener un nombre accesible.
- Los errores deben explicar qué dato corregir o qué acción tomar.

## 7. Fichas detalladas de interfaz

Cada ficha vincula la pantalla con las HU y CU que resuelve, describe sus
interacciones y justifica las decisiones con el contexto real de uso.

### UI-01 — Buscar: inicio, filtros y resultados

**Historias de Usuario asociadas:** HU-05, HU-06

**Casos de uso asociados:** CU-05, CU-06

**Wireframe:** Elaborado en Figma (enlace en `diagramas/wireframes/wireframe.md`).

**Navegación:** Viene de la navegación inferior (Buscar); va al detalle de producto (UI-02).

**Objetivo de la pantalla:** Permitir que Silvia encuentre rápidamente un
producto y vea las variantes y cantidades disponibles, tanto al responder una
consulta como al revisar qué reponer.

**Patrones de diseño propuestos:**

- Campo de búsqueda visible al inicio para nombre, código interno o marca.
- Panel inferior de filtros que se abre sobre la lista, con filtros seleccionados
  visibles como chips.
- Resultados agrupados por producto, cada tarjeta muestra nombre, marca, temporada, precio y las variantes que coinciden con los criterios, cada una con su cantidad. Todas las variantes del producto, incluidas las agotadas, las sin cantidad asignada y las inactivas, se ven en el detalle (UI-02).
- Navegación inferior fija: Buscar, Ventas, Fiados y Administración.

**Justificación:** El relevamiento identifica la consulta de disponibilidad
desde el celular como la necesidad central; Silvia suele responder consultas
recibidas por WhatsApp o Instagram y hoy debe revisar físicamente la mercadería.
El campo de búsqueda visible reduce el inicio del recorrido. El panel de filtros
permite combinar criterios opcionales (RF-BUS-04 a RF-BUS-06) sin abandonar los
resultados. Agrupar las variantes bajo el producto mantiene el contexto de la
prenda, mientras que mostrar cantidad y precio responde a RF-BUS-12 y RF-BUS-13.
La misma pantalla permite ordenar por cantidad y filtrar agotados para apoyar la
reposición (CU-06, RF-BUS-08 y RF-BUS-14).

**Acciones principales e interacción:**

- Buscar por nombre con coincidencias parciales o por código interno o por marca.
- Abrir filtros y combinar categoría, grupo, género, talle, color, temporada y
  disponibilidad; los criterios no seleccionados no restringen la búsqueda.
- Aplicar los filtros seleccionados conjuntamente y volver a los resultados.
- Ordenar la lista por cantidad disponible de menor a mayor.
- Incluir productos y variantes inactivos mediante una opción explícita; por
  defecto quedan ocultos.
- Abrir el detalle del producto (UI-02) al tocar un resultado.
- Quitar un filtro tocando su chip, o limpiar todos los filtros.
- Cambiar entre las secciones principales mediante la navegación inferior.

**Formulario y criterios:**

- Campos: texto de búsqueda; filtros de categoría, grupo, género, talle, color,
  temporada y disponibilidad; opción para incluir inactivos.
- Flujo: búsqueda y resultados en la misma pantalla; filtros en un panel que se
  puede abrir y cerrar sin perder el contexto de la lista.
- Validaciones: exigir al menos un criterio, entendiendo como criterio cualquier filtro, incluidos "Disponibles" y "Agotados" (no "Todos"); combinar los criterios activos; informar cuando no hay coincidencias.
- El filtro de stock bajo no define un umbral: se resuelve mediante el orden
  ascendente para que Silvia evalúe visualmente las cantidades.

**Estados a representar:**

- Inicio sin búsqueda aplicada.
- Cargando resultados.
- Resultados encontrados.
- Sin resultados para los criterios seleccionados.
- Resultados con productos o variantes inactivos, identificados con la palabra
  "Inactivo" o "Inactiva".
- Catálogo todavía vacío.
- Error de conexión con posibilidad de reintentar.

**Prueba de recorrido para el wireframe:** Simular la consulta “body nena,
talle 2, rosa” y contar los toques desde que Silvia abre la aplicación hasta que
puede leer la cantidad de la variante. El objetivo es reducir pasos innecesarios;
el wireframe permitirá evaluar el recorrido antes de fijar un límite concreto.

**Accesibilidad:** La disponibilidad debe aparecer como texto (“Agotado”,
“Quedan 2”), no solo como color. Los controles de filtro deben poder identificarse
por nombre y operarse cómodamente desde el celular.

### UI-02 — Detalle de producto y variantes

**Historias de Usuario asociadas:** HU-03, HU-04, HU-05, HU-18, HU-19, HU-20

**Casos de uso asociados:** CU-03, CU-04, CU-18, CU-19, CU-20 (CU-05 como origen)

**Wireframe:** Elaborado en Figma (enlace en `diagramas/wireframes/wireframe.md`);
pendiente de ajuste por el nombre de la acción de stock (DEC-011).

**Navegación:** Viene de UI-01 (al tocar un resultado), de UI-03 (tras guardar un
producto) y de UI-06 (al tocar un registro; en ese caso, volver regresa al
historial). Va a UI-03 (editar producto, agregar variante), UI-05 (asignar,
corregir o reponer stock) y UI-06 (historial de una variante).

**Objetivo de la pantalla:** Mostrar un producto con todos sus datos y todas sus
variantes, y ser el punto de partida de las acciones de gestión sobre el producto
y sobre cada variante.

**Patrones de diseño propuestos:**

- Encabezado compacto con los datos clave del producto.
- Lista de variantes ordenada por talle, con cantidad y estado visibles en cada fila.
- Menú de acciones por variante en un panel inferior.
- Acciones del producto agrupadas en la parte superior.
- Confirmación para inactivar un producto o una variante, con advertencia si hay
  stock.
- Aviso visible cuando el producto está inactivo.
- Las variantes inactivas siguen en la lista, identificadas con la palabra
  "Inactiva" y sin acciones de stock.

**Justificación:** Silvia necesita ver todas las variantes de un producto,
incluidas las agotadas y las sin cantidad, y actuar sobre una puntual sin perder de
vista cuál es. UI-01 muestra solo lo que coincide con la búsqueda; esta pantalla es
la única con el panorama completo. Un menú por variante evita repetir botones en
cada fila y mantiene la lista legible en el celular. Ordenar por talle y mostrar el
género respeta cómo ella reconoce una prenda (relevamiento, sección 6.1). Separar la
consulta (UI-01 y UI-02) de la edición (UI-03) y de los formularios de stock (UI-05)
evita pantallas sobrecargadas.

**Acciones principales e interacción:**

- Volver a UI-01 conservando filtros y posición de la lista.
- Editar producto: abre UI-03 (CU-18).
- Inactivar o reactivar: pide confirmación y advierte si hay stock (CU-18, RF-CAT-24).
- Agregar variante: abre UI-03 en la sección de variantes (CU-03). No se ofrece si
  el producto está inactivo o si tiene una variante única activa (RN16); en ese
  último caso, una variante cargada por error se inactiva y se agrega la correcta.
- Por variante activa: "Asignar stock" (solo si no tiene cantidad), "Corregir o
  reponer stock" (CU-04), "Ver historial" (CU-19) e "Inactivar variante" (CU-20). Las
  primeras abren UI-05 y UI-06; la inactivación pide confirmación y advierte si la
  variante tiene stock o es la única activa (RF-CAT-26).
- Por variante inactiva: "Reactivar variante" y "Ver historial".
- Si el producto está inactivo, las variantes no ofrecen inactivar ni reactivar
  (CU-20, E3).

**Información que se muestra:**

- Producto: código interno (solo lectura), nombre, marca, categoría, grupo,
  temporada, precio vigente y estado.
- Variante: talle, género, color, estampado (si aplica), cantidad y estado, con los
  mismos textos que UI-01: "Quedan N", "Agotado", "Sin cantidad asignada" e
  "Inactiva".

**Formulario y criterios:**

- La pantalla no tiene formularios propios; están en UI-03 y UI-05.
- Código interno y categoría se muestran solo como lectura.
- Una variante sin cantidad asignada ofrece "Asignar stock" y no "Corregir o reponer
  stock".
- Una variante inactiva conserva su cantidad visible, pero no admite asignar ni
  corregir stock hasta reactivarla (RF-STK-21).

**Estados a representar:**

- Cargando.
- Producto activo con variantes con stock, agotadas y sin cantidad asignada.
- Producto inactivo, con aviso visible y sin la acción "Agregar variante".
- Producto con variante única activa, sin la acción "Agregar variante".
- Confirmación de inactivación de producto con advertencia de stock.
- Variante inactiva, identificada con la palabra "Inactiva".
- Confirmación de inactivación de variante, con advertencia si tiene stock o es la
  única activa.
- Error de conexión con posibilidad de reintentar.

**Prueba de recorrido para el wireframe:** Desde un resultado de UI-01, llegar a
corregir la cantidad de una variante puntual (body nena, talle 2, rosa) y contar los
toques hasta abrir el formulario de UI-05.

**Accesibilidad:** El estado de cada variante se indica con texto y no solo con
color. Filas y menú con zonas táctiles cómodas. Las acciones de inactivar (producto o
variante) se diferencian de las demás y piden confirmación para evitar tocarlas por
error. Ninguna acción
depende de gestos como mantener presionado.

### UI-03 — Alta y edición de producto

**Historias de Usuario asociadas:** HU-01, HU-03, HU-18

**Casos de uso asociados:** CU-01 (registrar), CU-03 (agregar variante), CU-18
(modificar datos)

**Wireframe:** Elaborado en Figma (enlace en `diagramas/wireframes/wireframe.md`);
pendiente de ajuste por el aviso de éxito hacia UI-05 (DEC-011).

**Navegación:** Viene de Administración (UI-14, "Nuevo producto") y de UI-02
("Editar producto" y "Agregar variante"). Al guardar un alta o nuevas variantes,
muestra el aviso de éxito con dos opciones: "Asignar cantidades ahora" (UI-05, con
las variantes recién creadas) y "Ver producto" (UI-02). Al guardar una edición va
directo a UI-02. Al cancelar vuelve a la pantalla de origen.

**Objetivo de la pantalla:** Permitir que Silvia registre un producto con sus
variantes, corrija sus datos generales o agregue variantes que faltan, con un
mismo formulario y pocos toques.

**Modos de la pantalla:** Un solo formulario con tres modos, para no duplicar
pantallas.

| Modo | Se abre desde | Qué se puede hacer |
|------|---------------|--------------------|
| Alta | UI-14, "Nuevo producto" | Completar los datos generales y definir las variantes (CU-01). |
| Edición | UI-02, "Editar producto" | Modificar nombre, marca, grupo, temporada y precio (CU-18). |
| Agregar variante | UI-02, "Agregar variante" | Abre la sección de variantes, con las existentes en solo lectura, para sumar combinaciones nuevas (CU-03). |

La inactivación y la reactivación del producto (CU-18) y de sus variantes (CU-20)
se hacen en UI-02, donde ya está la confirmación con advertencia; esta pantalla solo
crea y edita datos.

**Patrones de diseño propuestos:**

- Dos secciones diferenciadas en una misma pantalla con desplazamiento vertical:
  "Datos del producto" y "Variantes".
- Campos con etiqueta siempre visible, no solo texto de ayuda dentro del campo.
- Selección sin listas desplegables extensas: chips para los catálogos con pocos
  valores (temporada, género, grupo) y panel inferior para los más numerosos
  (categoría, color, estampado, talle).
- Generador de variantes: se eligen talles, colores y géneros, y el sistema propone
  todas las combinaciones, que se pueden quitar una a una antes de guardar.
- Barra inferior fija con "Guardar" y "Cancelar", al alcance del pulgar.
- Código interno visible como dato de solo lectura.

**Justificación:** El relevamiento (sección 7) indica que parte de la compra a
proveedores es "por curva": un mismo diseño en toda la escala de talles. Cargar cada
combinación a mano multiplica los toques, por eso el generador. El alta es esporádica
(CU-01) y la carga inicial masiva se hace por planilla (CU-02), de modo que esta
pantalla se optimiza para claridad y para evitar errores antes que para velocidad
extrema. Separar datos generales y variantes responde al criterio global de la
sección 2 y a que precio, temporada y marca son del producto y comunes a todas sus
variantes (RN13, RN15). Un solo formulario para alta, edición y agregado de variantes
mantiene acotado el inventario de pantallas y reutiliza las validaciones.

**Acciones principales e interacción:**

- Completar nombre y precio vigente; elegir la categoría y la temporada; opcionalmente
  completar la marca y elegir un grupo.
- Elegir talles, colores y géneros y, de forma opcional, un estampado; tocar "Generar
  variantes", revisar la lista y quitar las combinaciones que no existan.
- Marcar talle, género o color como "No aplica" cuando el producto no lo requiera.
- Agregar un valor de catálogo que falta (por ejemplo, un color nuevo) desde el
  propio selector, con la opción "Agregar valor" al final de la lista.
- Guardar: valida e informa el resultado. Si se crearon variantes, ofrece asignar sus
  cantidades en UI-05 en ese momento o más tarde desde UI-02; si no, lleva a UI-02.
- Cancelar: si hay datos ingresados sin guardar, pide confirmación antes de
  descartarlos.
- En edición, ver el resumen de cambios (valor anterior y nuevo) antes de
  confirmar.

**Variante única ("No aplica"):** Cuando Silvia marca talle, género o color como
"No aplica", el producto se registra con una única variante (RN16, DEC-010).
El generador se reemplaza por la elección de un solo valor para cada atributo que sí
aplica. Si hace falta distinguir colores en un producto sin talle o sin género, se
registran productos distintos (por ejemplo, "Vincha rosa" y "Vincha celeste"). Un
producto con variante única activa no ofrece "Agregar variante"; si la variante se
cargó por error, se inactiva en UI-02 (CU-20) y se agrega la correcta.

**Generación rápida de variantes:**

- Los talles se ofrecen en el orden definido por la propietaria (RN43), no
  alfabético, y solo se ofrecen valores activos de catálogo (RF-CAT-21).
- Talles, colores y géneros admiten selección múltiple. El estampado es opcional y se
  elige uno para todo el lote, porque un mismo diseño lleva el mismo estampado en
  todos los talles; otro estampado se carga como otro lote.
- Antes de agregar, se informa cuántas variantes se generarán.
- Una combinación repetida dentro del producto no se agrega y se informa (CU-01 E3,
  RN18). En "Agregar variante" se omiten las combinaciones que ya existen, activas o
  inactivas, y se informa cuántas; si la existente está inactiva, se ofrece
  reactivarla (RF-CAT-28, RN47).
- Las variantes generadas quedan sin cantidad; la cantidad se asigna a continuación en
  UI-05 (CU-03), sin pedir motivo. Se mantiene separada de esta pantalla para que cada
  una resuelva una sola tarea: aquí se define qué variantes existen y allí cuántas hay.

**Alta rápida de valores de catálogo:** El selector de cada catálogo termina con
"Agregar valor", que abre el mismo panel que UI-07: el nombre y, si es un talle,
"Ubicar después de…", con el final propuesto por defecto. Se aplican las validaciones
de CU-16: nombre obligatorio, distinto de "No aplica" (RN49), único en su catálogo sin
distinguir mayúsculas y, si coincide con un valor desactivado, se ofrece reactivarlo.
El valor queda seleccionado al volver al formulario. El mantenimiento de los
catálogos (renombrar, ordenar, desactivar y reactivar) sigue en UI-07, según RNF-04.

**Información que se muestra:**

- Producto: código interno (solo lectura; en el alta, "Se genera al guardar"),
  nombre, marca, categoría, grupo, temporada, precio vigente y estado.
- Variante en la lista: talle, color, género y estampado. En las ya existentes,
  también cantidad y estado, con los mismos textos que UI-01 y UI-02.

**Formulario y criterios:**

- Campos obligatorios: nombre, categoría, temporada, precio y al menos una variante
  (CU-01 E1 y E4). Opcionales: marca, grupo y estampado.
- Precio: teclado numérico; debe ser un número mayor a cero (RN48, CU-01 E2,
  CU-18 E1).
- Marca: texto libre; mientras se escribe se sugieren las marcas ya usadas para
  evitar variantes de escritura que dispersen las búsquedas.
- En edición, el código interno y la categoría son solo lectura; si la categoría se
  cargó por error, se inactiva el producto y se registra otro (CU-18 E5).
- Cambiar la temporada la aplica a todas las variantes y la pantalla lo aclara
  (RF-STK-09). Cambiar el precio solo afecta a las ventas posteriores (RN14, RN45) y
  el resumen lo dice.
- Un valor de catálogo desactivado no se ofrece para elegir, pero si el producto ya
  lo tiene se muestra como valor actual con la marca "desactivado" y se puede guardar
  sin cambiarlo (RF-CAT-21).
- Si no se modificó ningún dato, informa que no hay cambios y no guarda (CU-18 E2).
- En un producto inactivo se pueden editar los datos, pero la sección de variantes
  queda en solo lectura, porque agregar variantes exige un producto activo
  (precondición de CU-03).
- Los errores se muestran junto al campo y explican qué corregir.

**Estados a representar:**

- Alta con formulario vacío y edición con datos cargados.
- Errores de validación por campo, variante repetida y falta de variantes.
- Producto con variante única, sin la opción "Agregar variante".
- Catálogo sin valores (por ejemplo, ninguna categoría cargada), con el aviso de que
  puede agregarse el primer valor desde el selector.
- Panel "Agregar valor" abierto, con sus errores.
- Guardando, con la confirmación desactivada para evitar envíos duplicados.
- Resumen de cambios antes de confirmar la edición.
- Confirmación al salir con datos sin guardar.
- Éxito del alta o del agregado de variantes: aviso con el código generado (en el
  alta) y las opciones "Asignar cantidades ahora" (UI-05) y "Ver producto" (UI-02).
  Si se elige la segunda, las variantes quedan "Sin cantidad asignada" hasta que se
  asignen.
- Éxito de la edición, que lleva a UI-02 con el aviso.
- Error de conexión: no se guarda nada parcial, se conservan los datos ingresados y
  se permite reintentar (CU-01 E6, CU-18 E7).
- Producto inactivo, con aviso visible y variantes en solo lectura.

**Prueba de recorrido para el wireframe:** Registrar el producto "Body manga larga",
categoría Body, grupo bebé nena, temporada invierno, con los talles 1 a 5 en rosa y
género nena, y contar los toques desde "Nuevo producto" hasta ver el producto
guardado. Repetir cargando las cinco variantes de a una para medir cuánto ahorra el
generador. Segunda prueba: registrar una vincha rosa sin talle ni género (variante
única). Tercera prueba: cambiar el precio de un producto existente y contar los
toques hasta confirmar.

**Accesibilidad:** Cada campo tiene etiqueta visible y un tamaño de texto de al menos
16 px. Los chips seleccionados se distinguen con un símbolo o texto, no solo con
color, y exponen su estado a lectores de pantalla. Los controles tienen zonas
táctiles cómodas y la barra fija no tapa el campo activo. Los errores nombran el
campo y la acción.

### UI-05 — Asignación, corrección y reposición de stock

**Historias de Usuario asociadas:** HU-03, HU-04

**Casos de uso asociados:** CU-03 (asignar), CU-04 (corregir o reponer)

**Wireframe:** Pendiente; guardar como `diagramas/wireframes/05-asignar-corregir-stock.png`.

**Navegación:** Viene de UI-03 (opción "Asignar cantidades ahora" tras guardar variantes
nuevas), de UI-02 (acciones "Asignar stock" y "Corregir o reponer stock" de una
variante) y de UI-08 (una prenda de la venta sin stock suficiente). Al confirmar o
cancelar vuelve a UI-02 del producto o, si vino de UI-08, a la venta en curso.

**Objetivo de la pantalla:** Permitir que Silvia registre cuántas unidades hay de cada
variante, tanto por primera vez como cuando la cantidad cambia (llegó mercadería o
hay una diferencia con lo que tiene en el local), con pocos toques y sin dejar de
registrar qué pasó.

**Modos de la pantalla:** Una sola pantalla con dos modos, porque comparten la
identificación de la variante y la validación de cantidades, pero tienen reglas
distintas.

| Modo | Se abre desde | Qué se puede hacer |
|------|---------------|--------------------|
| Asignar | UI-03, "Asignar cantidades ahora"; UI-02, "Asignar stock"; UI-08, "Asignar stock" | Ingresar la cantidad de varias variantes del producto que no tienen cantidad, sin motivo y sin historial (CU-03). Desde UI-08 muestra solo la variante elegida. |
| Corregir o reponer | UI-02, "Corregir o reponer stock"; UI-08, "Corregir stock" | Cambiar la cantidad de una sola variante que ya tiene cantidad, con motivo y resumen antes de confirmar (CU-04). |

**Patrones de diseño propuestos:**

- Encabezado compacto con el nombre y el código del producto, de solo lectura.
- Modo Asignar: lista de las variantes activas sin cantidad, ordenadas por talle como
  en UI-02, con un campo numérico por fila. Encima de la lista, un campo "Misma
  cantidad para todas" con el botón "Aplicar a todas", que se muestra cuando hay dos
  o más filas.
- Modo Corregir o reponer: variante identificada, cantidad actual destacada y tres
  chips para elegir cómo indicar el cambio: "Cantidad final", "Sumar" y "Restar".
  Un único campo numérico y, debajo, el resultado calculado ("Quedará en 8").
- Motivos como lista de opciones visibles, sin desplegable: son cinco y entran en
  pantalla.
- Panel inferior de resumen antes de confirmar una corrección.
- Barra inferior fija con la acción principal y "Cancelar", al alcance del pulgar.

**Justificación:** UI-03 define qué variantes existen y UI-05 cuántas hay de cada una;
separarlas evita una pantalla con un campo de cantidad por cada talle y color, que en
el celular obligaría a recorrer un formulario muy largo mientras se completan también
los datos del producto. Por eso el alta termina ofreciendo pasar directo a UI-05 con
un toque. Escribir una cantidad por variante es inevitable cuando difieren; el atajo
"Misma cantidad para todas" evita repetirla cuando son iguales y, como cada fila sigue
editable, no obliga a que lo sean. La reposición de mercadería de una variante
existente es esperable (HU-06 busca justamente qué conviene reponer) y se resuelve con
la misma corrección: sumar unidades
en lugar de calcular el total evita un error de cuenta, deja el movimiento en el
historial y no agrega un segundo mecanismo para modificar cantidades (DEC-011). Los
chips "Sumar" y "Restar" evitan escribir un signo, que el teclado numérico del
celular suele no tener. Mostrar el resultado calculado antes de confirmar cumple el
criterio global de resumen en correcciones (sección 2).

**Acciones principales e interacción:**

- Modo Asignar: ingresar la cantidad de cada variante, o aplicar una misma cantidad a
  todas y cambiar solo las que difieran; confirmar. Las filas que se dejen vacías
  siguen "Sin cantidad asignada" y se pueden completar más tarde. El cero es una
  cantidad válida (la variante queda "Agotado").
- "Aplicar a todas" completa todas las filas con el valor indicado, reemplazando lo
  que ya se hubiera escrito; después se puede cambiar cualquier fila.
- Modo Corregir o reponer: elegir "Cantidad final", "Sumar" o "Restar", ingresar el
  número, elegir el motivo, tocar "Revisar", comprobar el resumen y confirmar.
- Cancelar: si hay datos ingresados sin guardar, pide confirmación antes de
  descartarlos.
- Al confirmar, vuelve a UI-02 con un aviso de éxito y las cantidades actualizadas.

**Motivos de la corrección:** Una lista cerrada, de elección obligatoria y sin texto
libre (RN19, RF-STK-13).

| Motivo | Cuándo se usa |
|--------|---------------|
| Conteo físico | Al contar la mercadería, la cantidad real es distinta de la registrada. |
| Error de carga | La cantidad se ingresó mal. |
| Mercadería dañada o perdida | Se descartó, se rompió o no aparece. |
| Reposición de mercadería | Llegó mercadería de una variante que ya tenía cantidad. |
| Otro | Cualquier caso no previsto en los anteriores. |

En el modo "Sumar" se propone "Reposición de mercadería", que se puede cambiar. En
los demás casos no hay un motivo preseleccionado.

**Información que se muestra:**

- Producto: nombre y código interno (solo lectura).
- Variante: talle, color, género y estampado (si aplica).
- En Corregir o reponer: cantidad actual, el resultado calculado y, en el resumen,
  cantidad anterior, cantidad nueva, diferencia (por ejemplo, "+6") y motivo.

**Formulario y criterios:**

- Las cantidades son números enteros, sin decimales, con teclado numérico (CU-03 E1,
  CU-04 E1).
- Asignar: la cantidad debe ser mayor o igual a cero; no pide motivo ni se registra en
  el historial, porque no modifica un valor anterior (CU-03). Solo se guardan las filas
  con cantidad.
- Cantidad final: mayor o igual a cero.
- Sumar o restar: la cantidad ingresada es un entero positivo. El resultado no puede
  ser menor a cero; si lo es, el error indica la cantidad actual y no permite
  continuar (RF-STK-07, RF-STK-22, CU-04 E8).
- El motivo es obligatorio y el botón "Revisar" no avanza sin él (RN19, CU-04 E2).
- Si el resultado coincide con la cantidad actual (por ejemplo, se suman cero
  unidades), informa que no hay cambios y no guarda (CU-04 E3).
- Cada corrección confirmada queda en el historial con fecha, variante, cantidad
  anterior, cantidad nueva y motivo (RN20), consultable desde UI-06.
- Una variante inactiva no admite asignar ni corregir (RF-STK-21); UI-02 no ofrece
  esas acciones y, si la variante se inactivó mientras tanto, informa que debe
  reactivarse primero (CU-04 E7).
- Los errores se muestran junto a la fila o el campo y explican qué corregir.

**Estados a representar:**

- Asignar con todas las filas vacías y con el atajo "Misma cantidad para todas".
- Asignar con filas completas, filas vacías y una fila con error (decimal o negativo).
- Corregir o reponer en cada uno de los tres modos de ingreso, con el resultado
  calculado.
- Error por resultado negativo.
- Sin cambios: el resultado coincide con la cantidad actual.
- Panel de resumen antes de confirmar la corrección.
- Confirmación al salir con datos sin guardar.
- Guardando, con la confirmación desactivada para evitar envíos duplicados.
- Éxito: vuelve a UI-02 con el aviso.
- Error de conexión: no se guarda nada, se conservan los datos ingresados y se permite
  reintentar (CU-03 E5, CU-04 E6).
- Variante inactiva.

**Prueba de recorrido para el wireframe:** Primera prueba: después de registrar
"Body manga larga" con los talles 1 a 5 en rosa, asignar 3 unidades a cada talle con
"Misma cantidad para todas" y contar los toques desde "Asignar cantidades ahora";
repetir ingresando cinco cantidades distintas, para medir cuánto ahorra el atajo.
Segunda prueba: llegan 6 bodies talle 2 rosa que ya tenían 2 unidades; desde UI-02,
sumar 6 y contar los toques hasta ver 8 en el detalle. Tercera prueba: el sistema
indica 3 unidades pero al contar hay 1; corregir con la cantidad final y el motivo
"Conteo físico".

**Accesibilidad:** Cada campo de cantidad tiene una etiqueta visible con el talle y el
color de su variante, y un tamaño de texto de al menos 16 px. El resultado calculado
se muestra como texto y se anuncia a los lectores de pantalla cuando cambia. Los
chips de modo y los motivos indican la opción elegida con un símbolo o texto, no solo
con color. Los controles tienen zonas táctiles cómodas y la barra fija no tapa el
campo activo.

### UI-06 — Historial de correcciones

**Historias de Usuario asociadas:** HU-19

**Casos de uso asociados:** CU-19 (consultar el historial)

**Wireframe:** Pendiente; guardar como `diagramas/wireframes/06-historial-correcciones.png`.

**Navegación:** Viene de Administración (UI-14, "Historial de correcciones"), sin
filtros aplicados, y de UI-02 ("Ver historial" de una variante), filtrado por esa
variante. Al tocar un registro va al detalle del producto (UI-02); al volver desde ahí
se conservan los filtros y la posición de la lista. Al volver desde el historial
regresa a la pantalla de origen.

**Objetivo de la pantalla:** Permitir que Silvia vea qué cantidades cambió a mano,
cuándo y por qué, para explicar las diferencias entre lo registrado y la mercadería
del local.

**Patrones de diseño propuestos:**

- Lista de registros ordenada del más reciente al más antiguo, una tarjeta por
  corrección.
- Panel inferior de filtros, con los filtros aplicados visibles como chips, igual que
  en UI-01.
- Autocompletado para elegir el producto y, después, lista de sus variantes.
- Chips para el período y para los motivos.
- Una línea fija sobre la lista: "Incluye correcciones y reposiciones. No incluye
  ventas, anulaciones ni la primera asignación de stock".
- Botón "Ver más" al final de la lista.

**Justificación:** El historial se consulta poco y con dos preguntas distintas: qué
pasó con una prenda puntual y qué se cambió últimamente, por ejemplo después de un
conteo o antes de una compra. La primera se resuelve desde la variante, sin volver a
buscarla (RF-STK-19), y la segunda desde Administración, a la vista pero fuera de las
tareas diarias (DEC-013). Como las reposiciones también quedan registradas (DEC-011),
el filtro por motivo permite apartarlas y ver solo las diferencias. La pantalla aclara
qué incluye porque las ventas y las anulaciones cambian la cantidad sin generar un
registro, de modo que la cantidad nueva de una corrección puede no coincidir con la
anterior de la siguiente.

**Acciones principales e interacción:**

- Recorrer los registros y cargar más antiguos con "Ver más".
- Filtrar por producto o variante, por período y por motivo, combinando los criterios
  (RF-STK-18).
- Quitar un filtro tocando su chip, o limpiar todos. Al quitar la variante quedan las
  correcciones de todo el producto; al quitar el producto, las de todos.
- Tocar un registro para abrir su producto en UI-02.
- No hay acciones para modificar ni eliminar registros (RF-STK-20).

**Filtros:**

| Filtro | Opciones | Criterio |
|--------|----------|----------|
| Producto | Autocompletado por nombre o código interno. | Incluye los productos inactivos. |
| Variante | Variantes del producto elegido. | Solo se ofrece con un producto elegido; incluye las inactivas. |
| Período | "Todas", "Últimos 7 días", "Últimos 30 días" y "Elegir fechas". | Por defecto, "Todas". Con "Elegir fechas" se indican desde y hasta, ambas incluidas; para un solo día se repite la fecha. |
| Motivo | Conteo físico, Error de carga, Mercadería dañada o perdida, Reposición de mercadería y Otro. | Se puede elegir más de uno; sin ninguno elegido se muestran todos. |

**Información que se muestra:** En cada registro:

- Fecha y hora de la corrección.
- Producto: nombre y código interno.
- Variante: talle, color, género y estampado (los que apliquen).
- Cantidad anterior, cantidad nueva y diferencia (por ejemplo, "2 → 8 (+6)").
- Motivo.
- La palabra "Inactivo" o "Inactiva" cuando el producto o la variante lo están.

**Formulario y criterios:**

- La pantalla es de solo lectura; los únicos datos que se ingresan son los filtros.
- No exige ningún criterio: sin filtros muestra todo el historial.
- Se muestran los 20 registros más recientes y "Ver más" agrega los 20 siguientes. Los
  filtros se aplican sobre todo el historial, no solo sobre lo ya mostrado.
- En "Elegir fechas", la fecha "hasta" no puede ser anterior a la fecha "desde".
- El producto y la variante se muestran con sus datos actuales.
- Los registros de productos o variantes inactivos se muestran igual (CU-19 E3).

**Estados a representar:**

- Cargando.
- Historial completo, sin filtros.
- Historial filtrado por una variante, al venir de UI-02.
- Panel de filtros abierto, incluido el error de fechas.
- Todavía no hay correcciones registradas (CU-19 E1).
- Ninguna corrección cumple los filtros, con la opción de limpiarlos (CU-19 E2). Si se
  vino de una variante sin correcciones, lo dice y permite quitar el filtro.
- Cargando más registros y fin de la lista, sin "Ver más".
- Registro de un producto o una variante inactivos.
- Error de conexión con posibilidad de reintentar (CU-19 E4).

**Prueba de recorrido para el wireframe:** Primera prueba: desde el detalle de "Body
manga larga", averiguar por qué la variante talle 2 rosa tiene 8 unidades y contar los
toques hasta leer el motivo. Segunda prueba: desde Administración, ver las diferencias
de los últimos 30 días sin las reposiciones y contar los toques.

**Accesibilidad:** La diferencia lleva signo y texto, sin depender del color, y el
cambio se lee a los lectores de pantalla como "de 2 a 8". Los chips seleccionados se
distinguen con un símbolo o texto. Los registros, los chips y "Ver más" tienen zonas
táctiles cómodas.

### UI-07 — Administración de catálogos

**Historias de Usuario asociadas:** HU-16, HU-17

**Casos de uso asociados:** CU-16 (consultar y agregar valores), CU-17 (renombrar,
ubicar, desactivar o reactivar un valor)

**Wireframe:** Pendiente; guardar como `diagramas/wireframes/07-catalogos.png`.

**Navegación:** Viene de Administración (UI-14, "Catálogos"). Primero muestra la lista
de catálogos; al tocar uno, sus valores. Volver desde los valores regresa a la lista de
catálogos, y desde ahí a UI-14. Las acciones sobre un valor se resuelven en paneles
dentro de la pantalla, sin ir a otras.

**Objetivo de la pantalla:** Permitir que Silvia mantenga en orden las opciones que usa
al cargar productos (corregir un nombre, ubicar un talle, retirar un valor que ya no
usa) sin alterar los productos ni las ventas registrados.

**Niveles de la pantalla:**

| Nivel | Qué muestra | Qué se puede hacer |
|-------|-------------|--------------------|
| Catálogos | Los siete catálogos, cada uno con la cantidad de valores activos. | Elegir un catálogo. |
| Valores | Los valores del catálogo elegido: primero los activos y, al final, la sección "Desactivados". | Agregar un valor y tocar uno para ver sus acciones. |

**Patrones de diseño propuestos:**

- Lista simple de catálogos, en el orden de RF-CAT-15.
- Lista de valores con los activos arriba y, debajo, una sección titulada
  "Desactivados", con la palabra "Desactivado" en cada valor.
- Botón "Agregar valor" en una barra inferior fija, al alcance del pulgar.
- Panel inferior de acciones al tocar un valor, igual que el menú por variante de UI-02.
- Para los talles, el control "Ubicar después de…": un panel con los talles activos en
  orden, más la opción "Al principio". Debajo se lee dónde quedará ("Quedará entre
  3 años y 4").
- Panel inferior de resumen antes de confirmar un cambio de nombre o una
  desactivación.

**Justificación:** El mantenimiento de catálogos es poco frecuente (CU-17) y el alta de
un valor nuevo también puede hacerse sin salir de UI-03 (DEC-010), por lo que esta
pantalla se optimiza para la claridad. Separar catálogos y valores en dos niveles evita
mostrar siete listas a la vez en el celular. Repetir el menú de acciones de UI-02 usa un
patrón que Silvia ya conoce. Los desactivados quedan al final para que la lista muestre
primero las opciones vigentes, sin ocultarlos, porque desde ahí se reactivan (CU-16,
paso 2).

Los talles mezclan meses, años y números (RN03), y ni el orden alfabético ni el numérico
los ordenan bien: el alfabético pone "10" antes que "4" y "3 meses" después de "3 años";
el numérico pone "1 año" antes que "3 meses". Por eso conservan un orden definido por la
propietaria (RN43). "Ubicar después de…" ubica un talle con dos toques; con flechas,
haría falta un toque por posición, y arrastrar depende de un gesto incómodo en el
celular. El mismo control sirve para el alta y para mover un talle mal ubicado
(DEC-014).

Solo piden confirmación los cambios que se propagan o retiran opciones: un nombre nuevo
se ve en todos los productos y ventas que usan el valor (HU-17), y desactivar lo quita
de UI-03. Reactivar o mover un talle se deshace con un toque, por lo que se aplica
directo. El resumen indica cuántos productos usan el valor, para dimensionar el efecto
antes de confirmar.

**Acciones principales e interacción:**

- Elegir un catálogo y recorrer sus valores.
- "Agregar valor": abre un panel con el nombre y, en los talles, "Ubicar después de…",
  con el final propuesto por defecto (CU-16). Es el mismo panel que se abre desde UI-03.
- Tocar un valor activo: "Cambiar nombre", "Cambiar posición" (solo talles) y
  "Desactivar".
- Tocar un valor desactivado: "Cambiar nombre" y "Reactivar".
- "Cambiar nombre": muestra el nombre actual para editarlo; "Revisar" abre el resumen
  y se confirma.
- "Desactivar": abre el resumen y se confirma.
- "Cambiar posición": abre "Ubicar después de…"; al elegir, se aplica y se informa.
- "Reactivar": se aplica al tocar y se informa.
- Cancelar un panel lo cierra sin cambios (CU-16 E5, CU-17 E6).
- No hay acción para eliminar un valor, esté o no en uso (RN41, CU-17 E5).

**Catálogos:**

| Catálogo | Qué agrupa | Orden de los valores |
|----------|------------|----------------------|
| Categorías | Tipo de producto: body, remera, pantalón. | Alfabético. |
| Grupos | Clasificación comercial: bebé nena, teen. | Alfabético. |
| Talles | Meses, años y números. | Definido por la propietaria (RN43). |
| Géneros | Nena, varón, neutro. | Alfabético. |
| Colores | — | Alfabético. |
| Temporadas | Verano, invierno, todo el año. | Alfabético. |
| Estampados | — | Alfabético. |

"No aplica" no figura en ningún catálogo: talle, género y color lo admiten siempre
(RN16, RN49).

**Información que se muestra:**

- Catálogos: nombre y cantidad de valores activos.
- Valores: nombre y, en los desactivados, la palabra "Desactivado".
- Resumen de un cambio de nombre: "Rosa → Rosa chicle. El nombre cambia en los 12
  productos que lo usan y en sus ventas."
- Resumen de una desactivación: "Rosa deja de ofrecerse al cargar productos. Los 12
  productos que lo usan lo conservan y en Buscar se puede seguir filtrando por él."
- Si ningún producto usa el valor, el resumen lo dice. La cuenta incluye los productos
  inactivos.

**Formulario y criterios:**

- El nombre es obligatorio (CU-16 E1, CU-17 E1).
- El nombre no puede ser "No aplica", sin distinguir mayúsculas (RN49).
- El nombre es único en su catálogo sin distinguir mayúsculas, comparando con los
  valores activos y los desactivados (RN42). Al agregar, si coincide con un valor
  desactivado, se ofrece reactivarlo (CU-16 E3); al renombrar, se informa la
  coincidencia y no se guarda (CU-17 E2).
- Se puede renombrar un valor cambiando solo sus mayúsculas ("rosa" → "Rosa"): no
  cuenta como repetido de sí mismo.
- Si el nombre no cambió, informa que no hay cambios y no guarda.
- Un talle nuevo va al final si no se elige otra ubicación. "Ubicar después de…" ofrece
  los talles activos. Un talle desactivado conserva su posición y vuelve a ella al
  reactivarlo.
- Se puede desactivar un valor en uso: deja de ofrecerse en UI-03, los productos y
  ventas lo conservan y el filtro de UI-01 lo sigue ofreciendo (RF-CAT-21, CU-17 E3).
  Al reactivarlo vuelve a ofrecerse (CU-17 E4).
- Los errores se muestran junto al campo y explican qué corregir.

**Estados a representar:**

- Cargando.
- Lista de catálogos.
- Catálogo con valores activos y desactivados.
- Catálogo sin valores, con la invitación a agregar el primero (CU-16 E4).
- Panel "Agregar valor", con los errores de nombre vacío, repetido y "No aplica", y la
  coincidencia con un valor desactivado que ofrece reactivarlo.
- Panel de acciones de un valor activo, de un talle activo y de un valor desactivado.
- Panel "Ubicar después de…", con la posición resultante.
- Resumen de un cambio de nombre y de una desactivación, con productos que usan el
  valor y sin ellos.
- Guardando, con la confirmación desactivada para evitar envíos duplicados.
- Éxito: aviso y lista actualizada (CU-17, paso 6).
- Error de conexión: no se guarda nada, se conserva lo ingresado y se permite
  reintentar (CU-16 E6, CU-17 E7).

**Prueba de recorrido para el wireframe:** Primera prueba: agregar el talle "Recién
nacido", que faltaba, y ubicarlo al principio; contar los toques desde Administración.
Segunda prueba: corregir el color "Fuxia" a "Fucsia" y contar los toques hasta ver el
resumen. Tercera prueba: desactivar un estampado que ya no se trae y comprobar que no
aparece en UI-03 pero sí en los filtros de UI-01.

**Accesibilidad:** La palabra "Desactivado" y el título de la sección identifican los
valores desactivados, sin depender del color. "Desactivar" se diferencia de las demás
acciones y pide confirmación. Ninguna acción depende de arrastrar ni de mantener
presionado. La posición resultante de un talle se muestra como texto y se anuncia a los
lectores de pantalla. Valores, acciones y botones tienen zonas táctiles cómodas.

### UI-08 — Nueva venta

**Historias de Usuario asociadas:** HU-07, HU-09

**Casos de uso asociados:** CU-07 (venta cobrada), CU-09 (venta fiada)

**Wireframe:** Pendiente; guardar como `diagramas/wireframes/08-nueva-venta.png`.

**Navegación:** Se abre solo desde Ventas, con el botón "Nueva venta" del listado
(UI-09); no hay acceso desde Buscar. Si una prenda no tiene stock suficiente, va a
UI-05 y vuelve a la venta en curso sin perder lo cargado. Al registrar la venta
muestra un aviso con dos opciones: "Ver venta" (detalle en UI-09) y "Nueva venta". Al
cancelar vuelve al listado de ventas.

**Objetivo de la pantalla:** Permitir que Silvia registre una venta mientras la clienta
está presente, con el total a la vista, y que el stock se descuente sin pasos
adicionales, tanto si cobra en el momento como si la venta queda fiada.

**Pasos de la pantalla:** Una sola pantalla con dos pasos, porque la venta cobrada y la
fiada comparten la carga de productos y solo difieren en cómo se paga.

| Paso | Qué muestra | Qué se puede hacer |
|------|-------------|--------------------|
| 1. Productos | Los ítems de la venta, el subtotal, el descuento y el total. | Agregar y quitar ítems, cambiar cantidades y precios, y aplicar un descuento. |
| 2. Pago | El total y la elección entre "Cobrada" y "Fiado". | En una venta cobrada, elegir los medios de pago y sus importes; en una fiada, elegir o registrar el Cliente. Registrar la venta. |

**Patrones de diseño propuestos:**

- Indicador de paso visible ("Paso 1 de 2: Productos").
- Botón "Agregar producto" que abre un panel inferior con un buscador con
  autocompletado por nombre o código interno. Al elegir un producto se ven sus
  variantes, cada una con su cantidad disponible.
- Control de cantidad con "+" y "−" y teclado numérico.
- Lista de ítems en tarjetas, cada una con su subtotal.
- Barra inferior fija con el total y la acción del paso ("Continuar" o "Registrar
  venta"), al alcance del pulgar.
- Chips para elegir entre "Cobrada" y "Fiado", para los medios de pago y para indicar
  si la transferencia se acreditó.
- Autocompletado para buscar el Cliente y panel inferior para registrar uno nuevo.

**Justificación:** Según el relevamiento (sección 3), Silvia registra la venta al final,
cuando la clienta ya eligió la prenda y se acordó el pago, y hoy calcula el monto con
calculadora cuando hay más de un producto. Por eso la pantalla muestra el total en todo
momento y se abre desde Ventas, donde se registran y se consultan las ventas, y no
desde Buscar, cuyo objetivo es responder consultas. Separar productos y pago en dos
pasos sigue el orden real de la venta: primero se arma el total y después la clienta
elige cómo paga. El paso 2 ya muestra el total, por lo que no se agrega un resumen aparte
antes de confirmar.

El buscador propio de la venta evita salir a Buscar y volver: solo se necesita encontrar
la prenda que la clienta tiene en la mano. Como al principio no habrá conteos periódicos
(relevamiento, sección 5), puede pasar que una prenda esté en el local y el sistema la
muestre agotada. RF-STK-16 impide venderla, así que la venta ofrece corregir el stock
sin perder lo cargado mientras la clienta espera (DEC-015).

En los medios de pago, el importe se completa solo cuando hay uno y, cuando hay dos o
más, el último se completa con lo que falta, porque lo habitual es un solo medio y la
mayoría de las ventas se cobran por transferencia (relevamiento, sección 4). La
transferencia se propone como "Acreditada" porque Silvia normalmente espera la
acreditación antes de entregar; la entrega sin acreditar es una excepción con clientas
de confianza. "Cobrada" se propone por defecto porque el fiado es poco frecuente.

**Acciones principales e interacción:**

- Paso 1:
  - "Agregar producto": buscar, elegir el producto y luego la variante. Un producto con
    variante única pasa directo a la cantidad.
  - Indicar la cantidad, que empieza en 1, y agregar el ítem.
  - Si se agrega una variante que ya está en la venta, la cantidad se suma a ese ítem en
    lugar de crear otro.
  - Tocar un ítem para cambiar su cantidad, cambiar su precio o quitarlo.
  - Cambiar el precio: se escribe el precio por unidad; "Volver al precio vigente"
    deshace el cambio.
  - Escribir un descuento en porcentaje, opcional.
  - "Continuar": pasa al paso 2.
- Paso 2:
  - Elegir "Cobrada" o "Fiado".
  - Cobrada: elegir uno o más medios de pago entre Efectivo, Transferencia y Débito, e
    indicar los importes cuando hay más de uno. Con transferencia, indicar si está
    "Acreditada" o "Pendiente".
  - Fiado: buscar al Cliente por nombre, apellido o teléfono y elegirlo, o "Registrar
    cliente" si no existe. "Cambiar" permite elegir a otra persona.
  - "Volver a productos" regresa al paso 1 sin perder nada.
  - "Registrar venta": guarda la venta y descuenta el stock.
- Desde una variante sin stock suficiente: "Corregir stock", o "Asignar stock" si no tiene
  cantidad asignada, abre UI-05 para esa variante. Al volver, la venta sigue como estaba
  y la variante muestra su cantidad nueva.
- Cancelar, o tocar otra sección de la navegación inferior: si hay ítems cargados, pide
  confirmación antes de descartar la venta.

**Información que se muestra:**

- Producto en el buscador: nombre, código interno y precio vigente.
- Variante en el buscador: talle, color, género y estampado (los que apliquen) y su
  cantidad, con los mismos textos que UI-01 y UI-02: "Quedan N", "Agotado" y "Sin
  cantidad asignada".
- Ítem de la venta: nombre del producto, variante, cantidad, precio por unidad y
  subtotal. Si el precio se cambió: "Precio modificado (vigente $X)".
- Totales: subtotal, descuento con su porcentaje y su importe ("Descuento 10 %: −$850")
  y total final.
- Medios de pago: importe de cada medio y, mientras no coincidan con el total, cuánto
  falta o sobra ("Faltan $500").
- Transferencia pendiente: "La venta quedará Pendiente de confirmación hasta que la
  confirmes desde Ventas."
- Cliente elegido: nombre, apellido, teléfono, saldo pendiente actual y saldo después
  de esta venta.
- Fiado: "Si paga una parte ahora, registrá el pago desde Fiados después de guardar la
  venta."

**Formulario y criterios:**

- Solo se ofrecen productos y variantes activos (RF-VTA-22, RF-VTA-23). Las variantes
  agotadas o sin cantidad asignada se muestran deshabilitadas, con el texto de su estado
  y la acción para corregir o asignar el stock.
- Cantidad: número entero, de 1 hasta la cantidad disponible. Si se pide más, se informa
  la cantidad disponible y se ofrece "Corregir stock" (RF-STK-16, CU-07 E1).
- Precio aplicado: número mayor a cero (RN50, CU-07 E3). Cambiarlo no modifica el precio
  vigente del producto (RN24).
- Descuento: opcional; si se indica, es un porcentaje mayor a 0 y menor a 100. Su
  importe se redondea al peso entero (RN51, CU-07 E4).
- El paso 1 exige al menos un ítem para continuar (CU-07 E2).
- Venta cobrada: al menos un medio de pago, y los importes, cada uno mayor a cero,
  suman exactamente el total. No se calcula vuelto (RN52, CU-07 E5). Con un solo medio,
  su importe es el total y no se escribe; con dos o más, se escriben todos menos el
  último, que se completa con lo que falta.
- Transferencia: se propone "Acreditada". Si se marca "Pendiente", toda la venta queda
  "Pendiente de confirmación", aunque tenga otros medios (CU-07 E6, RN27).
- Venta fiada: exige un Cliente (CU-09 E4). El total completo queda pendiente en su
  cuenta corriente; un pago en el momento se registra después, desde Fiados (DEC-015).
  Puede tener saldo pendiente (RN29).
- Registrar cliente: nombre, apellido y teléfono, los tres obligatorios (RN07, CU-09 E2).
  El teléfono lleva 10 dígitos, con el código de área sin 0 y el número sin 15 (por
  ejemplo, "3764 123456"); al comparar se ignoran espacios y guiones (RN53). Si ya
  pertenece a un Cliente, se informa y se ofrece elegirlo (RN09, CU-09 E3). El Cliente
  nuevo se guarda junto con la venta: si se cancela, no queda registrado.
- La fecha es la actual y no se puede cambiar (RN25).
- Al registrar, el sistema vuelve a validar el stock. Si cambió, indica el ítem y la
  cantidad disponible y no guarda la venta.
- Los errores se muestran junto al ítem o el campo y explican qué corregir.

**Estados a representar:**

- Paso 1 sin ítems.
- Buscador abierto, con variantes disponibles, agotadas y sin cantidad asignada.
- Paso 1 con ítems, con un precio modificado y con descuento.
- Cantidad mayor a la disponible, con la opción "Corregir stock".
- Errores de precio y de descuento.
- Paso 2, cobrada, con un medio de pago y con dos medios cuyos importes todavía no
  coinciden con el total.
- Transferencia pendiente, con el aviso de su efecto.
- Paso 2, fiado, con la búsqueda del Cliente, sin coincidencias y con un Cliente elegido
  y su saldo.
- Panel "Registrar cliente", con los errores de datos faltantes, teléfono inválido y
  teléfono ya registrado.
- Regreso desde UI-05 con la venta en curso.
- Confirmación al salir con ítems cargados.
- Guardando, con la confirmación desactivada para evitar envíos duplicados.
- Stock insuficiente detectado al registrar.
- Éxito de una venta cobrada y de una venta fiada, esta última con el saldo actualizado
  del Cliente.
- Error de conexión: no se guarda nada, no se descuenta stock, se conservan los datos
  ingresados y se permite reintentar (CU-07 E8, CU-09 E8).

**Prueba de recorrido para el wireframe:** Primera prueba: una clienta lleva un body
talle 2 rosa y paga por transferencia, ya acreditada; contar los toques desde Ventas
hasta ver "Venta registrada". Segunda prueba: dos remeras y un pantalón con un 10 % de
descuento, pagados una parte en efectivo y el resto por transferencia. Tercera prueba:
una venta fiada a una clienta que todavía no está registrada. Cuarta prueba: la clienta
elige una prenda que el sistema muestra agotada; corregir el stock y terminar la venta
sin volver a cargarla.

**Accesibilidad:** El estado de cada variante y de la transferencia se indica con texto y
no solo con color. El total, la diferencia de los importes y el saldo del Cliente se
muestran como texto y se anuncian a los lectores de pantalla cuando cambian. Los chips
indican la opción elegida con un símbolo o texto. Cada campo tiene una etiqueta visible y
un tamaño de texto de al menos 16 px. Los botones "+" y "−" y "Quitar" tienen un nombre
accesible que incluye el producto. Los controles tienen zonas táctiles cómodas y la
barra fija no tapa el campo activo.

### UI-09 — Listado y detalle de ventas

**Historias de Usuario asociadas:** HU-15

**Casos de uso asociados:** CU-15 (consultar el listado y el detalle de ventas)

**Wireframes:** Pendientes; guardar como `diagramas/wireframes/09-listado-ventas.png` y
`diagramas/wireframes/09-detalle-venta.png`.

**Navegación:** El listado es el destino "Ventas" de la navegación inferior. Desde él, el
botón "Nueva venta" abre UI-08 y tocar una venta abre su detalle. El detalle también se
abre desde UI-08 con "Ver venta". Desde el detalle, "Confirmar transferencia" y "Anular
venta" abren UI-10, y "Ver cuenta corriente" abre UI-11. Al volver del detalle al listado
se conservan los filtros y la posición; al volver de UI-10 después de confirmar o anular,
el detalle aparece actualizado y con un aviso. Si se llegó desde UI-08, volver lleva al
listado, que muestra la venta nueva arriba.

**Objetivo de la pantalla:** Permitir que Silvia revise lo que vendió, encuentre la venta
sobre la que necesita actuar y vea cómo está: si falta confirmar una transferencia, si
quedó fiada o si fue anulada.

**Patrones de diseño propuestos:**

- Listado: una tarjeta por venta, de la más reciente a la más antigua.
- Botón "Nueva venta" visible al abrir la pantalla y al alcance del pulgar.
- Panel inferior de filtros, con los filtros aplicados visibles como chips, igual que en
  UI-01 y UI-06.
- Chips para el período, el estado y el medio de pago.
- Etiqueta de estado con texto en cada tarjeta.
- Botón "Ver más" al final de la lista.
- Detalle: pantalla completa, con secciones (estado y fecha, productos, totales, pago o
  Cliente) y una zona de acciones fija en la parte inferior.

**Justificación:** Hoy las ventas se anotan en un cuaderno (relevamiento, sección 3). El
listado lo reemplaza para la revisión, y por eso la pantalla se resuelve para dos
momentos: revisar lo vendido, y localizar una venta para confirmarla o anularla. Para el
segundo no hay filtros por producto ni por Cliente, porque RF-VTA-20 no los pide y las
ventas de un Cliente ya están en su cuenta corriente (UI-11). En su lugar, cada tarjeta
resume los productos, y en las fiadas muestra el nombre del Cliente. Silvia reconoce la
venta ("el body rosa") sin abrirla. El filtro "Hoy" responde a la revisión del día, la más
habitual. Para ordenar las ventas de un mismo día y mostrar "Hoy 18:42", la venta registra
también la hora (DEC-016).

El cuaderno anota las ventas fiadas aparte y solo las suma cuando se cobran. Por eso el
estado de una venta es siempre un solo texto (RN54) y "Fiada pagada" nombra lo que RN32 llama
venta cancelada, para no confundirla con una venta anulada. El listado no muestra totales
de ventas: ningún requisito los pide y no hay una definición de qué período suman
(DEC-016).

**Estados de una venta (RN54):**

| Estado | Cuándo | Acciones en el detalle |
|--------|--------|------------------------|
| Cobrada | Venta cobrada por completo, o con la transferencia ya confirmada. | "Anular venta" (CU-13). |
| Pendiente de confirmación | Tiene una transferencia sin acreditar (RN27, RN40). | "Confirmar transferencia" (CU-08) y "Anular venta" (CU-13). |
| Fiada | Venta fiada con importe pendiente. | "Anular venta": CU-13 si no tiene pagos aplicados, CU-14 si los tiene. |
| Fiada pagada | Venta fiada cuyos pagos aplicados alcanzan su importe (RN32). | "Anular venta" (CU-14, porque tiene pagos). |
| Anulada | Fue anulada (RN35). | Ninguna (CU-15 E3). |

**Acciones principales e interacción:**

- Listado:
  - Recorrer las ventas y cargar más antiguas con "Ver más".
  - Filtrar por período, estado y medio de pago, combinando los criterios (RF-VTA-20).
  - Quitar un filtro tocando su chip, o limpiar todos.
  - Tocar una venta para abrir su detalle.
  - "Nueva venta": abre UI-08.
- Detalle:
  - Revisar la venta; la pantalla no modifica datos.
  - "Confirmar transferencia": solo en una venta pendiente de confirmación.
  - "Anular venta": en toda venta no anulada. Está separada de "Confirmar transferencia" y
    tiene un estilo menos destacado, porque cambia el stock y la cuenta corriente; la
    confirmación se pide en UI-10.
  - "Ver cuenta corriente": solo en una venta fiada, abre UI-11 para ese Cliente.
  - Volver al listado.

**Filtros:**

| Filtro | Opciones | Criterio |
|--------|----------|----------|
| Período | "Todas", "Hoy", "Últimos 7 días", "Últimos 30 días" y "Elegir fechas". | Por defecto, "Todas". Con "Elegir fechas" se indican desde y hasta, ambas incluidas; para un solo día se repite la fecha. |
| Estado | Cobrada, Pendiente de confirmación, Fiada y Anulada. | Se puede elegir más de uno; sin ninguno elegido se muestran todos. "Fiada" incluye las ventas "Fiada pagada". |
| Medio de pago | Efectivo, Transferencia y Débito. | Se puede elegir más de uno; muestra las ventas que usan al menos uno de los elegidos. Una venta fiada no tiene medios de pago, así que no aparece. |

Las opciones de un mismo filtro se suman y los filtros entre sí se combinan: una venta debe
cumplir todos. No se deshabilitan combinaciones; las que no dan resultados llevan al
estado "sin coincidencias".

**Información que se muestra:**

- En cada tarjeta del listado:
  - Fecha y hora de registro: "Hoy 18:42", "Ayer 11:05" o la fecha completa y la hora.
  - Resumen de los productos: el primero con su variante y, si hay más, "y N más".
  - Total.
  - Medios de pago ("Transferencia", "Efectivo y Débito") o "Fiado" si es una venta
    fiada.
  - Estado, con el texto de RN54. En una "Fiada" se agrega lo que falta: "Fiada · Falta
    $X".
  - En una venta fiada, nombre y apellido del Cliente.
  - En una venta anulada, la tarjeta se atenúa y lleva el texto "Anulada".
- En el detalle:
  - Estado, y fecha y hora de registro.
  - Venta anulada: motivo y fecha de anulación.
  - Productos: nombre, variante, cantidad, precio aplicado por unidad y subtotal de cada
    ítem. Un producto o una variante inactivos llevan la palabra "Inactivo" o "Inactiva".
  - Totales: subtotal, descuento con su porcentaje y su importe ("Descuento 10 %: −$850")
    y total.
  - Venta cobrada o pendiente: el importe de cada medio de pago y, en las transferencias,
    si están "Acreditada" o "Pendiente".
  - Venta fiada: nombre, apellido y teléfono del Cliente; "Pagado $X de $Y" y "Falta $Z",
    según los pagos aplicados (RN30).
  - Venta fiada anulada con pagos: un aviso de que se registró un ajuste en la cuenta
    corriente (RN39).

**Formulario y criterios:**

- La pantalla es de solo lectura; los únicos datos que se ingresan son los filtros.
- No exige ningún criterio: sin filtros muestra todas las ventas, incluidas las anuladas.
- Se muestran las 20 ventas más recientes y "Ver más" agrega las 20 siguientes. Los
  filtros se aplican sobre todas las ventas, no solo sobre lo ya mostrado.
- El orden es por fecha y hora de registro, de la más reciente a la más antigua (RF-VTA-18).
- En "Elegir fechas", la fecha "hasta" no puede ser anterior a la fecha "desde".
- Los precios, el descuento y el total son los de la venta (RF-VTA-05, RN24); no cambian
  si luego se modifica el precio vigente del producto.
- Los datos del producto, de la variante y del Cliente son los actuales (RN10).
- Las acciones se ofrecen según el estado de la tabla anterior; en una venta anulada no
  se ofrece ninguna (CU-15 E3) y en una cobrada no se ofrece confirmar (CU-15 E4).

**Estados a representar:**

- Cargando.
- Listado sin filtros, con una tarjeta de cada estado: cobrada, pendiente de confirmación,
  fiada con saldo, fiada pagada y anulada.
- Listado con filtros aplicados, con sus chips.
- Panel de filtros abierto, incluido el error de fechas.
- Todavía no hay ventas registradas, con la invitación a "Nueva venta" (CU-15 E1).
- Ninguna venta cumple los filtros, con la opción de limpiarlos (CU-15 E2).
- Cargando más ventas y fin de la lista, sin "Ver más".
- Detalle de una venta cobrada, con un medio de pago y con dos medios.
- Detalle de una venta pendiente de confirmación, con "Confirmar transferencia".
- Detalle de una venta con descuento y con un producto inactivo.
- Detalle de una venta fiada con pagos parciales, con "Ver cuenta corriente", y de una
  fiada pagada.
- Detalle de una venta anulada, sin acciones, y de una fiada anulada con ajuste.
- Detalle al volver de UI-10, con el aviso de éxito, y al llegar desde UI-08.
- Error de conexión con posibilidad de reintentar, en el listado y en el detalle (CU-15 E5).

**Prueba de recorrido para el wireframe:** Primera prueba: confirmar la transferencia que
quedó pendiente ayer; contar los toques desde Ventas hasta ver "Confirmar transferencia".
Segunda prueba: anular una venta de la semana pasada, de la que solo se recuerda "un body
rosa"; contar los toques hasta "Anular venta". Tercera prueba: ver cuánto falta pagar de
una venta fiada y llegar a la cuenta corriente de ese Cliente. Cuarta prueba: después de
registrar una venta en UI-08, tocar "Ver venta" y volver al listado, que muestra esa
venta arriba.

**Accesibilidad:** Los cinco estados se indican con texto en la tarjeta y en el detalle, y
las ventas anuladas no dependen de verse atenuadas. Los importes que faltan, el total y el
resultado de los filtros se muestran como texto y se anuncian a los lectores de pantalla
cuando cambian. Los chips seleccionados se distinguen con un símbolo o texto. Cada
tarjeta tiene un nombre accesible que resume fecha, total y estado. Las tarjetas, los
chips, "Ver más" y los botones de acción tienen zonas táctiles cómodas, y la zona de
acciones fija no tapa el contenido del detalle.

### Fichas pendientes

Continuar con el resto del inventario de la sección 4 (UI-10 a UI-13). UI-04 no lleva ficha porque la carga inicial no es una pantalla; se
especifica en [11-carga-inicial.md](./11-carga-inicial.md). La pantalla UI-14 (menú de
Administración) no tiene ficha propia por ahora: solo da acceso a UI-03, UI-06 y UI-07.