# 01 · Análisis y documentación inicial (RA1)


## 1. Sector y empresas (CE 1a, 1b)

**Sector:** comercio electrónico de juegos de cartas coleccionables (TCG), juegos de mesa y accesorios, incluido el mercado de segunda mano.

### Clasificación de empresas (CE 1a)

| Empresa | Tipo | Ámbito | Producto o servicio | Fuente |
|---|---|---|---|---|
| Wallapop | Marketplace generalista | España | Compraventa de segunda mano entre particulares, con envío protegido | https://es.wallapop.com/envios-wallapop · 2026-11-25 |
| Cardmarket | Marketplace especializado en TCG | Europa | Compraventa entre particulares y profesionales, con comisión por venta | https://omr.com/en/cardmarket-trading-card-platform · 2026-11-26 |
| CardTrader | Marketplace especializado en TCG | Internacional | Compraventa de cartas con servicio de envío consolidado (Zero) | https://www.cardtrader.com/en/pages/zero · 2026-11-25 |
| eBay | Marketplace generalista | Global | Subastas y precio fijo, para particulares y profesionales | https://www.es.ebay.com/help/selling/fees-credits-invoices/comisiones-y-tarifas-para-vendedores-profesionales?id=4809 · 2026-11-25 |
| Vinted | Marketplace de segunda mano, sobre todo moda | Europa | Compraventa sin comisión para el vendedor (según informe sectorial) | https://sacra.com/research/vinted · 2026-11-25 |
| Zacatrus (ejemplo) | Tienda especializada (física y online) | España | Venta de juegos de mesa nuevos | https://www.interempresas.net/Juguetes/634454-Los-juegos-de-mesa-consolidan-su-posicion-gracias-a-la-diversificacion-del-consumidor.html · 2026-11-26 (solo confirma que existe) |
| Editoriales (Tranjis Games, Educa Borras, Falomir) | Fabricantes/editores | España | Diseño y edición de juegos de mesa | https://www.interempresas.net/Juguetes/634473-La-industria-analiza-la-categoria-de-Juegos-de-Mesa-(Parte-2).html · 2026-11-26 |


### Empresa tipo (CE 1b)

**Empresa tipo:** pyme que opera un marketplace especializado de juegos de cartas y de mesa. Es un modelo genérico construido por mí a partir del sector, **no** describe ninguna empresa real. 

```mermaid
flowchart TD
    DG[Dirección general]
    DG --> TEC[Tecnología]
    DG --> OPS[Operaciones y atención al cliente]
    DG --> MKT[Marketing y comunidad]
    DG --> ADM[Administración y legal]
    TEC --> DEV[Desarrollo]
    TEC --> SYS[Sistemas e infraestructura]
    OPS --> SOP[Soporte y mediación de disputas]
    OPS --> LOG[Logística y envíos]
    MKT --> COM[Gestión de tiendas y eventos]
    ADM --> FIS[Fiscalidad y facturación]
    ADM --> LEG[Cumplimiento normativo y privacidad]
```

| Departamento | Funciones |
|---|---|
| Dirección general | Estrategia, relaciones con tiendas y proveedores, presupuesto |
| Tecnología | Desarrollo y mantenimiento de la plataforma, seguridad, copias de seguridad |
| Operaciones y atención al cliente | Resolución de incidencias y disputas, moderación de anuncios, coordinación de envíos |
| Marketing y comunidad | Captación de usuarios y tiendas locales, promoción de torneos y eventos |
| Administración y legal | Facturación, impuestos, protección de datos, información a Hacienda sobre vendedores (ver apartado 5) |

## 2. Necesidades y oportunidades (CE 1c, 1d)

### Necesidades priorizadas (CE 1c)

| Prioridad | Necesidad | Quién la cubre hoy | Fuente |
|---|---|---|---|
| 1 | Encontrar cartas y juegos de segunda mano cerca, sin depender de marketplaces internacionales | Wallapop (sin fichas de carta), Cardmarket y CardTrader (envío internacional) | `01b-sota.md`, apartado 2 |
| 2 | Fichas de producto específicas (edición, estado, idioma) | Cardmarket y CardTrader (solo TCG) | `01b-sota.md`, apartado 2 |
| 3 | Un único sitio para cartas, juegos de mesa y accesorios | Ninguna de las soluciones analizadas cubre todo | `01b-sota.md`, apartado 5 |
| 4 | Dar visibilidad a torneos y eventos de tiendas locales de varios juegos | Play! Pokémon (un solo juego y tiendas aprobadas) | https://events.pokemon.com/es-mx/events · 2026-11-26 |

### Oportunidades de negocio con datos (CE 1d)

| Dato | Cifra | Fuente |
|---|---|---|
| Facturación de los juegos de mesa en España | Unos 150 millones de euros, creciendo cada año | El País (reproducido por Teleamazonas): https://www.teleamazonas.com/tendencias/entretenimiento/boom-juegos-mesa-tendencias-alternativa-99327/ · 2026-11-26 |
| Mercado nacional de juegos de mesa, impulsado en parte por los TCG | Más de 140 millones de euros, con crecimiento anual cercano al 7 % | Vozpópuli: https://www.vozpopuli.com/altavoz/cultura/los-juegos-de-cartas-coleccionables-aspiran-a-superar-los-17000-millones-de-euros-en-2026.html · 2026-11-26 |
| Mercado mundial de juegos de mesa | 15.830 millones de dólares en 2025, con crecimiento anual compuesto previsto del 10,7 % hasta 2034 | Straits Research: https://straitsresearch.com/es/report/board-games-market · 2026-11-26 |


## 3. Tipo de proyecto elegido (CE 1e)

**Proyecto:** aplicación web de marketplace especializado (usuario con usuario) para cartas, juegos de mesa y accesorios, con perfiles de tienda local para vender y publicar torneos o eventos.

**Por qué:** responde a las necesidades 1 a 4 del apartado 2 y al hueco descrito en `01b-sota.md` (apartado 5).

**Alternativas descartadas**:

| Alternativa | Motivo de descarte |
|---|---|

## 4. Requisitos y restricciones (CE 1f)

| ID | Requisito | Tipo | Cómo se verifica |
|---|---|---|---|
| RF-01 | Un usuario puede registrarse e iniciar sesión con correo y contraseña | funcional | Prueba de integración: registro y login correctos e incorrectos |
| RF-02 | Un usuario puede publicar un anuncio con título, categoría (carta, juego de mesa, accesorio), estado, precio y al menos una foto | funcional | Prueba funcional con datos válidos y con campos obligatorios vacíos |
| RF-03 | Los anuncios de carta incluyen juego, edición, idioma y estado | funcional | Prueba funcional sobre el formulario y la ficha |
| RF-04 | Un usuario puede buscar anuncios por texto, categoría y rango de precio | funcional | Prueba con un conjunto de datos conocido |
| RF-05 | Un comprador puede contactar con el vendedor desde el anuncio | funcional | Prueba de extremo a extremo |
| RF-06 | Una tienda local puede crear un perfil de tienda y publicar eventos o torneos con fecha y lugar | funcional | Prueba funcional con una cuenta de tienda |
| RF-07 | Los usuarios pueden ver los eventos próximos filtrados por zona y juego | funcional | Prueba con eventos de prueba |
| RF-08 | Un usuario puede denunciar un anuncio y un administrador puede retirarlo | funcional | Prueba de flujo de denuncia |

| RNF-01 | La búsqueda responde en menos de 2 s con 10.000 anuncios en la base de datos | no funcional | Prueba de carga con datos de prueba |
| RNF-02 | Las contraseñas se guardan con un algoritmo de hash seguro (no en texto plano) | no funcional | Revisión del código y de la base de datos |
| RNF-03 | La web se usa correctamente en pantalla de móvil (ancho de 360 px) | no funcional | Prueba manual y auditoría de Lighthouse |
| RNF-04 | La aplicación cumple el RGPD: consentimiento, política de privacidad y borrado de cuenta | no funcional | Lista de comprobación legal (ver apartado 5) |
| RNF-05 | La plataforma conserva los datos del vendedor que pide la normativa fiscal sobre plataformas (ver apartado 5) | no funcional | Revisión de los campos guardados frente a la norma |

| REST-02 | Tecnología preferente: Java 21, Spring Boot y SQL (lo visto en el ciclo) | restricción | Revisión de `decisiones/` |
| REST-03 | Presupuesto: por definir  | restricción | pendiente |

### Matriz de trazabilidad

| Objetivo | Requisito | Caso de uso | Pantalla o endpoint | Prueba o indicador |
|---|---|---|---|---|
| OBJ-01 Permitir compraventa de segunda mano entre usuarios | RF-01 a RF-05, RNF-01 | pendiente | pendiente | pendiente |
| OBJ-02 Ofrecer fichas específicas de cartas y juegos | RF-03, RF-04 | pendiente | pendiente | pendiente |
| OBJ-03 Dar visibilidad a tiendas y eventos locales | RF-06, RF-07 | pendiente | pendiente | pendiente |
| OBJ-04 Operar con seguridad y cumplir la normativa | RF-08, RNF-02, RNF-04, RNF-05 | pendiente | pendiente | pendiente |

## 5. Obligaciones fiscales, laborales y de prevención (CE 1g)



| Obligación | Norma o fuente | Condiciones |
|---|---|---|
| Si la plataforma gestiona ventas de terceros, informar a Hacienda sobre los vendedores (DAC7) | Directiva DAC7, Orden HAC/72/2024 (modelos 040 y 238). BOE: https://www.boe.es/boe/dias/2024/02/05/pdfs/BOE-A-2024-2092.pdf · 2026-11-26 · AEAT: https://sede.agenciatributaria.gob.es/Sede/todas-gestiones/impuestos-tasas/declaraciones-informativas/modelo-238-decl_____informacion-parte-operadores-plataformas/preguntas-frecuentes/cuestiones-generales.html · 2026-11-26 | El modelo 238 se presenta anualmente. El modelo 040 sirve para el registro de operadores de plataforma. No genera un impuesto nuevo, solo obligación de información.  Abrir las preguntas frecuentes de la AEAT para ver qué vendedores y plataformas quedan excluidos (por ejemplo, según volumen) |
| Alta en el RETA con tarifa plana (si me doy de alta como autónomo) | Seguridad Social. Fuentes secundarias: https://www.infoautonomos.com/seguridad-social/tarifa-plana-autonomos/ y https://www.vidacaixa.es/articulos/finanzas-y-ahorro/tarifa-plana-autonomos · 2026-11-26 | Cuota de 80 € al mes durante 12 meses (en 2026, 88,64 € con el MEI según esas webs). Hay que no haber estado de alta en los dos años anteriores y no tener deudas. Prórroga posible si los rendimientos no superan el SMI |


## 6. Ayudas y subvenciones (CE 1h)

| Ayuda | Fuente | Requisitos | Plazo / estado | ¿Me sirve? |
|---|---|---|---|---|
| Tarifa plana de autónomos (80 €/mes el primer año) | Secundaria: https://www.infoautonomos.com/seguridad-social/tarifa-plana-autonomos/ · 2026-11-26 | Alta inicial en el RETA o sin alta en los dos años previos; sin deudas | En vigor en 2026, se solicita al darte de alta | Sí, si te das de alta como autónomo |
| ENISA, línea Jóvenes Emprendedores | Secundaria: https://emprendedores.es/ayudas/directorio-quien-te-ayuda-a-emprender/enisa-77585 · 2026-11-26 | Pyme de reciente constitución con mayoría de capital de menores de 40 años; préstamo participativo; aportación de socios de al menos el 50 % del préstamo | Importe mínimo 25.000 €| Posible a medio plazo, no para un proyecto académico |

## 7. Guion de trabajo (CE 1i)


| Fase | Contenido | Hito / fecha | Responsable |
|---|---|---|---|
| H1 | Análisis (`01-analisis.md`) y SOTA breve (`01b-sota.md`, apartados 1, 2 y 5) | 26-nov-2026 | Yo |
| H2 | SOTA completo (4-6 páginas), modelos de negocio, herramientas y decisiones | 21-ene-2027 | Yo |
| H3 | Pendiente de fecha: diseño técnico y primeras funcionalidades | por definir | Yo |
| Fases siguientes | Desarrollo, pruebas, documentación y entrega final | por definir | Yo |


## 8. Glosario

| Término | Definición | Sinónimos que NO uso |
|---|---|---|
| Anuncio | Publicación de un usuario o tienda que ofrece un producto a la venta | oferta, artículo, listing |
| Usuario | Persona registrada que compra o vende a título particular | cliente, miembro |
| Tienda | Negocio local con perfil propio que vende y publica eventos | comercio, vendedor profesional |
| Evento | Torneo, quedada o actividad organizada por una tienda y publicada en la plataforma | torneo (solo es un tipo de evento), quedada |
| TCG | Juego de cartas coleccionables (Trading Card Game) | juego de cartas (término más amplio) |
| Marketplace | Plataforma que conecta vendedores y compradores sin vender producto propio | mercado, portal |

---

## Criterios de evaluación de este documento (texto literal)

- **1a)** Se han clasificado las empresas del sector por sus características organizativas y el tipo de producto o servicio que ofrecen.
- **1b)** Se han caracterizado las empresas tipo indicando la estructura organizativa y las funciones de cada departamento.
- **1c)** Se han identificado las necesidades más demandadas a las empresas.
- **1d)** Se han valorado las oportunidades de negocio previsibles en el sector.
- **1e)** Se ha identificado el tipo de proyecto requerido para dar respuesta a las demandas previstas.
- **1f)** Se han determinado las características específicas requeridas al proyecto.
- **1g)** Se han determinado las obligaciones fiscales, laborales y de prevención de riesgos y sus condiciones de aplicación.
- **1h)** Se han identificado posibles ayudas o subvenciones para la incorporación de nuevas tecnologías de producción o de servicio que se proponen.
- **1i)** Se ha elaborado el guión de trabajo que se va a seguir para la elaboración del proyecto.