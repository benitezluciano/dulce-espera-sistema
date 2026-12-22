# Estado actual

**Última actualización:** 2026-12-22
**Versión / hito actual:** Mapa de navegación, inventario de pantallas, fichas UI-01 a UI-03 y UI-05 a UI-09 (completas las de la Entrega 1), especificación de la carga inicial y decisiones hasta DEC-016. Los wireframes de UI-01 a UI-03 están en Figma. La Issue coordinadora de UI es #29.

## Objetivo del momento
Avanzar el diseño de UI-05 a UI-09 con Gabi y seguir con las fichas de VTA, FIA, PAG y ANU (UI-10 a UI-13). Se trabaja con una rama por tarea (DEC-007) y se conversan los puntos abiertos antes de redactar (DEC-008).

## En curso
- [ ] Gabi: wireframe de UI-05 y ajustes de UI-02 y UI-03 por DEC-011. Sumar en UI-03 la temporada como campo obligatorio (DEC-012).

## Pendiente (en orden de prioridad)
1. Asignar a Gabi el diseño de UI-06, con la tercera entrada del menú de Administración (DEC-013), de UI-07 (DEC-014), de UI-08 (DEC-015) y de UI-09 (DEC-016).
2. Fichas y wireframes de VTA, FIA, PAG y ANU (UI-10 a UI-13), según el alcance de #29; los wireframes de UI-08 en adelante.
3. Redactar el Modelo de Datos (`docs/08-modelo-de-datos.md` y `diagramas/er.puml` siguen siendo la plantilla vacía), con el estado activo/inactivo de productos, variantes y valores de catálogo, la posición de los talles, la fecha y hora de cada corrección y de cada venta, el estado de cobro de cada venta (derivable según RN54), el precio aplicado por ítem y el teléfono normalizado del Cliente, y el diagrama de casos de uso (`diagramas/casos-de-uso.puml`, también plantilla).
4. Armar un prototipo de Apps Script: puntos abiertos de DEC-006 y script de carga inicial (`docs/11-carga-inicial.md`), probado sobre una copia.
5. Planificar el conteo de mercadería y la fecha de arranque.
6. Definir la lista de motivos de anulación.
7. Preguntar a Silvia cómo trata las devoluciones y los cambios; avisarle que las variantes se pueden inactivar y que la carga inicial no la hará ella.
8. Registrar acá los números de los sub-issues de #29 y crear los que falten.
9. Activar en GitHub "Automatically delete head branches".

## Bloqueado
- Ninguno por el momento.

## Cerrado recientemente
- Ficha UI-09 (listado y detalle de ventas), RN54 y DEC-016.
- PR #59: ficha UI-08 (nueva venta), RN50 a RN53 y DEC-015.
- PR #56: ficha UI-07 (catálogos), RN49 y DEC-014.
- Ficha UI-06 (historial de correcciones), filtro por motivo y acceso desde Administración (DEC-013).
- Carga inicial definida (DEC-012): `docs/11-carga-inicial.md`; UI-04 deja de ser una pantalla.
- PR #48: ficha UI-05, RF-STK-22 y DEC-011.

## Próximo paso concreto
Mergear el PR de `docs/UI-09`, crear los sub-issues de #29 para el diseño de UI-08 y UI-09 y asignárselos a Gabi, y crear la rama de UI-10 desde `main` actualizada para conversar sus puntos abiertos.

## Dudas / riesgos abiertos
- La importación debe terminar dentro de los 6 minutos de ejecución de Apps Script; falta comprobarlo con la prueba.
- Definir si quien implementa conserva el permiso de edición sobre la planilla de Silvia después de la carga.
- DEC-006 depende de dos supuestos de Apps Script sin verificar: el script debe pertenecer a la cuenta de Silvia y debe funcionar con varias cuentas de Google en el celular.
- El alcance aprobado (`01-alcance.md`) no menciona la inactivación de variantes. Está cubierta por "administrar productos y sus variantes" (sección 5.1).
- `main` no tiene protección de rama. El push directo se usa solo para cambios mínimos.

## Enlaces útiles
- [DECISIONES.md](./DECISIONES.md)
- [BITACORA.md](./BITACORA.md)
- [docs/04-requisitos.md](../docs/04-requisitos.md)
- [docs/06-historias-de-usuario.md](../docs/06-historias-de-usuario.md)
- [docs/07-casos-de-uso.md](../docs/07-casos-de-uso.md)
- [docs/09-interfaz-usuario.md](../docs/09-interfaz-usuario.md)
- [docs/11-carga-inicial.md](../docs/11-carga-inicial.md)
