# Issues Activos - Servicio Core

## #23: Actualización de Documentación, CI/CD y Versión del Proyecto
**Creado:** 2025-07-04T23:22:57+00:00

**Labels:** documentation, enhancement, ci/cd

## Descripción

Se han realizado cambios significativos en la configuración de la documentación automática y el pipeline de CI/CD, además de una actualización de la versión del proyecto.

## Cambios Detallados

- **Pipeline de Documentación:**
  - Se ha añadido un nuevo workflow (`.github/workflows/generate-docs.yml`) para generar documentación completa del proyecto, incluyendo diagramas.
  - Se ha eliminado el antiguo workflow de pages (`.github/workflows/pages.yml`).
  - Se han añadido diagramas de arquitectura, secuencia y modelo de datos en formato Mermaid en la carpeta `docs/diagrams`.

- **Actualizaciones de Versión:**
  - La versión de Java se ha actualizado de 21 a 24 en `pom.xml` y en los `Dockerfile`.
  - La versión del proyecto se ha actualizado a `0.3.1` en `pom.xml`.

- **Refactorización del Scheduler:**
  - La tarea programada para la importación de datos se ha movido del `ProgramaDiaController` a su propia clase `ImportWebDataScheduler`.

- **Actualización del CHANGELOG:**
  - Se ha añadido una nueva entrada para la versión `0.3.1`.

## Commits Relevantes

- `193088d`: Rehabilitación del proceso automático
- `fa65f14`: feat(release): 0.3.0


---

