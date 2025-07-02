# Issues Activos - Servicio Core

## #18: feat(release): Prepare 0.2.0 with tracking and scheduled task re-enablement
**Creado:** 2025-07-02T22:22:18+00:00

**Labels:** documentation, dependencies, feature

This issue reflects the changes made to the repository, leading to version 0.2.0.

**Changes:**

*   **Version Update:**
    *   `CHANGELOG.md` updated to version `0.2.0` with recent changes.
    *   `pom.xml` updated from `0.1.0` to `0.2.0`.

*   **Tracking Functionality Implementation:**
    *   Added `TrackClient.java` for tracking.
    *   Introduced `TrackDto.java` to define tracking data structure.
    *   Modified `MakeFacturaProgramaDiaClient.java` and `VouchersClient.java` to incorporate `TrackDto` in relevant methods.
    *   Updated `ProgramaDiaService.java` to utilize the new tracking client and DTO.

*   **Scheduled Task Re-enablement:**
    *   The `@Scheduled` annotation in `ProgramaDiaController.java` for `importManyCompletedFromWebScheduled` has been uncommented, re-enabling the scheduled task.

**Relevant Commits:**

*   `2f2645a` - Merge pull request #17 from ETEREA-services/16-deshabilitar-tarea-programada-en-programadiacontroller
*   `4c50789` - Eliminación temporal del Scheduled de Facturación Automática
*   `31bcccd` - Merge pull request #15 from ETEREA-services/14-release-010-new-features-dependency-updates-and-documentation-improvements
*   `bb1a87d` - feat(release): prepare 0.1.0 with new features and documentation
*   `8444fb0` - Merge pull request #13 from ETEREA-services/12-actualización-de-dependencias-y-mejoras-en-el-manejo-de-logs

---

