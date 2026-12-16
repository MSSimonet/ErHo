> **CONGELADO.** MiroFish no se instala, ejecuta ni integra ([DEC-0007](../../docs/decisiones/DEC-0007-mirofish-laboratorio-sintetico.md)). Este documento se conserva como antecedente.

# Protocolo de experimentación con MiroFish — ErHo

**Versión:** 1.0  
**Estado:** diseño previo; no autorizado para ejecución hasta superar las puertas indicadas.  
**Herramienta:** MiroFish como sistema externo, aislado y no integrado en producción.

## 1. Objetivo

Explorar escenarios ficticios para detectar objeciones que el equipo no haya considerado, tensiones entre coordinación y autonomía, condiciones de aceptación, rechazo y revocación, fallos de comprensión de una propuesta y preguntas nuevas que convenga evaluar en investigación cualitativa real.

No se utiliza para medir demanda, prevalencia, aceptación poblacional, intención de compra, disposición a pagar ni para predecir conductas de personas reales.

## 2. Puertas de autorización

### G0 — Revisión de la herramienta
Antes de instalar o ejecutar: revisar el commit candidato, licencia AGPL-3.0, dependencias, avisos de seguridad, configuración, servicios externos, credenciales, costes y retención. La auditoría técnica existente es preliminar y corresponde a un commit concreto; no equivale a una certificación ni garantiza el estado actual de la rama.

### G1 — Aislamiento técnico
Entorno desechable y restringido; sin exposición pública, sin cuentas multiusuario, sin datos reales, sin secretos en el repositorio y con acceso de red limitado a lo imprescindible. No desplegar en infraestructura de producción de ErHo.

### G2 — Datos sintéticos
Usar únicamente escenarios ficticios redactados para el experimento. Prohibido incorporar entrevistas, notas, audios, transcripciones, consentimientos, contactos, documentos familiares o fragmentos derivados de participantes, incluso si se sustituyeron nombres.

### G3 — Diseño revisado
Definir pregunta, hipótesis exploratoria, variables, perfiles, escenarios, condiciones de comparación, número de corridas y criterios de interpretación antes de ejecutar.

### G4 — Registro reproducible
Registrar commit exacto, configuración, modelo/proveedor, fecha, prompts, parámetros, número de agentes, rondas, errores, costes y archivos generados. No guardar credenciales.

Si cualquiera de estas puertas no se cumple, el experimento permanece **NO EJECUTABLE**.

## 3. Preguntas experimentales permitidas

- ¿Qué objeciones aparecen cuando una persona conserva el control de cada permiso?
- ¿Qué ambigüedades produce la expresión «compartir información»?
- ¿Qué condiciones hacen que una propuesta resulte invasiva?
- ¿Qué alternativas sencillas podrían resolver el episodio sin una plataforma?
- ¿Qué sucede cuando una persona revoca un permiso?
- ¿Qué conflicto aparece cuando dos familiares discrepan sobre una tarea?

No formular preguntas como «¿qué porcentaje de mayores usaría ErHo?» o «¿cuánto pagarían las familias?».

## 4. Diseño de una corrida

Completar esta ficha antes de ejecutar:

| Campo | Registro requerido |
|---|---|
| ID del experimento | MFS-AAAAMMDD-## |
| País/contexto | Argentina, España o neutral; justificar |
| Pregunta | Una pregunta concreta |
| Hipótesis exploratoria | Qué tensión se espera observar; no es hipótesis validada |
| Escenario | Texto ficticio versionado |
| Perfiles | IDs y versiones de research/mirofish-perfiles-sinteticos.md |
| Variable modificada | Una variable por comparación |
| Condiciones constantes | Perfiles, instrucciones y parámetros que no cambian |
| Corridas | Cantidad y motivo; no equivale a muestra estadística |
| Métrica cualitativa | Objeciones, condiciones, contradicciones, preguntas |
| Riesgo de sesgo | Cómo puede inducir la respuesta el prompt |
| Criterio de cierre | Qué resultado justificaría reformular la pregunta |

## 5. Secuencia de trabajo

1. Redactar el escenario sin mencionar una solución al inicio cuando se explora el problema.
2. Revisar que cada hecho sea ficticio y que los desconocidos no se completen.
3. Ejecutar un escenario por vez.
4. Conservar resultados completos en un espacio de prueba restringido y temporal.
5. Clasificar cada salida como objeción, condición, alternativa, contradicción, ambigüedad o artefacto.
6. Repetir solo cuando exista una razón definida: estabilidad, sensibilidad a una variable o exploración de un caso límite.
7. Redactar una síntesis que incluya resultados desfavorables y explicaciones alternativas.
8. Eliminar archivos temporales conforme a la política del entorno de prueba.

## 6. Registro de resultados

| ID de salida | Tipo | Descripción breve | Supuesto involucrado | ¿Requiere pregunta real? |
|---|---|---|---|---|
| — | Objeción / condición / alternativa / contradicción / artefacto | — | — | Sí / No / A confirmar |

No utilizar conteos de agentes o repeticiones como porcentajes, intervalos de confianza o frecuencias de población. Las repeticiones permiten observar sensibilidad del sistema, no representatividad social.

## 7. Criterios de calidad

- **Trazabilidad:** cada hallazgo remite a escenario, perfil, prompt y corrida.
- **Contradicción:** se conservan resultados que cuestionan la hipótesis.
- **Estabilidad:** se identifica si la salida cambia con pequeñas modificaciones.
- **No inducción:** se revisa si la pregunta o el prompt sugieren la respuesta.
- **No falsa precisión:** no se inventan atributos ni cifras.
- **Utilidad:** cada salida debe producir una pregunta o caso límite concreto; si no, no justifica más corridas.

## 8. Entregables

- ficha de experimento aprobada;
- escenario y perfiles versionados;
- registro técnico y costes;
- matriz de hallazgos sintéticos;
- lista de preguntas nuevas para investigación;
- limitaciones y decisión de cierre;
- registro de borrado de archivos temporales, cuando corresponda.

## 9. Prohibiciones

- No usar datos personales reales ni seudonimizados de participantes.
- No enviar información identificable o confidencial a proveedores externos.
- No usar resultados para decisiones sobre personas concretas.
- No afirmar que los agentes representan a la población.
- No presentar simulaciones como entrevistas, evidencia empírica o validación de mercado.
- No desplegar públicamente MiroFish ni integrarlo en ErHo sin una nueva decisión técnica y jurídica.

## 10. Estado inicial

**NO EJECUTADO.** La existencia de este protocolo no autoriza instalación ni ejecución. La auditoría técnica preliminar recomienda no instalar ni desplegar MiroFish por ahora. Primero debe actualizarse la revisión sobre un commit candidato y resolverse G0–G3.
