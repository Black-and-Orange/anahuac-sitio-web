# Inventario de componentes

Base del análisis de impacto: componente ↔ páginas. **Mantener al día en cada cambio.**

> Poblado desde el UI Kit de Figma y el Home — ingesta 2026-06-08.

## Componentes globales (aparecen en todas las páginas)

| Componente | Spec | Estado | Páginas |
|---|---|---|---|
| `header` | `design/components/header.md` | pendiente | todas |
| `footer` | `design/components/footer.md` | pendiente | todas |

## Componentes de sección

| Componente | Spec | Estado | Páginas |
|---|---|---|---|
| `hero` | `design/components/hero.md` | pendiente | Home |
| `stats-section` | `design/components/stats-section.md` | pendiente | Home, Descubre Anáhuac |
| `path-card` | `design/components/path-card.md` | pendiente | Home, Foráneos |
| `area-card` | `design/components/area-card.md` | pendiente | Home, Oferta Académica |
| `feature-section` | `design/components/feature-section.md` | pendiente | Home, Descubre Anáhuac |
| `story-card` | `design/components/story-card.md` | pendiente | Home |
| `step-card` | `design/components/step-card.md` | pendiente | Home, Admisiones |
| `event-card` | `design/components/event-card.md` | pendiente | Home |
| `cta-section` | `design/components/cta-section.md` | pendiente | Home |
| `experience` | `design/components/experience.md` | pendiente | Home, Psicología, Foráneos, Nutrición |
| `support-hero` | `design/components/support-hero.md` | construido (`apoyos-hero.module`) | Apoyos Económicos |
| `support-overview` | `design/components/support-overview.md` | construido (`apoyos-panorama.module`) | Apoyos Económicos |
| `support-detail` | `design/components/support-detail.md` | construido (`apoyos-detalle.module`) | Apoyos Económicos |
| `financing-options` | `design/components/financing-options.md` | construido (`apoyos-financiamiento.module`) | Apoyos Económicos |
| `support-considerations` | `design/components/support-considerations.md` | construido (`apoyos-consideraciones.module`) | Apoyos Económicos |
| `support-steps` | `design/components/support-steps.md` | construido (`apoyos-pasos.module`) | Apoyos Económicos |
| `support-faq` | `design/components/support-faq.md` | construido (`apoyos-faq.module`) | Apoyos Económicos |
| `support-advisor` | `design/components/support-advisor.md` | construido (`apoyos-asesoria.module`) | Apoyos Económicos, Foráneos |
| `services-map` | `specs/foraneos.md` (`.mapa-*`) | construido local | Foráneos |
| `location-dialog` | `design/interactions.md` + `specs/foraneos.md` | construido local | Foráneos |
| `health-overview` | `specs/foraneos.md` (M9) | construido local | Foráneos |
| `tips-anahuac` | `specs/foraneos.md` (M6 + M9) · `specs/area-ciencias-de-la-salud.md` | construido local | Foráneos, Área Ciencias de la Salud |
| `porque-card--destacada` | `specs/area-ciencias-de-la-salud.md` (M3) | construido local; variante de imagen con `.campus-slider` | Área Ciencias de la Salud |
| `lic-*` (molde de licenciatura) | `specs/nutricion.md` · `specs/comunicacion.md` · `specs/gastronomia.md` · `specs/licenciatura-biotecnologia.md` · `specs/licenciatura-terapia-fisica-y-rehabilitacion.md` · `specs/licenciatura-cirujano-dentista.md` · `specs/licenciatura-administracion-turistica.md` · `specs/licenciatura-direccion-internacional-de-hoteles.md` · `specs/licenciatura-direccion-de-restaurantes.md` · `psicologia.html` | construido local | Psicología, Nutrición, Comunicación, Gastronomía, Biotecnología, Terapia Física y Rehabilitación, Médico Cirujano Dentista, Administración Turística, Dirección Internacional de Hoteles, Dirección de Restaurantes |
| `gas-*`/`at-*`/`dih-*`/`dr-*` (desviaciones de Gastronomía: carrusel de convenios, mapa de destinos, `campo-band--doble`, `*.js` de interacción propio) | `specs/gastronomia.md` · `specs/licenciatura-administracion-turistica.md` · `specs/licenciatura-direccion-internacional-de-hoteles.md` · `specs/licenciatura-direccion-de-restaurantes.md` · `gastronomia.js` · `administracion-turistica.js` · `direccion-internacional-de-hoteles.js` · `direccion-de-restaurantes.js` | construido local | Gastronomía, Administración Turística, Dirección Internacional de Hoteles, Dirección de Restaurantes |
| `campo-band--cta-lateral` (copy izq. + CTAs a la derecha en columna) | `psicologia.css` § CAMPO LABORAL (molde, alcance `.pagina-carrera`) · `specs/nutricion.md` (M6) · `design/CHANGELOG.md` (2026-09-28) | construido local · promovido al molde | Nutrición, Biotecnología |
| `.pagina-carrera` (alcance del molde corregido) | `psicologia.css` § revisión de diseño · `design/CHANGELOG.md` (2026-08-31) | construido local | Psicología, Nutrición — **no** Área de Ciencias de la Salud |
| `media-pendiente` | `gastronomia.css` § 0 | construido local · **[PLACEHOLDER]** | Gastronomía |
| `gas-destinos` (chips de destino) | `specs/gastronomia.md` (M9) · `gastronomia.css` § 5 | construido local | Gastronomía |
| `gas-convenios` (carrusel de convenios) | `specs/gastronomia.md` (M9) · `gastronomia.css` | construido local | Gastronomía |
| `com-inst-grid` (instalaciones de la Facultad) | `specs/comunicacion.md` (M7) · `comunicacion.css` § 5 | construido local | Comunicación |
| `salud-campus-grupo` | `specs/area-ciencias-de-la-salud.md` (M4) | construido local | Área Ciencias de la Salud |
| `campus-slider` | `psicologia.html` · `script.js` | construido local | Psicología, Nutrición, Área Ciencias de la Salud, Biotecnología, Terapia Física y Rehabilitación, Médico Cirujano Dentista, Área Turismo Gastronomía y Hospitalidad |
| `tgh-*` (deviaciones de la página de área TGH; clon de `salud-*` renombrado; retícula de 4 carreras 2×2) | `specs/area-turismo-gastronomia-y-hospitalidad.md` · `area-turismo-gastronomia-y-hospitalidad.css` | construido local | Área Turismo, Gastronomía y Hospitalidad |
| `colab-logo--pendiente` | `psicologia.css` · `assets/nutricion/logos/README.md` | construido local · **[PLACEHOLDER]** | Nutrición, Biotecnología, Terapia Física y Rehabilitación, Médico Cirujano Dentista |
| `bio-plan-tabs` (retícula 9 tabs por semestre: `repeat(9,1fr)`, 3×3 ≤1240px) · `bio-colab-nota` (nota de respaldo de la Facultad, M9) | `specs/licenciatura-biotecnologia.md` (M5, M9) · `licenciatura-biotecnologia.css` | construido local | Biotecnología |
| `tfr-plan-tabs` (retícula 10 tabs: 5×2 escritorio, 2 col ≤1024px, dropdown ≤540px) · `tfr-aeo` (tarjeta AEO de 3 datos con «+1» de servicio social) · `tfr-colab-nota` | `specs/licenciatura-terapia-fisica-y-rehabilitacion.md` (M4, M5, M9) · `licenciatura-terapia-fisica-y-rehabilitacion.css` | construido local | Terapia Física y Rehabilitación |

## Componentes atómicos (UI Kit)

| Componente | Spec | Estado | Usado por |
|---|---|---|---|
| `btn-lg` | `design/components/btn.md` | pendiente | header, hero, cta-section, step-card, path-card |
| `btn-md` | `design/components/btn.md` | pendiente | event-card, area-card |
| `btn-sm` | `design/components/btn.md` | pendiente | tags, filtros |
| `enlace` | `design/components/enlace.md` | pendiente | footer, nav |
| `slider-arrow` | `design/components/slider-arrow.md` | pendiente | area-card scroller |
| `checkbox` | `design/components/checkbox.md` | pendiente | formularios |

## Proceso de admisión — módulos HubSpot

| Módulo | Estado | Sección origen |
|---|---|---|
| `admision-hero` | construido | `.adm-hero` |
| `admision-pasos` | construido | `.adm-steps` |
| `admision-fechas` | congelado (HubDB) | `.adm-fechas` |
| `admision-cta` | construido | `.adm-cta` |
| `admision-propedeuticos` | construido | `.adm-prop` |
| `admision-siguiente-paso` | construido | `.adm-siguiente` |
| `admision-faq` | construido | `.adm-faq` |
| `admision-asesoria` | congelado — reutiliza `apoyos-asesoria` | `.adm-asesoria` |
| `admision-formulario` | construido | `.adm-form` |

## Variantes de botón (del UI Kit)

| Variante | Fill | Text | Border | Notas |
|---|---|---|---|---|
| Primary (dark) | Negro | Blanco | — | Botón principal estándar |
| Primary (orange) | Naranja Anáhuac | Blanco | — | CTA destacado |
| Outline (dark) | Transparente | Negro | Negro 2px | Botón secundario |
| Outline (white) | Transparente | Blanco | Blanco 2px | Sobre fondo oscuro |
| Ghost | Transparente | Negro | — | Botón texto |
| Icon only | Negro/Transparente | — | — | Solo icono |
| With icon | Negro | Blanco | — | Texto + icono (left o right) |
| Dropdown | Negro | Blanco | — | Texto + chevron |

> Todas las variantes usan `borderRadius: 10px` (`--radius-button`).
> Los botones grandes tienen padding `15px 40px`, los medianos `12px 40px`.

## Leyenda de estado
- `pendiente` — identificado, falta documentar el contrato de fields.
- `documentado` — contrato listo en `design/components/*.md`.
- `construido` — materializado en el adapter (HubSpot).
- `validado` — pasó reporte del validator sin bloqueantes.

- 2026-10-22: `lic-colab` / `docente-card` de Biotecnología: cuatro docentes confirmados con descripción; formato compartido sin cambios y fotografías pendientes.

- 2026-10-22: `campus-slider` / `lic-inst-card` de Biotecnología: siete instalaciones, incluyendo Bioterio y Laboratorio de Fisiología con imágenes de referencia; sin cambios al componente compartido.

- 2026-10-26: `afinidad-card` / `afinidad-tag-group` en Medicina: cuatro textos y tres grupos de áreas clínicas actualizados; formato compartido sin cambios. Ver `specs/medicina.md`.

- 2026-10-26: Medicina conserva cuatro áreas clínicas y seis `porque-card`; contenido de Educación Médica Continua sin chips. Textos locales sincronizados con `specs/medicina.md`, sin cambios al componente compartido.

- 2026-10-26: Medicina: diez `lic-inst-card`, cuatro `docente-card` y solo convenios nacionales en `colab-aliados`. Actualización de contenido local sin cambios de CSS ni JavaScript.

- 2026-11-04: variante local .ecn-areas de program-card: fondo y degradado ligados al contenido para cubrir los títulos; componente global sin cambios.

- 2026-11-04: prueba compacta de .ecn-areas / program-card con escalas derivadas de tokens existentes; alcance exclusivo Estudia con nosotros.

- 2026-11-04: .ecn-tips-titulo / .ecn-tips-script reutilizan el patrón editorial de Campus Norte y Sur. Contenido y resto del módulo conservados.

- 2026-11-04: revisión local de Estudia con nosotros: `.ecn-hero-hook`, `.ecn-tips-script` y `.ecn-ruta-script` usan `--font-heading`; `.ecn-show` incorpora CTA en cinco opciones no deportivas; `.ecn-areas` vuelve a `.program-scroller`. Sin cambios en componentes ni páginas compartidas.

- 2026-11-04: CTA del contenido principal de Estudia con nosotros: padding y altura adaptable con alcance .ecn-page main .btn, sin cambiar el componente global.

- 2026-11-04: .ecn-show tiene siete experiencias, incluyendo Acompañamiento; reutiliza la estructura de Pastoral y navegación dinámica existente.

- 2026-11-04: variante local de fondo .ecn-show con tinte lila y puntos en esquinas alternadas; sin impacto en secciones compartidas.

- 2026-11-09: hero de las nueve carreras nuevas de Ingeniería y Ciencias: sin párrafo introductorio debajo del claim; etiquetas de ubicación sin Campus/Bicampus. Sin cambios al componente CSS compartido.

- 2026-11-09: afinidad-tags en nueve carreras de Ingeniería y Ciencias: dos grupos de cuatro etiquetas cada uno; ajustes de contenido en Ambiental, Civil e Industrial.

- 2026-11-09: plan-aeo de las nueve carreras de Ingeniería y Ciencias sin nota de Modelo 2025; título, semestres y créditos conservados.

- 2026-11-09: plan de estudios de nueve carreras de Ingeniería y Ciencias sin créditos por semestre/materia/bloque; enlace Minors reutiliza plan-minors-link y modal compartidos.

- 2026-11-09: lic-inst-showcase de Actuaría: dos tarjetas de instalaciones (laboratorios y aulas) sin direcciones ni enlaces de campus, con CTA final de tour. CSS compartido sin cambios.

- 2026-11-09: docente-card de Actuaría: cuatro docentes con nombres y cargos de la fuente oficial; formato y avatares actuales conservados.

- 2026-11-09: docente-card de Ciencia de Datos comparte los cuatro nombres y cargos oficiales incorporados en Actuaría, con formato sin cambios.

- 2026-11-09: lic-porque2-cards de Actuaría incorpora una tarjeta de internacionalización; siete tarjetas, con estilos compartidos sin cambios.

- 2026-11-10: colab-logo de Biotecnología: doce logos reales, seis por grupo; fuentes en assets/biotecnologia/aliados/README.md.

- 2026-11-10: Medicina, solo local: cuatro biografías proporcionadas por la usuaria y 19 logos de convenios clínicos; tarjetas/carrusel compartidos conservados. CSS exclusivo para integrar fondos blancos; originales en assets/medicina/convenios.

- 2026-11-11: lic-inst-slider compartido utilizado en las ocho ingenierías; imágenes de referencia y nombres por carrera, CTA de tour. Actuaría y Ciencia de Datos sin cambios.

- 2026-11-12: lic-porque2-cards incorpora séptima tarjeta de Internacionalización y movilidad en las ocho ingenierías, por solicitud explícita. Sin cambio al componente compartido.

- 2026-11-19: ecn-show-nav de Estudia con nosotros incorpora iconos vectoriales de categoría, radios del sistema, selección morada y navegación móvil de una etiqueta entre flechas; teclado y seguimiento de activa.

- 2026-11-19: ecn-visit2 de Estudia con nosotros: tarjetas equivalentes de tour y cita con cabecera, cuerpo y acción; cita lila con icono de asesor. Eventos incorporan sede bajo título y CTA informativo al pie.

- 2026-11-20: ecn-visit2-event incorpora time lateral y ecn-event-content flexible, variante exclusiva de Estudia con nosotros.

- 2026-11-20: revisión de fecha ecn-event-date: etiqueta morada a la derecha, día blanco y mes/año lila; sustituye fecha lateral sin fondo.

- 2026-11-20: ecn-visit2-event usa cabecera título/sede y fecha; descripción y footer ocupan ambas columnas.

- 2026-11-20: índice interno paginas.html amplía idx-card a Contacto, Costos y Becas y Test vocacional; misma variante is-review existente.

- 2026-11-20: revisión del índice: costos-becas.html excluida por petición de la usuaria; nuevas entradas únicamente Contacto y Test vocacional.

- 2026-11-20: idx-pill.is-overdue roja para revisiones sin respuesta en Cirujano Dentista y Nutrición, exclusiva de paginas.html.

- 2026-11-23: Engineering Management reutiliza hero compacto; eng-hero-marca independiente gris para evitar interferir con ajuste automático del H1. Alcance exclusivo pagina-engmgmt.

- 2026-11-24: curso-hero ordena descripción → curso-chips → button-row; CTA ampliado exclusivo de pagina-curso.

- 2026-11-24: variantes exclusivas pagina-curso: calendario con histórico details, formulario HubSpot con controles ampliados, barra móvil secundaria de contorno y espaciado compacto. Componentes globales sin cambios.

- 2026-11-26: licenciatura-educacion.html reutiliza lic-hero, lic-afinidad, porque-grid/porque-plan, lic-plan, plan-tabs (nueve cuatrimestres)/plan-bloques (dos), lic-campo/campo-band, lic-campus, pasos-grid y lic-faq. Hoja exclusiva pagina-educacion; sin cambios a globales.

- 2026-11-26: Educación incorpora lic-porque2-layout, campo-layout/campo-tile, lic-inst-slider, stories y lic-colab (docentes y logos), junto con pasos-grid canónico. Medios de recursos usan iconos en el contenedor de imagen del módulo existente.

- 2026-11-26: Educación incorpora experience/experience-card y lic-form/solicita con estructura del molde; formulario desactivado en propuesta local.
- 2026-11-27: Ciencias Religiosas reutiliza la composición aprobada en Educación: hero compacto/botones paralelos, pasos-grid de tres tarjetas, lic-faq con ocho preguntas, experience con contenido a distancia, lic-form desactivado y etiqueta RVOE pendiente. Ajustes exclusivos de pagina-religiosas, sin cambios a componentes globales ni imágenes.

2026-11-27: por revisión humana, Ciencias Religiosas recupera la misma escala del H1 que Psicología (sin reducción local); nombre largo permite tres renglones sin preposición huérfana. Tags exactos: 11 cuatrimestres, En línea, Clases en Vivo. Ajuste solo local.
- 2026-12-01: Estudia con nosotros, instancia ecn-visit2-card--solid con naranja del token existente y retrato de Leonel en cabecera; título/subtítulo separados, reserva de altura del título previo para mantener tamaño. Sin cambios a tarjetas compartidas ni a la tarjeta Tour.
- 2026-12-01: ecn-visit2-card--solid prueba Leonel transparente, título negro, texto oscuro y CTA blanco/morado; solo instancia de Estudia con nosotros. Medidas y contenidos conservados; sin modificaciones globales.

2026-12-01: Revalidación y equivalencia incorpora CTA Contacta a un asesor al final de Tu proceso, naranja con letras blancas y destino contacto.html ya utilizado en la página. Patrón btn-orange existente, estilos de separación/alineación exclusivos de pagina-revalidacion. Solo local, sin capturas.

2026-12-08: índice sincronizado con columna Aprobado del Excel,60 páginas:12 autorizadas,39 en revisión,4 pendientes cliente,2 sin respuesta,2 en ajustes y1 por aprobar final. Educación, Ciencias Religiosas y Administración de Negocios pasan a En revisión coordinador por indicación de usuaria; reflejado también en Excel E59:E61. Costos y becas sigue excluida. Índice local pendiente de publicación.

2026-12-09: usuaria solicita Revalidación y equivalencia EN REVISIÓN FINAL en índice. Conteo38 en revisión y2 en etapa final (incluye Estudia por aprobar final), total60sin cambios. Ajuste local pendiente de publicación.

2026-12-09: usuaria solicita copiar etiqueta azul Pendiente páginas para ajustar de Ingeniería y Ciencias a áreas Negocios y Economía, Ejecutivas y Artes y Humanidades. Conteo35 en revisión y5 en ajustes; total60sin cambios. Índice local, pendiente de publicación.

2026-12-10: Business & Wealth Management se coteja con folleto web(1) entregado por usuaria. Nombre comercial intacto;45 materias en9 cuatrimestres verificadas. C7 Estadía empresarial sin I conforme al nuevo folleto; descripción patrimonial corregida (valuación no es posterior a C7). Se agrega descarga íntegra del folleto. Intro compactada y textos de compatibilidad laboral ajustados. No se publican años de duración ni créditos por inconsistencias internas del folleto; acreditaciones no se amplían. Solo local, sin capturas.

2026-12-10: revisión de usuaria: retirar tags45 materias/AACSB del hero, introducción breve de afinidad, restaurar bloques Profesional/Anáhuac/Interdisciplinario de leyenda del folleto sin créditos inconsistentes, marcar cinco materias Anáhuac por color de fuente y quitar grupo Acreditaciones del programa del módulo de colaboradores. No se asignan materias al bloque interdisciplinario sin desglose inequívoco. Mantener nombre y demás secciones. Solo local.

2026-12-10: usuaria solicita Business & Wealth Management POR ENVIAR en el índice. Etiqueta naranja existente is-dev; resumen actualizado a34 en revisión y1 por enviar, total60sin cambios. Solo local.

2026-12-10: por corrección de usuaria, Terapia Física y Rehabilitación usa Órtesis (plan, FAQ y datos estructurados) y María Arrez Sánchez en lugar de María Artes. Especificación sincronizada; solo local.

2026-12-10: revisión de usuaria: áreas separadas de poblaciones en tarjeta existente Áreas de la fisioterapia, con nueve áreas aportadas; se mantienen seis tarjetas. Afinidad: cuatro tags de Herramientas de intervención (ejercicio y entrenamiento funcional; terapia manual y agentes físicos; educación; prescripción de aditamentos) y cuatro de Tecnología y aditamentos (realidad virtual; exoesqueletos; órtesis; prótesis). No se afirma disponibilidad de estas tecnologías en campus. World Physiotherapy 2023 respalda ejercicio, actividad física y educación; lista de áreas y tecnología tomada de comentarios de usuaria, sin atribuir lista exacta al PDF: https://world.physio/sites/default/files/2024-01/PS-2023-Description.pdf. Esta revisión prevalece sobre textos anteriores. Solo local.

2026-12-10: Historias Anáhuac México integra cinco trayectorias breves en tercera persona, sin citas inventadas: María Arrez Sánchez (jefatura de Fisioterapia en escuela de danza a los23 años), Daniela Cueva (Mundial de gimnasia Stuttgart2019), Niria Lorelú Priego Guarneros (docencia, Impacta y servicio social Cruz Azul), Irina Segura Escobar (Vesalio Clinic y experiencia internacional), Mariana Jiménez Osorio (fisioterapia pediátrica, Atención Temprana e investigación). Fuente: información entregada por usuaria. Se retira sexta fila vacía; se conserva patrón alternado de filas/tarjetas. Fotografías reales de egresadas y contexto continúan pendientes; imágenes heredadas son de maqueta, no retratos atribuidos. Esta revisión sustituye instrucción anterior de reservar egresadas solo a Campo laboral. Solo local.

2026-12-10: usuaria proporciona tres perfiles docentes. Se sustituyen seis tarjetas vacías por María Dolores Rius Suárez (rehabilitación cardiaca, Instituto Nacional de Cardiología, docencia e investigación), Estrella Jalife Galante (piso pélvico femenino y presidencia de sociedad profesional) y Miguel Ángel Martínez Camacho (fisioterapia intensiva y coordinación en Hospital General de México). Semblanzas de20–23 palabras, sin cédulas ni currículums extensos; no se atribuyen grados en trámite. Fotografías pendientes con iniciales. Molde y estilos intactos. Fuente: Texto pegado.txt entregado por usuaria. Solo local.

2026-12-10: usuaria solicita Terapia Física y Rehabilitación PENDIENTE LOGOS en índice, etiqueta naranja is-pending agrupada como pendiente de cliente. Resumen pasa a5 pendientes de cliente y4 en ajustes, total60sin cambios. Solo local.

2026-12-10: usuaria solicita retirar los textos Semestre1 a Semestre8 dentro de los paneles de materias de Artes Visuales. Eliminados ocho párrafos plan-sem-creditos redundantes; pestañas, selector móvil y materias intactos. Solo local.

2026-12-10: usuaria reemplaza íntegramente la respuesta sobre diferencia entre Artes Visuales y Diseño Gráfico. Texto aprobado aplicado literalmente en FAQ visible y FAQPage; distingue expresión artística y comunicación visual, sin referencia a Diseño Multimedia. Solo local.

2026-12-10: usuaria solicita aplicar limpieza de rótulos redundantes de semestre a Música Contemporánea (9) y Teatro y Actuación (8). Solo se retiran párrafos plan-sem-creditos de materias; navegación, contenido y plantilla intactos. Solo local.

2026-12-10: usuaria solicita EN REVISIÓN COORDINADOR para Artes Visuales, Música Contemporánea y Teatro y Actuación en el índice. Se conserva etiqueta morada is-review y conteo34 en revisión;60 páginas totales. Solo local.

2026-12-10: usuaria solicita EN REVISIÓN COORDINADOR en índice para Derecho, Pedagogía Organizacional y Educativa y Relaciones Internacionales. Se conserva etiqueta morada y conteo de revisión; se integraron primero20 commits remotos por fast-forward, incluidos cambios recientes del índice. Solo local.
