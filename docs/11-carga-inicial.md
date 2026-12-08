# Carga inicial de stock

## 1. Propósito

Este documento especifica cómo se incorpora el inventario existente antes de
empezar a usar el sistema: el formato de la planilla, las validaciones y los pasos.
Corresponde a HU-02, CU-02, RF-STK-10, RF-STK-11, RN21 y DEC-012.

La carga inicial **no es una pantalla de la aplicación**. La hace una sola vez la
persona responsable de la implementación, desde la planilla de Google Sheets, con un
menú de Apps Script. La mercadería que llegue después la registra la propietaria
desde la aplicación (UI-03 y UI-05).

## 2. Estructura de la planilla

La carga usa dos pestañas de preparación, separadas de las hojas donde el sistema
guarda los datos. Esas hojas no se editan a mano: solo las escribe el sistema.

### 2.1. Pestaña "Listas"

Una columna por catálogo, con un valor por celda:

| Columna | Observaciones |
|---------|---------------|
| Categorías | Tipo de producto: body, remera, pantalón, medias. |
| Grupos | Clasificación comercial: bebé nena, bebé varón, teen, entre otros. |
| Temporadas | Incluir un valor para lo que se vende siempre (por ejemplo, "Todo el año"), porque la temporada es obligatoria. |
| Talles | El orden de arriba hacia abajo es el orden en que se muestran (RN43). |
| Géneros | Nena, varón, neutro. |
| Colores | — |
| Estampados | Solo los que se usen. |

Dentro de una columna no se repiten nombres, sin distinguir mayúsculas. "No aplica"
no hace falta agregarlo: talle, género y color lo admiten siempre.

### 2.2. Pestaña "Carga inicial"

**Cada fila es una variante** (una combinación de talle, género, color y estampado)
con su cantidad. Los datos del producto se repiten en todas sus filas.

| Columna | Obligatoria | Qué admite |
|---------|-------------|------------|
| Nombre | Sí | Texto. |
| Marca | No | Texto libre; escribirla siempre igual. |
| Categoría | Sí | Un valor de "Listas". |
| Grupo | No | Un valor de "Listas". |
| Temporada | Sí | Un valor de "Listas". |
| Precio | Sí | Número mayor a cero (RN48). |
| Talle | Sí | Un valor de "Listas" o "No aplica". |
| Género | Sí | Un valor de "Listas" o "No aplica". |
| Color | Sí | Un valor de "Listas" o "No aplica". |
| Estampado | No | Un valor de "Listas". |
| Cantidad | Sí | Número entero mayor o igual a cero. |

Las columnas con valores de "Listas" ofrecen una lista desplegable. El menú vuelve a
validarlas, porque al pegar datos se puede evitar el desplegable.

El código interno no se completa: lo genera el sistema (RF-CAT-03).

## 3. Cómo se forman los productos

Las filas con el mismo **nombre, marca y categoría** son un solo producto. La
comparación no distingue mayúsculas ni espacios sobrantes.

| Nombre | Categoría | Precio | Talle | Género | Color | Cantidad |
|--------|-----------|--------|-------|--------|-------|----------|
| Body manga larga | Body | 8000 | 1 | Nena | Rosa | 3 |
| Body manga larga | Body | 8000 | 2 | Nena | Rosa | 2 |
| Body manga larga | Body | 8000 | 2 | Nena | Blanco | 1 |
| Remera lisa | Remera | 6000 | 4 | Varón | Azul | 5 |

El ejemplo (con precios ficticios y sin las columnas Marca, Grupo, Temporada y
Estampado) produce dos productos: el body con tres variantes y la remera con una.

- Las filas de un mismo producto deben tener el mismo precio, grupo y temporada
  (RN13, RN15). Si son prendas distintas, se les ponen nombres distintos.
- Una combinación de talle, género, color y estampado no se repite dentro de un
  producto (RN18).
- Un producto con "No aplica" en talle, género o color ocupa una sola fila (RN16,
  DEC-010). Una vincha rosa y una celeste sin talle son dos productos.

## 4. Validaciones

La validación revisa toda la planilla antes de incorporar algo. **Si hay un solo
error, no se importa nada** (RN21, RF-STK-11). Los errores se listan en una pestaña
"Errores", con la pestaña de origen, el número de fila y el motivo.

- Falta una pestaña o una columna, o cambió su nombre.
- La pestaña "Carga inicial" está vacía.
- Falta un dato obligatorio.
- Un valor no figura en "Listas", o una lista tiene nombres repetidos.
- El precio no es un número mayor a cero.
- La cantidad es negativa, decimal o no numérica.
- Las filas de un producto difieren en precio, grupo o temporada.
- Hay una variante repetida, o un producto con "No aplica" tiene más de una fila.
- El sistema ya tiene productos registrados.

## 5. Menú y pasos

La planilla tiene un menú "Carga inicial" con dos opciones: **Validar** e
**Importar**.

1. Contar la mercadería y completar "Listas".
2. Completar "Carga inicial". Se puede hacer en varios días.
3. Ejecutar **Validar** y corregir hasta que no queden errores.
4. Ejecutar **Importar**: vuelve a validar, muestra cuántos productos, variantes y
   unidades se van a cargar, y pide confirmación.
5. Revisar en la aplicación algunos productos contra la mercadería.

Al importar se crean los valores de catálogo, los productos con su código interno,
las variantes y sus cantidades. Los valores de catálogo que ya existan no se
duplican. Las cantidades importadas son la primera asignación, por lo que no quedan
en el historial de correcciones.

## 6. Condiciones

- **Una sola importación.** Solo se ejecuta si no hay productos registrados, para no
  duplicar el inventario. Lo que falte se carga después desde la aplicación
  (RF-STK-02, RF-STK-12) y las diferencias se corrigen en UI-05.
- **Sin datos parciales.** Si la importación falla a mitad de camino, se deshace lo
  escrito (CU-02, E5).
- **Prueba previa.** Antes de la carga real se prueba con algunas filas sobre una
  copia de la planilla.
- **Límite de ejecución.** Apps Script detiene una ejecución a los
  [6 minutos](https://developers.google.com/apps-script/guides/services/quotas); el
  script debe escribir los datos en bloque. La prueba previa confirma que alcanza
  para el volumen estimado, de hasta 100 productos.
- **Acceso.** La planilla pertenece a la cuenta de la propietaria (DEC-006) y quien
  carga necesita permiso de edición. El menú solo funciona en un
  [script vinculado a la planilla](https://developers.google.com/apps-script/guides/menus).
- **Fecha de arranque.** Lo que se venda entre el conteo y la importación se descuenta
  en la planilla antes de importar, o se corrige después en UI-05.
