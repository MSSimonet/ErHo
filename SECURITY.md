# Política de seguridad

## Alcance
ErHo está en etapa de definición. No se declara actualmente un servicio de producción ni se garantiza un tiempo de respuesta de seguridad.

## Reporte responsable
No publiques vulnerabilidades, credenciales ni datos personales en issues públicos.

Hasta que se habilite un canal privado específico, contacta al titular del repositorio mediante los canales privados de GitHub. Incluye:
- descripción y contexto;
- pasos mínimos para reproducir;
- impacto potencial;
- versión, commit o componente afectado;
- evidencia técnica sin datos de terceros.

No realices pruebas que afecten disponibilidad, integridad o confidencialidad de sistemas ajenos.

## Manejo de secretos
- Nunca subir claves, tokens, contraseñas, certificados privados ni archivos .env.
- Si un secreto se publica accidentalmente, revocarlo y rotarlo inmediatamente; borrar el archivo del último commit no invalida una credencial expuesta.
- Utilizar variables de entorno o un gestor de secretos en futuros despliegues.

## Principios de seguridad previstos
- Mínimo privilegio y denegación por defecto.
- Autorización del lado servidor en cada operación.
- Protección contra acceso directo inseguro a objetos y escalamiento de privilegios.
- Registro de eventos de seguridad minimizando datos personales.
- Gestión documentada de incidentes y recuperación.
