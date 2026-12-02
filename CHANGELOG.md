# Historial de versiones

Todos los cambios relevantes del método se recogen en este fichero. Cada versión publicada tiene su etiqueta en git (`v0.1`, `v0.2`…).

## [0.2] · 2026-12-02

- Aceptación: si falla antes de integrar el delta, no hay bug; el mismo delta vuelve a la conversación de ejemplos y a la redacción para corregir criterios y contrapruebas (§6.1, §7 y §9.2).
- El bug tipo C queda para los fallos de validación descubiertos cuando el cambio ya está integrado o en producción.
- Cuándo se acepta: cada equipo decide si acepta antes o después de integrar, con lo que implica cada opción (§9.2).
- Métricas: nueva métrica de aceptaciones fallidas antes de integrar, y nota sobre comparar bugs tipo C entre equipos que aceptan en momentos distintos.

## [0.1] · 2026-10-13

Primera propuesta pública.

- Principios P1–P9.
- Modelo de sistema: spec de sistema y capacidades versionadas con historial.
- Contrapruebas: funcionales y técnicas, diseñadas y de caracterización; reglas de aislamiento, derivabilidad, vínculo por ID, ejecución de control y consistencia automática.
- Deltas tipados: adición, enmienda, derogación, bug (clasificación A/B/C), refactor y cimientos.
- Ciclo completo y feedback por niveles: criterio, contraprueba quemada y escalado.
- Organización de repositorios, rama de delta y pipeline de verificación.
- Operación de la factory: recorrido de un cambio en seis momentos, límites WIP, citas fijas, responsabilidades, capacidad del equipo, revisión de escalados y métricas.
- Retirada gradual de la revisión humana.
- Adopción en proyectos existentes: revisión 0, caracterización y zonas.
- Influencias, aportaciones propias y limitaciones.

[0.2]: https://github.com/j2logo/dgc/releases/tag/v0.2
[0.1]: https://github.com/j2logo/dgc/releases/tag/v0.1
