# Issues Activos - Servicio Core

## #20: Implementación de Tracking y Re-habilitación de Tarea Programada
**Creado:** 2025-07-03T00:09:02+00:00

**Labels:** documentation, feature

Se han implementado las siguientes funcionalidades y cambios:

*   **Actualización de Versión:**
    *   `pom.xml`: Versión actualizada de `0.2.0` a `0.3.0`.
    *   `CHANGELOG.md`: Actualizado con la versión `0.3.0` y la entrada `feat(service): add tracking and re-enable scheduled task`.

*   **Funcionalidad de Tracking:**
    *   `src/main/java/eterea/programa/dia/service/service/facade/ProgramaDiaService.java`: Se ha añadido la funcionalidad de tracking y se ha re-habilitado el tracking en los métodos `facturaReserva` y `importOneFromWeb`. Se han añadido logs para el tracking.

*   **Tarea Programada:**
    *   `src/main/java/eterea/programa/dia/service/controller/facade/ProgramaDiaController.java`: Se ha comentado la anotación `@Scheduled` en el método `importManyCompletedFromWebScheduled`.

*   **Documentación:**
    *   `scripts/generate_wiki.py`: Se ha actualizado el script para cambiar "Eterea Core Service" a "Servicio de Programa del Día" en la generación de la wiki.

**Commits Relevantes:**
*   `697ba97`: feat(service): add tracking and re-enable scheduled task

---

