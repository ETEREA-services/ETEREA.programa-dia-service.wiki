# Issues Cerrados - Servicio Core

## #22: Rehabilitación del proceso automático
**Creado:** 2025-07-03T00:17:26+00:00
**Cerrado:** 2025-07-03T00:17:32+00:00

Sin descripción

---

## #21: feat(release): 0.3.0
**Creado:** 2025-07-03T00:14:17+00:00
**Cerrado:** 2025-07-03T00:14:36+00:00

**Milestone:** Improvements

**Labels:** enhancement

Sin descripción

---

## #20: Implementación de Tracking y Re-habilitación de Tarea Programada
**Creado:** 2025-07-03T00:09:02+00:00
**Cerrado:** 2025-07-03T00:14:37+00:00

**Milestone:** Improvements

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

## #19: feat(service): add tracking and re-enable scheduled task
**Creado:** 2025-07-02T22:26:51+00:00
**Cerrado:** 2025-07-02T22:27:42+00:00

**Milestone:** Improvements

**Labels:** documentation, dependencies, feature

## Descripción
Este Pull Request introduce la versión 0.2.0 del servicio, incorporando una nueva funcionalidad de seguimiento y reactivando una tarea programada clave. Resuelve la issue #18.

## Cambios Realizados
- [x] **Actualización de Versión:** Se actualizó `CHANGELOG.md` y `pom.xml` a la versión `0.2.0`.
- [x] **Implementación de Tracking:**
    - Se añadió `TrackClient.java` para la interacción con el servicio de seguimiento.
    - Se creó `TrackDto.java` para definir la estructura de datos de seguimiento.
    - Se modificaron `MakeFacturaProgramaDiaClient.java` y `VouchersClient.java` para integrar `TrackDto` en sus métodos relevantes.
    - Se actualizó `ProgramaDiaService.java` para utilizar el nuevo cliente y DTO de seguimiento.
- [x] **Reactivación de Tarea Programada:** Se re-habilitó la anotación `@Scheduled` en `ProgramaDiaController.java` para `importManyCompletedFromWebScheduled`, reactivando la tarea programada de importación.

## Impacto Potencial
- [ ] La integración del tracking podría tener un impacto en el rendimiento si el servicio de tracking tiene alta latencia.
- [ ] La reactivación de la tarea programada podría aumentar la carga del sistema en los momentos de ejecución programada.

## Verificación
1. `git checkout 18-featrelease-prepare-020-with-tracking-and-scheduled-task-re-enablement`
2. `mvn clean install`
3. `mvn spring-boot:run`
4. Verificar que la aplicación inicia correctamente y que la tarea programada se ejecuta según lo esperado (cada 30 minutos).
5. Realizar pruebas de integración para las funcionalidades de `MakeFacturaProgramaDiaClient` y `VouchersClient` para asegurar que el tracking se envía correctamente.

## Notas Adicionales
Este PR aborda la issue #18.

---

## #18: feat(release): Prepare 0.2.0 with tracking and scheduled task re-enablement
**Creado:** 2025-07-02T22:22:18+00:00
**Cerrado:** 2025-07-02T22:27:43+00:00

**Milestone:** Improvements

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

## #17: refactor(controller): deshabilitar tarea programada de importación
**Creado:** 2025-07-02T17:38:27+00:00
**Cerrado:** 2025-07-02T17:39:09+00:00

**Milestone:** Improvements

**Labels:** refactor

## Descripción
Este Pull Request deshabilita la tarea programada `importManyCompletedFromWebScheduled()` en `ProgramaDiaController.java` al comentar la anotación `@Scheduled`.

## Cambios Realizados
- Se ha comentado la línea `@Scheduled(cron = "0 30 * * * *")` en el método `importManyCompletedFromWebScheduled()` dentro de `src/main/java/eterea/programa/dia/service/controller/facade/ProgramaDiaController.java`.

## Impacto Potencial
- La importación automática de programas completados desde la web, que se ejecutaba a través de esta tarea programada, dejará de funcionar. Esto podría requerir una ejecución manual o una reconfiguración si la funcionalidad es necesaria.

## Verificación
1.  Asegúrate de que la rama `16-deshabilitar-tarea-programada-en-programadiacontroller` esté activa.
2.  Revisa el archivo `src/main/java/eterea/programa/dia/service/controller/facade/ProgramaDiaController.java` y confirma que la línea `@Scheduled` del método `importManyCompletedFromWebScheduled()` está comentada.
3.  Verifica que la aplicación se compila y ejecuta correctamente.

## Notas Adicionales
Este cambio se realiza para deshabilitar temporalmente la ejecución automática de esta tarea.

---

## #16: Deshabilitar tarea programada en ProgramaDiaController
**Creado:** 2025-07-02T17:31:42+00:00
**Cerrado:** 2025-07-02T17:39:09+00:00

**Milestone:** Improvements

**Labels:** refactor

Se ha deshabilitado la tarea programada `importManyCompletedFromWebScheduled()` en `src/main/java/eterea/programa/dia/service/controller/facade/ProgramaDiaController.java` al comentar la anotación `@Scheduled`.

Este cambio se encuentra actualmente sin commitear.

**Commits recientes relevantes:**
- `31bcccd - Daniel Quinteros, 2 days ago : Merge pull request #15 from ETEREA-services/14-release-010-new-features-dependency-updates-and-documentation-improvements`
- `bb1a87d - dqmdz, 2 days ago : feat(release): prepare 0.1.0 with new features and documentation`
- `8444fb0 - Daniel Quinteros, 3 months ago : Merge pull request #13 from ETEREA-services/12-actualización-de-dependencias-y-mejoras-en-el-manejo-de-logs`
- `6ec6f75 - dqmdz, 3 months ago : chore(deps): update dependencies and improve documentation`
- `f31cf2c - Daniel Quinteros, 6 months ago : Merge pull request #11 from ETEREA-services/10-separar-endpoint-y-scheduled-task-para-importación-de-programas-completados`

---

## #15: feat(release): prepare 0.1.0 with new features and documentation
**Creado:** 2025-06-30T17:46:53+00:00
**Cerrado:** 2025-06-30T17:47:28+00:00

**Milestone:** Improvements

**Labels:** documentation, dependencies, feature, refactor, ci/cd

## Descripción
Este Pull Request prepara la versión 0.1.0 del servicio, integrando nuevas funcionalidades, actualizando dependencias y mejorando la documentación y los procesos de CI/CD.

Cierra: #14

## Cambios Realizados
- **Nuevas Características:**
  - Implementación de `SnapshotClient` y `SnapshotDto` para la gestión de snapshots.
  - Adición del endpoint `/importOneFromWeb/{orderNumberId}` en `ProgramaDiaController.java` y su lógica de servicio asociada.
- **Actualizaciones de Dependencias y Build:**
  - Actualización de las versiones de Spring Boot y Spring Cloud.
  - Inclusión de nuevas dependencias: `feign-hc5`, `spring-boot-starter-validation` y `caffeine`.
  - Actualización de `springdoc-openapi-starter-webmvc-ui`.
  - Ajustes en el comando de build de Maven en `maven.yml`.
- **Mejoras en Documentación y CI/CD:**
  - Creación de `CHANGELOG.md` y actualización de `README.md` para reflejar la nueva versión y detalles del proyecto.
  - Introducción de un nuevo workflow de GitHub Actions (`pages.yml`) para el despliegue automatizado de la documentación de la API y la generación de la Wiki.
  - Adición de scripts Python (`fetch_github_data.py`, `generate_docs.py`, `generate_wiki.py`) para automatizar la generación de documentación.
- **Refactorización:**
  - Refactorización del método `importManyCompletedFromWeb` para utilizar el nuevo método `importOneFromWeb`, mejorando la reutilización del código.

## Impacto Potencial
- Actualizaciones de dependencias mayores que podrían requerir pruebas exhaustivas.
- Nuevos endpoints y lógica de negocio que deben ser validados.
- Cambios en la estructura de la documentación y el proceso de CI/CD.

## Verificación
Para verificar los cambios localmente:
1.  Asegúrate de estar en la rama `14-release-010-new-features-dependency-updates-and-documentation-improvements`.
2.  Ejecuta `mvn clean install` para construir el proyecto.
3.  Ejecuta la aplicación localmente con `mvn spring-boot:run`.
4.  Verifica el funcionamiento del nuevo endpoint `/importOneFromWeb/{orderNumberId}`.
5.  Revisa los archivos `CHANGELOG.md` y `README.md` para confirmar las actualizaciones.
6.  (Opcional) Si tienes acceso a la configuración de GitHub Actions, puedes verificar el nuevo workflow `pages.yml`.

## Notas Adicionales
Este PR agrupa varios cambios relacionados con la preparación de la versión 0.1.0. Aunque se ha intentado mantener la atomicidad, la naturaleza de una actualización de versión implica la consolidación de múltiples mejoras.


---

## #14: Release 0.1.0: New Features, Dependency Updates, and Documentation Improvements
**Creado:** 2025-06-30T17:41:47+00:00
**Cerrado:** 2025-06-30T17:47:29+00:00

**Milestone:** Improvements

**Labels:** documentation, dependencies, feature, refactor, ci/cd

This issue summarizes the changes for the 0.1.0 release, including new features, dependency updates, and significant documentation improvements.

**Key Changes:**

*   **New Features:**
    *   Added `diferenciaWeb` field for web price differences (from `93d0336`).
    *   Introduced a new endpoint `/importOneFromWeb/{orderNumberId}` in `ProgramaDiaController.java`.
    *   Added `SnapshotClient.java` and `SnapshotDto.java` for snapshot functionality.

*   **Dependency Updates:**
    *   Updated `spring-boot-starter-parent` from `3.4.3` to `3.5.3`.
    *   Updated `spring-cloud.version` from `2024.0.0` to `2025.0.0`.
    *   Updated `springdoc-openapi-starter-webmvc-ui` from `2.8.5` to `2.8.9`.
    *   Added `feign-hc5`, `spring-boot-starter-validation`, and `caffeine` dependencies.
    *   Referenced in commit `6ec6f75`.

*   **Documentation and CI/CD Improvements:**
    *   New `CHANGELOG.md` and updated `README.md` reflecting the new version and project details.
    *   Added GitHub Actions workflow (`pages.yml`) for deploying API documentation and generating Wiki pages.
    *   Introduced Python scripts (`fetch_github_data.py`, `generate_docs.py`, `generate_wiki.py`) for automated documentation generation.
    *   Updated Maven build command in `maven.yml`.

*   **Refactoring:**
    *   Separated REST endpoint from scheduled task in `ProgramaDiaService.java` (from `95f96ca`).

**Relevant Commits:**
*   `8444fb0` - Merge pull request #13 from ETEREA-services/12-actualización-de-dependencias-y-mejoras-en-el-manejo-de-logs
*   `6ec6f75` - chore(deps): update dependencies and improve documentation
*   `f31cf2c` - Merge pull request #11 from ETEREA-services/10-separar-endpoint-y-scheduled-task-para-importación-de-programas-completados
*   `95f96ca` - refactor(controller): separate REST endpoint from scheduled task
*   `93d0336` - Merge pull request #9 from ETEREA-services/8-agregar-campo-diferenciaweb-para-manejo-de-diferencias-en-precios-web


---

## #13: chore(deps): update dependencies and improve documentation
**Creado:** 2025-03-20T21:40:24+00:00
**Cerrado:** 2025-03-20T21:40:58+00:00

**Milestone:** Improvements

**Labels:** enhancement

- Update Spring Boot from 3.4.1 to 3.4.3
- Update Springdoc OpenAPI from 2.7.0 to 2.8.5
- Add comprehensive project documentation in README.md
- Improve logging and validation in ProgramaDiaService
  * Add payment validation check
  * Extract logging logic to separate method
  * Enhance log messages for better traceability

This commit includes:
- Dependency updates for improved stability
- Better error handling and logging
- Complete project documentation
- Code maintainability improvements

Closes #12

---

## #12: Actualización de dependencias y mejoras en el manejo de logs
**Creado:** 2025-03-20T21:36:13+00:00
**Cerrado:** 2025-03-20T21:41:00+00:00

**Milestone:** Improvements

**Labels:** enhancement

# Actualización de dependencias y mejoras en el manejo de logs

## Descripción
Se requieren varios cambios para mejorar la mantenibilidad y estabilidad del servicio:
1. Actualización de dependencias críticas:
   - Spring Boot de 3.4.1 a 3.4.3
   - Springdoc OpenAPI de 2.7.0 a 2.8.5
2. Mejoras en el manejo de logs y validaciones en `ProgramaDiaService`
3. Documentación completa del proyecto en README.md

## Cambios propuestos
### Actualizaciones de dependencias
- Actualizar Spring Boot a la versión 3.4.3
- Actualizar Springdoc OpenAPI a la versión 2.8.5

### Mejoras en ProgramaDiaService
- Agregar validación de pago en `OrderNoteDto` antes de procesar
- Extraer lógica de logging a un método separado `logProgramaDiaDto`
- Mejorar mensajes de log para mejor trazabilidad

### Documentación
- Agregar sección completa de descripción del proyecto
- Incluir requisitos previos detallados
- Agregar instrucciones de instalación y ejecución
- Documentar proceso de despliegue con Docker
- Incluir guía de contribución
- Agregar información de licencia

## Archivos afectados
- `pom.xml`
- `src/main/java/eterea/programa/dia/service/service/facade/ProgramaDiaService.java`
- `README.md`

## Beneficios
- Mayor estabilidad con las últimas versiones de dependencias
- Mejor manejo de errores y logging
- Código más mantenible y legible
- Documentación completa para nuevos desarrolladores

## Tipo de cambio
- [ ] Bug fix
- [x] Nueva funcionalidad
- [x] Mejora de código
- [ ] Breaking change

## ¿Cómo ha sido probado?
- Verificar que la aplicación compila correctamente con las nuevas versiones
- Comprobar que los logs se generan correctamente
- Validar que el proceso de importación funciona como se espera
- Confirmar que la documentación es clara y completa

---

## #11: refactor(controller): separate REST endpoint from scheduled task
**Creado:** 2024-12-22T21:56:08+00:00
**Cerrado:** 2024-12-22T21:56:20+00:00

- Remove @Scheduled annotation from importManyCompletedFromWeb endpoint
- Create new importManyCompletedFromWebScheduled method with @Scheduled
- Keep same business logic in both methods

BREAKING CHANGE: None

---

## #10: Separar endpoint y scheduled task para importación de programas completados
**Creado:** 2024-12-22T21:52:11+00:00
**Cerrado:** 2024-12-22T21:56:20+00:00

**Labels:** enhancement

# Separar endpoint y scheduled task para importación de programas completados

## Descripción
Actualmente, el método `importManyCompletedFromWeb` tiene una doble responsabilidad: funciona como endpoint REST y como tarea programada. Es necesario separar estas responsabilidades en métodos distintos para mejorar la mantenibilidad y seguir el principio de responsabilidad única.

## Cambios propuestos
- Remover la anotación `@Scheduled` del método `importManyCompletedFromWeb`
- Crear un nuevo método `importManyCompletedFromWebScheduled` con la anotación `@Scheduled`
- Mantener la misma lógica de negocio en ambos métodos

## Archivos afectados
- `src/main/java/eterea/programa/dia/service/controller/facade/ProgramaDiaController.java`

## Beneficios
- Mejor separación de responsabilidades
- Mayor claridad en el código
- Facilita el mantenimiento y testing
- Permite modificar la configuración del scheduled task sin afectar el endpoint REST

## Tipo de cambio
- [ ] Bug fix
- [x] Nueva funcionalidad
- [x] Mejora de código
- [ ] Breaking change

## ¿Cómo ha sido probado?
- Verificar que el endpoint REST sigue funcionando correctamente
- Confirmar que la tarea programada se ejecuta cada 30 minutos

---

## #9: feat(dto): add diferenciaWeb field for web price differences
**Creado:** 2024-12-21T22:57:02+00:00
**Cerrado:** 2024-12-21T22:58:31+00:00

- Add BigDecimal diferenciaWeb field to ReservaContextDto
- Add BigDecimal diferenciaWeb field to ReservaDto
- Initialize both fields with BigDecimal.ZERO as default value

---

## #8: Agregar campo diferenciaWeb para manejo de diferencias en precios web
**Creado:** 2024-12-21T22:54:42+00:00
**Cerrado:** 2024-12-21T22:58:31+00:00

**Labels:** enhancement

# Agregar campo diferenciaWeb para manejo de diferencias en precios web

## Descripción
Se requiere agregar un nuevo campo `diferenciaWeb` de tipo `BigDecimal` para manejar las diferencias de precios que pueden existir entre las reservas web y el sistema interno.

## Cambios Técnicos
Se agregará el campo `diferenciaWeb` en las siguientes clases:
- `ReservaContextDto`
- `ReservaDto`

### Detalles de la Implementación
1. Agregar la importación de `java.math.BigDecimal` en ambas clases
2. Inicializar el campo `diferenciaWeb` con `BigDecimal.ZERO` como valor por defecto
3. El campo será utilizado para registrar las diferencias monetarias que puedan existir entre los precios web y el sistema

## Archivos Modificados
- `src/main/java/eterea/programa/dia/service/domain/dto/ReservaContextDto.java`
- `src/main/java/eterea/programa/dia/service/domain/dto/ReservaDto.java`

## Tipo de Cambio
- [x] Nueva Funcionalidad
- [x] Corrección de Bug
- [ ] Mejora de Rendimiento
- [x] Refactorización
- [ ] Documentación

## Checklist
- [x] El código sigue los estándares de codificación del proyecto
- [ ] Se han agregado las pruebas unitarias necesarias
- [ ] La documentación ha sido actualizada
- [x] Los cambios han sido probados en ambiente local

## Información Adicional
Este cambio es necesario para mantener un registro preciso de las diferencias de precios entre las reservas realizadas a través de la web y el sistema interno.

---

## #7: chore(dependencies): update Spring Boot Starter Parent version to 3.4.1
**Creado:** 2024-12-21T16:53:55+00:00
**Cerrado:** 2024-12-21T16:54:45+00:00

Updated the pom.xml file to change the Spring Boot Starter Parent version from 3.4.0 to 3.4.1.

Closes #6

---

## #6: Update Spring Boot Starter Parent Version from 3.4.0 to 3.4.1
**Creado:** 2024-12-21T16:51:58+00:00
**Cerrado:** 2024-12-21T16:54:47+00:00

**Labels:** enhancement

### Issue Title
Update Spring Boot Starter Parent Version from 3.4.0 to 3.4.1

### Issue Description
El archivo `pom.xml` del repositorio `ETEREA.programa-dia-service` ha sido actualizado para cambiar la versión del Spring Boot Starter Parent de `3.4.0` a `3.4.1`.

#### Detalles:
- **Archivo:** `pom.xml`
- **Diferencia:**
  ```diff
  - <version>3.4.0</version>
  + <version>3.4.1</version>
  
  ### Pasos para Reproducir
1. Abrir el archivo `pom.xml` en el repositorio `ETEREA.programa-dia-service`.
2. Observar el cambio de versión en la etiqueta parent de `3.4.0` a `3.4.1`.

### Comportamiento Esperado
El archivo `pom.xml` ahora debería usar la versión actualizada `3.4.1` del Spring Boot Starter Parent.

### Comportamiento Actual
La versión fue actualizada exitosamente.

### Contexto Adicional
Esta actualización es parte de una serie de actualizaciones de versiones para mantener las dependencias del proyecto actualizadas.

Por favor, revisa los cambios y asegúrate de que todo funcione como se espera con la nueva versión.

---

## #5: Upgrading versions
**Creado:** 2024-12-05T21:05:57+00:00
**Cerrado:** 2024-12-05T21:06:09+00:00

Sin descripción

---

## #4: Cambio de orderStatus de venta web
**Creado:** 2024-11-14T14:18:57+00:00
**Cerrado:** 2024-11-14T14:19:06+00:00

Sin descripción

---

## #3: Time Transfer Fixed
**Creado:** 2024-10-14T16:22:02+00:00
**Cerrado:** 2024-10-14T16:22:09+00:00

Sin descripción

---

## #2: Update README.md
**Creado:** 2024-10-13T20:00:46+00:00
**Cerrado:** 2024-10-13T20:00:53+00:00

Sin descripción

---

## #1: Create maven.yml
**Creado:** 2024-10-13T19:56:16+00:00
**Cerrado:** 2024-10-13T19:56:25+00:00

Sin descripción

---

