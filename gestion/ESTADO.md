# Estado actual

**Última actualización:** 2026-12-07
**Versión / hito actual:** `main` incluye el mapa de navegación, el inventario de pantallas, las fichas UI-01 a UI-03 y UI-05, y las decisiones hasta DEC-011. Los wireframes de UI-01 a UI-03 están en Figma. La Issue coordinadora de UI es #29.

## Objetivo del momento
Completar las fichas de UI de la Entrega 1 (UI-04, UI-06 y UI-07). Se trabaja con una rama por tarea (DEC-007) y se conversan los puntos abiertos antes de redactar (DEC-008).

## En curso
- [ ] Ficha UI-04: definir primero cómo se hace la carga inicial de stock.
- [ ] Gabi: wireframe de UI-05 y ajustes de UI-02 y UI-03 por DEC-011 (texto del sub-issue preparado).

## Pendiente (en orden de prioridad)
1. Fichas UI-06 (historial, que incluye las reposiciones) y UI-07 (catálogos).
2. Fichas y wireframes de VTA, FIA, PAG y ANU (UI-08 a UI-13), según el alcance de #29.
3. Redactar el Modelo de Datos (`docs/08-modelo-de-datos.md` y `diagramas/er.puml` siguen siendo la plantilla vacía), con el estado activo/inactivo de productos y variantes, y el diagrama de casos de uso (`diagramas/casos-de-uso.puml`, también plantilla).
4. Armar un prototipo mínimo de Apps Script para verificar los puntos abiertos de DEC-006.
5. Definir la lista de motivos de anulación.
6. Preguntar a Silvia cómo trata las devoluciones y los cambios, y avisarle que las variantes se pueden inactivar.
7. Registrar acá los números de los sub-issues de #29 y crear los que falten.
8. Activar en GitHub "Automatically delete head branches".

## Bloqueado
- La ficha UI-04 espera la decisión sobre el mecanismo de la carga inicial.

## Cerrado recientemente
- PR #48: ficha UI-05, RF-STK-22 y DEC-011. Rama `docs/UI-05` borrada.
- PR #46: wireframe de UI-03 y actualización de los de UI-01 y UI-02.
- PR #43 y #44: ficha UI-03, inactivación de variantes (DEC-009) y criterios del formulario de producto (DEC-010).

## Próximo paso concreto
Decidir cómo se hace la carga inicial: desde Google Sheets con un script de Apps Script, o desde una pantalla de la aplicación. Con eso resuelto, crear la rama `docs/UI-04` desde `main`.

## Dudas / riesgos abiertos
- El mecanismo de la carga inicial puede modificar RF-STK-10 y RF-STK-11, RN21, HU-02, CU-02, el alcance (sección 5.2) y el inventario de pantallas.
- La carga inicial necesita un conteo físico y una fecha de arranque, para que las ventas hechas mientras tanto no desajusten el stock.
- DEC-006 depende de dos supuestos de Apps Script sin verificar: el script debe pertenecer a la cuenta de Silvia y debe funcionar con varias cuentas de Google en el celular.
- El alcance aprobado (`01-alcance.md`) no menciona la inactivación de variantes. Está cubierta por "administrar productos y sus variantes" (sección 5.1).
- `main` no tiene protección de rama. El push directo se usa solo para cambios mínimos, como este registro de gestión.

## Enlaces útiles
- [DECISIONES.md](./DECISIONES.md)
- [BITACORA.md](./BITACORA.md)
- [docs/04-requisitos.md](../docs/04-requisitos.md)
- [docs/06-historias-de-usuario.md](../docs/06-historias-de-usuario.md)
- [docs/07-casos-de-uso.md](../docs/07-casos-de-uso.md)
- [docs/09-interfaz-usuario.md](../docs/09-interfaz-usuario.md)
