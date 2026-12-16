# Inventario de proveedores y arquitectura de datos — ErHo

## 1. Estado y alcance

**Versión:** 1.0 — propuesta preliminar.  
**Fecha:** 2026-12-14.  
**Estado:** NO APROBADO PARA DATOS REALES NI TRABAJO DE CAMPO.  
**Decisión actual:** no hay proveedores seleccionados ni contrataciones acreditadas en este repositorio.

Este documento define qué información debe relevarse antes de contratar o configurar servicios y propone una arquitectura mínima para la investigación de ErHo en Argentina y España. No afirma que una herramienta esté contratada, configurada, auditada o cumpla por sí sola la normativa.

## 2. Principios de arquitectura

1. Minimización: recoger solo datos imprescindibles para coordinar y analizar cada entrevista.
2. Separación: los datos de contacto y la llave de identidad se almacenan separados de las notas.
3. Seudonimización: usar códigos de participante en notas y análisis; no confundir seudonimización con anonimización.
4. Acceso mínimo: acceso por persona y función, con autenticación reforzada cuando esté disponible.
5. Sin grabación por defecto: audio solo si existe necesidad justificada, autorización independiente y almacenamiento aprobado.
6. Sin automatización externa no evaluada: no enviar datos reales, audios o transcripciones identificables a simuladores, transcriptores o sistemas externos antes de aprobar proveedor, contrato, ubicación, subencargados y flujo.
7. Borrado verificable: definir conservación y eliminación por tipo de dato antes de recolectar.
8. Portabilidad y salida: poder exportar los datos necesarios y eliminarlos al finalizar el servicio.
9. Entornos separados: investigación real, datos sintéticos, desarrollo y pruebas no comparten datos personales.
10. La ubicación comercial del proveedor no demuestra dónde se alojan los datos ni desde dónde se accede a ellos.

## 3. Arquitectura lógica propuesta

```text
Participante
   |
   +--> Información y aceptación documentada
   |
   +--> Datos mínimos de coordinación
   |       [Repositorio A: contacto / agenda]
   |       acceso restringido; eliminación según plazo
   |
   +--> Entrevista sin audio por defecto
           |
           +--> Código de participante
                   |
                   +--> [Repositorio B: notas seudonimizadas]
                   |       sin nombre, teléfono, domicilio ni identificadores directos
                   |
                   +--> [Repositorio C: llave código-identidad]
                           separado de B; acceso excepcional y restringido

Notas revisadas y minimizadas
   |
   +--> [Repositorio D: análisis / hallazgos]
           sin llave de identidad ni datos de contacto
           resultados agregados y citas revisadas por riesgo de reidentificación
```

Los repositorios A, B, C y D son separaciones lógicas mínimas; pueden ser servicios distintos o espacios con controles equivalentes. La decisión técnica final depende de las herramientas, accesos y riesgos que se documenten.

### 3.1 Flujos prohibidos hasta aprobación

- Subir audio o transcripciones identificables a servicios de transcripción o IA no evaluados.
- Copiar notas reales a repositorios públicos, issues, demostraciones o entornos de desarrollo.
- Compartir la llave de identidad con personas que solo necesitan analizar respuestas.
- Usar cuentas personales compartidas o enlaces públicos para almacenar datos de participantes.
- Reutilizar datos para marketing, entrenamiento de modelos, perfiles o finalidades incompatibles no informadas.

## 4. Inventario de tratamientos y repositorios

| ID | Activo / conjunto | Datos permitidos inicialmente | Datos excluidos | Acceso | Retención | Estado |
|---|---|---|---|---|---|---|
| D-01 | Contacto y coordinación | Medio de contacto mínimo, disponibilidad, país | Respuestas de entrevista, salud, documentos | Coordinador autorizado | Pendiente de definir | No habilitado |
| D-02 | Llave de identidad | Código y dato mínimo para vincular contacto cuando sea necesario | Notas y audio | Responsable designado, acceso excepcional | Pendiente de definir | No habilitado |
| D-03 | Notas de entrevista | Código, perfil amplio, respuestas relevantes minimizadas | Nombre, teléfono, domicilio, diagnósticos, datos de terceros | Investigadores autorizados | Pendiente de definir | No habilitado |
| D-04 | Audio, si se aprueba | Voz de la entrevista estrictamente necesaria | Audio ambiental o de terceros no participantes | Acceso excepcional | Plazo corto por justificar | Desactivado por defecto |
| D-05 | Transcripción, si se aprueba | Texto revisado y desidentificado | Identificadores directos y contenido no necesario | Investigadores autorizados | Pendiente de definir | No habilitado |
| D-06 | Análisis | Códigos, categorías, fragmentos minimizados y agregados | Llave de identidad, contacto, datos sensibles | Equipo de análisis | Según plan de investigación | No habilitado |
| D-07 | Consentimientos y constancias | Código, versión, fecha, decisiones separadas de participación y grabación | Copias de documentos de identidad salvo necesidad legal documentada | Responsable designado | Pendiente de definir | No habilitado |

## 5. Inventario de proveedores

No se selecciona ningún proveedor en esta versión. Completar una fila por servicio y por entidad contractual; si hay subencargados, registrar cada uno.

| Servicio | Proveedor / producto | Entidad contractual | País de almacenamiento | Acceso remoto desde | Subencargados | Contrato / DPA | Base / región configurada | Estado |
|---|---|---|---|---|---|---|---|---|
| Correo y contacto | Por decidir | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | No seleccionado |
| Agenda / formularios | Por decidir | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | No seleccionado |
| Videollamada | Por decidir | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | No seleccionado |
| Almacenamiento de contacto | Por decidir | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | No seleccionado |
| Almacenamiento de notas | Por decidir | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | No seleccionado |
| Gestor de consentimientos | Por decidir | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | No seleccionado |
| Transcripción | No usar inicialmente | — | — | — | — | — | — | Deshabilitado |
| Analítica / investigación | Por decidir | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | No seleccionado |

## 6. Evaluación obligatoria de cada proveedor

Antes de habilitar un servicio, registrar evidencia para cada punto:

- Identidad legal del proveedor y entidad que firma.
- Función: responsable independiente, encargado, subencargado u otro rol; justificarlo según el servicio real.
- Finalidad y categorías de datos que recibirá.
- País y región de alojamiento de datos primarios, réplicas, copias y registros técnicos.
- Países desde los que personal de soporte o subencargados pueden acceder.
- Lista de subencargados y mecanismo de aviso/cambio.
- Contrato de tratamiento o instrumento aplicable, instrucciones, confidencialidad y asistencia en derechos e incidentes.
- Mecanismo de transferencia internacional, si existe; comprobar adecuación u otra garantía aplicable según origen, destino y rol.
- Cifrado en tránsito y reposo, gestión de claves y opciones de autenticación.
- MFA, roles, permisos, registros de acceso y revisión de usuarios.
- Copias de seguridad, recuperación, borrado, retención y tratamiento al terminar el contrato.
- Uso de datos para publicidad, analítica propia, entrenamiento o mejora de servicios; desactivar usos no necesarios y no aceptar términos incompatibles.
- Exportación, portabilidad, formatos y plazo de eliminación al cerrar la cuenta.
- Historial de incidentes relevante, canal de notificación y compromisos contractuales.
- Evidencia disponible: DPA, condiciones, documentación técnica, certificaciones y configuración real. Una certificación no sustituye el análisis del caso.

## 7. Criterios de selección y descarte

### Requisitos excluyentes

- No permite identificar entidad contractual, ubicación o subencargados.
- No ofrece condiciones contractuales suficientes para el rol que desempeña.
- No permite limitar accesos ni eliminar datos conforme al plan.
- Usa datos para finalidades incompatibles que no se pueden desactivar o justificar.
- No permite conocer o controlar transferencias y accesos internacionales relevantes.
- Exige recopilar más datos de los necesarios.

### Preferencias

- Almacenamiento regional seleccionable y documentado.
- Cifrado, MFA, roles granulares y registros de auditoría.
- Exportación en formatos abiertos y eliminación verificable.
- Contratos claros, soporte y documentación técnica accesible.
- Coste proporcional al piloto y posibilidad de cancelar sin bloqueo tecnológico.

## 8. Controles técnicos mínimos

| Control | Requisito de salida | Evidencia | Estado |
|---|---|---|---|
| Identidades individuales | Sin cuentas compartidas; usuarios nominativos | Lista de usuarios y roles | Pendiente |
| MFA | Activado en cuentas con acceso a datos personales cuando el servicio lo permita | Captura o registro de configuración sin datos de participantes | Pendiente |
| Mínimo privilegio | Cada usuario accede solo a los conjuntos necesarios | Matriz de permisos probada | Pendiente |
| Cifrado | Transporte seguro y cifrado en reposo o justificación documentada de alternativa | Documentación y configuración | Pendiente |
| Copias | Política de respaldo y expiración conocida | Configuración y prueba de restauración | Pendiente |
| Registro | Accesos y cambios relevantes trazables sin registrar contenido innecesario | Configuración y muestra técnica | Pendiente |
| Eliminación | Borrado de originales, exportaciones y copias según posibilidades y plazos | Procedimiento y prueba | Pendiente |
| Incidentes | Contacto, clasificación, escalamiento y evaluación de notificación | Procedimiento aprobado | Pendiente |
| Entornos | Datos sintéticos en desarrollo; datos reales solo en entorno aprobado | Inventario de entornos | Pendiente |

## 9. Retención preliminar: decisiones pendientes

No se fijan plazos numéricos sin conocer finalidad, base jurídica, obligaciones y proveedores. El responsable deberá aprobar un calendario que cubra, por separado:

1. Datos de contacto de personas que no participan.
2. Datos de coordinación de participantes.
3. Llave de identidad y código.
4. Notas originales y notas minimizadas.
5. Audio, si se habilita.
6. Transcripciones, si se habilitan.
7. Constancias de información y decisiones de consentimiento.
8. Resultados agregados y documentación de auditoría.
9. Copias de seguridad y registros técnicos.

Cada plazo debe indicar inicio del cómputo, motivo, responsable de eliminación, método, copias afectadas y evidencia de cierre.

## 10. Flujo de datos y transferencias

Por cada proveedor, elaborar un diagrama con:

- país desde el que se obtiene el dato;
- entidad que lo recoge y rol jurídico;
- servicio y entidad que lo procesa;
- región de alojamiento, réplicas y copias;
- acceso remoto de soporte y subencargados;
- país de destino de cada transferencia;
- instrumento jurídico y evaluación aplicable;
- retorno, exportación y borrado.

La adecuación de Argentina y de la Unión Europea para transferencias entre ambos territorios no resuelve los flujos hacia terceros países ni sustituye el resto de obligaciones de protección de datos. Verificar la vigencia de las decisiones y el recorrido real del dato antes de cada alta de proveedor.

## 11. Decisiones de arquitectura pendientes

| ID | Decisión | Alternativa recomendada para el piloto | Quién debe aprobar | Estado |
|---|---|---|---|---|
| A-01 | ¿Grabar entrevistas? | No; notas manuales minimizadas | Responsable de investigación y privacidad | Propuesta |
| A-02 | ¿Guardar datos de contacto junto a notas? | No; separación lógica y permisos distintos | Responsable | Propuesta |
| A-03 | ¿Usar transcripción automática? | No durante el piloto inicial | Responsable y privacidad | Propuesta |
| A-04 | ¿Usar simuladores con datos reales? | No; solo datos sintéticos no derivados de participantes identificables | Responsable | Propuesta |
| A-05 | ¿Un repositorio por país? | Decidir tras identificar responsable, proveedores, transferencias y necesidad operativa | Responsable y asesor local | Pendiente |
| A-06 | ¿Una entidad responsable para ambos países? | No asumir; analizar roles y establecimiento real | Titular del proyecto y asesores locales | Pendiente |

## 12. Puerta de habilitación

El servicio no puede almacenar datos reales de participantes hasta que se cumplan todos estos puntos:

- [ ] Responsable y roles definidos.
- [ ] Finalidad y base jurídica por país documentadas.
- [ ] Inventario de datos aprobado.
- [ ] Proveedores y subencargados evaluados.
- [ ] Ubicación, accesos y transferencias documentados.
- [ ] Contratos e instrumentos aplicables revisados.
- [ ] Seguridad y permisos probados.
- [ ] Retención, exportación y borrado aprobados.
- [ ] Avisos y procedimientos de derechos operativos.
- [ ] Revisión local y ética/institucional completada cuando corresponda.
- [ ] Autorización escrita para el piloto.

**Estado global: BLOQUEADO.** Hasta entonces solo se permiten datos ficticios o sintéticos, sin información personal real ni combinaciones que permitan identificar a personas.

## 13. Relación con otros documentos

- `archivo/enfoque-familiar-2026-12-15/sustituidos/matriz-cumplimiento-argentina-espana.md`
- `archivo/enfoque-familiar-2026-12-15/sustituidos/consentimiento-y-datos.md`
- `archivo/enfoque-familiar-2026-12-15/registro-operativo.md`
- `product/permisos-y-privacidad.md`
- `docs/decisiones/DEC-0006-trabajo-de-campo-y-datos.md`

## 14. Historial

- 2026-12-14 — v1.0: inventario y arquitectura lógica propuestos. No se seleccionaron proveedores ni se habilitó el tratamiento de datos reales.
