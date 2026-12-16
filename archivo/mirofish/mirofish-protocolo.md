> **CONGELADO.** MiroFish no se instala, ejecuta ni integra ([DEC-0007](../../docs/decisiones/DEC-0007-mirofish-laboratorio-sintetico.md)). Este documento se conserva como antecedente.

# Protocolo de simulación sintética para investigación — ErHo

## Propósito y límites
MiroFish se conserva como opción externa para explorar escenarios ficticios, objeciones, situaciones límite y preguntas adicionales. Sus agentes son sintéticos: no representan una muestra real, no estiman prevalencia, aceptación, demanda, disposición a pagar ni comportamiento de personas reales.

Los resultados nunca se mezclarán con entrevistas reales ni se presentarán como evidencia de mercado. No se permite cargar entrevistas, notas, audios, transcripciones, consentimientos, contactos ni datos seudonimizados de participantes.

## Estado técnico y autorización
**NO INSTALADO NI EJECUTADO PARA ErHo.** La auditoría técnica preliminar y su revalidación recomiendan no instalarlo, no desplegarlo públicamente y no integrarlo en el código del producto mientras persistan los riesgos identificados.

La existencia de este protocolo no autoriza instalación ni ejecución. Cualquier reconsideración requiere:
1. identificar y fijar un commit candidato;
2. revisar licencia, dependencias, scripts, servicios externos, secretos, telemetría y costes;
3. revisar autenticación, autorización, CORS, claves, exposición de red, almacenamiento y borrado;
4. preparar un entorno aislado, desechable y sin datos reales;
5. aprobar diseño, perfiles, prompts y criterios de interpretación;
6. registrar la decisión y la autorización antes de ejecutar.

## Perfiles y escenarios
Los perfiles vigentes están definidos en [Perfiles sintéticos](mirofish-perfiles-sinteticos.md). No se deben añadir atributos biográficos, diagnósticos, capacidad, ingresos ni hábitos que no estén definidos y justificados en el escenario.

Los escenarios posibles incluyen coordinación de tareas, distancia entre familiares, privacidad, desacuerdos, sobrecarga, revocación de permisos, rechazo de herramientas y alternativas existentes. Cada experimento debe formular una pregunta concreta y evitar inducir una respuesta.

## Protocolo de ejecución
Aplicar [el protocolo de experimentación](mirofish-protocolo-experimentacion.md). Mantener constantes las variables que no se estén estudiando, registrar configuración y resultados, conservar contradicciones y clasificar artefactos.

## Validación e interpretación
Aplicar [Validación e interpretación de resultados](mirofish-validacion-resultados.md). Una salida sintética puede generar una pregunta para investigar; no confirma que esa situación exista en la población.

El contraste con evidencia real se realiza fuera de MiroFish por el equipo investigador, una vez autorizado el trabajo de campo. No se copian registros de participantes al simulador.

## Instrucción base para agentes
“Representá únicamente el perfil ficticio y el escenario definidos. No presupongas que ErHo es necesario ni deseable. Podés rechazar la propuesta o pedir aclaraciones. No inventes datos biográficos, leyes, servicios, precios ni costumbres. Si falta información, indicá incertidumbre. No infieras incapacidad por edad ni consentimiento por parentesco. Explicá qué hecho del escenario sustenta tu respuesta.”

## Informe obligatorio
- ID, versión y pregunta del experimento;
- commit exacto, configuración, modelo/proveedor y parámetros;
- perfiles y escenario versionados;
- resultados sintéticos, contradicciones y artefactos;
- preguntas nuevas que podrían investigarse;
- costes, errores, límites e incertidumbres;
- confirmación de que no se usaron datos personales reales;
- decisión de cierre y borrado de temporales.

## Decisión de arquitectura
MiroFish no se incorpora al código de producción de ErHo. Se mantiene como herramienta externa potencial, aislada y exclusivamente sintética, sujeta a una nueva decisión documentada y a la aprobación de las puertas técnicas y metodológicas.
