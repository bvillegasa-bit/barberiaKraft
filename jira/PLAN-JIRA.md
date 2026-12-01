# Plan Jira — Barbería Kraft (G6)

> Proyecto base: `barberia-kraft`. **Project key CSV: `BK`** (cambiar por la key real antes de importar si difiere).

## Equipo G6

| Nombre | Rol | Responsabilidad |
|---|---|---|
| Villegas Arceles, Bernabé Alberto | Líder / Product Owner | Dirección, prototipo, QA/despliegue e informe; revisor final. |
| Armas Morante, Deyvi Smith | Programador | HU11-HU15 e informe AIBO (nombre corregido; en portada aparece “Armas Mortante”). |
| Quispe Venegas, Fernando Daniel | Programador | HU01-HU10. |
| Salas Ampuero, Cielo Almendra | QA / Gestora de Calidad | Criterios de aceptación y métricas; QA HU impares y E2E formal. |
| Carbajal Ocmin, Jhon Antonio | QA / Tester | Descripción de HU, QA HU pares y matriz ISO 25010 (4 tareas QA, una por sprint). |

## Lista única de responsables ( Assignee del CSV )

- Bernabé Villegas Arceles (Líder / Product Owner)
- Quispe Venegas, Fernando Daniel (Programador)
- Armas Morante, Deyvi Smith (Programador)
- Salas Ampuero, Cielo Almendra (QA / Gestora de Calidad)
- Carbajal Ocmin, Jhon Antonio (QA / Tester)

## Sprints y avance

**Fórmula:** `% avance = (Story Points Done / Story Points totales del sprint) × 100`.
**Regla:** se excluyen los 4 epics (sin Story Points ni Progreso %); se incluyen las 4 tareas QA nuevas.

| Sprint | Fechas | Objetivo | HUs/Tareas | Puntos | Done | Responsables | % Avance |
|---|---|---|---|---|---:|---|---:|
| Sprint 1 | Según hist_hus_raw.txt (Iteración 1) | Entregar MVP de consulta, registro y sesión | HU01, HU03, HU04, HU05, HU07 + QA S1 | 20 | 20 | Quispe Venegas, Fernando Daniel; Salas Ampuero, Cielo Almendra; Carbajal Ocmin, Jhon Antonio; Bernabé Villegas Arceles | 100.00% |
| Sprint 2 | Según hist_hus_raw.txt (Iteración 2) | Gestión operativa de servicios, ocupación y clientes | HU02, HU08, HU09, HU13, HU15 + QA S2 | 18 | 18 | Quispe Venegas, Fernando Daniel; Armas Morante, Deyvi Smith; Salas Ampuero, Cielo Almendra; Carbajal Ocmin, Jhon Antonio; Bernabé Villegas Arceles | 100.00% |
| Sprint 3 | Según hist_hus_raw.txt (Iteración 3) | Promociones e historial de atención | HU06, HU10, HU11, HU12, HU14 + QA S3 | 18 | 18 | Quispe Venegas, Fernando Daniel; Armas Morante, Deyvi Smith; Salas Ampuero, Cielo Almendra; Carbajal Ocmin, Jhon Antonio; Bernabé Villegas Arceles | 100.00% |
| Sprint 4 | 17-24 nov 2026 | Cierre, hardening y entrega final | 8 tareas Done + 4 pendientes (3.3/3.4, seed, E2E formal, QA S4) | 37 | 26 | Bernabé Villegas Arceles; Quispe Venegas, Fernando Daniel; Armas Morante, Deyvi Smith; Salas Ampuero, Cielo Almendra; Carbajal Ocmin, Jhon Antonio | 70.27% |
| **Total** | - | - | 15 HU + 15 tareas (11 cierre + 4 QA); 4 epics excluidos | **93** | **82** | G6 (5 responsables) | **88.17%** |

## Cálculo detallado

- Sprint 1: 20/20 × 100 = **100.00%** (18 HU + 2 QA Done)
- Sprint 2: 18/18 × 100 = **100.00%** (16 HU + 2 QA Done)
- Sprint 3: 18/18 × 100 = **100.00%** (16 HU + 2 QA Done)
- Sprint 4: 26/37 × 100 = **70.27%** (8 tareas Done = 26 pts; 4 pendientes = 11 pts: 3 + 2 + 3 + 3)
- Total: 82/93 × 100 = **88.17%** (epics sin puntos: 84 pts duplicados eliminados)

## Actividades / Issues

| ID | Actividad | Sprint | Iteración | Responsable | Rol | Estado | Puntos | % Avance | Entregable/Evidencia |
|---|---|---|---|---|---|---|---:|---:|---|
| HU01 | HU01 Consulta de servicios y precios | Sprint 1 | Iteración 1 | Quispe Venegas, Fernando Daniel / QA: Salas Ampuero, Cielo Almendra / PO: Bernabé Villegas Arceles | Programador+QA | Done | 3 | 100% | pages/catalogo.html y tests de assets. |
| HU02 | HU02 Consulta de ocupación y espera | Sprint 2 | Iteración 2 | Quispe Venegas, Fernando Daniel / QA: Carbajal Ocmin, Jhon Antonio / PO: Bernabé Villegas Arceles | Programador+QA | Done | 3 | 100% | ocupacion-logica.test.js. |
| HU03 | HU03 Registro de clientes | Sprint 1 | Iteración 1 | Quispe Venegas, Fernando Daniel / QA: Salas Ampuero, Cielo Almendra / PO: Bernabé Villegas Arceles | Programador+QA | Done | 5 | 100% | clientes-logica.test.js y validacion. |
| HU04 | HU04 Inicio de sesión por rol | Sprint 1 | Iteración 1 | Quispe Venegas, Fernando Daniel / QA: Carbajal Ocmin, Jhon Antonio / PO: Bernabé Villegas Arceles | Programador+QA | Done | 5 | 100% | sesion-logica.test.js y TDD HU04. |
| HU05 | HU05 Cierre de sesión | Sprint 1 | Iteración 1 | Quispe Venegas, Fernando Daniel / QA: Salas Ampuero, Cielo Almendra / PO: Bernabé Villegas Arceles | Programador+QA | Done | 2 | 100% | sesion-logica.test.js CP-15..CP-18. |
| HU06 | HU06 Promociones vigentes | Sprint 3 | Iteración 3 | Quispe Venegas, Fernando Daniel / QA: Carbajal Ocmin, Jhon Antonio / PO: Bernabé Villegas Arceles | Programador+QA | Done | 3 | 100% | catálogo/promociones en frontend. |
| HU07 | HU07 Alta de servicio | Sprint 1 | Iteración 1 | Quispe Venegas, Fernando Daniel / QA: Salas Ampuero, Cielo Almendra / PO: Bernabé Villegas Arceles | Programador+QA | Done | 3 | 100% | panel admin servicios. |
| HU08 | HU08 Modificación de servicio | Sprint 2 | Iteración 2 | Quispe Venegas, Fernando Daniel / QA: Carbajal Ocmin, Jhon Antonio / PO: Bernabé Villegas Arceles | Programador+QA | Done | 3 | 100% | panel admin servicios. |
| HU09 | HU09 Eliminación de servicio | Sprint 2 | Iteración 2 | Quispe Venegas, Fernando Daniel / QA: Salas Ampuero, Cielo Almendra / PO: Bernabé Villegas Arceles | Programador+QA | Done | 2 | 100% | panel admin servicios. |
| HU10 | HU10 Alta de promoción | Sprint 3 | Iteración 3 | Quispe Venegas, Fernando Daniel / QA: Carbajal Ocmin, Jhon Antonio / PO: Bernabé Villegas Arceles | Programador+QA | Done | 3 | 100% | panel admin promociones. |
| HU11 | HU11 Modificación de promoción | Sprint 3 | Iteración 3 | Armas Morante, Deyvi Smith / QA: Salas Ampuero, Cielo Almendra / PO: Bernabé Villegas Arceles | Programador+QA | Done | 3 | 100% | panel admin promociones. |
| HU12 | HU12 Eliminación de promoción | Sprint 3 | Iteración 3 | Armas Morante, Deyvi Smith / QA: Carbajal Ocmin, Jhon Antonio / PO: Bernabé Villegas Arceles | Programador+QA | Done | 2 | 100% | panel admin promociones. |
| HU13 | HU13 Consulta de clientes registrados | Sprint 2 | Iteración 2 | Armas Morante, Deyvi Smith / QA: Salas Ampuero, Cielo Almendra / PO: Bernabé Villegas Arceles | Programador+QA | Done | 5 | 100% | clientes-logica.test.js y panel admin. |
| HU14 | HU14 Historial de atención | Sprint 3 | Iteración 3 | Armas Morante, Deyvi Smith / QA: Carbajal Ocmin, Jhon Antonio / PO: Bernabé Villegas Arceles | Programador+QA | Done | 5 | 100% | historial-logica.test.js y admin-reservas-logica.test.js. |
| HU15 | HU15 Actualización de nivel de ocupación | Sprint 2 | Iteración 2 | Armas Morante, Deyvi Smith / QA: Salas Ampuero, Cielo Almendra / PO: Bernabé Villegas Arceles | Programador+QA | Done | 3 | 100% | ocupacion-logica.test.js y commit fadaccd. |
| S4-01 | Rediseño A1 landing y navegación | Sprint 4 | Cierre/Hardening | Bernabé Villegas Arceles | Líder / Product Owner | Done | 5 | 100% | commit 0d79326 y UI-DESIGN.md. |
| S4-02 | Reservas y ticket imprimible | Sprint 4 | Cierre/Hardening | Quispe Venegas, Fernando Daniel | Programador | Done | 3 | 100% | reserva-logica.test.js, ticket-logica.test.js, commit a1c3ac6. |
| S4-03 | Multimedia logo galería y videos | Sprint 4 | Cierre/Hardening | Armas Morante, Deyvi Smith | Programador | Done | 3 | 100% | assets-integridad.test.js, media-videos.test.js. |
| S4-04 | Paleta WCAG y tokens visuales | Sprint 4 | Cierre/Hardening | Bernabé Villegas Arceles | Líder / Product Owner | Done | 2 | 100% | paleta-contraste.test.js y commit b6cae59. |
| S4-05 | Feriados e historial CSV admin | Sprint 4 | Cierre/Hardening | Quispe Venegas, Fernando Daniel | Programador | Done | 3 | 100% | admin-feriados-logica.test.js, historial-logica.test.js, commit 0a47c47. |
| S4-06 | Nombres sin números y limpieza UI | Sprint 4 | Cierre/Hardening | Armas Morante, Deyvi Smith | Programador | Done | 3 | 100% | quitar-numeros.test.js y commit d6c53c0. |
| S4-07 | Fix 23502 ocupación de sillas | Sprint 4 | Cierre/Hardening | Quispe Venegas, Fernando Daniel | Programador | Done | 2 | 100% | commit fadaccd y ocupacion-logica.test.js. |
| S4-08 | Métricas dinámicas e informe Word | Sprint 4 | Cierre/Hardening | Bernabé Villegas Arceles | Líder / Product Owner | Done | 5 | 100% | docs/METRICAS-COBERTURA-CP.md y commit 0a47c47. |
| S4-09 | Completar secciones 3.3 y 3.4 del informe | Sprint 4 | Cierre/Hardening | Bernabé Villegas Arceles | Líder / Product Owner | To Do | 3 | 0% | documento Word con secciones completas y revisadas. |
| S4-10 | Seed de datos de demostración | Sprint 4 | Cierre/Hardening | Armas Morante, Deyvi Smith | Programador | To Do | 2 | 0% | datos reproducibles en Supabase y verificados en UI. |
| S4-11 | Ejecución E2E formal de cierre | Sprint 4 | Cierre/Hardening | Salas Ampuero, Cielo Almendra | QA / Gestora de Calidad | To Do | 3 | 0% | reporte de ejecución con casos, resultado y hallazgos. |
| QA-S1 | Revisión QA y matriz ISO 25010 – Sprint 1 | Sprint 1 | Iteración 1 | Carbajal Ocmin, Jhon Antonio | QA / Tester | Done | 2 | 100% | matriz ISO 25010 y criterios de aceptación del sprint. |
| QA-S2 | Revisión QA y matriz ISO 25010 – Sprint 2 | Sprint 2 | Iteración 2 | Carbajal Ocmin, Jhon Antonio | QA / Tester | Done | 2 | 100% | matriz ISO 25010 y criterios de aceptación del sprint. |
| QA-S3 | Revisión QA y matriz ISO 25010 – Sprint 3 | Sprint 3 | Iteración 3 | Carbajal Ocmin, Jhon Antonio | QA / Tester | Done | 2 | 100% | matriz ISO 25010 y criterios de aceptación del sprint. |
| QA-S4 | Revisión QA y matriz ISO 25010 – Sprint 4 | Sprint 4 | Cierre/Hardening | Carbajal Ocmin, Jhon Antonio | QA / Tester | To Do | 3 | 0% | matriz ISO 25010 consolidada y revisión QA final. |

## Cómo importar en Jira Cloud

1. Verificar/crear proyecto con key `BK` (o ajustar columna `Project key` en CSV).
2. Jira → **Project settings / System settings** → **External system import** → **CSV**.
3. Subir `jira/import/barberia-kraft-jira-import-v2.csv` (UTF-8 con BOM, separador coma, cabecera sin comillas; 34 filas de datos y 13 columnas). Es la versión limpia: evita el error de **Summary** sin mapear y los errores de **Sprint/Assignee/Reporter**; Sprint y responsables se asignan después según la sección "Importación limpia (v2)". El archivo original `barberia-kraft-jira-import.csv` queda como referencia histórica.
4. Mapear campos según la tabla de MAPEO OBLIGATORIO:

| Campo Jira | Columna CSV |
|---|---|
| Resumen / Summary | `Summary` |
| Tipo de incidencia / Issue Type | `Issue Type` |
| Proyecto / Project | `Project key` |
| Descripción / Description | `Description` |
| Estado / Status | `Status` |
| Prioridad / Priority | `Priority` |
| Responsable / Assignee | `Assignee` |
| Informador / Reporter | `Reporter` |
| Etiquetas / Labels | `Labels` |
| Sprint | `Sprint` |
| Story Points | `Story Points` |
| Componente / Component | `Component` |
| Progreso % | `Progreso %` (custom field numérico; si no existe, crear o ignorar) |

En la pantalla de mapeo, aunque el auto-detector marque Summary, confirma el dropdown; si aparece vacío, elige la columna Summary a mano y luego Next.

5. **Progreso %**: mapear a un custom field numérico (crear antes “Progreso %”, tipo Number Field). En los 4 epics dejarse vacío (no suman puntos).
6. Revisar mapeo de usuarios por nombre/email real en Jira; los 5 responsables deben quedar con su nombre completo.
7. Confirmar importación y revisar backlog/board por Sprint.

## Importación limpia (v2)

Archivo: `jira/import/barberia-kraft-jira-import-v2.csv` (34 filas, 13 columnas, UTF-8 con BOM y cabecera sin comillas). La importación original falló porque el campo **Sprint** solo acepta IDs numéricos (no `Sprint 1 | Iteración 1`) y **Assignee/Reporter** exigen email o username válidos (no nombres completos). Por eso en v2 `Sprint`, `Assignee` y `Reporter` se dejaron vacíos, y el responsable se conserva en `Labels` como sufijo `resp-*` para asignarlo después por bulk. El resto de columnas queda intacto.

**Asignar sprints por JQL + bulk**

1. Si aún no hay sprints: Backlog → **Create sprint** con los nombres del plan (`Sprint 1`, `Sprint 2`, `Sprint 3`, `Sprint 4`).
2. Buscar `project = BK AND labels = "sprint-1"` → seleccionar todas → **Bulk change** → **Move to sprint** → elegir **Sprint 1** → confirmar.
3. Repetir con `project = BK AND labels = "sprint-2"`, `"sprint-3"` y `"sprint-4"`, moviendo cada lote a su sprint correspondiente.

**Asignar responsables por JQL + bulk**

Buscar `project = BK AND labels = "resp-fernando"` → seleccionar todas → **Bulk change** → **Assign** → usuario Fernando → confirmar. Repetir para los 5 códigos:

| Código | Nombre completo | Rol |
|---|---|---|
| `resp-bernabe` | Bernabé Villegas Arceles | Líder / Product Owner |
| `resp-fernando` | Quispe Venegas, Fernando Daniel | Programador |
| `resp-deyvi` | Armas Morante, Deyvi Smith | Programador |
| `resp-cielo` | Salas Ampuero, Cielo Almendra | QA / Gestora de Calidad |
| `resp-jhon` | Carbajal Ocmin, Jhon Antonio | QA / Tester |

**Obtener el ID numérico de un sprint (si se quiere importar con `Sprint` ya puesto)**

Abrir el sprint en el board y mirar la URL `.../sprint/<ID>`, o usar el menú **View sprint**; el número mostrado es el ID que acepta la columna `Sprint`.

**Advertencia**

Si el asistente muestra "0 proyectos", es normal: las incidencias se importaron al proyecto existente `BK`. Verificar en **Backlog** que aparezcan las 34 incidencias.

## Capturas sugeridas

- **Backlog**: vista con los 4 sprints (Sprint 1-3 cerrados/Done, Sprint 4 con 4 pendientes).
- **Board**: columnas con issues Done y las 4 tareas To Do en Sprint 4.
- **Detalle de issue**: campo `Progreso %` visible en una HU Done y en la tarea QA To Do; vacío en los epics.
- **Reporte**: Burndown/Burnup de Sprint 4 mostrando 26 pts completados de 37.
- **Resumen**: tabla/listado con responsables G6 completos (5 nombres, incluido Jhon Antonio).

## Notas

- Los 4 epics tienen `Story Points` y `Progreso %` vacíos (S1-S3 en `To Do`, S4 en `In Progress`) para no duplicar 84 puntos.
- Cielo Almendra sigue como QA en HU impares y en S4-11 (E2E formal); Jhon Antonio es responsable real de las 4 tareas QA.
- Fórmula aplicada sobre issues no-epic: S1 20/20, S2 18/18, S3 18/18, S4 26/37, total 82/93.
- Todos los nombres se usan completos, sin abreviar.
- QA por HU: impares Cielo Almendra Salas Ampuero; pares Jhon Antonio Carbajal Ocmin. PO/revisor final: Bernabé Alberto Villegas Arceles.
- HU01-HU10 asignadas a Quispe Venegas, Fernando Daniel; HU11-HU15 a Armas Morante, Deyvi Smith.
- Estado real: todas las HU entregadas (Done). Sprint 4 tiene 4 pendientes explícitas.
- Fuente de iteraciones: `hist_hus_raw.txt` (no presente en repo; datos provistos por usuario).
