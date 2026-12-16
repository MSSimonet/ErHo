# DEC-0007 — MiroFish como laboratorio externo y sintético

- **Estado:** aceptada como criterio de arquitectura y gobernanza; ejecución técnica no autorizada.
- **Fecha:** 2026-12-15.
- **Contexto:** ErHo necesita explorar escenarios, objeciones y casos límite sin confundir simulaciones generadas por agentes con evidencia de personas reales. Existe una auditoría técnica preliminar de MiroFish que recomienda no instalarlo ni desplegarlo por las carencias observadas en el commit examinado.
- **Opciones consideradas:**
  1. Integrar MiroFish directamente en ErHo.
  2. Utilizarlo como herramienta externa y aislada.
  3. Descartarlo definitivamente.
- **Decisión:** conservar MiroFish como opción de laboratorio externo para experimentos exclusivamente sintéticos. No integrarlo en el código de ErHo, no desplegarlo públicamente y no instalarlo ni ejecutarlo hasta repetir la revisión sobre un commit candidato y superar las puertas técnicas y metodológicas del protocolo.
- **Límites de datos:** prohibido cargar entrevistas, notas, audios, transcripciones, consentimientos, contactos, documentos familiares o información seudonimizada de participantes. La sustitución de nombres no convierte por sí sola un registro en dato sintético.
- **Límites de inferencia:** sus resultados sirven para generar preguntas, objeciones y escenarios. No validan H1–H9, no estiman prevalencia, aceptación, demanda, disposición a pagar ni comportamiento de la población.
- **Separación:** los experimentos sintéticos y la investigación real tendrán registros, almacenamiento y resultados separados. El contraste con evidencia real se realizará fuera de MiroFish, por el equipo investigador, una vez autorizado el trabajo de campo.
- **Licencia:** el repositorio MiroFish declara AGPL-3.0. No copiar ni modificar su código dentro de ErHo sin revisión específica de las obligaciones aplicables.
- **Consecuencia:** se documentan perfiles sintéticos, protocolo de experimentación y marco de validación. El estado actual es **NO EJECUTADO**; la auditoría técnica existente sigue siendo preliminar y no equivale a una auditoría certificada.
- **Documentos relacionados:**
  - `archivo/mirofish/mirofish-protocolo.md`
  - `archivo/mirofish/mirofish-auditoria-tecnica.md`
  - `archivo/mirofish/mirofish-perfiles-sinteticos.md`
  - `archivo/mirofish/mirofish-protocolo-experimentacion.md`
  - `archivo/mirofish/mirofish-validacion-resultados.md`
  - `docs/arquitectura-datos-y-proveedores.md`
- **Revisión:** antes de cualquier instalación, ejecución, cambio de proveedor, uso de datos o integración de código.
