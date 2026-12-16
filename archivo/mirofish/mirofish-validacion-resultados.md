> **CONGELADO.** MiroFish no se instala, ejecuta ni integra ([DEC-0007](../../docs/decisiones/DEC-0007-mirofish-laboratorio-sintetico.md)). Este documento se conserva como antecedente.

# Validación e interpretación de resultados sintéticos — ErHo

**Versión:** 1.0  
**Estado:** marco metodológico; no existen resultados de simulación acreditados.

## 1. Principio

Una salida de MiroFish es el resultado de agentes artificiales, prompts, datos de entrada, configuración y modelo. No es una observación de una persona real. La coherencia narrativa, el detalle o la repetición de una respuesta no convierten la salida en evidencia empírica.

MiroFish puede sugerir preguntas y escenarios. No puede validar por sí solo una hipótesis de mercado de ErHo.

## 2. Clasificación obligatoria

Cada resultado se etiqueta con una sola categoría principal:

| Categoría | Definición | Uso permitido |
|---|---|---|
| Objeción sintética | Razón ficticia para rechazar o limitar la propuesta | Convertir en pregunta abierta |
| Condición sintética | Condición hipotética para aceptar o continuar | Explorar si existe en casos reales |
| Alternativa | Forma ficticia de resolver el escenario sin ErHo | Investigar alternativas reales |
| Caso límite | Situación extrema o poco considerada | Revisar diseño y salvaguardas |
| Contradicción | Salida que cuestiona la hipótesis inicial | Revisar supuestos del equipo |
| Artefacto | Respuesta incoherente, inducida o no sustentada | Excluir y registrar |

No se etiqueta como «necesidad detectada», «preferencia de usuarios», «demanda» ni «validación».

## 3. Matriz de contraste con investigación real

La comparación se realiza por el equipo investigador, fuera de MiroFish, y solo después de que el trabajo de campo esté autorizado y existan resultados obtenidos legítimamente. No se cargan transcripciones, citas, notas ni bases reales en MiroFish.

| Hallazgo sintético | Pregunta que podría investigarse | Evidencia real necesaria | Estado |
|---|---|---|---|
| Una persona rechaza compartir información general | ¿Qué información considera privada y qué compartiría voluntariamente? | Respuesta directa de personas mayores; casos favorables y contrarios | No investigado |
| Una persona acepta permisos acotados | ¿Qué alcance, destinatario y duración considera aceptables? | Decisión directa y condiciones expresadas por la persona | No investigado |
| Familiares discrepan sobre permisos | ¿Cómo se resuelven hoy desacuerdos y quién decide? | Episodios concretos de familias; no inferir desde un agente | No investigado |
| Una alternativa manual parece suficiente | ¿Qué herramientas usan y qué problemas quedan sin resolver? | Episodios, frecuencia, consecuencias y alternativas actuales | No investigado |
| Revocar un permiso genera conflicto | ¿Qué ocurre cuando alguien cambia de opinión? | Relato directo, límites y prácticas actuales | No investigado |

La tabla es una guía de preguntas, no un registro de hallazgos reales.

## 4. Reglas de contraste

1. Evaluar Argentina y España por separado.
2. Buscar evidencia favorable, contraria y casos que no encajan.
3. Dar prioridad a episodios concretos y conducta relatada, no a opiniones abstractas.
4. Para autonomía y aceptación, utilizar evidencia directa de la persona mayor; la opinión de familiares no la sustituye.
5. Diferenciar relato de participante, interpretación del equipo y verificación externa.
6. No contar coincidencias entre simulación y entrevistas como confirmación independiente.
7. No modificar retrospectivamente el prompt para hacer que la simulación coincida con los resultados reales.
8. Registrar también los temas reales que MiroFish no anticipó.

## 5. Trazabilidad y auditoría

Por cada hallazgo sintético conservar:
- ID de experimento y salida;
- versión de escenario y perfil;
- commit de MiroFish;
- modelo/proveedor y parámetros;
- fecha y número de corrida;
- clasificación y justificación;
- pregunta de investigación sugerida;
- decisión de incluir, reformular o excluir.

Por cada contraste real conservar únicamente el código de investigación y la referencia interna aprobada; no copiar datos identificables al entorno de simulación.

## 6. Decisiones que no pueden basarse en MiroFish

No decidir con simulaciones:
- tamaño o atractivo de mercado;
- prevalencia de una dificultad;
- aceptación de personas mayores;
- disposición a pagar;
- selección de segmentos comerciales;
- eficacia, seguridad o impacto social;
- cumplimiento legal o ético;
- priorización de funcionalidades como si existiera demanda demostrada.

Estas decisiones requieren evidencia y métodos adecuados a cada pregunta.

## 7. Cierre de experimento

El informe final debe responder:
1. ¿Qué preguntas nuevas produjo?
2. ¿Qué objeciones o casos límite merecen investigación?
3. ¿Qué resultados fueron inestables o artefactos?
4. ¿Qué supuestos del equipo quedaron cuestionados?
5. ¿Qué evidencia real haría falta?
6. ¿Qué no puede concluirse?

**Conclusión obligatoria:** «Estos resultados son sintéticos y exploratorios. No representan una muestra real ni validan demanda, aceptación o comportamiento de mercado».

## 8. Estado actual

No hay resultados de MiroFish para ErHo documentados en este repositorio. No se debe completar esta sección con resultados hipotéticos ni marcar hipótesis H1–H9 como validadas a partir de simulaciones.
