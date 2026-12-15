# Protocolo de simulación sintética para investigación — ErHo

## Propósito y límites
MiroFish se considera una herramienta externa de exploración de escenarios. Puede ayudar a generar objeciones, situaciones límite y preguntas adicionales. Sus agentes son sintéticos: no representan una muestra real, no estiman prevalencia, aceptación, demanda ni disposición a pagar.

Los resultados nunca se mezclarán con entrevistas reales ni se presentarán como evidencia de mercado.

## Estado técnico
Pendiente de instalación, inspección local, revisión de licencia, configuración, análisis de dependencias, costes y pruebas. No se ha ejecutado una simulación para ErHo.

## Diseño de experimentos
Realizar experimentos independientes para Argentina y España. Mantener constantes los ejes de investigación y adaptar únicamente el contexto local sustentado en fuentes. No introducir estereotipos ni asumir conductas por nacionalidad o edad.

### Perfiles sintéticos
- Persona mayor autónoma que no desea compartir información.
- Persona mayor que acepta ayuda bajo condiciones propias.
- Familiar que asume tareas de coordinación.
- Familiar que vive lejos.
- Familiar con baja disponibilidad.
- Familiares con desacuerdos.
- Persona que prefiere resolver la situación con herramientas existentes.
- Participante crítico que no percibe necesidad de una plataforma.

Los perfiles deben incluir diversidad de preferencias, hábitos y circunstancias. No simular diagnósticos ni inferir capacidad.

### Escenarios
1. Coordinación de tareas.
2. Familiar que vive lejos.
3. Información que una persona decide no compartir.
4. Desacuerdo entre familiares.
5. Sobrecarga de una persona.
6. Revocación de un permiso.
7. Rechazo de una herramienta.
8. Presentación neutral de una propuesta de solución, solo después de explorar el problema.

## Instrucción base para agentes
“Representá un perfil ficticio con preferencias, límites y contexto definidos. No presupongas que ErHo es necesario ni deseable. Explicá qué harías en una situación concreta y por qué. Podés rechazar la propuesta. No inventes datos sobre leyes, servicios o costumbres del país. Si falta información, indicá incertidumbre. La autonomía y la decisión de la persona acompañada deben tratarse como elementos centrales. No aceptes que el parentesco conceda acceso automático.”

## Controles contra sesgos
- Incluir agentes que rechazan la propuesta.
- No premiar respuestas favorables.
- Variar perfiles y condiciones.
- Registrar prompt, parámetros, modelo, fecha y número de corridas.
- Repetir escenarios con cambios controlados.
- Separar observaciones emergentes de interpretaciones del equipo.
- No convertir frecuencia de respuestas sintéticas en porcentajes poblacionales.

## Informe obligatorio
- versión de configuración y escenario;
- perfiles y supuestos;
- resultados sintéticos;
- objeciones y casos negativos;
- preguntas nuevas para entrevistas;
- límites, incertidumbres y posibles sesgos;
- separación explícita de evidencia real.

## Auditoría previa de la herramienta
Antes de instalar:
- verificar repositorio oficial y commit/tag;
- confirmar licencia y obligaciones de redistribución/uso;
- revisar requisitos de Node, Python y servicios externos;
- identificar claves/API necesarias y costes;
- inspeccionar dependencias, scripts y contenedores;
- revisar manejo de archivos, secretos y telemetría;
- no introducir información personal real;
- ejecutar primero con datos ficticios no sensibles.

## Decisión de arquitectura
MiroFish no se incorpora al código de producción de ErHo. Se mantiene como herramienta externa de investigación, salvo decisión futura documentada y revisión de licencia, seguridad y arquitectura.
