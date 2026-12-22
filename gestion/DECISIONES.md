### DEC-000 — Título corto y claro *(plantilla de ejemplo, no es una decisión real, no se borra)*

- **Fecha:** AAAA-MM-DD
- **Estado:** Propuesta | Cerrada | Reemplazada por DEC-000
- **Participantes:** quiénes intervinieron
- **Contexto:** qué problema o necesidad motivó la decisión.
- **Decisión:** qué se resolvió, en una o dos frases.
- **Alternativas consideradas:**
  - Opción A: por qué se descartó.
  - Opción B: por qué se descartó.
- **Consecuencias:** qué implica (ventajas, costos, riesgos, tareas derivadas).
- **Relacionado con:** Issues, PRs u otras decisiones (#12, DEC-002).

---

### DEC-001 — Adoptar una metodología de gestión liviana con GitHub Issues como unidad de tarea

- **Fecha:** 2026-09-25
- **Estado:** Cerrada
- **Participantes:** Usuario (rol de PM/analista funcional del proyecto)
- **Contexto:** El historial de conversaciones de Copilot no es persistente entre sesiones; al retomar el proyecto después de un tiempo sin abrirlo, se perdió el registro de qué se había decidido y por qué. Además, se prevé sumar a una segunda persona (desarrolladora) al proyecto, por lo que la información de avance no puede depender de la memoria de una sola persona ni de un chat.
- **Decisión:** Crear la carpeta `gestion/` con tres archivos versionados (`DECISIONES.md`, `ESTADO.md`, `BITACORA.md`) más un `README.md` con las reglas de uso. El flujo de trabajo se organiza como un Kanban liviano (Backlog → Por Hacer → En curso → En revisión → Hecho), usando los Issues de GitHub —que ya se venían usando en el proyecto— como la unidad atómica de tarea.
- **Alternativas consideradas:**
  - Confiar en el historial de chat de Copilot: descartada porque no persiste de forma confiable entre sesiones.
  - Usar solo Issues de GitHub sin un registro de decisiones aparte: descartada porque un Issue documenta una tarea, pero no el razonamiento de por qué se eligió un camino y se descartó otro.
  - Sumar una herramienta externa de gestión (Trello, Notion, etc.): descartada por ahora para no fragmentar la información fuera del repositorio versionado.
- **Consecuencias:** Cada sesión relevante debe cerrar con una actualización de `ESTADO.md` y una entrada en `BITACORA.md`. Las decisiones de fondo (alcance, tecnología, reglas de negocio) deben quedar registradas acá con un ID `DEC-XXX` antes de considerarse cerradas.
- **Relacionado con:** #23

---

### DEC-002 — Posponer GitHub Projects (tablero Kanban) hasta sumar a la segunda persona

- **Fecha:** 2026-10-01
- **Estado:** Reemplazada por DEC-005
- **Participantes:** Usuario (rol de PM/analista funcional del proyecto)
- **Contexto:** Se evaluó crear el tablero de GitHub Projects ahora para representar las columnas del Kanban (Backlog → Por Hacer → En curso → En revisión → Hecho). El usuario está trabajando solo en la etapa de análisis funcional y considera que montar el tablero en este momento es burocracia innecesaria que le resta foco a terminar el análisis, además de no tener aún claro cómo usarlo en la práctica.
- **Decisión:** No crear el GitHub Project por ahora. Mientras el usuario trabaje en solitario, se sigue solo el flujo interno de `gestion/` (`ESTADO.md` + `BITACORA.md` en cada sesión, `DECISIONES.md` para decisiones de fondo), sin tablero ni labels de Kanban. El tablero se retoma y se estudia en profundidad recién cuando se sume la segunda persona (desarrolladora) y haya tareas reales de desarrollo que coordinar entre dos.
- **Alternativas consideradas:**
  - Crear el Project ahora, vacío, para tenerlo listo: descartada porque un tablero sin contenido real no valida si el flujo de 5 columnas funciona, y agrega carga de configuración sin beneficio inmediato trabajando en solitario.
  - Usar labels (`backlog`, `por-hacer`, `en-curso`) sin tablero visual: descartada por ahora también, ya que ni siquiera esa capa liviana es necesaria mientras hay una sola persona trabajando.
- **Consecuencias:** Se actualiza `ESTADO.md` para sacar el Project de los pendientes. Cuando se sume la segunda persona, habrá que retomar este punto como una nueva tarea/Issue antes de empezar a coordinar trabajo entre dos.
- **Relacionado con:** DEC-001

---

### DEC-003 — Criterio de corte para redactar Historias de Usuario (vertical slicing)

- **Fecha:** 2026-10-05
- **Estado:** Cerrada
- **Participantes:** Usuario (rol de PM/analista funcional del proyecto)
- **Contexto:** Al redactar la primera Historia de Usuario del módulo CAT, surgió la duda de si separar en historias distintas el alta de datos básicos de un producto (nombre, categoría, variantes) y el alta de sus atributos comerciales (precio, marca, temporada), ya que cada uno agrupa RF distintos.
- **Decisión:** Las Historias de Usuario se dividen por **valor de negocio completo y usable (corte vertical)**, no por agrupación técnica o tipo de atributo (corte horizontal). Una historia solo se separa de otra cuando el fragmento resultante sigue siendo útil y verificable por sí mismo sin obligar a la usuaria a completar otra historia antes de poder usarlo. Por eso, el alta completa de un producto (datos básicos + atributos comerciales + variantes) queda en una sola historia (HU-01), ya que un producto sin precio o sin variantes no es vendible ni stockeable por sí solo.
- **Alternativas consideradas:**
  - Separar en dos historias (datos básicos vs. atributos comerciales): descartada porque ninguna de las dos mitades resultantes es útil de forma independiente; viola el criterio "Valiosa" de INVEST.
- **Consecuencias:** Este criterio se aplica como estándar para el resto de las Historias de Usuario del proyecto (`docs/06-historias-de-usuario.md`), incluidas las de los módulos STK, BUS, VTA, FIA, PAG y ANU aún pendientes de redactar.
- **Relacionado con:** #23, `docs/06-historias-de-usuario.md`

---

### DEC-004 — Cierre del estado "transferencia pendiente" mediante una confirmación simple

- **Fecha:** 2026-10-24
- **Estado:** Cerrada
- **Participantes:** Usuario (rol de PM/analista funcional del proyecto)
- **Contexto:** Al redactar la Historia de Usuario de ventas (módulo VTA) se detectó que `RF-VTA-13` permitía registrar una venta con transferencia pendiente de confirmación, pero ningún requisito definía cómo se cerraba ese estado una vez acreditado el pago.
- **Decisión:** Se agrega `RF-VTA-17` y la regla `RN40`: el sistema debe permitir marcar como confirmada una venta con transferencia pendiente, sin modificar ningún otro dato de la venta. Se optó explícitamente por la alternativa más simple (un cambio de estado) para no agregar complejidad de desarrollo evitable.
- **Alternativas consideradas:**
  - No contemplar ninguna acción de cierre y dejar el estado "pendiente" sin resolución formal en el MVP: descartada porque una venta real quedaría para siempre sin poder contabilizarse como cobrada.
  - Diseñar un flujo más completo de conciliación de transferencias (con comprobantes, fechas de acreditación, etc.): descartada por desproporcionada para el volumen y el contexto de una única usuaria; se prioriza la opción de menor esfuerzo de implementación.
- **Consecuencias:** Se actualizan `docs/04-requisitos.md` (RF-VTA-17), `docs/05-reglas-de-negocio.md` (RN40) y `docs/06-historias-de-usuario.md` (HU-08).
- **Relacionado con:** #23, `docs/06-historias-de-usuario.md`

---

### DEC-005 — Usar GitHub Projects para coordinar el trabajo con Gabi

- **Fecha:** 2026-11-02
- **Estado:** Cerrada
- **Participantes:** Usuario (responsable del análisis y coordinación del proyecto)
- **Contexto:** DEC-002 pospuso el tablero mientras el usuario trabajaba en solitario. Ahora se creó un GitHub Project con un Kanban liviano y se prevé sumar a Gabi para colaborar en el diseño y los wireframes.
- **Decisión:** Utilizar el GitHub Project creado para visualizar y coordinar las Issues del trabajo de interfaz cuando Gabi se incorpore. Mantener `gestion/` como registro versionado del estado y las decisiones; las Issues siguen siendo las unidades de trabajo y cada entrega se revisa mediante PR.
- **Alternativas consideradas:**
  - Continuar solo con `ESTADO.md` y `BITACORA.md`, sin tablero: descartada porque habrá trabajo distribuido entre dos personas y entregas dependientes.
  - Usar únicamente Issues sin una vista Kanban: descartada porque el Project ya está creado y permite ver el avance y las dependencias de las entregas.
- **Consecuencias:** DEC-002 queda reemplazada. Se organizará el trabajo de UI bajo la Issue coordinadora #29 y sus Issues hijas; antes de asignar trabajo, se completará la incorporación de Gabi al repositorio y al flujo de revisión.
- **Relacionado con:** DEC-001, DEC-002, Issue #29

---

### DEC-006 — Autenticación mediante la cuenta de Google, sin pantalla de login propia

- **Fecha:** 2026-11-20
- **Estado:** Cerrada
- **Participantes:** Usuario (responsable del análisis y coordinación del proyecto)
- **Contexto:** El mapa de navegación de `docs/09-interfaz-usuario.md` dejaba pendiente si la pantalla inicial debía tener un login propio. RNF-08 exigía "usuario y contraseña", sin precisar el mecanismo. La alternativa elegida (Google Sheets + Apps Script, ver `10-alternativas-de-solucion.md`) no ofrece un lugar seguro para guardar credenciales, y el objetivo de UI-01 es responder una consulta con pocos toques.
- **Decisión:** No habrá pantalla de login propia. El acceso se controla con la autenticación de Google: la aplicación web se publica con acceso restringido a la cuenta de la propietaria, la planilla de datos se comparte únicamente con esa cuenta y se recomienda activar la verificación en dos pasos. Opcionalmente, el servidor verifica que el correo de quien accede sea el autorizado. La pantalla inicial es Buscar (UI-01); el rechazo de una cuenta no autorizada es un estado transversal.
- **Alternativas consideradas:**
  - Login propio con usuario y contraseña guardados en una hoja de cálculo: descartada porque almacenar credenciales en Sheets es menos seguro que no tener login propio, y agrega pasos al recorrido crítico de consulta.
  - Aplicación publicada con acceso abierto y un PIN o clave dentro de la aplicación: descartada por la misma razón y porque expone los datos a cualquiera que tenga el enlace.
  - Sin ninguna restricción de acceso: descartada porque la información de stock, ventas y deudas de terceras personas es sensible.
- **Consecuencias:** Se reformula RNF-08 y se actualizan el mapa de navegación de `docs/09-interfaz-usuario.md` y los supuestos de `docs/01-alcance.md`. Quedan dos puntos a verificar con un prototipo mínimo antes de implementar: (1) el script debe pertenecer a la cuenta de Silvia, o transferirse, para publicarse con acceso restringido a ella; (2) el comportamiento de Apps Script cuando el celular tiene varias cuentas de Google con sesión abierta.
- **Relacionado con:** RNF-08, DEC-001, `docs/10-alternativas-de-solucion.md`

---

### DEC-007 — Una rama por tarea, desde `main` actualizada, fusionada con merge commit

- **Fecha:** 2026-11-20
- **Estado:** Cerrada
- **Participantes:** Usuario (responsable del análisis y coordinación del proyecto)
- **Contexto:** Se venía reutilizando la rama `docs/UI` para varias tareas y se acumularon ramas ya fusionadas sin borrar. Al separar el trabajo de autenticación y limpieza, se comprobó que reutilizar una rama larga obliga a verificar a mano qué commits están o no en `main`, y que un "squash and merge" reescribiría los commits y generaría conflictos en las ramas que parten de ellos.
- **Decisión:** Cada tarea (normalmente una Issue) tiene su propia rama, creada desde `main` actualizada (`git checkout main`, `git pull`) y nombrada con el patrón `docs/<tarea>` (por ejemplo, `docs/UI-03`). Se integra con un Pull Request usando **"Create a merge commit"**, nunca squash ni rebase. Después del merge se actualiza `main` y se borra la rama, local y remota, con `git branch -d`, que se niega a borrar si hay commits sin fusionar.
- **Alternativas consideradas:**
  - Reutilizar una rama larga para varias tareas (`docs/UI`): descartada porque mezcla trabajo nuevo con commits ya fusionados y complica el historial de cada PR.
  - Squash and merge: descartada porque rompe la ascendencia de los commits y genera conflictos en las ramas derivadas.
- **Consecuencias:** Quedan eliminadas las ramas ya fusionadas (`docs/UI`, `docs/UI-acceso-y-limpieza`, `docs/CU`, `docs/CU-HU-17-19`, `docs/alcance`, `docs/requisitos`, `diagramas`). Se recomienda activar en GitHub "Automatically delete head branches" (pendiente de confirmar por el usuario). La rama `docs/add-wireframe-link` no está fusionada y se decide aparte.
- **Relacionado con:** DEC-005, Issue #29

---

### DEC-008 — Conversar los puntos abiertos antes de redactar un entregable

- **Fecha:** 2026-11-20
- **Estado:** Cerrada
- **Participantes:** Usuario (responsable del análisis y coordinación del proyecto)
- **Contexto:** Al iniciar la ficha UI-03 se redactó el documento completo y se dejó al final una lista de "puntos a validar". Varios de esos puntos podían modificar documentos ya cerrados (RN16, RF-CAT-10, RF-STK-12), por lo que debían resolverse antes de escribir.
- **Decisión:** Cuando una tarea tenga decisiones sin definir o inconsistencias con documentos cerrados, no se redacta en los archivos. Primero se conversa en el chat y se hacen las preguntas necesarias; cuando haya información suficiente, se pide una confirmación final antes de redactar. Los documentos no incluyen secciones de dudas pendientes: lo resuelto queda como decisión (`DECISIONES.md`) o como requisito.
- **Alternativas consideradas:**
  - Redactar con una sección de "puntos a validar" al final: descartada porque deja dudas dentro de entregables que se delegan (por ejemplo, a Gabi) y puede propagar supuestos sin validar.
  - Que el asistente decida por defecto todo lo no definido: descartada porque algunas decisiones modifican requisitos y reglas ya aprobados.
- **Consecuencias:** Se espera una etapa de preguntas antes de cada ficha o documento nuevo. Los detalles menores con una opción razonable por defecto se resuelven y se informan sin consulta previa. Aplica también a quien colabore con el repositorio.
- **Relacionado con:** DEC-003, Issue #29

---

### DEC-009 — Las variantes se inactivan y se reactivan; no se eliminan

- **Fecha:** 2026-11-24
- **Estado:** Cerrada
- **Participantes:** Usuario (responsable del análisis y coordinación del proyecto)
- **Contexto:** Al diseñar el formulario de producto (UI-03) se detectó que RF-STK-12 habla de "corregir productos y variantes", pero ningún requisito definía cómo corregir o retirar una variante cargada por error. Los productos (RF-CAT-12) y los valores de catálogo (RF-CAT-20) sí se inactivan. Una variante errónea quedaría para siempre como "Agotada" o "Sin cantidad asignada" y, por HU-06, el sistema sugeriría reponer algo inexistente.
- **Decisión:** Las variantes se inactivan y se reactivan, igual que los productos. Una variante inactiva conserva su cantidad, ventas e historial; no se ofrece en ventas nuevas ni en búsquedas normales; no admite asignaciones ni correcciones de stock; y su combinación de atributos sigue ocupada (se ofrece reactivarla). Se advierte antes de inactivar una variante con stock o que sea la única activa. Se crean HU-20 y CU-20, RF-CAT-25 a RF-CAT-28, RF-STK-21, RF-VTA-23, RN46 y RN47, y se extienden RF-BUS-09 y RF-BUS-10 a las variantes.
- **Alternativas consideradas:**
  - Editar los atributos de una variante ya cargada: descartada porque, si tiene ventas, altera el historial, algo que el proyecto evita en todos sus requisitos (RN14, RN17, RN35).
  - No hacer nada en el MVP: descartada porque deja variantes inexistentes figurando como agotadas y distorsiona la decisión de reposición.
- **Consecuencias:** Se modifican `04-requisitos.md`, `05-reglas-de-negocio.md`, `06-historias-de-usuario.md`, `07-casos-de-uso.md` y las fichas UI-01, UI-02 y UI-03. Queda pendiente reflejar el estado de variante en el modelo de datos.
- **Relacionado con:** DEC-003, RN17, RN44, HU-06, `docs/09-interfaz-usuario.md`

---

### DEC-010 — Criterios del formulario de producto

- **Fecha:** 2026-11-24
- **Estado:** Cerrada
- **Participantes:** Usuario (responsable del análisis y coordinación del proyecto)
- **Contexto:** Al preparar la ficha UI-03 surgieron cuatro puntos sin definir o con redacción ambigua en los requisitos.
- **Decisión:**
  - **"No aplica" se mantiene en su lectura literal (RN16):** si un producto no requiere talle, género o color, se registra con una única variante. El volumen de esos productos es bajo y no justifica controlarlos por separado. Si hace falta distinguir colores, se registran productos distintos.
  - **Alta rápida de valores de catálogo desde el formulario de producto.** RNF-04 se aclara: separa el mantenimiento de catálogos (consultar, renombrar, ordenar, desactivar y reactivar), no el alta de un valor nuevo.
  - **El precio vigente debe ser un número mayor a cero** (RF-CAT-07, RN48).
  - **La marca es opcional y de texto libre** (RF-CAT-02); la sección 4.1 de requisitos, que decía que formaba parte de la identificación del producto, se corrige.
  - **Administración es un menú simple** (UI-14) con tres entradas: Nuevo producto, Catálogos y Carga inicial de stock.
- **Alternativas consideradas:**
  - "No aplica" por atributo, con variantes que se multiplican por los atributos que sí aplican: descartada porque no hay necesidad real de controlar por separado esos productos y exigiría reescribir RN16 y RF-CAT-10.
  - Alta de valores solo en el apartado de Catálogos: descartada porque obliga a salir del formulario y puede perder los datos ya ingresados, justo cuando aparecen colores o estampados nuevos en cada reposición.
  - Permitir precio cero: descartada para evitar productos vendibles sin precio.
- **Actualización:** el menú de Administración quedó con dos entradas (DEC-012).
- **Consecuencias:** Se modifican RF-CAT-02, RF-CAT-07, RNF-04, la sección 4.1 de requisitos, RN48 y los casos de uso CU-01 y CU-18. Una consecuencia de la lectura literal de RN16: un producto con variante única activa no ofrece "Agregar variante"; si se cargó por error, se inactiva (CU-20) y se agrega la correcta.
- **Relacionado con:** RN16, RF-CAT-10, DEC-009, `docs/09-interfaz-usuario.md`

---

### DEC-011 — Asignación y reposición de stock en una pantalla propia (UI-05)

- **Fecha:** 2026-12-03
- **Estado:** Cerrada
- **Participantes:** Usuario (responsable del análisis y coordinación del proyecto)
- **Contexto:** Al preparar la ficha UI-05 surgieron tres puntos: si la asignación de cantidades debía resolverse dentro del formulario de producto (UI-03) o en una pantalla aparte; cómo registrar la llegada de mercadería de una variante que ya tiene cantidad, algo que ningún requisito contemplaba (la asignación es solo para variantes sin cantidad, y la corrección exigía ingresar el total); y cuál es la lista de motivos de corrección que RN19 y RF-STK-13 dejaban pendiente.
- **Decisión:**
  - **UI-03 y UI-05 se mantienen separadas.** UI-03 define qué variantes existen; UI-05 cuántas hay de cada una. Al guardar un alta o nuevas variantes, UI-03 ofrece "Asignar cantidades ahora", que va directo a UI-05 con un toque; también se puede hacer después desde UI-02.
  - **Asignar varias variantes:** campo por variante, atajo "Misma cantidad para todas" y edición individual. Las filas vacías quedan "Sin cantidad asignada"; el cero es válido.
  - **La reposición de una variante existente es una corrección.** Al corregir se puede indicar la cantidad final o sumar o restar unidades (RF-STK-22); el sistema muestra el resultado y no permite que sea menor a cero. En "Sumar" se propone el motivo "Reposición de mercadería". La acción de UI-02 se llama "Corregir o reponer stock".
  - **Motivos de corrección (lista cerrada, sin texto libre):** Conteo físico, Error de carga, Mercadería dañada o perdida, Reposición de mercadería y Otro.
- **Alternativas consideradas:**
  - Ingresar las cantidades dentro de UI-03: descartada porque tipear una cantidad por variante es lo mismo en ambas pantallas y, en cambio, sumaría un formulario por talle a una pantalla que ya tiene los datos del producto y el generador de variantes.
  - Una acción propia de "Reponer", separada de la corrección: descartada para no duplicar la pantalla ni crear un segundo mecanismo para modificar cantidades.
  - Dejar la corrección solo con la cantidad final: descartada porque obliga a calcular el total en cada reposición y deja espacio a errores de cuenta.
  - Motivo "Devolución" en lugar de "Otro": descartado porque no hay evidencia de que ocurra y una devolución de una venta también afecta las ventas registradas, no solo el stock. Si se devuelve toda una venta corresponde anularla (CU-13). El caso de la devolución parcial o el cambio de talle, si resultara frecuente, se trata como un requisito del módulo de ventas.
  - Quitar "Otro" para no tener un motivo comodín: descartado porque obliga a elegir el motivo menos malo y ensucia el historial.
- **Consecuencias:** Se modifican RF-STK-06, la sección 4.1 de requisitos, HU-04, CU-04 (nueva excepción E8), las fichas UI-02 y UI-03, el inventario y el mapa de navegación; se agrega RF-STK-22 y la ficha UI-05. El historial de correcciones (UI-06) incluirá las reposiciones, por lo que su ficha debe contemplarlo. Queda anotado consultar a Silvia cómo trata las devoluciones y los cambios. El ajuste del nombre de la acción de UI-02 debe sumarse al ajuste del wireframe UI-02 de Gabi.
- **Relacionado con:** HU-03, HU-04, CU-03, CU-04, RN19, RN20, RF-STK-22, DEC-009, DEC-010, `docs/09-interfaz-usuario.md`

---

### DEC-012 — La carga inicial se hace una sola vez desde la planilla, no desde una pantalla

- **Fecha:** 2026-12-08
- **Estado:** Cerrada
- **Participantes:** Usuario (responsable del análisis y coordinación del proyecto)
- **Contexto:** El inventario de pantallas preveía UI-04 para que la propietaria subiera una planilla. En la práctica, la primera carga la hará el responsable de la implementación, para que Silvia empiece con sus productos ya cargados y después solo registre lo nuevo con UI-03. Además, DEC-006 reserva la aplicación a la cuenta de Silvia.
- **Decisión:**
  - **La carga se hace desde Google Sheets** con un menú de Apps Script que valida e importa. UI-04 deja de ser una pantalla y el menú de Administración queda con dos entradas.
  - **Una sola importación**, permitida solo si no hay productos registrados. La planilla puede completarse en varios días.
  - **Los valores de catálogo se importan desde una pestaña "Listas".**
  - **Una fila por variante.** Las filas con el mismo nombre, marca y categoría son un producto, y deben coincidir en precio, grupo y temporada.
  - **La temporada es obligatoria** en todo producto, también en el alta desde la aplicación.
- **Alternativas consideradas:**
  - Pantalla de carga en la aplicación: descartada porque exige construir la subida del archivo, los errores y sus estados para algo que se usa una vez, y obliga a que quien carga entre a la aplicación.
  - Cargar producto por producto con UI-03: descartada por el volumen (hasta unos 100 productos, cada uno con varias variantes).
  - Escribir directo en las hojas de datos: descartada porque saltea las validaciones y la generación del código interno (ver `docs/10-alternativas-de-solucion.md`).
  - Importar por tandas: descartada porque obliga a controlar duplicados contra lo ya cargado y no aporta nada, ya que la planilla puede completarse de a poco.
- **Consecuencias:** Se crea `docs/11-carga-inicial.md` y cambian HU-01, HU-02, HU-16, CU-01, CU-02 (actor nuevo: responsable de la implementación), CU-18, RF-CAT-05, la ficha UI-03, el inventario y el mapa de navegación. RF-STK-10, RF-STK-11, RN21 y el alcance aprobado no cambian. Quien carga necesita permiso de edición sobre la planilla de Silvia. Antes de la carga hay que contar la mercadería y fijar una fecha de arranque; el script debe desarrollarse y probarse sobre una copia.
- **Relacionado con:** DEC-006, DEC-010, HU-02, CU-02, RN21, `docs/11-carga-inicial.md`
- **Actualización:** el menú de Administración pasó a tener tres entradas (DEC-013).

---

### DEC-013 — Acceso al historial de correcciones y filtro por motivo (UI-06)

- **Fecha:** 2026-12-08
- **Estado:** Cerrada
- **Participantes:** Usuario (responsable del análisis y coordinación del proyecto)
- **Contexto:** HU-19 y CU-19 permiten consultar el historial completo, pero ninguna pantalla daba acceso a él: solo se llegaba desde una variante en UI-02. Además, al incluir las reposiciones (DEC-011), las diferencias de stock podían quedar tapadas entre ellas, y RF-STK-18 no permitía filtrar por motivo.
- **Decisión:**
  - **El historial se abre desde dos lugares:** una tercera entrada en Administración, "Historial de correcciones" (sin filtros), y "Ver historial" de una variante en UI-02 (filtrado por ella).
  - **Se puede filtrar por motivo,** además de por producto o variante y por fecha o período.
- **Alternativas consideradas:**
  - Acceso solo desde la variante: descartada porque para ver todos los cambios habría que entrar por un producto cualquiera y quitar los filtros, un camino difícil de descubrir y de recordar en una consulta poco frecuente.
  - Filtros sin motivo: descartada porque obliga a leer cada registro para apartar las reposiciones.
- **Consecuencias:** Se modifican RF-STK-18, las secciones 4 y 4.1 de requisitos (se cierra el tema pendiente 4.2), HU-19, CU-19, el inventario, el mapa de navegación y la ficha UI-02; se agrega la ficha UI-06. El modelo de datos debe guardar la fecha y la hora de cada corrección.
- **Relacionado con:** HU-19, CU-19, RF-STK-17 a RF-STK-20, RN20, DEC-011, DEC-012, `docs/09-interfaz-usuario.md`

---

### DEC-014 — Mantenimiento de catálogos: sin eliminación, "No aplica" reservado y orden de talles (UI-07)

- **Fecha:** 2026-12-10
- **Estado:** Cerrada
- **Participantes:** Usuario (responsable del análisis y coordinación del proyecto)
- **Contexto:** Al preparar la ficha UI-07 surgieron cuatro puntos. El criterio 7 de HU-17 daba a entender que un valor sin uso podía eliminarse, en contra de RN41 y de CU-17 (E5). Ningún requisito impedía crear un valor llamado "No aplica", aunque talle, género y color lo admiten siempre sin cargarlo (`11-carga-inicial.md`). El orden de los talles (RF-CAT-18) no tenía un mecanismo cómodo en el celular, y se evaluó quitarlo por la complejidad que agrega. Por último, CU-17 pedía resumen y confirmación para cualquier cambio, incluso los que se deshacen con un toque.
- **Decisión:**
  - **Ningún valor de catálogo se elimina,** aunque no esté en uso. Un nombre mal escrito se corrige renombrándolo.
  - **"No aplica" queda reservado** (RN49): no figura en los catálogos y no puede usarse como nombre al agregar ni al renombrar.
  - **El orden de los talles se mantiene y se define con un solo control, "Ubicar después de…",** que ofrece los talles activos en orden más la opción "Al principio". Sirve para el alta, con el final propuesto por defecto, y para mover un talle existente. Un talle desactivado conserva su posición.
  - **Solo se confirman el cambio de nombre y la desactivación,** con un resumen que indica cuántos productos usan el valor. La reactivación y el cambio de posición se aplican directo, con un aviso.
  - Los valores desactivados se muestran al final de cada catálogo, en una sección aparte.
- **Alternativas consideradas:**
  - Permitir eliminar valores sin uso: descartada para mantener una sola regla (RN41); el renombre ya cubre el error de escritura.
  - Ordenar los talles alfabéticamente y quitar RF-CAT-18 y RN43: descartada porque los talles mezclan meses, años y números. El orden alfabético da "1 año, 10, 12, 12 meses, 18 meses, 2 años…", y uno numérico tampoco sirve, porque pone "1 año" antes que "3 meses". Ese orden aparecería en el generador de variantes, en el detalle del producto y en los filtros.
  - Definir la posición solo al crear el talle: descartada porque un talle mal ubicado no podría corregirse, y moverlo reutiliza el mismo control.
  - Flechas para subir y bajar, o arrastrar: descartadas porque las flechas piden un toque por posición y arrastrar depende de un gesto incómodo en el celular.
  - Confirmar todos los cambios, como decía CU-17: descartada porque reactivar y mover un talle se deshacen con un toque.
- **Consecuencias:** Se modifican HU-16, HU-17, CU-16 (nueva excepción E7), CU-17 (pasos 3 a 5 y nueva excepción E8), la sección 4.1 de requisitos, la ficha UI-03 y el inventario; se agregan RN49 y la ficha UI-07. RF-CAT-18 y RN43 no cambian. El modelo de datos debe guardar la posición de cada talle y el estado de cada valor de catálogo. El diseño de UI-07 queda para asignar a Gabi.
- **Relacionado con:** HU-16, HU-17, CU-16, CU-17, RF-CAT-18, RN41 a RN43, RN49, DEC-010, DEC-012, `docs/09-interfaz-usuario.md`

---

### DEC-015 — Registro de ventas: acceso desde Ventas, dos pasos e importes exactos (UI-08)

- **Fecha:** 2026-12-15
- **Estado:** Cerrada
- **Participantes:** Usuario (responsable del análisis y coordinación del proyecto)
- **Contexto:** Al preparar la ficha UI-08 surgieron varios puntos. En el mapa de navegación, "Nueva venta" salía de Buscar. Esa flecha se dibujó con el mapa (2026-11-02), sin un motivo registrado, mientras que la sección Ventas solo llevaba al listado. CU-07 pedía en el paso 7 que los importes "cubran" el total y en E5 que "coincidan". Ningún documento decía qué hacer si una prenda está en el local pero el sistema la muestra agotada, ni si una venta fiada admite un pago en el momento. HU-09 y RN07 podían leerse como si solo el teléfono fuera obligatorio, en contra del relevamiento (sección 8.1) y de CU-09. CU-07 E4 aceptaba un descuento del 100 %, que deja la venta con total cero. Por último, nada fijaba el formato del teléfono que identifica a la persona (RN09).
- **Decisión:**
  - **Una venta nueva se inicia solo desde Ventas,** con el botón "Nueva venta" del listado. No hay acceso desde Buscar.
  - **La pantalla tiene dos pasos:** productos y total, y pago (cobrada o fiado). El paso 2 muestra el total, por lo que no hay un resumen aparte antes de confirmar. "Cobrada" viene marcada.
  - **Los productos se agregan con un buscador propio de la venta,** con autocompletado por nombre o código interno. Las variantes agotadas o sin cantidad se muestran deshabilitadas.
  - **Una prenda sin stock suficiente ofrece "Corregir stock"** (o "Asignar stock"), que abre UI-05 y vuelve a la venta sin perder lo cargado.
  - **Los importes de los medios de pago suman exactamente el total, sin vuelto** (RN52). Con un medio, el importe se completa solo; con dos o más, el último se completa con lo que falta.
  - **Una transferencia se propone como "Acreditada".** Si se marca "Pendiente", toda la venta queda pendiente de confirmación.
  - **El fiado deja pendiente el total completo.** Un pago en el momento se registra después, como un pago de la deuda (CU-12).
  - **Datos válidos:** precio aplicado mayor a cero (RN50); descuento mayor a 0 y menor a 100, redondeado al peso entero (RN51); nombre, apellido y teléfono obligatorios (RN07), y teléfono de 10 dígitos, sin 0 ni 15 (RN53).
- **Alternativas consideradas:**
  - Iniciar la venta también desde Buscar: descartada porque Buscar responde consultas y la venta se registra al final, con la prenda ya elegida. Un solo acceso, desde Ventas, es más fácil de recordar.
  - Agregar productos desde Buscar con "agregar a la venta": descartada porque mezcla dos tareas en una pantalla.
  - Un resumen final antes de confirmar: descartado porque el paso 2 ya muestra el total y los medios de pago, y sumaría un toque en cada venta.
  - Salir de la venta para corregir el stock y empezar de nuevo: descartada porque la clienta está esperando.
  - Registrar el importe entregado y calcular el vuelto: descartada porque el vuelto no cambia el importe de la venta y agrega un dato que no se usa.
  - "Pendiente" sin opción marcada de entrada: descartada porque agrega un toque a la mayoría de las ventas, cobradas por transferencia ya acreditada.
  - Permitir un pago parcial dentro de la venta fiada: descartada para no mezclar los módulos de ventas y de pagos en una misma pantalla; el pago se registra con un paso más.
- **Consecuencias:** Se modifican HU-09, RN07, CU-03 y CU-04 (paso 1), CU-07 (pasos 5 a 7 y excepciones E1, E3, E4 y E5), CU-09 (E1, E2 y nueva excepción E9), CU-11 (nueva excepción E5), la relación entre casos de uso, la sección 4.1 de requisitos, la ficha UI-05, el inventario y el mapa de navegación; se agregan RN50 a RN53 y la ficha UI-08. El diseño de UI-08 queda para asignar a Gabi. El wireframe de UI-01 no tiene un acceso a ventas, por lo que no requiere ajustes.
- **Relacionado con:** HU-07, HU-09, CU-07, CU-09, CU-11, RF-STK-16, RF-VTA-01 a RF-VTA-16, RF-FIA-01 a RF-FIA-03, RN07, RN09, RN50 a RN53, DEC-004, DEC-011, `docs/09-interfaz-usuario.md`

---

### DEC-016 — Listado y detalle de ventas: estados, hora de registro y resumen de productos (UI-09)

- **Fecha:** 2026-12-22
- **Estado:** Cerrada
- **Participantes:** Usuario (responsable del análisis y coordinación del proyecto)
- **Contexto:** Al preparar la ficha UI-09 surgieron varios puntos. CU-15 filtraba por tres estados (pendiente de confirmación, fiada y anulada), pero las ventas cobradas no tenían estado ni filtro, y una fiada puede tener saldo, pagos parciales o estar totalmente pagada. RN32 llama "cancelada" a esa última, y la palabra se confunde con "anulada". RF-VTA-09 y RN25 registran solo la fecha de la venta, por lo que no hay un orden entre las ventas de un mismo día, que el listado necesita. Los filtros de RF-VTA-20 (período, estado y medio de pago) no permiten buscar por producto ni por Cliente, y Silvia necesita reconocer una venta para confirmarla o anularla. Por último, RF-VTA-21 pedía solo la persona asociada en una venta fiada, pero CU-14 necesita saber qué pagos recibió, y RF-ANU-05 habla de un "total de ventas válidas" sin pedir que el listado lo muestre.
- **Decisión:**
  - **Cinco estados visibles, con un único texto por venta (RN54):** Cobrada, Pendiente de confirmación, Fiada, Fiada pagada y Anulada. "Fiada pagada" es el nombre visible de lo que RN32 llama venta cancelada.
  - **El filtro de estado ofrece Cobrada, Pendiente de confirmación, Fiada y Anulada.** "Fiada" incluye las "Fiada pagada". Los filtros de período ("Todas", "Hoy", "Últimos 7 días", "Últimos 30 días" y "Elegir fechas") y de medio de pago se combinan con él. Una venta fiada no tiene medios de pago y no aparece al filtrar por medio.
  - **Las ventas registran fecha y hora** (RN25, RF-VTA-09); el listado se ordena por ambas y muestra "Hoy 18:42".
  - **Cada tarjeta del listado resume los productos** (el primero y "y N más") y, en las fiadas, el nombre del Cliente. No se agregan filtros por producto ni por Cliente.
  - **El listado no muestra totales de ventas.**
  - **El detalle de una venta fiada muestra cuánto se pagó y cuánto falta,** según los pagos aplicados (RN30), y da acceso a la cuenta corriente del Cliente (UI-11).
  - **Acciones del detalle según el estado:** "Confirmar transferencia" solo en una venta pendiente de confirmación; "Anular venta" en toda venta no anulada, con CU-14 si es fiada con pagos; ninguna en una anulada.
- **Alternativas consideradas:**
  - Dejar las cobradas sin estado ni filtro, como en CU-15: descartada porque con ninguna opción elegida se ven todas, pero no se pueden ver solo las cobradas, que son la mayoría.
  - Llamar "Cancelada" a la fiada pagada, como RN32: descartada porque se confunde con "Anulada" en una pantalla donde las dos conviven.
  - Ordenar solo por fecha: descartada porque las ventas de un día quedan sin un orden estable, justo en la franja de más movimiento.
  - Agregar filtros por producto y por Cliente: descartada para no ampliar RF-VTA-20; el resumen en la tarjeta resuelve el reconocimiento y las ventas de un Cliente están en su cuenta corriente.
  - Mostrar una línea con el total de las ventas del período: descartada porque ningún requisito la pide y habría que definir cómo se tratan las fiadas, las pendientes y las anuladas.
  - Mostrar solo la persona en las fiadas, sin pagos: descartada porque CU-14 y la decisión de anular necesitan ver qué se pagó.
- **Consecuencias:** Se modifican RN25, HU-07 (criterio 4), HU-15, CU-07, CU-09, CU-15 (pasos 1 a 3 y excepción E2), la relación entre casos de uso, la sección 4.1 de requisitos, el inventario y el mapa de navegación; se agrega RN54 y la ficha UI-09. RF-VTA-09, RF-VTA-19 y RF-VTA-21 no cambian de texto: la hora, el resumen y los importes pagado y pendiente se registran en la sección 4.1. El modelo de datos debe guardar la fecha y hora de cada venta, y el estado de cobro de la venta debe poder derivarse (RN54). RF-PAG-02 sigue registrando solo la fecha de cada pago; la cuenta corriente (UI-11) deberá revisar si necesita la hora. El diseño de UI-09 queda para asignar a Gabi.
- **Relacionado con:** HU-15, CU-15, CU-08, CU-10, CU-13, CU-14, RF-VTA-09, RF-VTA-18 a RF-VTA-21, RF-ANU-05, RN25, RN27, RN32, RN54, DEC-015, `docs/09-interfaz-usuario.md`
