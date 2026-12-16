> **CONGELADO.** MiroFish no se instala, ejecuta ni integra ([DEC-0007](../../docs/decisiones/DEC-0007-mirofish-laboratorio-sintetico.md)). Este documento se conserva como antecedente.

# Auditoría técnica preliminar de MiroFish para ErHo

**Fecha de revisión:** 2026-12-14  
**Repositorio examinado:** [666ghj/MiroFish](https://github.com/666ghj/MiroFish)  
**Rama:** `main`  
**Commit observado:** `7657031ac01184afe2cb220f5ee3545573b5e843`  
**Método:** inspección estática de archivos y metadatos públicos, revisión de issues/PRs y consulta de avisos publicados. No se instaló, ejecutó ni sometió a pruebas dinámicas el proyecto.

## Dictamen ejecutivo

**No integrar MiroFish en ErHo ni exponerlo a Internet.** La rama revisada presenta carencias estructurales de seguridad para un servicio multiusuario: no se observa una capa de autenticación/autorización en la fábrica Flask ni en las rutas examinadas; CORS permite cualquier origen en `/api/*`; el backend escucha en `0.0.0.0` por defecto; y la clave secreta conserva un valor de desarrollo conocido si no se configura otra. También se identifican rutas de archivos construidas con identificadores recibidos por API sin normalización de ruta.

MiroFish puede seguir considerándose, en el futuro, como experimento local aislado con datos enteramente ficticios. La utilidad potencial no compensa hoy el riesgo operativo, la dependencia de servicios externos y la falta de validez empírica de sus resultados.

## 1. Seguridad

### Hallazgos confirmados en el código de la rama examinada

| Severidad | Hallazgo | Evidencia y consecuencia |
|---|---|---|
| Crítica para uso público | No se observa autenticación ni autorización de usuarios/recursos | `backend/app/__init__.py` registra los blueprints de graph, simulation y report sin middleware de identidad. Las rutas revisadas operan con IDs de proyecto, simulación y reporte. No hay aislamiento por propietario/tenant. |
| Alta | CORS comodín | La fábrica configura `CORS(app, resources={r"/api/*": {"origins": "*"}})`. No restringe los orígenes al dominio que utiliza la aplicación. CORS por sí solo no reemplaza autenticación, pero amplía la superficie de exposición del navegador. |
| Alta | Secreto de desarrollo por defecto | `backend/app/config.py` define `SECRET_KEY` como `mirofish-secret-key` cuando falta la variable de entorno. La aplicación no fuerza un secreto aleatorio ni falla al arrancar por ese valor. |
| Alta | Escucha pública por defecto | `backend/run.py` usa `FLASK_HOST` con valor por defecto `0.0.0.0`; Docker publica los puertos 3000 y 5001 en el host. No debe confundirse una configuración de desarrollo con una frontera de seguridad. |
| Alta | IDs usados como componentes de rutas | `ProjectManager._get_project_dir(project_id)` y `SimulationManager._get_simulation_dir(simulation_id)` concatenan IDs directamente con directorios base. Los IDs llegan desde rutas y cuerpos de API. No se aprecia una comprobación canónica de que la ruta final permanezca dentro del directorio permitido. |
| Alta | Registro potencial de contenido sensible | `ReportLogger` persiste íntegramente el requisito de simulación, contexto, llamadas/resultados de herramientas y respuestas del modelo en `agent_log.jsonl`. Los logs pueden contener texto de documentos o información que no debería circular ni quedar retenida sin política de acceso y eliminación. |
| Media | Subida de archivos con controles limitados | Se limita el tamaño total de la petición a 50 MB y se filtran extensiones PDF/MD/TXT/Markdown. El nombre guardado se reemplaza por uno aleatorio, lo cual es positivo; no equivale a análisis antimalware, validación profunda del contenido ni protección frente a documentos malformados. |
| Alta | Errores con información interna | Algunas rutas de simulación y reporte devuelven `traceback.format_exc()` al cliente en respuestas 500. Puede revelar rutas, estructura interna y detalles operativos. |

**Alcance de la afirmación:** la ausencia de autenticación se concluye de la fábrica y las rutas inspeccionadas y coincide con la FAQ mantenida por el propio repositorio. No se realizó un análisis exhaustivo de cada línea de todas las rutas ni una prueba de penetración.

### Avisos e issues de seguridad que requieren seguimiento

- [Issue #487 — Missing Authentication for Critical Functions](https://github.com/666ghj/MiroFish/issues/487): abierto en la consulta realizada; describe exposición de operaciones críticas sin autenticación.
- [Issue #488 — Cross-Tenant IPC Command Injection](https://github.com/666ghj/MiroFish/issues/488): abierto en la consulta; reporta que IDs de simulación influyen en rutas IPC y que el proceso de simulación acepta comandos desde archivos IPC. La implementación actual conserva una comunicación IPC basada en archivos; no se ejecutó una prueba de explotación.
- [Issue #489 — Arbitrary SQLite Database Read](https://github.com/666ghj/MiroFish/issues/489): abierto en la consulta; reporta traversal mediante el parámetro `platform` en endpoints de posts/comments. Debe comprobarse la corrección exacta de esas rutas antes de cualquier uso.
- [Issue #306 — Path traversal via unsanitized IDs](https://github.com/666ghj/MiroFish/issues/306): abierto en la consulta; se relaciona con IDs de proyecto, simulación y reporte.
- [Issue #483 — Werkzeug Remote Code Execution](https://github.com/666ghj/MiroFish/issues/483): figura cerrado. La configuración actual establece DEBUG por defecto en falso; eso reduce el riesgo concreto de depurador expuesto, pero no corrige las carencias de autenticación/autorización anteriores.

La FAQ del proyecto también advierte expresamente que la configuración por defecto no es apta para un servicio público multiusuario y enumera CORS comodín, secreto por defecto, ausencia de identidad/tenancy y problemas de validación de rutas.

## 2. Dependencias y cadena de suministro

### Lo que se verificó

- Existe `backend/uv.lock`, con versiones resueltas y hashes; el proyecto declara Python `>=3.11,<3.13`.
- Existe `frontend/package-lock.json` (lockfile v3); el proyecto declara Node `>=18`.
- `backend/pyproject.toml` combina rangos amplios para varias dependencias con versiones fijadas para otras (por ejemplo, Zep Cloud y CAMEL/OASIS). Tener lockfiles mejora la reproducibilidad, pero no garantiza que las versiones estén libres de vulnerabilidades.
- El uso normal requiere credenciales separadas para el proveedor LLM y Zep Cloud. La FAQ del proyecto confirma que el flujo oficial depende de Zep Cloud y no de una instancia local autogestionada.

### Estado de vulnerabilidades

La FAQ oficial del proyecto (#726), actualizada el 8 de agosto de 2026 y verificada por sus autores contra un commit de julio, indica que `npm audit` de raíz y frontend reportaban cero vulnerabilidades conocidas en ese momento. Ese resultado **no cubre dependencias Python ni garantiza el estado del commit revisado aquí**. Los lockfiles actuales sí permiten reproducir una auditoría, pero en esta revisión no se ejecutó OSV-Scanner, `npm audit`, ni se generó un SBOM.

Antes de instalar se requiere ejecutar, sobre el commit exacto y en un entorno aislado:
1. OSV-Scanner o herramienta equivalente sobre `uv.lock` y ambos lockfiles npm disponibles.
2. Auditoría npm de raíz y frontend.
3. SBOM (CycloneDX o SPDX) y revisión de licencias directas/transitivas.
4. Verificación de procedencia, integridad de imágenes Docker y acciones de CI.
5. Revisión de alertas por versión realmente resuelta y ruta de dependencia; no aplicar actualizaciones forzadas a ciegas.

No se instalaron paquetes ni se ejecutaron escáneres en esta revisión.

## 3. Calidad de perfiles y simulaciones

### Riesgo de fabricar atributos

El generador de perfiles (`backend/app/services/oasis_profile_generator.py`) solicita al modelo completar atributos como edad, género, ubicación, profesión, MBTI, intereses, antecedentes y opiniones. El prompt pide una representación “lo más realista posible” y contempla rasgos que pueden no estar contenidos en las fuentes. Cuando falla el LLM, el fallback basado en reglas asigna valores aleatorios a edad, género, país y MBTI para ciertos tipos de entidad.

Esto crea un riesgo claro de **falsa precisión**: un agente puede parecer una persona fundamentada en datos cuando parte de su biografía es inventada. MBTI tampoco debe tratarse como variable validada para segmentación o predicción. Para ErHo, los perfiles sintéticos deben usar únicamente atributos declarados en el escenario, marcar explícitamente lo ficticio y evitar edad, salud, capacidad, ingresos o relaciones personales no sustentadas.

### Riesgo de conclusiones engañosas

La simulación multiagente genera interacciones dentro de un entorno y reglas definidos por el propio sistema. No hay evidencia de que la distribución de agentes, sus perfiles o su comportamiento estén calibrados para representar a familias de Argentina o España. La frecuencia de una respuesta entre agentes no equivale a prevalencia poblacional, intención de compra ni disposición a pagar.

La generación de informes usa un agente ReAct con acceso a herramientas de consulta del grafo. El informe es una salida generativa, no una evaluación independiente. Se deben revisar trazabilidad de cada afirmación, datos de origen, supuestos, resultados negativos y estabilidad entre corridas.

### Criterios mínimos si se ensaya más adelante

- Solo datos sintéticos y no identificables; nunca entrevistas, transcripciones, documentos familiares ni datos personales reales.
- Separar los experimentos de Argentina y España.
- Incluir perfiles que rechacen la solución y escenarios de revocación de permisos y desacuerdo.
- Prohibir que el modelo complete atributos personales ausentes; usar “desconocido” en vez de inventar.
- Registrar versión, commit, modelo, parámetros, prompts, número de corridas y costes.
- Presentar resultados como hipótesis exploratorias, nunca como validación de mercado.
- Contrastar cada pregunta útil surgida de la simulación con entrevistas reales independientes.

## 4. Servicios externos, datos y costes

La configuración oficial requiere `LLM_API_KEY` y `ZEP_API_KEY`. El código de construcción del grafo transmite fragmentos/documentos al servicio Zep Cloud y usa el proveedor LLM configurado. Por tanto, no se debe asumir procesamiento exclusivamente local ni introducir información de participantes reales. Se deben revisar términos, región, retención, eliminación, subencargados y condiciones de cada proveedor.

El coste depende de tokens, modelo, volumen de documentos, agentes, rondas, llamadas de informe y uso de Zep. No se ha calculado un coste real porque no se ejecutaron pruebas ni se dispone de una configuración y tarifa cerradas.

## 5. Licencia

El repositorio declara **AGPL-3.0**. No equivale a prohibición de uso comercial, pero puede imponer obligaciones de entrega de código fuente y avisos cuando se distribuye una versión modificada; la cláusula de interacción remota de AGPL también requiere evaluación jurídica si se ofrece una versión modificada como servicio de red. Mantener MiroFish como herramienta externa, sin copiar código al repositorio ErHo, reduce acoplamiento técnico, pero no sustituye una revisión legal del caso de uso.

## 6. Decisión para ErHo

**Decisión recomendada: no instalar, no desplegar públicamente y no integrar MiroFish en ErHo por ahora.**

Solo reconsiderar un ensayo local y aislado cuando se cumplan todos estos puntos:
1. Revisar un commit reciente y verificar correcciones de autenticación, autorización, tenancy, CORS, secretos, path traversal e IPC.
2. Resolver y documentar avisos de dependencias y licencias.
3. Deshabilitar acceso de red externo salvo el estrictamente necesario a proveedores, con secretos fuera del repositorio.
4. Usar datos sintéticos, directorios temporales y borrado verificable.
5. Ejecutar pruebas de seguridad y calidad de simulación en un entorno desechable.
6. Demostrar que el resultado aporta preguntas útiles que no se obtienen con un ejercicio más simple y económico.

## 7. Limitaciones de esta auditoría

Es una revisión estática preliminar, no una auditoría certificada ni una prueba de penetración. No se ejecutó el software, no se validaron exploits, no se analizaron exhaustivamente todos los endpoints, no se generó un SBOM ni se verificaron una por una las alertas de dependencias. El estado de la rama puede cambiar. Antes de tomar una decisión de instalación debe repetirse la revisión sobre el commit candidato.

## Fuentes principales

- [MiroFish — FAQ #726](https://github.com/666ghj/MiroFish/issues/726)
- [Código: aplicación Flask](https://github.com/666ghj/MiroFish/blob/main/backend/app/__init__.py)
- [Código: configuración](https://github.com/666ghj/MiroFish/blob/main/backend/app/config.py)
- [Código: inicio del backend](https://github.com/666ghj/MiroFish/blob/main/backend/run.py)
- [Código: perfiles OASIS](https://github.com/666ghj/MiroFish/blob/main/backend/app/services/oasis_profile_generator.py)
- [Código: gestor de proyectos](https://github.com/666ghj/MiroFish/blob/main/backend/app/models/project.py)
- [Issues de seguridad #306, #487, #488 y #489](https://github.com/666ghj/MiroFish/issues)
- [Dependencias Python](https://github.com/666ghj/MiroFish/blob/main/backend/pyproject.toml) y [lockfile](https://github.com/666ghj/MiroFish/blob/main/backend/uv.lock)
- [Licencia AGPL-3.0](https://github.com/666ghj/MiroFish/blob/main/LICENSE)


## 8. Revalidación del repositorio upstream — 2026-12-15

Se volvió a consultar el repositorio oficial y la rama `main` el 15/12/2026 mediante sus metadatos públicos y los archivos de configuración vigentes.

- Repositorio: https://github.com/666ghj/MiroFish
- Rama predeterminada: `main`.
- HEAD observado: `7657031ac01184afe2cb220f5ee3545573b5e843` (commit del 01/10/2026).
- Licencia declarada en metadatos: AGPL-3.0.
- Archivos reexaminados: `backend/app/__init__.py`, `backend/app/config.py`, `backend/run.py` y `LICENSE`.

Los puntos críticos de la revisión previa siguen presentes en el HEAD consultado:

1. La fábrica Flask mantiene CORS comodín para `/api/*`.
2. La clave secreta conserva el valor por defecto `mirofish-secret-key` si no se configura otra.
3. El backend conserva `0.0.0.0` como host por defecto.
4. Las rutas de API siguen registrándose sin que la fábrica examinada muestre una capa general de autenticación/autorización.
5. La configuración mantiene como valores predeterminados un endpoint LLM compatible con OpenAI y un modelo `gpt-4o-mini`; la configuración efectiva depende de variables de entorno.

Esta revalidación confirma que el commit observado en la auditoría anterior sigue siendo el HEAD de `main` al momento de la consulta; no demuestra que no existan ramas, forks o cambios no fusionados. Tampoco constituye una auditoría completa ni una prueba de explotación. No se instalaron paquetes ni se ejecutó el sistema.

**Dictamen actualizado:** se mantiene la recomendación de no instalar, no desplegar públicamente y no integrar MiroFish en ErHo. La opción de un ensayo futuro solo puede reconsiderarse tras una revisión técnica completa y controles compensatorios verificables.
