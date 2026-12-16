# Estudio de mercado de ErHo (investigación documental)

**Fecha:** 2026-12-16.
**Qué es:** copia en el repo del estudio de mercado hecho el 16 de diciembre de 2026. Se hizo solo con fuentes públicas, sin hablar con personas.
**Cómo leerlo:** el informe empezó evaluando el enfoque anterior (la familia coordina el cuidado) y terminó en el enfoque actual (la persona mayor independiente). Las secciones "Resumen" a "Enfoques alternativos" evalúan el enfoque anterior y se conservan como contexto. Las ideas elegidas están en "Las partes de ErHo" y desde "Ideas para la persona mayor que todavía vive sola" en adelante. Ver [DEC-0010](../docs/decisiones/DEC-0010-enfoque-persona-mayor-independiente.md).

## Las partes de ErHo

ErHo se organiza en siete partes; tres ya tienen una idea elegida. En todas se repite la misma regla: la persona mayor decide a quién invita, qué puede ver esa persona y hasta cuándo. Salud, servicios y un módulo extra que Marcelo definirá quedan vacíos por ahora.

| Parte | Idea | Qué hace, en simple |
|---|---|---|
| ErHo ayuda | Ayuda cuando yo la pido | Si se traba con un turno, el banco o un formulario, pide ayuda a quien elija. Esa persona ve solo esa tarea y el permiso se termina solo |
| ErHo agenda | Turnos, compromisos y tiempo para los nietos | Un solo lugar para sus turnos y compromisos. Los carga como le resulte más fácil: sacándole una foto al papel del turno, dictándolo con la voz o escribiéndolo. Marca qué días puede cuidar a los nietos y cuáles tiene planes propios; los hijos piden y ella acepta o no |
| ErHo trámites | Mi jubilación bajo control (Argentina) | Cada mes le explica el recibo de la jubilación en palabras simples y le dice cómo reclamar si algo está mal |
| ErHo seguridad | Avisos y permisos | Le avisa si aparece en el recibo un crédito o una mutual que no pidió. Muestra quién tiene permiso para qué y hasta cuándo, con un botón para cortarlo |
| ErHo salud | Vacío | Candidata sin decidir: "Acompañame a la consulta" |
| ErHo servicios | Vacío | La agenda de abuelos pasó a ErHo agenda |
| Módulo extra | Vacío | Lo definirá Marcelo |

**Notas:**
- ErHo seguridad no tiene una idea propia: usa partes de ErHo ayuda y ErHo trámites. Las ideas de seguridad más obvias, como detectar estafas, ya tienen competidores directos (ver más abajo).
- Un calendario de turnos y compromisos solo, sin la parte de los nietos, compite con calendarios gratuitos como Google Calendar. Lo distinto de ErHo agenda es que la persona mayor protege su tiempo y decide qué acepta.
- Cargar citas con una foto ya existe, pero pensado para la familia: [Anida](https://anidaapp.com/) escanea recetas e informes con IA y crea las citas en un calendario familiar. En ErHo agenda la que carga y decide es la persona mayor.

## Resumen

Hay mercado por demografía, pero la evidencia pública no muestra que las familias busquen ni paguen una app para coordinarse. La oportunidad de ErHo depende de su diferencia (que la persona mayor controle sus permisos), y esa diferencia solo se puede validar hablando con personas.
- **Tamaño:** España tiene 10,2 millones de personas de 65+ (20,7 %) y 1,64 millones con prestación de dependencia; Argentina, unos 5,4 millones de 65+ (11,8 %).
- **Competencia:** al menos seis apps ofrecen coordinación familiar por 0 a 15 € al mes. Ninguna dice que la persona mayor gestione sus permisos, pero tampoco ninguna muestra tracción grande, y dos apps del sector cerraron.
- **Demanda:** se busca "cuidadora" (+19 % en España y +39 % en Argentina desde 2022), no apps; WhatsApp es la herramienta de hecho.
- **Hipótesis:** H1 y H5 apoyadas en parte; H7, H8 y H9 debilitadas; H4 y H6 necesitan usuarios.
- **Recomendación:** priorizar España, auditar los permisos de la competencia, medir demanda con una prueba de humo y explorar canales donde paga un tercero.

## Propuesta de ErHo e hipótesis del repo

ErHo explora una plataforma de coordinación familiar para acompañar a personas mayores en **Argentina y España**, con una diferencia candidata ([DEC-0009](../docs/decisiones/DEC-0009-hipotesis-diferenciacion.md)): que la propia persona mayor decida, revise y revoque qué información comparte, con quién y para qué.

El repo no tiene MVP ni datos de campo. Este informe contrasta con fuentes públicas las nueve hipótesis de la [matriz H1–H9](../archivo/enfoque-familiar-2026-12-15/investigacion.md):

| Id | Hipótesis |
|---|---|
| H1 | Existe una dificultad real de coordinación familiar |
| H2 | La dificultad tiene impacto suficiente |
| H3 | Las soluciones actuales dejan necesidades sin resolver |
| H4 | La persona mayor aceptaría participar voluntariamente |
| H5 | Es posible preservar autonomía y control |
| H6 | Los familiares aceptarían permisos limitados |
| H7 | Alguien impulsaría y sostendría la adopción |
| H8 | Existe disposición económica real |
| H9 | El modelo puede ser viable en ambos mercados |

## Tamaño del mercado

España tiene casi el doble de personas mayores que Argentina y un sistema público que ya mide la necesidad de cuidados; Argentina tiene más población joven pero envejece rápido y no publica un registro equivalente de dependencia.

| Indicador | España | Argentina |
|---|---|---|
| Personas de 65+ | 10.178.625 (20,7 %), 2025 — [IEGD-CSIC vía Europa Press](https://alicanteplaza.es/alicanteplaza/espana/espana-supera-por-primera-vez-los-10-millones-de-habitantes-mayores-de-65-anos-el-207-de-la-poblacion); 21,1 % en 2026 según [INE](https://ine.es/dyngs/Prensa/PROP20262076.htm?print=1) | 11,8 % de 45,9 millones (unos 5,4 millones, cálculo propio), Censo 2022 — [Tiempo Argentino](https://www.tiempoar.com.ar/ta_article/menos-ninos-y-mas-adultos-mayores-que-nos-dice-la-foto-actual-de-la-poblacion-argentina/), [El Cronista](https://www.cronista.com/economia-politica/censo-2022-resultados-definitivos-cuanto-envejecimos-los-argentinos-y-otros-tres-datos-clave) |
| Tendencia | Máximo de 30,9 % de 65+ en 2076 ([INE](https://ine.es/dyngs/Prensa/PROP20262076.htm?print=1)) | Índice de envejecimiento de 40 a 53 entre 2010 y 2022 ([Infobae](https://www.infobae.com/politica/2023/11/29/censo-2022-el-indice-de-envejecimiento-registro-el-aumento-mas-alto-en-los-ultimos-50-anos/)); los de 75+ son el 30,3 % de los de 60+ ([INDEC](https://www.indec.gob.ar/ftp/cuadros/poblacion/dosier_personas_mayores_2026.pdf)) |
| Necesidad de cuidados medida | 1.635.462 personas con prestación de dependencia y 152.693 en lista de espera, dic. 2025 ([Ministerio de Derechos Sociales](https://www.dsca.gob.es/es/comunicacion/notas-prensa/lista-espera-dependencia-baja-casi-20-ano-registra-maximo-historico)); 1 de cada 4 hogares con mayores tiene un dependiente y más de 530.000 hogares tienen necesidades no cubiertas, 2024 ([CSIC](https://www.cchs.csic.es/sites/default/files/24octubre2025informe_personas_mayores_def.pdf)) | Sin registro nacional público equivalente localizado |
| Uso digital de mayores | 70,5 % de 65–74 y 34,6 % de 75+ usan internet a diario ([CSIC](https://www.cchs.csic.es/sites/default/files/24octubre2025informe_personas_mayores_def.pdf)) | 82 de cada 100 personas de 60+ usan celular y 21 computadora ([INDEC vía Unidiversidad](https://www.unidiversidad.com.ar/las-personas-mayores-utilizan-mas-el-celular-que-la-computadora)) |
| Capacidad económica | Precios de competidores en euros, de 5,99 a 14,95 €/mes (ver Competencia) | 89,4 % de cobertura previsional; las mujeres cobran 72 por cada 100 de los varones, 2025–2026 ([INDEC](https://www.indec.gob.ar/ftp/cuadros/poblacion/dosier_personas_mayores_2026.pdf)) |

**Estimación ilustrativa, no validada.** Si en España se toma como base a las familias con una persona con prestación de dependencia (unos 1,6 millones) y se supone que entre el 1 % y el 3 % pagara unos 8 €/mes, el ingreso anual sería de 1,5 a 4,6 millones de euros. En Argentina no hay base comparable ni precio local probado. Las tasas de adopción son supuestos míos: ninguna fuente pública permite fijarlas.

## Competencia

La coordinación familiar ya está cubierta por apps baratas en ambos países, pero ninguna muestra tracción grande: la más conocida a nivel internacional ronda las 27.000 instalaciones en Android, y las locales tienen cientos. Ninguna web revisada dice que la persona mayor gestione sus propios permisos; en todas decide la familia.

| Producto | Mercado | Qué hace | Precio publicado | Tracción visible | Quién controla el acceso |
|---|---|---|---|---|---|
| [Orbi](https://orbi.care/) | Argentina (y otros) | Círculo familiar, medicación, turnos, notas de voz, pagos a cuidadores; directorio de 6.500 residencias | Gratis hasta 3 personas; Familia US$10/mes; residencias $10.000/mes por residente | 100+ descargas en [Google Play](https://play.google.com/store/apps/details?id=care.orbi.app&hl=es), sin reseñas | Roles por miembro; "la familia es dueña de la información" |
| [Anida](https://anidaapp.com/) | España | Calendario, pastillero, escáner de recetas con IA, muro familiar, vista para cuidadora | Gratis; 5,99 €/mes; 9,99 €/mes con cuidadora | 500+ descargas, 4,8 con 14 reseñas en [Google Play](https://play.google.com/store/apps/details?id=es.novalog.anida.mobile&hl=es); piden alergias y critican el precio Pro | "Tú decides qué ve la cuidadora" (la familia) |
| [AmparaT](https://www.amparat.com/) | España | Medicación, constantes, citas, PDF para el médico, vista sencilla para la persona mayor | 9,95 €/mes; 14,95 €/mes | Sin datos públicos | Familia con "control total"; la persona mayor solo tiene la vista sencilla |
| [Famivana](https://famivana.com/es/) | iPhone, sin país declarado | Medicación, citas, documentos, círculo familiar | Gratis; Premium y Max sin precio en la web | Sin datos públicos | El cuidador; no detalla el papel de la persona cuidada |
| [Lotsa Helping Hands](https://apps.apple.com/us/app/-/id606923858) | EE. UU., inglés | Calendario de ayudas (comidas, traslados) para una red de voluntarios | Gratis | Unas 27.000 instalaciones, 3,3 con 51 reseñas ([AppGoblin](https://appgoblin.info/apps/com.lotsahelpinghands.android.lotsa)); 2,7 en App Store | El organizador |
| [Jointly](https://www.carersuk.org/help-and-advice/technology-and-equipment/jointly-app-for-carers) | Reino Unido | Mensajes, tareas, calendario, medicación; de la ONG Carers UK | £2,99 pago único por círculo; gratis vía empleadores y ayuntamientos | Sin datos públicos | El creador del círculo |

**Sustitutos que compiten por el mismo problema:**
- **WhatsApp y herramientas genéricas.** WhatsApp es la app más usada por personas mayores en España y Latinoamérica según [Bleta](https://www.ultimahora.es/noticias/comunidades/2025/09/17/2471793/whatsapp-chrome-apps-mas-utilizadas-por-personas-mayores-segun-informe-bleta.html) (5.000 usuarios, 2025). En foros, las familias resuelven con grupos de mensajes, Google Calendar y tablas semanales ([AgingCare](https://www.agingcare.com/questions/amp/481137), [AARP](https://community.aarp.org/t5/Caregiving/Does-anyone-have-any-advice-or-solutions-they-found-to-make/m-p/2290328)).
- **Teleasistencia pública en España.** 1.262.252 personas atendidas a fin de 2025 ([Teleasistencia España con datos del Imserso](https://www.marketscale.com/industries/healthcare/espana-registro-310869-aparatos-de-teleasistencia-mas-en-2025-y-82320-usuarios-adicionales)). No coordina a la familia, pero ocupa el lugar de "tranquilidad" que una familia podría buscar.
- **Plataformas para contratar cuidadores.** [Familiados](https://apps.apple.com/es/app/familiados-ayuda-para-cuidar/id1526160430) en España declara 42.000 familias (4,1 con 173 valoraciones); [Cuidarlos](https://apps.apple.com/ar/app/cuidarlos/id1458778617) en Argentina declara más de 8.500 cuidadores registrados desde 2020 ([iProfesional](https://www.iprofesional.com/health-tech/386550-cuidado-de-ancianos-una-app-argentina-brinda-la-solucion)). Monetizan la contratación, no la coordinación.

**Cierres en la categoría.** [InvolveCare de Aetna](https://www.mobihealthnews.com/news/aetna-shut-down-new-caregiver-app-involvecare) se cerró en 2014 sin pasar a operación comercial, y [KinKeeper de Kith + Kin](https://intercom.help/kithandkin/en/articles/13624059-kinkeeper-being-discontinued-effective-may-1-2026) cerró el 1 de mayo de 2026 por no poder sostener los recursos. Es una señal de que coordinar cuidados como producto aislado cuesta monetizarlo.

## Tendencias y señales de demanda

La gente busca cuidadoras y residencias, no apps: en Google Trends, las búsquedas de una app de cuidado de mayores no llegan al volumen mínimo en ninguno de los dos países, mientras que "cuidadora" crece en ambos.

Interés medio anual en Google Trends (0–100, relativo dentro de cada país, no comparable entre países), dic. 2021 a dic. 2026, vía Firecrawl Trends:

| Término | 2022 | 2024 | 2026 | Cambio 2022–2026 |
|---|---|---|---|---|
| España: "cuidadora" | 35,0 | 31,0 | 41,6 | +19 % |
| España: "residencia de ancianos" | 45,5 | 39,3 | 40,5 | −11 % |
| España: "teleasistencia" | 28,5 | 29,3 | 32,8 | +15 % |
| España: "cuidado de mayores" | 16,1 | 13,5 | 13,0 | −19 % |
| España: "app cuidado mayores" | sin volumen | sin volumen | sin volumen | — |
| Argentina: "geriatrico" | 53,0 | 55,7 | 50,2 | −5 % |
| Argentina: "acompañante terapeutico" | 34,6 | 28,6 | 23,8 | −31 % |
| Argentina: "cuidadora" | 14,7 | 18,2 | 20,4 | +39 % |
| Argentina: "app cuidado adultos mayores" | sin volumen | sin volumen | sin volumen | — |

"Sin volumen" significa que Google no publica datos por falta de búsquedas, no que la demanda sea cero.

**Señales en foros y estudios:**
- Las familias describen la coordinación como un problema real: "se pierden cosas" con correos e invitaciones de calendario ([AgingCare](https://www.agingcare.com/questions/amp/481137)), o "no nos comunicamos de forma eficaz" ([AARP Community](https://community.aarp.org/t5/Caregiving/Does-anyone-have-any-advice-or-solutions-they-found-to-make/m-p/2290328)). Las respuestas proponen soluciones gratuitas: grupos de mensajes, Google Calendar, tablas y reuniones por Zoom. Son foros de EE. UU., en inglés.
- AARP en español mantiene varias guías sobre conflictos entre hermanos por el cuidado ([ejemplo de 2024](https://www.aarp.org/espanol/recursos-para-el-cuidado/prestar-cuidado/info-2024/como-manejar-conflicto-entre-hermanos.html)), lo que indica un tema recurrente, aunque no medido.
- El cuidado recae en pocas personas: en Argentina, el 31,4 % de las mujeres y el 20,3 % de los varones cuidan a miembros del hogar, con 6:07 y 3:30 horas diarias ([ENUT 2021 vía Los Andes](https://www.losandes.com.ar/sociedad/segun-el-indec-las-mujeres-destinan-el-doble-de-tiempo-que-los-hombres-para-el-cuidado-de-personas)); en España, el 72,3 % de las cuidadoras no profesionales del sistema de dependencia son mujeres ([Ministerio](https://www.dsca.gob.es/es/comunicacion/notas-prensa/lista-espera-dependencia-baja-casi-20-ano-registra-maximo-historico)).
- Las personas mayores quieren control fino sobre su información: en 10 grupos focales con 30 mayores de 75 y 23 cuidadores, no querían sentir que la familia los "espía" y preferían delegar el control de forma gradual; un acceso simple tipo apoderado no les servía ([Crotty et al., JAMA Internal Medicine 2015](https://www.rand.org/pubs/external_publications/EP51883.html)). Los hijos adultos cuentan que sus padres ocultan información para proteger su autonomía ([Toyokawa et al., 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8503870/)). Ambos estudios son de EE. UU.

## Qué dice la evidencia de cada hipótesis

La evidencia pública debilita las hipótesis comerciales (H3, H7, H8, H9) y apoya en parte el problema y la diferencia candidata (H1, H5). Las que dependen de la voluntad de las personas (H4, H6) no se pueden validar sin hablar con ellas.

| Id | Veredicto | Evidencia a favor | Evidencia en contra o faltante |
|---|---|---|---|
| H1 Dificultad de coordinación | Apoyada en parte | Foros con quejas concretas; el cuidado recae en pocas personas, sobre todo mujeres | Foros de EE. UU.; no hay medición en Argentina ni España de cuántas familias lo sufren |
| H2 Impacto suficiente | Mixta | España: 1,64 millones con prestación de dependencia y más de 530.000 hogares con necesidades no cubiertas | Esas cifras miden necesidad de cuidados, no el costo de coordinarse; sin dato equivalente en Argentina |
| H3 Necesidades sin resolver | Mixta | Ninguna app revisada dice que la persona mayor controle sus permisos | Al menos seis apps y sustitutos gratis (WhatsApp, Google Calendar); las familias dicen arreglarse con ellos |
| H4 La persona mayor participaría | Necesita usuarios | Capacidad digital: 70,5 % de 65–74 en España usa internet a diario; 82 % de 60+ en Argentina usa celular | Capacidad no es voluntad; solo se sabe preguntándoles |
| H5 Preservar autonomía y control | Apoyada en parte | Los mayores quieren control fino y gradual, no un apoderado total (Crotty 2015) | Estudio de EE. UU. con 30 mayores; nadie probó que puedan gestionar permisos en una app |
| H6 Familiares aceptan límites | Necesita usuarios | Ninguna fuente directa | Los hijos vigilan de forma indirecta cuando los padres ocultan información (Toyokawa 2021) |
| H7 Alguien impulsa la adopción | Debilitada | La impulsora probable es una hija o cuidadora principal | Apps con cientos de descargas; la internacional más conocida, unas 27.000; búsquedas de apps sin volumen |
| H8 Disposición a pagar | Debilitada | Hay precios publicados en España de 5,99 a 14,95 €/mes | Sustitutos gratis; reseñas que critican el precio; KinKeeper cerró por no sostenerse; Jointly cobra £2,99 una vez |
| H9 Viable en ambos mercados | Debilitada | España tiene más mayores, más datos y precios en euros | En Argentina, un solo competidor local con 100+ descargas y US$10/mes sin tracción visible; ingresos previsionales bajos |

**Lo que solo se puede validar hablando con personas:** si la persona mayor quiere decidir sus permisos y puede hacerlo (H4, H5), si la familia respeta esos límites (H6), quién paga realmente y cuánto (H7, H8), y si el problema duele lo suficiente como para cambiar WhatsApp por otra herramienta (H2, H3).

## Recomendaciones

Priorizar España, no competir como "otra agenda familiar" y validar la diferencia de control por la persona mayor con pruebas de bajo costo antes de cualquier desarrollo.
1. **Empezar por España.** Tiene el doble de mayores, un sistema de dependencia que mide la necesidad, mayor uso digital y precios de referencia en euros. Argentina queda como segundo mercado hasta tener evidencia de pago local.
2. **Probar los flujos de permisos de Anida, AmparaT, Orbi y Famivana** con cuentas de prueba y datos ficticios, como ya propone el repo. Confirmaría si la diferencia de DEC-0009 existe en la práctica y no solo en las webs.
3. **Medir demanda sin entrevistas con una prueba de humo:** una página que explique la propuesta y pida un correo, con anuncios pequeños segmentados a hijos e hijas de 45–65 años en España, sobre todo mujeres. Mide interés real, no opiniones. Requiere aviso de privacidad, así que entra en las condiciones de DEC-0006.
4. **Explorar canales B2B2C** donde otro paga: ayuntamientos y empresas de teleasistencia o ayuda a domicilio, como hace Jointly con empleadores y autoridades locales. Esto responde a la debilidad de H8 en consumidores.
5. **Mantener las entrevistas como paso necesario para H4, H5 y H6.** La investigación documental no las sustituye: lo que la persona mayor quiere y lo que la familia acepta solo se sabe preguntándoles.

## Enfoques alternativos que no compiten con WhatsApp

El enfoque más prometedor es coordinar a la familia con la cuidadora pagada: ahí ya se gasta dinero todos los meses y la persona mayor puede decidir qué ve la cuidadora. La venta a empresas de ayuda a domicilio queda como canal posterior en España, y la planificación anticipada como función diferencial, no como negocio aparte.

| Enfoque | Qué sería ErHo | Evidencia de mercado | Quién paga | Riesgo principal |
|---|---|---|---|---|
| 1. Familia + cuidadora pagada (recomendado) | Turnos, horas, tareas, pagos y avisos entre familia y cuidadora; la persona mayor decide qué información ve la cuidadora | España: unas 350.000 afiliadas al régimen de empleo de hogar en enero de 2025 y unas 415.000 empleadas según la EPA 2023 ([El Independiente](https://www.elindependiente.com/economia/2025/02/06/trabajo-pincha-con-las-empleadas-del-hogar-las-cotizantes-caen-a-minimos-de-2012-en-plena-subida-del-smi/amp/)); una interna cuesta de 1.600 a 2.200 €/mes ([CuántoMeCuesta](https://cuantomecuesta.com/es/cuidador-mayores/)). Argentina: 441.529 trabajadoras de casas particulares registradas en marzo de 2025 y un 77 % de informalidad ([El Ancasti](https://www.elancasti.com.ar/informacion-general/se-perdieron-mas-22000-puestos-el-servicio-domestico-n586546)); PAMI subsidia parte del costo de un cuidador desde 2025 ([BAE Negocios](https://www.baenegocios.com/economia/nuevo-subsidio-de-pami-como-tramitar-la-ayuda-para-pagar-un-cuidador-a-domicilio-20251024-0071.html)). Las búsquedas de "cuidadora" crecen en ambos países | La familia que ya paga a la cuidadora: 10 €/mes sería menos del 1 % de su gasto | Orbi, Anida (plan con cuidadora) y Cuidarlos ya tocan parte de esto; agencias como Cuideo, con más de 40.000 familias y 8,2 M€ levantados en 2022 ([Emprendedores](https://emprendedores.es/ayudas/cuideo-ronda/)), pueden añadirlo |
| 2. Herramienta para empresas de ayuda a domicilio y teleasistencia (España) | Portal para que la empresa comparta con la familia, con consentimientos que gestiona la persona atendida | Mercado de 2.850 M€ en 2025 (+7,5 %), 2,06 millones de usuarios, 92 % con financiación pública; las 5 primeras empresas tienen el 51,1 % ([DBK vía Corresponsables](https://www.corresponsables.com/actualidad/los-servicios-de-ayuda-a-domicilio-y-teleasistencia-alcanzan-los-2-850-millones-de-euros-en-espana/)). Jointly ya se distribuye gratis a través de ayuntamientos y empleadores | La empresa o el ayuntamiento, por contrato | Pocos compradores, ciclos de venta largos y licitaciones públicas; poco aplicable a Argentina |
| 3. Planificación anticipada centrada en la persona mayor | La persona mayor registra sus preferencias, quién la apoya y qué se comparta, antes de necesitarlo | España: 18.001 documentos de voluntades anticipadas ante notario en 2023 (+36 %) y 203.577 poderes generales y preventivos ([Notariado vía El Derecho](https://elderecho.com/?p=431074)); los poderes preventivos crecieron un 77 % entre 2017 y 2021 ([El Derecho](https://elderecho.com/crece-un-77-la-demanda-de-los-poderes-preventivos)). La Ley 8/2021 pone la voluntad de la persona en el centro | La persona mayor o un profesional (notaría, abogado) | Uso de una sola vez y venta difícil; exige análisis jurídico por país |

**Por qué el enfoque 1:** resuelve las dos debilidades más fuertes del estudio. Hay un pagador que ya gasta (H8) y una impulsora clara, la familia que contrata (H7). Además, la diferencia de DEC-0009 tiene sentido concreto: la persona mayor decide qué ve una persona ajena a la familia. Lo que falta saber, y no se puede saber sin hablar con familias y cuidadoras, es si la coordinación con la cuidadora duele lo suficiente como para dejar WhatsApp.

## Ideas para la persona mayor que todavía vive sola y se arregla sola

Revisé cinco ideas pensadas para la persona mayor, no para su familia. Cuatro ya tienen una app que hace lo mismo. Solo una no tiene un competidor directo que yo haya encontrado: **"Ayuda cuando yo la pido"**.

### La idea: "Ayuda cuando yo la pido"

La persona mayor hace sola casi todo, pero a veces se traba con una tarea concreta: sacar un turno, un trámite del banco, la jubilación o un formulario en internet. Con un botón pide ayuda para esa tarea. Elige a quién se la pide (un hijo, una vecina, un voluntario) y qué puede ver esa persona. El permiso se termina solo cuando la tarea está hecha, y queda anotado qué se hizo.

Nadie la vigila ni ve sus cosas si ella no lo pide. Es lo que el repo ya quiere: que la persona mayor decida.

**Por qué creo que hay necesidad:**
- En España, 600.000 personas firmaron en 2022 la campaña "Soy mayor, no idiota" para que los bancos las atiendan sin obligarlas a usar internet ([Valencia Plaza](https://valenciaplaza.com/valenciaplaza/la-campana-soymayornoidiota-registra-600000-firmas-en-el-ministerio-de-economia)).
- Mayores de 71 a 75 años cuentan que dependen de sus hijos para los trámites y que no saben sacar la clave para hacerlos por internet ([elDiario.es, 2025](https://www.eldiario.es/politica/mayores-tecnologia-tramites-administracion-analfabeta-sentia-inutil_1_12179534.amp.html)).
- En Argentina, en una encuesta a más de 250 personas de 60 años o más, el 75 % dice que ante un problema digital primero llamaría a hijos o nietos, y el 63 % siente miedo de usar apps y billeteras virtuales ([BTR Consulting vía iProUP, 2026](https://www.iproup.com/finanzas/71058-estafas-digitales-jubilados-pusieron-alerta-familias-pagan-bancos-billeteras)).
- Los ayuntamientos ya ponen voluntarios para ayudar a mayores con trámites, por ejemplo Madrid en centros de mayores ([Ayuntamiento de Madrid](https://madrid.es/UnidadesDescentralizadas/OficinaDigital/Nav_OfDigital/ficheros/transversales/VoluntariosDig.pdf)). Hay demanda, pero la ayuda es presencial o con gente desconocida.

**Qué existe parecido, y por qué no es lo mismo:**
- [SPC Care](https://www.ciudad.com.ar/tecno/2024/04/05/spc-termina-con-la-brecha-digital-con-la-app-spc-care-de-ayuda-remota): el familiar maneja el teléfono del mayor a distancia. Decide el familiar, no el mayor, y solo sirve con teléfonos de esa marca.
- Programas de voluntarios como "Madrid te Acompaña": ayuda de desconocidos, en una sola ciudad.
- Programas de control remoto genéricos: dan acceso a todo el teléfono, no a una sola tarea, y no se terminan solos.

**Lo que no sé y solo se sabe preguntando:** si los mayores usarían un botón así o prefieren seguir llamando por teléfono, y si alguien pagaría por esto o tendría que pagarlo un ayuntamiento o un banco.

### Ideas que descarté porque ya tienen competidor directo

| Idea | Quién ya lo hace |
|---|---|
| Revisar si un mensaje es una estafa | [Scamio de Bitdefender](https://www.bitdefender.com/es-es/consumer/scamio), gratis y por WhatsApp; el [chatbot de Maldita](https://maldita.es/recibe-los-desmentidos-de-maldito-bulo-en-whatsapp); [Lethi](https://play.google.com/store/apps/details?id=com.lethi), argentina, que además permite avisar a una persona de confianza |
| Guardar mis papeles importantes y decidir quién los ve | [NextCalm](https://apps.apple.com/es/app/nextcalm/id6450386398), en la tienda española, desde 5,99 €/mes; [BeforeVault](https://apps.apple.com/ar/app/beforevault/id1667165865) |
| Teléfono o app más fácil de usar | [Bleta](https://www.ultimahora.es/noticias/comunidades/2025/09/17/2471793/whatsapp-chrome-apps-mas-utilizadas-por-personas-mayores-segun-informe-bleta.html), con 170.000 descargas; [Maximiliana](https://www.holded.com/es/magazine/entrevista-maximiliana-magazine) |
| Conocer gente y hacer actividades | [+Simple BA](https://buenosaires.gob.ar/desarrollo-humano-y-habitat/personas-mayores/simple), app gratuita de la Ciudad de Buenos Aires; [Adopta un Abuelo](https://apps.apple.com/es/app/id1559513523) en España |

## Más ideas que se suman a "Ayuda cuando yo la pido"

Busqué siete ideas más. Tres no tienen una app igual en España ni en Argentina, y las tres usan la misma base: la persona mayor invita a alguien, solo para algo concreto y por un tiempo. La que mejor encaja es **"Acompañame a la consulta"**.

| Idea | En palabras simples | Por qué hace falta | Qué existe parecido |
|---|---|---|---|
| 1. Acompañame a la consulta (la que más encaja) | Va sola al médico, pero puede sumar a un hijo por teléfono solo durante esa consulta. Antes anota sus preguntas y después guarda lo que dijo el médico. Ella decide si alguien más lo ve | Las guías de salud aconsejan ir acompañado, preguntar antes a la persona si quiere compañía y respetar que hable a solas con el médico ([gobierno de EE. UU.](https://odphp.health.gov/espanol/myhealthfinder/viviendo-sanamente/salud-mental-relaciones-otras-personas/apoya-ser-querido-cuando-visite-doctor-consejos-rapidos)). Los mayores quieren ir cediendo el control de a poco, no todo de golpe ([Crotty 2015](https://www.rand.org/pubs/external_publications/EP51883.html)) | Las apps de videoconsulta conectan con el médico, no suman a un familiar a una consulta presencial. Hay apps para anotar preguntas, como [QuestionBuilder](https://www.ahrq.gov/es/questions/question-builder/index.html) del gobierno de EE. UU., pero no invitan a nadie |
| 2. Mi casa lista para seguir viviendo sola | Una revisión fácil de la casa (baño, escaleras, luz, alfombras), con arreglos simples, ayudas públicas y un técnico de confianza | En España, el 88 % prefiere que lo cuiden en su casa y solo el 8 % querría una residencia. El 22,9 % de los hogares de mayores vive en edificios con barreras y el 16,3 % no tiene ascensor ([Provivienda 2025](https://cendocps.carm.es/documentacion/2026Mayores_vivienda_informe.pdf)) | Solo guías en papel o web, como las de la [OCU](https://www.ocu.org/vivienda-y-energia/equipamiento-hogar/consejos/adaptar-casa-de-mayores) y la de [AARP](https://www-pi.aarp.org/content/dam/aarp/livable-communities/housing/2020/homefit/HomeFit-Spanish-Spread-Pages-122020.pdf). No encontré una app |
| 3. Achicar la casa sin drama | Ayuda para decidir qué guardar, regalar o vender, y organizar la mudanza a un lugar más chico | AARP en español tiene varias guías sobre el tema ([ejemplo](https://www.aarp.org/espanol/jubilacion/jubilacion-segura/info-2019/como-afrontar-mudanza-a-lugar-mas-pequeno.html)), pero no hay datos de cuántos mayores lo hacen en España o Argentina. Es la idea con menos pruebas | Servicios de mudanza y orden para cualquiera, como [Moving Planner](https://www.iprofesional.com/economia/363563-mudanzas-sin-estres-emprendedora-creo-un-negocio-inedito) en Buenos Aires. Nada pensado para mayores |

**Ideas que descarté porque ya existen:**
- Que una app explique cartas y facturas en palabras simples: ya está [Explicame](https://apps.apple.com/us/app/-/id6760152819), y los chatbots generales lo hacen.
- Avisos cuando vence el DNI o la ITV: en España lo hace [Mi Carpeta Ciudadana](https://www.xatakamovil.com/tutoriales/asi-como-puedes-configurar-alertas-mi-carpeta-ciudadana-para-renovar-dni-itv-carnet-conducir), del gobierno.
- Favores entre vecinos: ya existen los bancos de tiempo en muchos barrios ([Consumer](https://www.consumer.es/economia-domestica/sociedad-consumo/bancos-del-tiempo-el-regreso-del-trueque-vecinal.html)).
- Avisar que llegué bien cuando salgo: WhatsApp ya permite compartir la ubicación por un rato.

**Cómo encajan:** "Ayuda cuando yo la pido" y "Acompañame a la consulta" son el mismo gesto en dos momentos distintos: la persona mayor elige a quién invita, para qué y hasta cuándo. Las ideas 2 y 3 podrían sumarse después como tareas en las que se pide ayuda.

## Ideas en otras partes de la vida: plata, nietos, trabajo, comida

Busqué en temas que no tienen que ver con la salud ni con los trámites. De seis ideas, dos no tienen una app igual que yo haya encontrado.

### 1. "Mi jubilación bajo control" (Argentina)

Todos los meses, la persona ve su recibo de la jubilación explicado en palabras simples. Si aparece un descuento nuevo que ella no autorizó, como una mutual o un crédito, le avisa y le dice cómo reclamar paso a paso.
- **Por qué hace falta:** una abogada previsional cuenta que le llegan consultas por descuentos de créditos que los jubilados nunca pidieron, a veces de mutuales falsas ([iProfesional, febrero de 2026](https://www.iprofesional.com/actualidad/448194-alerta-jubilados-anses-por-que-es-importante-chequear-recibo-todos-meses)). En 2026, los diarios publicaron muchas guías para entender el recibo ([Ámbito](https://www.ambito.com/informacion-general/anses-explico-el-recibo-jubilaciones-que-significan-los-codigos-haberes-y-descuentos-n6297199), [Canal 26](https://www.canal26.com/economia/2026/07/11/anses-que-significa-cada-item-del-recibo-de-jubilacion-y-como-detectar-descuentos-que-no-corresponden/)), lo que muestra que la gente lo busca.
- **Qué existe:** Mi ANSES muestra el recibo, pero no lo explica ni avisa de cambios. El resto son notas de diario y abogados. No encontré una app.
- **Límite:** sirve sobre todo en Argentina. En España, las apps de los bancos y de finanzas personales ya avisan de cargos nuevos.

### 2. "Abuela o abuelo con agenda propia"

Muchos mayores independientes cuidan a sus nietos. Con esta herramienta, la abuela marca qué días puede y cuáles tiene sus propios planes. Los hijos le piden y ella acepta o no. Si tiene varios hijos, ve cómo reparte su tiempo entre ellos.
- **Por qué hace falta:** en España, el 46,7 % de los abuelos cuida a sus nietos habitualmente y el 28,6 % lo hace todos los días (CIS 2025), con un promedio de 16 horas por semana. El 48,6 % dice que existe el "síndrome del abuelo esclavo" ([Aldeas Infantiles, 2026](https://www.aldeasinfantiles.es/wp-content/uploads/2026/07/informe-abuelos-que-hariamos-sin-ellos-aldeas-infantiles-2026.pdf)).
- **Qué existe:** calendarios familiares para cualquiera, como Google Calendar. Ninguno está pensado para que la abuela proteja su tiempo y diga que no.
- **Límite:** no sé si los abuelos quieren una herramienta para esto o si prefieren arreglarlo hablando.

### Ideas que descarté porque ya existen

| Idea | Quién ya lo hace |
|---|---|
| Trabajos cortos para jubilados | [Adsenior](https://elreferente.es/startups/nace-adsenior-plataforma-conecta-perfiles-senior-startups-pymes-grandes-empresas/) en España; [Empleabilidad Plateada](https://buenosaires.gob.ar/desarrollo-humano-y-habitat/empleabilidad-plateada) en Buenos Aires |
| Escribir mi historia de vida para la familia | [StoryWorth](https://welcome.storyworth.com/es/ca), que ya está en español |
| Comer acompañado con gente nueva | [Timeleft](https://guiadelocio.es/madrid/cenando-con-desconocidos-timeleft/), que organiza cenas con desconocidos en Madrid y Buenos Aires |
| Intercambiar la casa para viajar | [HomeExchange](https://www.infoviajera.com/2022/11/intercambiar-casas-y-alojarse-gratis-con-home-exchange/), que crece en España |

## Método y fuentes

Investigación documental sin participantes, hecha el 16 de diciembre de 2026. No se usó MiroFish (DEC-0007 y DEC-0008). Las fichas de tiendas se leyeron desde copias recientes y pueden haber cambiado. No se pudo acceder a la API del Banco Mundial ni a los cuadros del INDEC desde este entorno, por lo que algunas cifras vienen de prensa que cita esas fuentes. Google Trends se consultó a través de Firecrawl.
- Repo: [ErHo](https://github.com/MSSimonet/ErHo), [investigacion.md](../archivo/enfoque-familiar-2026-12-15/investigacion.md), [alternativas-competitivas.md](../archivo/enfoque-familiar-2026-12-15/alternativas-competitivas.md)
- Demografía España: [INE, proyecciones 2026](https://ine.es/dyngs/Prensa/PROP20262076.htm?print=1); [IEGD-CSIC 2026 vía Europa Press](https://alicanteplaza.es/alicanteplaza/espana/espana-supera-por-primera-vez-los-10-millones-de-habitantes-mayores-de-65-anos-el-207-de-la-poblacion); [CSIC 2025](https://www.cchs.csic.es/sites/default/files/24octubre2025informe_personas_mayores_def.pdf); [Dependencia dic. 2025](https://www.dsca.gob.es/es/comunicacion/notas-prensa/lista-espera-dependencia-baja-casi-20-ano-registra-maximo-historico); [Teleasistencia 2025](https://www.marketscale.com/industries/healthcare/espana-registro-310869-aparatos-de-teleasistencia-mas-en-2025-y-82320-usuarios-adicionales)
- Demografía Argentina: [INDEC, dosier personas mayores 2026](https://www.indec.gob.ar/ftp/cuadros/poblacion/dosier_personas_mayores_2026.pdf); [Censo 2022 vía Tiempo Argentino](https://www.tiempoar.com.ar/ta_article/menos-ninos-y-mas-adultos-mayores-que-nos-dice-la-foto-actual-de-la-poblacion-argentina/); [El Cronista](https://www.cronista.com/economia-politica/censo-2022-resultados-definitivos-cuanto-envejecimos-los-argentinos-y-otros-tres-datos-clave); [Infobae](https://www.infobae.com/politica/2023/11/29/censo-2022-el-indice-de-envejecimiento-registro-el-aumento-mas-alto-en-los-ultimos-50-anos/); [ENUT 2021 vía Los Andes](https://www.losandes.com.ar/sociedad/segun-el-indec-las-mujeres-destinan-el-doble-de-tiempo-que-los-hombres-para-el-cuidado-de-personas); [Uso de celular vía Unidiversidad](https://www.unidiversidad.com.ar/las-personas-mayores-utilizan-mas-el-celular-que-la-computadora)
- Competencia: [Orbi](https://orbi.care/), [Anida](https://anidaapp.com/), [AmparaT](https://www.amparat.com/), [Famivana](https://famivana.com/es/), [Lotsa Helping Hands](https://apps.apple.com/us/app/-/id606923858), [Jointly](https://www.carersuk.org/help-and-advice/technology-and-equipment/jointly-app-for-carers), [Familiados](https://apps.apple.com/es/app/familiados-ayuda-para-cuidar/id1526160430), [Cuidarlos](https://apps.apple.com/ar/app/cuidarlos/id1458778617), [InvolveCare](https://www.mobihealthnews.com/news/aetna-shut-down-new-caregiver-app-involvecare), [KinKeeper](https://intercom.help/kithandkin/en/articles/13624059-kinkeeper-being-discontinued-effective-may-1-2026), [Bleta](https://www.ultimahora.es/noticias/comunidades/2025/09/17/2471793/whatsapp-chrome-apps-mas-utilizadas-por-personas-mayores-segun-informe-bleta.html)
- Estudios: [Crotty et al. 2015](https://www.rand.org/pubs/external_publications/EP51883.html); [Toyokawa et al. 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8503870/)
- Foros: [AgingCare](https://www.agingcare.com/questions/amp/481137); [AARP Community](https://community.aarp.org/t5/Caregiving/Does-anyone-have-any-advice-or-solutions-they-found-to-make/m-p/2290328); [AARP en español](https://www.aarp.org/espanol/recursos-para-el-cuidado/prestar-cuidado/info-2024/como-manejar-conflicto-entre-hermanos.html)
