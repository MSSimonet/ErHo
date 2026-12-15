# Criterios de arquitectura y calidad

## Estado
Documento de criterios. No describe una arquitectura implementada ni selecciona tecnologías. La decisión técnica queda condicionada a la validación del problema y a la definición del MVP.

## Principios
- Diseñar desde los requisitos y los riesgos, no desde la moda tecnológica.
- Mantener límites claros entre identidad, autorización, dominio y presentación.
- Aplicar mínimo privilegio y denegación por defecto.
- Validar autorización en el servidor en cada operación protegida.
- Minimizar datos y limitar su conservación.
- Hacer trazables los cambios sensibles sin registrar contenido privado innecesario.
- Priorizar accesibilidad, rendimiento razonable, mantenibilidad y recuperación.
- Evitar dependencias y servicios externos que no aporten valor demostrado.

## Decisiones técnicas pendientes
Antes de seleccionar stack deben definirse:
1. Segmento y problema prioritarios.
2. Casos de uso y recorridos críticos.
3. Modelo de identidad, pertenencia y permisos.
4. Categorías de datos y finalidades.
5. Necesidades de disponibilidad, recuperación y soporte.
6. Requisitos legales y de residencia/transferencia de datos por país.
7. Coste de infraestructura y coste variable por familia activa.
8. Capacidad real de mantenimiento.

## Requisitos de calidad
### Seguridad
- Autenticación robusta y recuperación segura de cuenta.
- Autorización del lado servidor, comprobada en cada recurso y acción.
- Protección contra IDOR, escalamiento horizontal y vertical de privilegios.
- Gestión de secretos fuera del repositorio.
- Cifrado en tránsito y protección adecuada en reposo.
- Registro y respuesta ante incidentes.
- Dependencias revisadas y actualizadas con control de cambios.

### Privacidad
- Inventario de datos, finalidad y base jurídica antes de implementar.
- Minimización y plazos de conservación definidos.
- Exportación, rectificación y supresión cuando corresponda.
- Separación de entornos y datos de prueba sintéticos.
- No utilizar datos reales de entrevistas en servicios externos sin evaluación y autorización adecuadas.

### Accesibilidad y experiencia
- Lenguaje claro, navegación consistente y diseño adaptable.
- Contraste, foco visible, etiquetas y operación por teclado.
- Tipografía legible y objetivos táctiles adecuados.
- Pruebas con personas con diferentes niveles de alfabetización digital.

### Ingeniería
- Código modular y tipado cuando la tecnología lo permita.
- Formateo, lint y análisis estático automatizados.
- Pruebas unitarias, integración y extremo a extremo según riesgo.
- Revisiones de cambios y documentación de decisiones.
- Integración continua reproducible.
- Observabilidad sin recopilar datos personales innecesarios.

## Criterios de aceptación técnica
Ninguna funcionalidad sensible se considera lista sin:
- pruebas de autorización positivas y negativas;
- pruebas de revocación y cambio de rol;
- revisión de privacidad;
- manejo de errores y estados vacíos;
- criterios de accesibilidad pertinentes;
- documentación actualizada.

## Prohibiciones de diseño
- No inferir consentimiento por parentesco.
- No hacer vigilancia continua por defecto.
- No usar controles solo visuales para proteger recursos.
- No registrar contraseñas, tokens ni secretos.
- No utilizar información médica para personalización sin necesidad, base jurídica y controles específicos.
