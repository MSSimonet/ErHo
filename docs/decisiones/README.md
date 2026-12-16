# Registro de decisiones

Este directorio conserva decisiones relevantes, su contexto y su estado. Una decisión no se considera aprobada por aparecer en una conversación: debe registrarse aquí con fecha, responsable y alcance.

## Formato recomendado

Cada decisión debe incluir:
- Identificador consecutivo (DEC-0001).
- Fecha.
- Estado: propuesta, aceptada, reemplazada o descartada.
- Contexto y problema.
- Opciones consideradas.
- Decisión y justificación.
- Consecuencias y riesgos.
- Evidencia o documentos relacionados.
- Condiciones para revisarla.

## Decisiones de base registradas

### DEC-0001 — Nombre del proyecto
- **Estado:** aceptada.
- **Decisión:** el nombre del proyecto es ErHo.
- **Consecuencia:** utilizar ErHo de forma consistente en documentación y producto.

### DEC-0002 — Principio rector de producto
- **Estado:** aceptada como principio de diseño.
- **Decisión:** la autonomía y dignidad de la persona acompañada orientan el producto.
- **Consecuencia:** el parentesco no concede acceso automático; los permisos deben ser explícitos, comprensibles, limitados y revocables.

### DEC-0003 — Mercados iniciales de investigación
- **Estado:** aceptada para investigación.
- **Decisión:** estudiar Argentina y España por separado.
- **Consecuencia:** no combinar muestras, condiciones económicas, prácticas ni análisis jurídicos antes de completar evaluaciones independientes.

### DEC-0004 — Validación antes del MVP
- **Estado:** aceptada.
- **Decisión:** no iniciar el desarrollo del MVP hasta contar con evidencia suficiente del problema, aceptación, alcance y viabilidad.
- **Consecuencia:** la hoja de ruta prioriza investigación y definición antes del diseño técnico detallado.

### DEC-0005 — Uso de simulaciones sintéticas
- **Estado:** aceptada como método complementario sujeto a auditoría.
- **Decisión:** cualquier simulación multiagente se utilizará para generar hipótesis y escenarios, nunca como sustituto de entrevistas ni como evidencia estadística de demanda.
- **Consecuencia:** los resultados sintéticos se identificarán y almacenarán separados de los testimonios reales.

### DEC-0006 — Condiciones previas al trabajo de campo
- **Estado:** aceptada como condición de preparación.
- **Archivo:** [DEC-0006 — Condiciones previas al trabajo de campo](DEC-0006-trabajo-de-campo-y-datos.md).
- **Decisión:** no iniciar reclutamiento ni entrevistas hasta completar y aprobar las condiciones jurídicas, informativas, operativas y de privacidad para el país y modalidad correspondientes.

### DEC-0007 — MiroFish como laboratorio externo y sintético
- **Estado:** aceptada como criterio de arquitectura y gobernanza; ejecución técnica no autorizada.
- **Archivo:** [DEC-0007 — MiroFish como laboratorio externo y sintético](DEC-0007-mirofish-laboratorio-sintetico.md).
- **Decisión:** conservarlo como opción externa, aislada y exclusivamente sintética; no instalar, ejecutar, desplegar públicamente ni integrar hasta superar la revisión técnica y metodológica.

### DEC-0008 — Consolidación documental y foco de ejecución
- **Estado:** reemplazada en parte por DEC-0010 (2026-12-16): `research/investigacion.md` pasó al archivo; `research/privacidad-y-consentimiento.md` sigue vigente.
- **Fecha:** 2026-12-15.
- **Decisión:** mantener dos documentos maestros de trabajo: `research/investigacion.md` y `research/privacidad-y-consentimiento.md`. Los documentos duplicados anteriores se conservan como referencias históricas sustituidas.
- **Consecuencia:** README y hoja de ruta apuntan a las fuentes vigentes. MiroFish queda congelado y no genera tareas activas. No abrir nuevas líneas documentales salvo necesidad demostrable.
- **Límite:** esta consolidación no aprueba el trabajo de campo, no valida hipótesis comerciales y no define el producto final.


### DEC-0009 — Hipótesis prioritaria de diferenciación
- **Estado:** reemplazada por DEC-0010 (2026-12-16).
- **Archivo:** [DEC-0009 — Hipótesis prioritaria de diferenciación](DEC-0009-hipotesis-diferenciacion.md).
- **Decisión:** investigar si la persona mayor necesita y puede controlar directamente, de forma comprensible y revocable, qué información comparte y con quién. La revisión competitiva muestra que coordinación y permisos genéricos ya existen en alternativas.
- **Límite:** no demuestra demanda ni ventaja competitiva; no autoriza funcionalidades, precios, desarrollo ni trabajo de campo. Este último sigue sujeto a DEC-0006.

### DEC-0010 — Nuevo enfoque: ErHo es para la persona mayor independiente
- **Estado:** aceptada.
- **Fecha:** 2026-12-16.
- **Archivo:** [DEC-0010 — Nuevo enfoque](DEC-0010-enfoque-persona-mayor-independiente.md).
- **Decisión:** la usuaria de ErHo es la persona mayor que todavía es independiente, no la familia ni la cuidadora. ErHo se organiza en ErHo ayuda ("Ayuda cuando yo la pido"), agenda, trámites ("Mi jubilación bajo control"), seguridad, y tres partes vacías (salud, servicios y un módulo extra).
- **Límite:** no valida las ideas ni autoriza desarrollo ni entrevistas; estas siguen sujetas a DEC-0004 y DEC-0006.

## Gobernanza

Las decisiones nuevas deben agregarse como archivos individuales (por ejemplo, DEC-0008-titulo.md). No reescribir decisiones históricas para ocultar cambios: cuando una decisión cambie, registrar una nueva y marcar la anterior como reemplazada.
