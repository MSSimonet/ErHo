> **ARCHIVADO (2026-12-16).** Este documento pertenece al enfoque anterior de ErHo, centrado en que la familia coordine el cuidado. Ya no es vigente. Se conserva como historial. Ver [DEC-0010](../../docs/decisiones/DEC-0010-enfoque-persona-mayor-independiente.md) y el [README del archivo](../README.md).

# Auditoría de coherencia documental — ErHo

**Fecha:** 2026-12-15  
**Alcance:** revisión cruzada de metodología, muestra, guiones, análisis, hipótesis, consentimiento, privacidad, proveedores, arquitectura y hoja de ruta.  
**Estado:** auditoría documental; no constituye revisión jurídica, ética ni de seguridad independiente.

## 1. Resultado ejecutivo

Los documentos revisados mantienen una línea metodológica coherente: ErHo continúa en definición y validación; no se acredita trabajo de campo; no se aprueba el MVP; Argentina y España deben analizarse por separado; la autonomía de la persona mayor prevalece sobre las expectativas de sus familiares; y las simulaciones sintéticas no sustituyen evidencia real.

Se detectó una inconsistencia de nivel de detalle: el protocolo de entrevistas no explicitaba con suficiente claridad que el piloto de cuatro entrevistas es una cohorte separada y no se suma automáticamente a la muestra principal. Se actualizó `research/protocolo-entrevistas.md` para alinearlo con el plan, el protocolo integral y el registro operativo.

## 2. Coherencias confirmadas

- **Muestra:** 40 entrevistas principales previstas, 20 por país; por país, 15 familiares y 5 personas mayores. Muestra cualitativa, intencional, no probabilística y no representativa.
- **Piloto:** cuatro entrevistas previstas en Argentina, dos familiares y dos personas mayores. Su inclusión en el análisis principal requiere decisión metodológica documentada; no se suma automáticamente.
- **Método:** primero experiencias y episodios concretos; ErHo y la hipótesis de solución se presentan solo después del descubrimiento del problema.
- **Análisis:** distingue hecho relatado, interpretación, opinión y suposición; exige evidencia favorable y contraria, casos negativos e incertidumbres.
- **Hipótesis:** H1–H9 se evalúan por país. H4 y H5 requieren evidencia directa de personas mayores. Interés verbal no equivale a adopción ni pago.
- **Privacidad:** contacto, llave de identidad, notas y análisis deben mantenerse separados; grabación desactivada por defecto; no enviar datos reales a MiroFish ni a servicios externos no evaluados.
- **Gobernanza:** DEC-0006 bloquea reclutamiento y entrevistas hasta cerrar las condiciones previas. La hoja de ruta no habilita por sí misma ninguna etapa.

## 3. Corrección documental aplicada

Se actualizó `research/protocolo-entrevistas.md` para:
- declarar expresamente la cohorte piloto separada;
- prohibir su incorporación automática a las 40 entrevistas principales;
- exigir una decisión documentada tras revisar cambios y comparabilidad del instrumento;
- diferenciar los códigos de piloto y muestra principal;
- vincular el inicio de cualquier invitación, reclutamiento o entrevista a las puertas de aprobación por país y modalidad.

## 4. Pendientes que bloquean el trabajo de campo

Los siguientes puntos no son meras tareas de documentación; requieren decisiones y evidencia operativa:

1. Designar la persona o entidad responsable del tratamiento y publicar un canal de contacto válido.
2. Definir finalidades y base jurídica por separado para reclutamiento, entrevista, notas, grabación opcional y seguimiento.
3. Seleccionar proveedores y documentar entidad contractual, regiones, accesos, subencargados, condiciones y transferencias.
4. Aprobar plazos de conservación y borrado por categoría de datos, incluyendo copias y llave de identidad.
5. Poner en funcionamiento los procedimientos para derechos, retiro, incidentes y eliminación.
6. Completar revisión profesional local para Argentina y España; determinar también si corresponde revisión ética o institucional.
7. Aprobar la información al participante y los instrumentos finales por país y modalidad.
8. Registrar una autorización escrita independiente para iniciar el piloto o el trabajo principal.

**Estado:** no se acredita el cierre de estos puntos. Reclutamiento, invitaciones y entrevistas permanecen bloqueados en ambos países.

## 5. Decisiones metodológicas pendientes, no resueltas por esta auditoría

- Justificar la distribución objetivo de 15 familiares y 5 personas mayores por país frente a los segmentos que finalmente se prioricen. Mantenerla como diseño exploratorio, no como cuota rígida.
- Definir criterios de diversidad y selección sin convertir edad, diagnóstico o discapacidad en sustitutos de necesidad o capacidad.
- Establecer cómo se documentarán las diferencias de vocabulario y contexto entre Argentina y España sin cambiar el constructo investigado.
- Definir el mecanismo de revisión secundaria de codificación y qué proporción de registros se revisará, si los recursos lo permiten.
- Resolver, después del piloto, qué entrevistas son comparables con la versión final del instrumento.

## 6. Límites de esta auditoría

- No se entrevistó a participantes ni se generó evidencia de mercado.
- No se verificó el cumplimiento legal de ErHo ni se emitió dictamen jurídico.
- No se seleccionaron proveedores ni se probaron configuraciones técnicas.
- No se ejecutó MiroFish ni se autorizaron datos reales en simuladores.
- No se aprobó el MVP, la arquitectura de producción ni el lanzamiento.

## 7. Documentos contrastados

- `research/plan-validacion.md`
- `research/protocolo-validacion-integral.md`
- `research/protocolo-entrevistas.md`
- `research/guion-familiares.md`
- `research/guion-personas-mayores.md`
- `research/analisis-entrevistas.md`
- `research/matriz-hipotesis.md`
- `research/registro-operativo.md`
- `research/consentimiento-y-datos.md`
- `research/matriz-cumplimiento-argentina-espana.md`
- `docs/arquitectura-datos-y-proveedores.md`
- `product/permisos-y-privacidad.md`
- `docs/vision-y-alcance.md`
- `docs/hoja-de-ruta.md`
- `docs/decisiones/DEC-0006-trabajo-de-campo-y-datos.md`

---
**Conclusión:** coherencia metodológica documental suficiente para continuar preparando la investigación, pero insuficiente para iniciar trabajo de campo. La siguiente prioridad es resolver los datos operativos y las revisiones locales que mantienen activa la DEC-0006.
