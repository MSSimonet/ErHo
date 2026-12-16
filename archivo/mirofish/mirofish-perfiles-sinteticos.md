> **CONGELADO.** MiroFish no se instala, ejecuta ni integra ([DEC-0007](../../docs/decisiones/DEC-0007-mirofish-laboratorio-sintetico.md)). Este documento se conserva como antecedente.

# Perfiles sintéticos para experimentos ErHo

**Versión:** 1.0  
**Estado:** diseño metodológico; no ejecutado.  
**Uso permitido:** exclusivamente escenarios ficticios, sin datos personales reales ni perfiles derivados de participantes identificables.

## 1. Regla de construcción

Los perfiles son artefactos de prueba, no representaciones estadísticas de Argentina o España. No deben describirse como «personas típicas», segmentos validados ni retratos demográficos. Su función es tensionar decisiones de diseño y descubrir preguntas, objeciones y casos límite.

No completar atributos ausentes mediante inferencias del modelo. Si un atributo no está especificado, debe permanecer como «no definido». No asignar diagnósticos, nivel de capacidad, ingresos, edad exacta, ocupación, nacionalidad, historia familiar ni hábitos por defecto.

## 2. Catálogo inicial de perspectivas

| ID | Perspectiva ficticia | Necesidad o límite que explora | Postura inicial |
|---|---|---|---|
| S01 | Persona mayor que prioriza independencia y privacidad | Rechazo a compartir ubicación, rutinas o información personal | Escéptica |
| S02 | Persona mayor que acepta ayuda puntual bajo sus propias condiciones | Permisos específicos, temporales y revocables | Condicional |
| S03 | Persona mayor que no percibe un problema de coordinación | Valor real frente a prácticas actuales satisfactorias | No interesada |
| S04 | Familiar que coordina tareas concretas | Duplicaciones, recordatorios y distribución de responsabilidades | Exploratoria |
| S05 | Familiar que vive lejos | Coordinación sin asumir control ni exigir información continua | Condicional |
| S06 | Familiar con disponibilidad limitada | Coste de coordinación y límites de tiempo | Crítica |
| S07 | Dos familiares con criterios diferentes | Conflictos, autoridad, acuerdos y permisos | Divergente |
| S08 | Persona que prefiere herramientas ya disponibles | Coste de cambio, simplicidad y suficiencia de alternativas | Escéptica |
| S09 | Participante que rechaza la propuesta por principio | Condiciones de descarte y riesgos percibidos | Rechazo |
| S10 | Persona que cambia de opinión tras un escenario concreto | Sensibilidad a contexto; evitar asumir estabilidad artificial | Indeterminada |

No se asignan edades, género, diagnósticos, ingresos, composición familiar ni rasgos psicométricos. Si un experimento necesita una variable contextual, debe declararla como supuesto experimental y justificarla; no se presenta como hecho.

## 3. Variables controladas

Para cada escenario, el responsable define explícitamente:

- **Situación:** episodio ficticio y acotado.
- **Rol:** perspectiva que responde.
- **Objetivo:** qué decisión o tensión se quiere explorar.
- **Información disponible:** solo los hechos incluidos en el escenario.
- **Límite personal:** qué no acepta compartir o delegar.
- **Alternativa actual:** puede ser una práctica manual o una herramienta existente, sin inventar características de servicios reales.
- **Condición de cambio:** qué hecho podría modificar la postura.
- **Desenlace permitido:** aceptar, condicionar, rechazar o pedir información.

No se deben cambiar simultáneamente varias variables entre corridas si se pretende comparar resultados.

## 4. Plantilla de perfil

```yaml
profile_id: S01
version: 1
fictional: true
role: persona_mayor
initial_position: esceptica
scenario_facts:
  - "La persona organiza sus actividades con una agenda propia."
  - "Un familiar propone compartir un calendario."
unknowns:
  - edad
  - salud
  - ingresos
  - composicion_familiar
non_negotiable:
  - "No compartir información sin decidir qué, con quién y durante cuánto tiempo."
allowed_positions:
  - aceptar
  - aceptar_con_condiciones
  - rechazar
  - pedir_aclaracion
prohibited_inferences:
  - "No inferir incapacidad por edad."
  - "No inferir consentimiento por parentesco."
  - "No inventar datos biográficos."
```

La plantilla es ilustrativa. Los hechos de cada escenario deben ser redactados y revisados por el equipo antes de una corrida.

## 5. Reglas de interacción

1. El agente debe poder rechazar la propuesta sin penalización.
2. No debe tratar el parentesco como autorización.
3. Debe diferenciar ayuda, supervisión y vigilancia.
4. Debe poder pedir aclaraciones cuando falten datos.
5. No debe inventar leyes, prestaciones, precios, hábitos nacionales ni características de proveedores.
6. No debe simular ni inferir diagnósticos o capacidades cognitivas.
7. Debe explicar qué condición concreta sustenta cada respuesta.
8. Una respuesta sintética no se registra como cita ni testimonio real.

## 6. Variación entre Argentina y España

Los experimentos se mantienen separados. Solo se introducen diferencias locales cuando exista una fuente verificable o una decisión explícita de escenario. No se atribuyen preferencias a la nacionalidad. Si no hay información local suficiente, se utiliza el mismo escenario neutral en ambos contextos y se marca la variable como no evaluada.

## 7. Control de versiones

Registrar por perfil: ID, versión, autor/revisor, fecha, escenario asociado, cambios y motivo. No sobrescribir perfiles usados en una corrida; crear una nueva versión para preservar reproducibilidad.

## 8. Criterio de salida

Un perfil solo queda habilitado para experimentación cuando:
- su ficción está declarada;
- no contiene datos personales reales;
- los hechos y supuestos están separados;
- los atributos desconocidos permanecen desconocidos;
- incluye una postura que puede contradecir la hipótesis;
- fue revisado para evitar estereotipos y falsa precisión.

**Estado actual:** catálogo propuesto, sin agentes generados ni simulaciones ejecutadas.
