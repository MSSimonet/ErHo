# Permisos, consentimiento y privacidad

## Principio rector
La persona titular conserva el control sobre qué información comparte, con quién, para qué finalidad y durante cuánto tiempo. El parentesco o la pertenencia a un grupo familiar no conceden acceso automático.

## Modelo de autorización
Se evaluará un modelo combinado: roles generales para simplificar tareas habituales y permisos específicos por recurso, acción y finalidad. Es una propuesta de diseño, no una arquitectura ya implementada.

## Requisitos
- Permisos explícitos, granulares y comprensibles.
- Separación entre lectura, creación, modificación y administración.
- Finalidad y vigencia visibles.
- Consulta sencilla de quién tiene acceso a qué.
- Revocación y revisión de autorizaciones.
- Registro de cambios relevantes.
- Denegación por defecto y mínimo privilegio.
- Protección contra escalamiento de privilegios.
- Procedimientos específicos para representación y apoyos a la decisión.

## Entidades conceptuales
Titular, integrante, rol, recurso, permiso, finalidad, vigencia y evento de auditoría.

## Reglas técnicas futuras
Toda operación protegida deberá autorizarse en el servidor. La interfaz no constituye un control de seguridad. Los permisos se revalidarán ante cambios de rol o membresía. Los registros de auditoría minimizarán datos personales y no expondrán contenido sensible innecesario.

## Privacidad por diseño
Antes de implementar se documentarán categorías de datos, finalidades, base jurídica, responsables y encargados, conservación, derechos, transferencias internacionales, medidas técnicas y organizativas, gestión de incidentes y evaluación de impacto cuando corresponda.

## Análisis por país
Argentina y España requieren análisis normativo diferenciado. En España deberá revisarse el RGPD y normativa nacional aplicable; en Argentina, la Ley 25.326 y sus normas complementarias vigentes. Este documento no constituye asesoramiento jurídico ni acredita cumplimiento.

## Casos que requieren decisión específica
Representación legal, apoyos para la toma de decisiones, capacidad cambiante, conflictos familiares, revocación, exportaciones y copias, acceso excepcional, fallecimiento y ejercicio de derechos. No se resolverán mediante excepciones técnicas improvisadas.
