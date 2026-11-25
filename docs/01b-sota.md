# 01b · Estado del arte (SOTA) de mi proyecto

> **Plantilla.** En **H1 (26-nov-2026)** entregas una **versión breve** (2-3 páginas: apartados **1, 2 y 5**), junto al `01-analisis.md`. Los apartados 3, 4, 6, 7 y 8 se completan en **H2 (21-ene-2027)** hasta las **4-6 páginas** del documento final. Aquí estudias qué soluciones, **modelos de negocio** y **herramientas** existen ya para el problema que has elegido, y justificas tus decisiones con ello. Cada apartado indica el criterio de evaluación (CE) que alimenta. Borra los bloques «Guía» al rellenar.

> **Guía.** Calendario de H1: **hasta el 18-nov** preguntas de búsqueda y tabla de soluciones (apartados 1 y 2) · **hasta el 25-nov** hueco y diferenciación (apartado 5). Los apartados 3, 4, 6, 7 y 8 son de H2.
>
> **Reglas.**
>
> - Solo cuenta lo que tiene **enlace y fecha de acceso**.
> - Si usas IA para buscar, **abre cada fuente** y comprueba que existe y dice lo que te cuenta la IA. Puede inventar productos, precios o referencias. Decláralo en [`declaracion-uso-ia.md`](declaracion-uso-ia.md).
> - Usa **solo información pública** de las soluciones que estudias. **Nada** de la empresa de prácticas ni de clientes reales.
> - Compara herramientas con **los mismos criterios**, no por opinión. Salvo razón argumentada, prefiere lo que has visto en el ciclo (Java 21, Spring Boot, SQL).
> - Si algo no lo has podido comprobar, dilo en el apartado 8.

## 1. Problema y preguntas de búsqueda (CE 1c)

*El problema en **una frase**. Después, **3-5 preguntas** que vas a contestar con este documento (por ejemplo: «¿Qué soluciones existen?», «¿Cómo ganan dinero?», «¿Qué tecnologías usan?»). Indica **dónde y cuándo** buscaste (buscadores, tiendas de aplicaciones, repositorios, informes del sector).*

**Problema:** Los juegadores de juegos de Cartas/Sobremesa tienen dificultad de encontrar productos de tercera mano, suelen estar obligados a recurir a marketplaces internacionales o tiendas especializadas

| # | Pregunta | Dónde busqué | Fecha |
|---|---|---|---|
| P1 | ¿Que alternativas existen para los jugadores? | busqueda web con ia | 2026-11-25 |
| P2 | ¿Cómo cobran estas soluciones a profesionales (suscripción, comisión, instalación)? | Webs de cada producto y comparativas | 2026-11-25 |
| P3 | ¿Que servicios complementarios ofrecen estas alternativas (Envios u otros)? | Webs de cada producto y comparativas  | 2026-11-25 |

## 2. Soluciones existentes (CE 1a, 1c, 2a)

*Tabla de **5-8** soluciones (productos, servicios o proyectos de código abierto) que resuelven total o parcialmente el problema. Incluye alguna **alternativa gratuita o de código abierto** y alguna **no digital** (hoja de cálculo, papel) si existe.*

| Solución | Para quién | Qué hace | Modelo de precio (a profesionales) | Servicios complementarios (envíos y otros) | Enlace y fecha de acceso | Estado (`leído` / `sin leer`) |
| --- | --- | --- | --- | --- | --- | --- |
| Wallapop | Particulares en España, de cualquier categoría | Marketplace generalista de segunda mano. | El vendedor no paga el envío, salvo que pida recogida a domicilio. No verificado si hay tarifas específicas para profesionales. | Envío integrado con protección del pago hasta que el comprador confirma que todo está bien. | https://es.wallapop.com/envios-wallapop · 2026-11-25 | sin leer |
| Cardmarket | Coleccionistas y vendedores profesionales de TCG, sobre todo en Europa | Marketplace entre particulares y profesionales: el comprador no compra a la empresa. | Comisión por venta (cifra no verificada). | Envíos certificados cubiertos por su servicio de garantía. API restringida a vendedores profesionales y con aprobación manual. | https://help.cardmarket.com/new-user-guide y https://help.cardmarket.com/professional-seller-guide · 2026-11-25 | sin leer |
| CardTrader | Compradores y vendedores internacionales de TCG | Marketplace especializado en cartas coleccionables. | Una reseña de usuario cita un 5 % en venta directa y un 7 % con CardTrader Zero. Sin confirmar en fuente oficial. | Compra a vendedores de todo el mundo con un solo envío (CardTrader Zero), con revisión del producto en su instalación antes de enviarlo. Tiene API pública. | https://www.cardtrader.com/en/pages/zero · 2026-11-25 | sin leer |
| eBay | Particulares y profesionales de cualquier país | Marketplace generalista con subastas y precio fijo. | Un porcentaje de la venta más 0,35 € por pedido. | Anuncios publicitarios y mejoras de anuncio opcionales. No revisé más servicios. | https://www.es.ebay.com/help/selling/fees-credits-invoices/comisiones-y-tarifas-para-vendedores-profesionales?id=4809 · 2026-11-25 | sin leer |
| Vinted | Particulares, sobre todo de moda | Marketplace de segunda mano. No he comprobado si tiene fichas de TCG. | Sin comisión para el vendedor, según un informe sectorial. | Taquillas de recogida, expandiéndose a España y Portugal (según ese informe, sin fecha clara). | https://sacra.com/research/vinted · 2026-11-25 | sin leer |

*Figura: comparativa de las soluciones (opcional, un cuadrante o un esquema).*

## 3. Modelos de negocio (CE 1d, 1e)

*Qué **patrones** se repiten en las soluciones del apartado 2 (suscripción, *freemium*, comisión por operación, licencia, publicidad, servicio gratuito o público) y por qué. Describe con un **Business Model Canvas** (opcional; el profesor te da el material) **2-3 casos**. Termina con el modelo que seguiría **tu** proyecto, o qué ahorra o mejora si no es un negocio.*

| Patrón | Soluciones que lo usan | Ventaja | Riesgo |
| --- | --- | --- | --- |
| [RELLENAR] | | | |

## 4. Herramientas y tecnologías (CE 2a, 2b)

*Para cada decisión técnica importante (lenguaje y *framework*, base de datos, despliegue, autenticación…), compara **2-3 opciones con los mismos criterios**. Marca la que eliges.*

| Decisión | Opción | Madurez | Licencia | Coste | Curva de aprendizaje | Encaje con el ciclo | Elegida |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [RELLENAR: p. ej. base de datos] | | | | | | | |

*Cada decisión importante se convierte en una decisión registrada en [`decisiones/`](decisiones/0000-plantilla.md).*

## 5. Hueco y diferenciación (CE 1e)

Wallapop y eBay son generalistas y no tienen fichas de carta, y Cardmarket y CardTrader están centrados en la compraventa de cartas, no en la tienda local. Los editores, como Play! Pokémon, tienen su propio localizador de eventos, pero solo de un juego y de tiendas aprobadas. Mi proyecto propone un marketplace especializado en cartas, juegos de mesa y accesorios, entre usuarios, con la posibilidad de permitir a empresas locales vender y publicitar torneos/eventos.

Fuente del localizador de Play! Pokémon: pendiente de añadir (no diste enlace ni fecha de acceso).

## 6. Decisiones derivadas (CE 1e, 1f, 2b)

*Qué consecuencias tiene este estudio en tu proyecto.*

- **Tipo de proyecto elegido** (enlaza con el apartado 3 de [`01-analisis.md`](01-analisis.md)): [RELLENAR]
- **Requisitos que salen del estudio** (con su ID del apartado 4 de `01-analisis.md`): [RELLENAR]
- **Decisiones técnicas** (enlace a cada archivo de `decisiones/`): [RELLENAR]

## 7. Fuentes y calidad (CE 2a)

*Al menos **2 fuentes independientes** (no dos páginas de la misma empresa). Datos oficiales o primarios antes que blogs.*

| # | Fuente (enlace) | Tipo | Fecha de acceso | Fiabilidad (alta / media / baja) y por qué |
| --- | --- | --- | --- | --- |
| F1 | https://es.wallapop.com/envios-wallapop | Web oficial de Wallapop | 2026-11-25 | Media |
| F2 | https://help.cardmarket.com/new-user-guide | Ayuda oficial de Cardmarket | 2026-11-25 | Media |
| F3 | https://help.cardmarket.com/professional-seller-guide | Ayuda oficial de Cardmarket | 2026-11-25 | Media |
| F4 | https://www.cardtrader.com/en/pages/zero | Web oficial de CardTrader | 2026-11-25 | - |
| F5 | https://www.es.ebay.com/help/selling/fees-credits-invoices/comisiones-y-tarifas-para-vendedores-profesionales?id=4809 | Ayuda oficial de eBay | 2026-11-25 | Alta |
| F6 | https://sacra.com/research/vinted | Informe sectorial | 2026-11-25 | Baja |

## 8. Límites

*Qué **no pudiste comprobar** y qué datos son estimaciones. Una lista corta y honesta es mejor que fingir certeza.*

- [RELLENAR]

---

## Criterios de evaluación que alimenta este documento (texto literal)

- **1a)** Se han clasificado las empresas del sector por sus características organizativas y el tipo de producto o servicio que ofrecen.
- **1c)** Se han identificado las necesidades más demandadas a las empresas.
- **1d)** Se han valorado las oportunidades de negocio previsibles en el sector.
- **1e)** Se ha identificado el tipo de proyecto requerido para dar respuesta a las demandas previstas.
- **1f)** Se han determinado las características específicas requeridas al proyecto.
- **2a)** Se ha recopilado información relativa a los aspectos que van a ser tratados en el proyecto.
- **2b)** Se ha realizado el estudio de viabilidad técnica del mismo.

> El SOTA **no añade criterios de evaluación**: reúne en un solo sitio lo que 1a-1f y 2a-2b ya piden. La evaluación sigue las listas de cotejo de H1 y H2.
