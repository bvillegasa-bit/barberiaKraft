# Importación Jira Data Center — JSON (Barbería Kraft G6)

Generado desde `jira/import/barberia-kraft-jira-import-v3.csv` (34 filas) → `jira/import/barberia-kraft-jira-dc.json`.

## Contenido generado

- **Usuarios:** 5 (`bvillegasa`, `fdquispeq`, `darmasmo`, `csalasa`, `jcarbajaloc`). `name` = parte local del correo (username de Jira), sin email.
- **Proyecto:** `Barbería Kraft G6`, key `BK`, tipo `software`.
- **Componentes:** `Frontend`, `Backend`, `QA`, `Documentación`, `Infra`.
- **Issues:** 34 → 4 Epics, 15 Stories, 14 Tasks, 1 Bug.
- **externalId:** `EPIC-1..EPIC-4`, `HU-01..HU-15`, `CIERRE-01..CIERRE-10` (tareas con label `cierre`), `QA-01..QA-04` (tareas con label `qa`), `BUG-23502`. Sin duplicados.
- **Custom fields:** `Story Points` y `Progreso %` solo cuando la fila trae valor (Epics sin custom fields).

## Pasos (v2)

- **Importar v2 (34 issues, sin usuarios ni estado).** Administración → Sistema → Importar y exportar → Importación de sistemas externos → JSON → subir `jira/import/barberia-kraft-jira-dc-v2.json` → validar/importar. El v2 no incluye `users`, ni `status/assignee/reporter` en issues; Jira asigna estado inicial del workflow y deja issues sin asignado.
- **Luego asignar en bloque por etiqueta:** JQL `project = BK AND labels = resp-fernando` → Bulk change → Assignee (repetir para `bvillegasa`, `fdquispeq`, `darmasmo`, `csalasa`, `jcarbajaloc`; usar el nombre de usuario real de Jira).
- **Luego cambiar estado en bloque:** JQL `project = BK AND labels = estado-done` → Bulk change → Transition a `Closed` o `Resolved` (según workflow); `estado-todo` se deja en el estado inicial. `estado-en-progreso` → transition correspondiente si aplica.
- **Luego asignar Sprint en el board.**
- **Nota:** si prefieres que el importador cree usuarios, el esquema correcto es `{"name","fullname","email","active":true,"groups":[...]}`; pero puede enviar invitaciones y fallar si el username no coincide. No se incluye para evitar efectos secundarios.

## Advertencias clave

- **Backup obligatorio antes de importar.** Exportar el sistema o respaldar la base de datos de Jira (XML backup) antes de ejecutar cualquier importación.
- **Desactivar Security Levels** durante la importación (Administración → Seguridad → *Security Levels*), o el asistente puede fallar/omitir issues sin permisos. Reactivar después.
- **Usuarios:** los usernames deben existir en Jira; si no existen, el asistente puede **crearlos automáticamente** (usuario inactivo sin contraseña) o ignorarlos según la configuración. Verificar que `bvillegasa`, `fdquispeq`, `darmasmo`, `csalasa`, `jcarbajaloc` existan antes de importar.
- **Estados (`status`)**: el JSON usa `To Do`, `In Progress`, `Done` tal como vienen del CSV. Si el proyecto usa otros nombres de estado (por ejemplo `Tareas por hacer`, `En curso`, `Finalizada`), **ajustar el mapeo** o la importación fallará en esos issues.
- **Sprint NO se importa:** el importador JSON no maneja de forma fiable el campo Sprint, por eso **no** se incluye en `customFieldValues` ni en los issues. Una vez creados los issues, **asignar cada issue a su Sprint desde el board** (labels `sprint-1..sprint-4` ya identifican el Sprint en cada issue).
- **Componentes por issue:** cada issue usa el único componente de su fila (`components: ["..."]`), no la lista completa.

## Capturas sugeridas

1. **Pantalla de subida JSON** — paso *Importar sistemas externos*, formato JSON seleccionado y archivo cargado.
2. **Pantalla de progreso** — barra/estado durante `Begin Import`.
3. **Issues creados** — listado del proyecto `BK` con los 34 issues (Epics, Stories, Tasks, Bug) y sus componentes.
