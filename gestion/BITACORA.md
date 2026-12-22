## 2026-12-22 — Sesión 15
**Duración aprox.:** No registrada · **Quién:** Usuario con asistencia de Claude Code

- **Objetivo de la sesión:** Redactar la ficha UI-09 (Listado y detalle de ventas).
- **Hecho:**
  - Se conversaron los puntos abiertos antes de redactar (DEC-008): estados visibles de una venta, hora de registro, forma de encontrar una venta para anularla, período y totales, contenido del detalle de una fiada y acciones según el estado.
  - Se redactó la ficha UI-09 y se ajustaron RN25, HU-07, HU-15, CU-07, CU-09, CU-15, la sección 4.1 de requisitos, el inventario, el mapa de navegación y el README; se agregó RN54.
- **Decidido:** (ver DECISIONES.md)
  - DEC-016 — Cinco estados visibles de una venta, fecha y hora de registro, resumen de productos en el listado, sin totales de ventas y detalle de la fiada con lo pagado y lo pendiente.
- **Cerrado:**
  - Ficha UI-09.
- **Pendiente / abierto:**
  - Asignar a Gabi el diseño de UI-08 y de UI-09.
  - Reflejar en el modelo de datos la fecha y hora de cada venta y la derivación del estado (RN54).
  - Revisar en UI-11 si la cuenta corriente necesita la hora de cada pago.
- **Problemas o aprendizajes:**
  - CU-15 no preveía un estado para las ventas cobradas ni distinguía una fiada pagada; sin RN54 los filtros y las acciones del detalle quedaban ambiguos.
  - RN32 llama "cancelada" a la fiada pagada, un término que se confunde con "anulada" al convivir en la misma pantalla.
- **Próximo paso:** Mergear el PR de `docs/UI-09`, crear los sub-issues de #29 para el diseño de UI-08 y UI-09 y empezar la ficha UI-10 (confirmar transferencia o anular venta).
- **Dudas para retomar:** Ninguna nueva.

---

## 2026-12-15 — Sesión 14
**Duración aprox.:** No registrada · **Quién:** Usuario con asistencia de Claude Code

- **Objetivo de la sesión:** Redactar la ficha UI-08 (Nueva venta).
- **Hecho:**
  - Se conversaron los puntos abiertos antes de redactar (DEC-008): acceso a la venta, pasos, buscador de productos, prenda sin stock en el sistema, medios de pago e importes, transferencia pendiente, pago parcial en el fiado y formato del teléfono.
  - Se revisó por qué el mapa sacaba "Nueva venta" de Buscar: la flecha se dibujó con el mapa (2026-11-02) sin un motivo registrado en la bitácora, las decisiones ni la ficha UI-01.
  - Se redactó la ficha UI-08 y se ajustaron HU-09, RN07, CU-03, CU-04, CU-07, CU-09, CU-11, la sección 4.1 de requisitos, la ficha UI-05, el inventario, el mapa de navegación y el README; se agregaron RN50 a RN53.
- **Decidido:** (ver DECISIONES.md)
  - DEC-015 — Venta solo desde Ventas, dos pasos, corrección de stock sin perder la venta, importes exactos sin vuelto, transferencia propuesta como acreditada, fiado sin pago inicial y teléfono de 10 dígitos.
- **Cerrado:**
  - Ficha UI-08.
- **Pendiente / abierto:**
  - Asignar a Gabi el diseño de UI-08.
  - Reflejar en el modelo de datos el estado de cobro de la venta, el precio aplicado por ítem y el teléfono normalizado.
- **Problemas o aprendizajes:**
  - Una flecha del mapa de navegación también es una decisión de diseño: dibujada sin un motivo, puede tomarse después como si lo tuviera. Conviene revisar el mapa contra cada ficha.
  - HU-09 y RN07 contradecían al relevamiento al dar a entender que solo el teléfono era obligatorio.
- **Próximo paso:** Asignar a Gabi el diseño de UI-08 y empezar la ficha UI-09 (listado y detalle de ventas).
- **Dudas para retomar:** Ninguna nueva.

---

## 2026-12-10 — Sesión 13
**Duración aprox.:** No registrada · **Quién:** Usuario con asistencia de Claude Code

- **Objetivo de la sesión:** Redactar la ficha UI-07 (Administración de catálogos).
- **Hecho:**
  - Se conversaron los puntos abiertos antes de redactar (DEC-008): eliminación de valores, "No aplica", orden de los talles, ubicación de los desactivados, confirmaciones y cantidad de productos en el resumen.
  - Se redactó la ficha UI-07 y se ajustaron HU-16, HU-17, CU-16, CU-17, la sección 4.1 de requisitos, la ficha UI-03, el inventario y el README; se agregó RN49.
- **Decidido:** (ver DECISIONES.md)
  - DEC-014 — Sin eliminación de valores, "No aplica" reservado, orden de talles con "Ubicar después de…" y confirmación solo para renombrar y desactivar.
- **Cerrado:**
  - Ficha UI-07. Con ella quedan completas las fichas de la Entrega 1.
- **Pendiente / abierto:**
  - Asignar a Gabi el diseño de UI-07.
  - Reflejar en el modelo de datos la posición de los talles y el estado de los valores de catálogo.
- **Problemas o aprendizajes:**
  - Se evaluó quitar el orden de los talles por la complejidad que agrega; el ejemplo con los talles reales mostró que el orden alfabético no sirve. Se simplificó el control en lugar de quitar el requisito.
  - HU-17 contradecía a RN41 al dar a entender que un valor sin uso podía eliminarse.
- **Próximo paso:** Asignar a Gabi el diseño de UI-06 y UI-07 y empezar las fichas de VTA (UI-08).
- **Dudas para retomar:** Ninguna nueva.

---

## 2026-12-08 — Sesión 12
**Duración aprox.:** No registrada · **Quién:** Usuario con asistencia de Claude Code

- **Objetivo de la sesión:** Redactar la ficha UI-06 (historial de correcciones).
- **Hecho:**
  - Se conversaron los puntos abiertos antes de redactar (DEC-008): el acceso al historial completo y el filtro por motivo.
  - Se redactó la ficha UI-06 y se ajustaron RF-STK-18, las secciones 4 y 4.1 de requisitos, HU-04, HU-19, CU-19, la ficha UI-02, el inventario, el mapa de navegación y el README.
- **Decidido:** (ver DECISIONES.md)
  - DEC-013 — Acceso al historial desde Administración y desde cada variante, y filtro por motivo.
- **Cerrado:**
  - Ficha UI-06.
  - Pendiente 4.2 de requisitos (desde dónde se consulta el historial).
- **Pendiente / abierto:**
  - Asignar a Gabi el diseño de UI-06.
  - Reflejar en el modelo de datos la fecha y hora de cada corrección.
- **Problemas o aprendizajes:**
  - HU-19 y CU-19 daban por hecho un acceso al historial completo que ninguna pantalla ofrecía.
- **Próximo paso:** Ficha UI-07 (Administración de catálogos).
- **Dudas para retomar:** Si las tareas de Gabi se siguen llamando "Wireframe", dado que entrega pantallas de alta fidelidad.

---

## 2026-12-08 — Sesión 11
**Duración aprox.:** No registrada · **Quién:** Usuario con asistencia de Claude Code

- **Objetivo de la sesión:** Definir la carga inicial de stock (UI-04), que había quedado en espera.
- **Hecho:**
  - Se conversaron los puntos abiertos antes de redactar (DEC-008): mecanismo de carga, cantidad de importaciones, valores de catálogo, formato de las filas y temporada.
  - Se consultó la documentación de Google: cada ejecución de Apps Script admite hasta 6 minutos y los menús solo pueden crearse desde un script vinculado a la planilla.
  - Se creó `docs/11-carga-inicial.md` y se ajustaron HU-01, HU-02, HU-16, CU-01, CU-02, CU-18, RF-CAT-05, las secciones 4.1 y 4.2 de requisitos, la ficha UI-03, el inventario, el mapa de navegación y el README.
- **Decidido:** (ver DECISIONES.md)
  - DEC-012 — La carga inicial se hace una sola vez desde la planilla, no desde una pantalla.
- **Cerrado:**
  - Mecanismo y formato de la carga inicial (columnas y valores permitidos).
- **Pendiente / abierto:**
  - Desarrollar y probar el script de carga.
  - Planificar el conteo de mercadería y la fecha de arranque.
  - Sumar la temporada obligatoria al ajuste del wireframe UI-03 de Gabi.
- **Problemas o aprendizajes:**
  - Preguntar quién va a hacer la carga cambió el diseño: no hacía falta una pantalla para algo que se usa una vez y que no hace la propietaria.
  - Aparecieron dos inconsistencias previas: HU-02 daba por existentes los productos que la planilla crea, y la temporada no figuraba entre los datos obligatorios aunque todo producto debe tenerla.
- **Próximo paso:** Ficha UI-06 (Historial de correcciones).
- **Dudas para retomar:** Ninguna nueva.

---

## 2026-12-03 — Sesión 10
**Duración aprox.:** No registrada · **Quién:** Usuario con asistencia de Claude Code · **Registrada:** 2026-12-07

- **Objetivo de la sesión:** Avanzar las fichas de UI: UI-04 (carga inicial de stock) y UI-05 (asignación y corrección de stock).
- **Hecho:**
  - Se conversó UI-04 sin redactar nada (DEC-008). La intención es que el responsable del análisis haga la primera carga (productos, variantes, cantidades y precio) para que Silvia después solo cargue lo nuevo. Se compararon dos caminos: cargar desde Google Sheets con un script de Apps Script, o construir una pantalla en la aplicación. Se recomendó el primero, y la decisión quedó en espera para investigarla.
  - Se redactó la ficha UI-05 (asignar, corregir o reponer stock). Se agregó RF-STK-22; se ajustaron RF-STK-06, la sección 4.1 de requisitos, HU-04, CU-04 (nueva excepción E8), las fichas UI-02 y UI-03, el inventario, el mapa de navegación y el README.
  - Se mergeó el PR #48 (ficha UI-05) y se borró la rama `docs/UI-05`, local y remota.
  - Gabi entregó el wireframe de UI-03 y la actualización de UI-01 y UI-02 (PR #46). Se actualizó el estado del wireframe en las fichas UI-01 a UI-03.
  - Se redactaron los textos de dos sub-issues de #29: ficha UI-05, y wireframe UI-05 con los ajustes de UI-02 y UI-03 para Gabi.
  - Se preparó una guía, local y fuera del repositorio, para validar las pantallas con Silvia.
- **Decidido:** (ver DECISIONES.md)
  - DEC-011 — Asignación y reposición de stock en una pantalla propia (UI-05), reposición como corrección y lista de motivos.
- **Cerrado:**
  - Ficha UI-05.
  - Lista de motivos de corrección de stock.
  - Wireframes de UI-01 a UI-03 (les falta el ajuste por DEC-011 en UI-02 y UI-03).
- **Pendiente / abierto:**
  - Decidir cómo se hace la carga inicial y, según eso, redactar o quitar UI-04.
  - Crear los sub-issues de UI-05, si aún no existen, y registrar sus números en `ESTADO.md`.
  - Preguntar a Silvia cómo trata las devoluciones y los cambios.
  - Definir la lista de motivos de anulación.
- **Problemas o aprendizajes:**
  - Había un vacío en los requisitos: estaban la primera asignación y la corrección por diferencias, pero no la llegada de mercadería de una variante que ya tenía cantidad.
  - La diferencia entre UI-03 y UI-05 no era evidente; quedó clara al separar qué variantes existen (UI-03) de cuántas hay de cada una (UI-05).
- **Próximo paso:** Definir el mecanismo de la carga inicial antes de redactar UI-04.
- **Dudas para retomar:** Carga desde Google Sheets o desde la aplicación.

---

## 2026-11-24 — Sesión 9
**Duración aprox.:** No registrada · **Quién:** Usuario con asistencia de Claude Code

- **Objetivo de la sesión:** Resolver conversando los puntos abiertos de UI-03 y redactar la ficha (DEC-008).
- **Hecho:**
  - Se explicaron y resolvieron los cinco puntos abiertos de UI-03 en el chat, antes de escribir nada. Se descartó el borrador previo de la ficha.
  - Se redactó la ficha UI-03 (Alta y edición de producto) sin lista de dudas pendientes, con tres modos: alta, edición y agregar variante.
  - Se agregó la inactivación de variantes: HU-20, CU-20, RF-CAT-25 a RF-CAT-28, RF-STK-21, RF-VTA-23, RN46 y RN47; se extendieron RF-BUS-09 y RF-BUS-10 y se ajustaron CU-03, CU-04, CU-05 y CU-07, y las fichas UI-01 y UI-02.
  - Se aplicaron los criterios de formulario: precio mayor a cero (RF-CAT-07, RN48), marca opcional de texto libre (RF-CAT-02), RNF-04 aclarado para permitir el alta rápida de valores de catálogo, y la sección 4.1 de requisitos corregida.
  - Se agregó UI-14 (menú de Administración) al inventario y se ajustó el mapa de navegación.
  - Se corrigió el typo "variamtes" en la ficha UI-01 y se actualizó el README (20 HU y 20 CU).
  - Tras el merge del PR #43, se detectó que la ficha UI-02 no indicaba cuándo ocultar "Agregar variante" (producto inactivo o con variante única activa), a diferencia de UI-03. Se corrigió en la rama `docs/UI-02-ajuste-agregar-variante` (PR #44) y se redactó un sub-issue de ajuste del wireframe para Gabi, que ya había terminado UI-02 antes de DEC-009.
  - Se mergearon en `main` los PR #43 (ficha UI-03) y #44 (ajuste de UI-02), ambos con merge commit. Se borraron, en local y remoto, las ramas `docs/UI-03`, `docs/UI-02-ajuste-agregar-variante` y `docs/add-wireframe-link` (fusionada en el PR #38). Queda solo `main`.
  - Por indicación del usuario, la actualización del estado del wireframe en la ficha UI-02 (elaborado en Figma, pendiente de ajuste por DEC-009) se hizo directo en `main`, por ser un cambio de una sola línea. El push no fue rechazado: `main` no tiene protección de rama.
- **Decidido:** (ver DECISIONES.md)
  - DEC-009 — Las variantes se inactivan y se reactivan; no se eliminan.
  - DEC-010 — Criterios del formulario de producto ("No aplica" literal, alta rápida de valores, precio mayor a cero, marca opcional, Administración como menú).
- **Cerrado:**
  - Ficha UI-03.
  - Vacío de requisito sobre corregir o retirar variantes.
- **Pendiente / abierto:**
  - Crear en GitHub, si aún no existen, los sub-issues de #29: ficha UI-03, wireframe UI-03, ajuste del wireframe UI-02 (texto preparado) y los dos hijos pendientes ("Inventario de pantallas y mapa de navegación" y "Definir ficha UI-01 Buscar stock"). Registrar sus números en `ESTADO.md`.
  - Actualizar en la ficha UI-01 el estado de su wireframe (ya elaborado en Figma) y sumar UI-03 al `wireframe.md` cuando Gabi lo entregue.
  - Redactar UI-04 a UI-13, el Modelo de Datos y el diagrama de casos de uso. El modelo de datos debe reflejar el estado activo/inactivo de las variantes.
  - Verificar con un prototipo mínimo los dos puntos abiertos de DEC-006.
  - Definir planilla de carga inicial y listas de motivos.
  - Activar en GitHub "Automatically delete head branches" (sugerido).
- **Problemas o aprendizajes:**
  - Cuando un entregable ya fue tomado por otra persona (el wireframe de UI-02 por Gabi), un cambio posterior en la ficha obliga a abrir un ajuste explícito; conviene comparar la versión anterior con la nueva y listar qué debe rehacer quien ya terminó.
  - Resolver los puntos abiertos antes de escribir evitó redactar una ficha que habría quedado desactualizada: dos de las cinco dudas cambiaron documentos ya cerrados (RN16 se mantuvo y se creó la inactivación de variantes).
  - Un mismo patrón de vacío apareció de nuevo: se definía cómo crear algo (variantes) pero no cómo retirarlo.
- **Próximo paso:** Ficha UI-04 (Carga inicial de stock), en una rama nueva desde `main`, conversando antes las columnas y valores permitidos de la planilla.
- **Dudas para retomar:** Ninguna nueva.

---

## 2026-11-20 — Sesión 8
**Duración aprox.:** No registrada · **Quién:** Usuario con asistencia de Claude Code

- **Objetivo de la sesión:** Recorrer todo el proyecto para recuperar el contexto, corregir las inconsistencias documentales, definir la autenticación, ordenar las ramas y preparar el inicio de la ficha UI-03.
- **Hecho:**
  - Se recorrió el repositorio completo (docs, gestión, diagramas y cuestionario) y se contrastó el estado real con lo registrado en `ESTADO.md` y el README.
  - Se reescribió `ESTADO.md`: figura la ficha UI-02 como cerrada, se agregaron los pendientes de modelo de datos, diagrama de casos de uso y vacíos de diseño (autenticación, planilla de carga inicial, listas de motivos).
  - Se corrigió el link del README al documento de interfaz (`09-interfaz-usuario.md`) y se actualizó su sección de estado y alcance del MVP.
  - Se eliminaron las menciones residuales a "reportes mensuales" que contradecían su descarte (README, `01-alcance.md`, RF-ANU-05, RN37, `10-alternativas-de-solucion.md`). Las menciones históricas en la bitácora y en HU-06/CU-06 se conservan porque documentan el descarte.
  - Se corrigió el typo "inacgittivo" en RN44.
  - Se deja constancia de trabajo previo sin entrada propia en la bitácora: la ampliación a HU-15 a HU-19 y CU-15 a CU-19 (la Sesión 6 registra solo 14 CU; hoy son 19) y la ficha UI-02 (commit `4d18adc`).
  - Se creó la rama `docs/UI-acceso-y-limpieza` (a partir de `docs/UI`) para separar este trabajo del PR de UI.
  - Se eliminaron `RECURSOS.md` e `integrantes.md` (restos de la plantilla académica; estaban en `.gitignore`, solo existían en local) y se limpió el `.gitignore`. El proyecto pasa a tener enfoque de portfolio profesional.
  - Se definió la autenticación: sin pantalla de login propia, acceso con la cuenta de Google. Se reformuló RNF-08, se actualizó el mapa de navegación (nuevo estado transversal "Acceso no autorizado") y se agregó un supuesto en `01-alcance.md`.
  - Se fusionaron en `main` los PR de `docs/UI` y `docs/UI-acceso-y-limpieza` (PR #40) con merge commit.
  - Se borraron, en local y remoto, las ramas ya fusionadas: `docs/UI`, `docs/UI-acceso-y-limpieza`, `docs/CU`, `docs/CU-HU-17-19`, `docs/alcance`, `docs/requisitos` y `diagramas`. Las dos últimas tenían commits locales que no estaban en su remota; se verificó que todos estaban en `main` antes de forzar el borrado.
  - Se creó la rama `docs/UI-03` desde `main` actualizada y se redactó el texto del Issue "Definir ficha UI-03 Alta y edición de producto" (pendiente de crear en GitHub, como parte de #29).
  - Se redactó un borrador completo de la ficha UI-03 en `docs/09-interfaz-usuario.md`, con una lista de puntos a validar. El usuario indicó que no debía escribirse antes de resolver esos puntos conversando; el borrador quedó **sin commitear** y se rehará (ver DEC-008).
- **Decidido:** (ver DECISIONES.md)
  - DEC-006 — Autenticación mediante la cuenta de Google, sin pantalla de login propia.
  - DEC-007 — Una rama por tarea, desde `main` actualizada, fusionada con merge commit.
  - DEC-008 — Conversar los puntos abiertos antes de redactar un entregable.
- **Cerrado:**
  - Revisión de consistencia documental.
  - Definición de la pantalla inicial y del mecanismo de acceso.
  - Limpieza de ramas y definición del flujo de ramas.
- **Pendiente / abierto:**
  - Conversar los puntos abiertos de UI-03 antes de redactar la ficha (ver "Dudas para retomar"). Decidir si se descarta el borrador sin commitear de `docs/09-interfaz-usuario.md`.
  - Crear en GitHub el Issue de UI-03 y los dos issues hijos pendientes de #29; abrir los de wireframe de UI-01 y UI-02.
  - Redactar UI-04 a UI-13, el Modelo de Datos y el diagrama de casos de uso.
  - Verificar con un prototipo mínimo los dos puntos abiertos de DEC-006 (propiedad del script y varias cuentas de Google).
  - Definir planilla de carga inicial y listas de motivos.
  - Decidir qué hacer con la rama remota `docs/add-wireframe-link` (referencia a un wireframe de Figma, no fusionada).
  - Activar en GitHub "Automatically delete head branches" (sugerido).
  - Typo menor sin corregir: "variamtes" en la ficha UI-01 de `09-interfaz-usuario.md`.
- **Problemas o aprendizajes:**
  - El trabajo de las sesiones intermedias no quedó registrado en `gestion/`, por lo que `ESTADO.md` y el README fueron quedando atrás. Conviene cerrar cada sesión actualizando `ESTADO.md` y la bitácora antes del commit.
  - Pedir "empezamos a trabajar en una ficha" no equivale a pedir su redacción: si hay puntos sin definir, primero se conversa (DEC-008).
  - Un "squash and merge" rompería la ascendencia de los commits y generaría conflictos en las ramas derivadas; por eso se usa merge commit (DEC-007).
- **Próximo paso:** Conversar los puntos abiertos de UI-03 y, con una confirmación final, redactar la ficha.
- **Dudas para retomar:** Puntos sobre UI-03 detectados al preparar el borrador, a resolver conversando: (1) si "No aplica" es por atributo o por producto (RN16 y RF-CAT-10 hablan de "variante única", pero una vincha podría no tener talle y venir en varios colores); (2) cómo corregir o retirar una variante cargada por error, que ningún requisito cubre (RF-STK-12); (3) qué es la pantalla Administración, que figura en el mapa pero no en el inventario de pantallas; (4) si se puede agregar un valor de catálogo desde el formulario de producto, dado RNF-04; (5) reglas finas de datos: si el precio cero es válido y si la marca lleva sugerencias de las ya usadas.

---

## 2026-11-02 — Sesión 7
**Duración aprox.:** No registrada · **Quién:** Usuario

- **Objetivo de la sesión:** Ordenar el avance de diseño UI bajo la Issue coordinadora #29, documentar los dos trabajos ya completados y adaptar la gestión a la incorporación próxima de Gabi.
- **Hecho:**
  - Se acordó Buscar como pantalla inicial, la navegación principal Buscar / Ventas / Fiados / Administración y el término visible "Cliente".
  - Se incorporaron a `docs/09-interfaz-usuario.md` los criterios globales, el mapa de navegación y el inventario de 13 pantallas/flujo trazado a las 19 HU y los 19 CU.
  - Se redactó la ficha de UI-01 Buscar con patrones, justificación, interacciones, filtros, validaciones, estados, accesibilidad y una prueba del recorrido crítico.
  - Se prepararon dos borradores de issues hijos para #29: "Inventario de pantallas y mapa de navegación" y "Definir ficha UI-01 Buscar stock". Sus números quedan pendientes de creación en GitHub.
  - Se aclaró que el wireframe visual de UI-01 aún no está hecho y debe tener un issue de entrega separado; no se cerrará como realizado por la ficha solamente.
  - El usuario creó el GitHub Project Kanban Liviano y prevé sumar a Gabi para colaborar en diseño y wireframes.
- **Decidido:** (ver DECISIONES.md)
  - DEC-005 — Utilizar GitHub Projects para coordinar el trabajo con Gabi; DEC-002 queda reemplazada.
- **Cerrado:**
  - Inventario de pantallas y mapa de navegación en el documento UI.
  - Ficha de interfaz UI-01 Buscar.
- **Pendiente / abierto:**
  - Crear en GitHub los dos issues hijos ya redactados, vincularlos a #29 y cerrarlos una vez registrados como completados.
  - Crear un issue separado para el wireframe visual de UI-01 y asignarlo cuando Gabi se incorpore.
  - Completar las fichas UI-02 a UI-07 antes de delegar esos wireframes.
  - Incorporar formalmente a Gabi al repositorio y al flujo de PR; añadir los números de Issues a `ESTADO.md` cuando existan.
  - Avanzar en paralelo con el Modelo de Datos.
- **Problemas o aprendizajes:**
  - Una ficha de interfaz y su wireframe son entregables distintos: documentar el comportamiento de UI-01 no significa que ya exista su diseño visual.
  - El Project visualiza el flujo de Issues entre colaboradores; `gestion/` sigue conservando el estado del proyecto y las decisiones duraderas.
- **Próximo paso:** Crear los dos issues hijos usando los borradores preparados, enlazarlos a #29 y abrir la tarea visual de UI-01 para Gabi.
- **Dudas para retomar:** Definir con Gabi el formato de entrega del wireframe (archivo editable/exportación o enlace) al asignar la tarea.

---

## 2026-10-26 — Sesión 6
**Duración aprox.:** No registrada · **Quién:** Usuario

- **Objetivo de la sesión:** Registrar el cierre de la tarea de Casos de Uso.
- **Hecho:**
  - Se completó `docs/07-casos-de-uso.md` con 14 casos de uso (CU-01 a CU-14), trazados a las Historias de Usuario, requisitos y reglas de negocio.
  - El usuario confirmó que los casos cumplen los criterios de aceptación del Issue correspondiente.
  - Quedó habilitado el siguiente trabajo acordado: preparar wireframes únicamente para los módulos ya elaborados, comenzando por CAT y STK.
- **Decidido:** No surgieron decisiones de fondo nuevas; no se agrega una entrada a `DECISIONES.md`.
- **Cerrado:**
  - Tarea de Casos de Uso: 14 CU completos.
- **Pendiente / abierto:**
  - Revisar y mergear la rama `docs/CU` a `main`.
  - Crear la tarea/módulo de diseño UI y preparar el encargo de wireframes para CAT y STK.
  - Elaborar el Modelo de Datos.
- **Problemas o aprendizajes:**
  - La trazabilidad CU → HU → RF y reglas de negocio permite revisar que los escenarios detallados cubran el comportamiento acordado, además de servir como base para wireframes.
- **Próximo paso:** Revisar el Pull Request de `docs/CU` y, tras el merge, preparar el trabajo de wireframes de CAT y STK.
- **Dudas para retomar:** Ninguna nueva.

---

## 2026-10-25 — Sesión 5
**Duración aprox.:** ~1 h · **Quién:** Usuario

- **Objetivo de la sesión:** Cerrar la redacción de Historias de Usuario completando los módulos FIA, PAG y ANU, y dejar la rama `docs/HU` lista para mergear a `main`.
- **Hecho:**
  - Se cerró el módulo FIA con tres historias (`HU-09` a `HU-11`): asociar una venta fiada a una persona (existente o nueva), consultar el historial y saldo de la cuenta corriente, y modificar los datos personales sin alterar el historial.
  - Se cerró el módulo PAG con una sola historia (`HU-12`): registrar un pago parcial o total, ya que todos sus RF describen un único acto de negocio indivisible.
  - Se cerró el módulo ANU con dos historias (`HU-13`, `HU-14`): anulación general de una venta, y el caso especial de anular una venta fiada con pagos parciales mediante un ajuste separado.
  - Con esto, `docs/06-historias-de-usuario.md` queda completo: 14 Historias de Usuario cubriendo los 7 módulos del sistema (CAT, STK, BUS, VTA, FIA, PAG, ANU).
- **Decidido:** Ninguna decisión de fondo nueva en esta sesión; se aplicó el criterio ya vigente de DEC-003 para los módulos restantes.
- **Cerrado:**
  - Documento completo de Historias de Usuario (`HU-01` a `HU-14`).
  - Rama `docs/HU` lista para Pull Request y merge a `main`.
- **Pendiente / abierto:**
  - Mergear `docs/HU` a `main`.
  - Redactar al menos un Caso de Uso antes de delegar wireframes.
  - Armar el encargo acotado de wireframes (CAT + STK) para una tercera persona.
- **Problemas o aprendizajes:**
  - No todos los módulos requieren el mismo número de historias: cuando todos los RF de un módulo describen un único acto indivisible (como en PAG), alcanza con una sola historia bien delimitada; forzar una división ahí sería un corte artificial sin valor, igual que fusionar sin criterio sería forzar demasiado junto.
- **Próximo paso:** Mergear `docs/HU` a `main` y arrancar la redacción de Casos de Uso.
- **Dudas para retomar:** Confirmar el mismo criterio de registrar `gestion/` en la próxima rama de trabajo (Casos de Uso) y mergearla pronto.

---

## 2026-10-24 — Sesión 4
**Duración aprox.:** ~1 h 30 min · **Quién:** Usuario

- **Objetivo de la sesión:** Continuar la redacción de Historias de Usuario en la rama `docs/HU`, cerrando los módulos STK, BUS y VTA.
- **Hecho:**
  - Se cerró el módulo STK con tres historias (`HU-02` a `HU-04`): carga inicial por planilla, asignación de stock a un producto o variante nueva en cualquier momento, y corrección manual con motivo e historial. Se detectó y resolvió un vacío: el motivo obligatorio aplica solo a corregir una cantidad existente, no a asignarla por primera vez (se documentó en `04-requisitos.md`).
  - Se cerró el módulo BUS con dos historias (`HU-05`, `HU-06`): responder consultas de clientes combinando filtros, e identificar stock bajo/agotado para decidir reposición (reemplazo directo del módulo de reportes descartado).
  - Se cerró el módulo VTA con dos historias (`HU-07`, `HU-08`): registrar una venta cobrada con uno o más medios de pago, y confirmar una venta con transferencia pendiente. Se detectó un vacío: no existía ningún requisito para cerrar el estado "pendiente de confirmación" de una transferencia; se resolvió agregando `RF-VTA-17` y `RN40`, optando por la alternativa más simple (cambio de estado) para no sumar complejidad de desarrollo.
  - Se discutió la conveniencia de adelantar wireframes de UI; se acordó esperar a tener al menos un Caso de Uso y delegar inicialmente solo los módulos ya cerrados (CAT + STK) para no comprometer un diseño prematuro.
- **Decidido:** (ver DECISIONES.md)
  - DEC-004 — Cierre del estado "transferencia pendiente" mediante una confirmación simple de estado, sin flujo de conciliación adicional.
- **Cerrado:**
  - Módulos STK, BUS y VTA de Historias de Usuario (`HU-02` a `HU-08`).
- **Pendiente / abierto:**
  - Redactar las Historias de Usuario de los módulos FIA, PAG y ANU.
  - Redactar al menos un Caso de Uso antes de delegar wireframes.
  - Armar el encargo acotado de wireframes (CAT + STK) para una tercera persona.
  - Seguir validando la convención de en qué rama registrar `gestion/` si `docs/HU` se extiende más sesiones.
- **Problemas o aprendizajes:**
  - El mismo patrón de "vacío de requisito" (un estado o acción sin su contraparte de cierre) volvió a aparecer, igual que en la sesión anterior con la carga de stock nuevo vs. corrección. Redactar Historias de Usuario a partir de los RF es una buena forma de detectar estos huecos antes de llegar a diseño.
  - Los wireframes deben apoyarse en Casos de Uso, no solo en Historias de Usuario, para no rediseñar pantallas cuando aparezcan los módulos de ventas fiadas y pagos.
- **Próximo paso:** Redactar la Historia de Usuario representativa del módulo FIA.
- **Dudas para retomar:** Ninguna nueva; se mantiene la de la sesión anterior sobre la convención de rama para `gestion/`.

---

## 2026-10-05 — Sesión 3
**Duración aprox.:** ~1 h · **Quién:** Usuario

- **Objetivo de la sesión:** Cerrar formalmente los requisitos funcionales y no funcionales, y arrancar la redacción de Historias de Usuario.
- **Hecho:**
  - Se evaluó el módulo de reportes mensuales (`REP`) y se descartó del MVP: la necesidad real (detectar stock bajo para decidir reposición) queda cubierta agregando `RF-BUS-14` (ordenar resultados de búsqueda de menor a mayor cantidad). Se documentó como mejora futura fuera del MVP en `01-alcance.md`.
  - Se definió una política de seguridad de acceso y resguardo de datos para la alternativa Google Sheets + Apps Script: login con recomendación de 2FA (`RNF-08`) y copias de seguridad periódicas automáticas independientes del historial de versiones (`RNF-09`).
  - Se dieron por cerrados los requisitos funcionales y no funcionales (`docs/04-requisitos.md`).
  - Se creó la rama `docs/HU` para trabajar exclusivamente la etapa de Historias de Usuario.
  - Se explicó la metodología INVEST y se discutió el criterio de corte de historias (vertical vs. horizontal), aplicándolo para definir y cerrar `HU-01` del módulo CAT (alta completa de un producto con sus variantes) en `docs/06-historias-de-usuario.md`.
- **Decidido:** (ver DECISIONES.md)
  - DEC-003 — Criterio de corte vertical para Historias de Usuario: una historia se separa de otra solo cuando el fragmento resultante sigue siendo útil y verificable por sí mismo.
- **Cerrado:**
  - Requisitos funcionales y no funcionales del MVP (#23).
  - HU-01 (módulo CAT).
- **Pendiente / abierto:**
  - Redactar las Historias de Usuario de los módulos STK, BUS, VTA, FIA, PAG y ANU.
  - Definir si las actualizaciones de `gestion/` se registran en la rama de trabajo (ej. `docs/HU`) o directo en `main`. Criterio inicial para sesiones cortas y ramas de corta duración: registrar junto con el trabajo funcional en la misma rama y fusionar a `main` pronto, para que `ESTADO.md` no quede desactualizado en `main` por mucho tiempo. Si una rama se extiende por varias sesiones, conviene reevaluar y volcar los archivos de `gestion/` directo en `main` en cada cierre de sesión, ya que son de proceso y no un entregable funcional atado a esa rama.
- **Problemas o aprendizajes:**
  - Separar una Historia de Usuario por tipo de atributo (ej. "datos básicos" vs. "atributos comerciales") es un corte horizontal que no aporta valor real: el criterio correcto es si el fragmento resultante ya es usable por sí solo.
- **Próximo paso:** Continuar en `docs/HU` con la Historia de Usuario representativa del módulo STK.
- **Dudas para retomar:** Confirmar convención de rama para los archivos de `gestion/` (ver punto pendiente arriba).

---

## 2026-10-01 — Sesión 2
**Duración aprox.:** ~30 min · **Quién:** Usuario

- **Objetivo de la sesión:** Repasar la metodología de `gestion/` y resolver la duda sobre crear o no el tablero de GitHub Projects.
- **Hecho:**
  - Se recorrió `gestion/` completa (README, DECISIONES, ESTADO, BITACORA) y se confirmó el estado dejado por la sesión anterior.
  - Se discutió si crear el GitHub Project ahora; el usuario planteó que es burocracia excesiva trabajando en solitario.
- **Decidido:** (ver DECISIONES.md)
  - DEC-002 — Posponer el GitHub Project (tablero Kanban) hasta sumar a la segunda persona; mientras tanto, seguir solo con ESTADO + BITÁCORA + DECISIONES.
- **Cerrado:**
  - La duda abierta sobre Project vs. labels, registrada en la sesión anterior.
- **Pendiente / abierto:**
  - Revisar qué requisitos o reglas de negocio quedan sin validar en `docs/` para continuar el análisis.
- **Problemas o aprendizajes:**
  - El nivel de proceso debe ajustarse al tamaño del equipo: con una sola persona trabajando, el tablero Kanban no resuelve ningún problema real todavía.
- **Próximo paso:** Continuar la etapa de análisis funcional revisando `docs/` pendientes.
- **Dudas para retomar:** Ninguna por el momento.

---

## 2026-09-25 — Sesión 1
**Duración aprox.:** ~1 h · **Quién:** Usuario

- **Objetivo de la sesión:** Resolver la pérdida del historial de chat y definir una metodología de gestión que no dependa de él.
- **Hecho:**
  - Se confirmó que el proyecto y sus archivos siguen intactos; lo que no persistió fue el historial de conversaciones de Copilot.
  - Se diseñó un Kanban liviano (Backlog → Por Hacer → En curso → En revisión → Hecho) apoyado en los Issues de GitHub como unidad de tarea.
  - Se creó la carpeta `gestion/` con `DECISIONES.md`, `ESTADO.md`, `BITACORA.md` y `README.md`.
- **Decidido:** (ver DECISIONES.md)
  - DEC-001 — Adoptar el sistema de gestión en `gestion/` con Issues de GitHub como unidad de tarea.
- **Cerrado:**
  - Puesta en marcha de la carpeta `gestion/` y sus plantillas.
- **Pendiente / abierto:**
  - Cargar las primeras tareas reales como Issues y mapearlas a las columnas del Kanban.
  - Confirmar si se va a usar GitHub Projects para visualizar el tablero.
- **Problemas o aprendizajes:**
  - Un repositorio Git no da privacidad por archivo: `BITACORA.md` es visible para cualquiera con acceso al repo, así que se trata como bitácora de trabajo, no como notas personales.
- **Próximo paso:** Abrir el primer Issue de esta etapa y probar el flujo completo con un caso real.
- **Dudas para retomar:** ¿Qué convención de labels o columnas se va a usar en GitHub para representar cada estado del Kanban?

---

## AAAA-MM-DD — Sesión N *(plantilla de ejemplo, no es una sesión real, no se borra)*
**Duración aprox.:** X h · **Quién:** nombres

- **Objetivo de la sesión:**
- **Hecho:**
  -
- **Decidido:** (ver DECISIONES.md)
  - DEC-000 — título
- **Cerrado:**
  -
- **Pendiente / abierto:**
  -
- **Problemas o aprendizajes:**
  -
- **Próximo paso:**
- **Dudas para retomar:**