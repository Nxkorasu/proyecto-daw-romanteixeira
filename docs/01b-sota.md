# 01b · Estado del arte (SOTA) de mi proyecto

## 1. Problema y preguntas de búsqueda (CE 1c)

**Problema:** Los jugadores de juegos de cartas y de mesa tienen dificultad para encontrar productos de segunda mano cerca de ellos y suelen verse obligados a recurrir a marketplaces internacionales o a tiendas especializadas.

| # | Pregunta | Dónde busqué | Fecha |
|---|---|---|---|
| P1 | ¿Qué alternativas existen para los jugadores? | Búsqueda web con IA, webs oficiales de cada producto | 2026-11-25 |
| P2 | ¿Cómo cobran estas soluciones a profesionales (suscripción, comisión, instalación)? | Webs de cada producto, ayudas oficiales y comparativas | 2026-11-25 / 2026-11-26 |
| P3 | ¿Qué servicios complementarios ofrecen (envíos u otros)? | Webs de cada producto y comparativas | 2026-11-25 |
| P4 | ¿Qué tamaño y tendencia tiene el mercado de juegos de mesa y cartas en España? | Prensa sectorial (Interempresas, Vozpópuli, El País), informe de mercado global | 2026-11-26 |

## 2. Soluciones existentes (CE 1a, 1c, 2a)

| Solución | Para quién | Qué hace | Modelo de precio (a profesionales) | Servicios complementarios | Enlace y fecha de acceso | Estado |
| --- | --- | --- | --- | --- | --- | --- |
| Wallapop | Particulares en España, cualquier categoría | Marketplace generalista de segunda mano | El vendedor no paga el envío salvo que pida recogida a domicilio. | Envío integrado con protección del pago hasta que el comprador confirma | https://ayuda.wallapop.com/hc/es-es/articles/360002049077-C%C3%B3mo-funciona-Wallapop-Env%C3%ADos?_gl=1%2Acriwzo%2A_gcl_au%2AOTU3OTI4NTYwLjE3OTU2ODU0ODI.%2A_ga%2AMjAwMjU0MDE3Mi4xNzk1Njg1NDgy%2A_ga_1QLHFVW5P3%2AczE3OTU2ODU0ODIkbzEkZzEkdDE3OTU2ODU2MTYkajM1JGwwJGg2NTUwODM4MzA. · 2026-11-25 | Leido |
| Cardmarket | Coleccionistas y vendedores profesionales de TCG, sobre todo Europa | Marketplace entre particulares y profesionales | Comisión del 5 % del precio final, según el responsable de la empresa citado por OMR (**F7**); es su única fuente de ingresos y no tiene publicidad. Cifras por nivel de vendedor (3 %, 1,5 %) solo aparecen en una calculadora de terceros, sin confirmar en fuente oficial | Envíos certificados cubiertos por su garantía. API restringida a vendedores profesionales con aprobación manual | https://help.cardmarket.com/new-user-guide · https://help.cardmarket.com/professional-seller-guide · https://omr.com/en/cardmarket-trading-card-platform · 2026-11-26 | Leido |
| eBay | Particulares y profesionales de cualquier país | Marketplace generalista con subastas y precio fijo | Porcentaje generl (9% Hasta 990€, 2% tras 990€) | Anuncios publicitarios y mejoras de anuncio opcionales | https://www.ebay.es/help/selling/fees-credits-invoices/servicios-de-pago-comisiones-y-tarifas-para-vendedores-profesionales?id=4809 · 2026-11-25 | Leido |
| Vinted | Particulares, sobre todo moda | Marketplace de segunda mano. Ofrece servicio para cartas/juegos de mesa en la seccion hobbies (reciente) | Sin comisión para el vendedor, según un informe sectorial | Taquillas de recogida, en expansión a España y Portugal | https://www.vinted.es/about https://www.vinted.es/catalog/4874-trading-cards · 2026-11-25 | Leido |
| CardTrader | Coleccionistas y vendedores profesionales de TCG, con foco en Europa y venta internacional | Marketplace especializado en cartas coleccionables (TCG) entre particulares y profesionales | Comisión por venta según la ubicación del vendedor. Vendedor UE, suscripciones desde marzo 2026: 5,3 % en venta directa y 7,3 % en ventas CardTrader Zero, mínimo 1 céntimo, más IVA sobre la comisión. Vendedor fuera de la UE: 7 % directa y 10 % Zero. Cuentas anteriores a marzo 2026: 5 % y 7 %, garantizado hasta el 31-12-2026 para vendedores activos. Sin comisión de retirada de fondos por transferencia. Cifras de un tercero (RestocksAIO, 7-nov-2026), que dice haberlas leído en la página oficial de tarifas | **CardTrader Zero**: el vendedor envía un único paquete semanal a un almacén de CardTrader y el comprador paga un solo envío. Requiere al menos 100 valoraciones y 1000 artículos únicos. **1 Day Ready** (opción de pago aparte, 16,5 % por artículo según un tercero). CardTrader retiene el pago hasta que el comprador confirma la recepción, salvo pedidos sin seguimiento de menos de 25 €. API con token desde el perfil de vendedor, además de herramientas como Autopricer y Shop Optimizer | https://www.cardtrader.com/en-US · https://restock.gg/blog/cardmarket-vs-cardtrader-for-sellers · https://www.hippolink.app/guides/mana-pool-vs-tcgplayer-vs-cardtrader/ · 2026-12-01 | Leído parcialmente |

## 3. Modelos de negocio (CE 1d, 1e) — borrador H2

| Patrón | Soluciones que lo usan | Ventaja | Riesgo |
| --- | --- | --- | --- |
| Comisión por venta | Cardmarket (5 %, según OMR), CardTrader, eBay | Solo se cobra cuando hay ingreso; escala con el volumen | Los vendedores se van si otra plataforma cobra menos. Existen competidores que presumen de comisiones menores o nulas |
| Servicio sin comisión al vendedor | Vinted (según Sacra), Wallapop (envío) | Atrae oferta y volumen | Hay que financiarse por otra vía (publicidad, servicios) |
| Servicios complementarios (envío protegido, revisión, publicidad de anuncios) | Wallapop, CardTrader Zero, eBay | Ingreso adicional y más confianza | Coste logístico y operativo |

**Modelo propuesto para mi proyecto (hipótesis):** comisión baja por venta entre usuarios + plan opcional para tiendas locales (destacar productos y publicar torneos o eventos).

## 4. Herramientas y tecnologías (CE 2a, 2b) — borrador H2

| Decisión | Opción | Madurez | Licencia | Coste | Curva de aprendizaje | Encaje con el ciclo | Elegida |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Backend | Java 21 + Spring Boot | pendiente | pendiente | pendiente | pendiente | Alto (visto en el ciclo) | Propuesta |
| Backend | Otra opción (por elegir) | pendiente | pendiente | pendiente | pendiente | pendiente | |
| Base de datos | PostgreSQL | pendiente | pendiente | pendiente | pendiente | Alto (SQL) | Propuesta |
| Base de datos | MySQL / MariaDB | pendiente | pendiente | pendiente | pendiente | Alto (SQL) | |

## 5. Hueco y diferenciación (CE 1e)

Wallapop y eBay son generalistas y no tienen fichas de carta. Cardmarket y CardTrader están centrados en la compraventa de cartas, no en la tienda local ni en los juegos de mesa. Los editores, como Play! Pokémon, tienen su propio localizador de eventos, pero solo de un juego y de tiendas aprobadas (fuente: https://events.pokemon.com/es-mx/events y la ficha de la app https://apps.apple.com/app/id6738208583, acceso 2026-11-26

Mi proyecto propone un marketplace especializado en cartas, juegos de mesa y accesorios, entre usuarios, que además permita a empresas locales vender y publicitar torneos y eventos.

## 6. Decisiones derivadas (CE 1e, 1f, 2b) — borrador H2

- **Tipo de proyecto elegido** (ver apartado 3 de [`01-analisis.md`](01-analisis.md)): aplicación web de marketplace especializado.
- **Requisitos que salen del estudio** (IDs de `01-analisis.md`): RF-01 a RF-08 y RNF-01 a RNF-05 (la ficha de producto con datos de carta responde al hueco frente a Wallapop y eBay; el perfil de tienda y los eventos responden al hueco frente a Cardmarket y CardTrader).
- **Decisiones técnicas** (enlaces a `decisiones/`): pendiente.

## 7. Fuentes y calidad (CE 2a)

| # | Fuente (enlace) | Tipo | Fecha de acceso | Fiabilidad y por qué |
| --- | --- | --- | --- | --- |
| F1 | https://es.wallapop.com/envios-wallapop | Web oficial de Wallapop | 2026-11-25 | Media: oficial, pero es publicidad propia |
| F2 | https://help.cardmarket.com/new-user-guide | Ayuda oficial de Cardmarket | 2026-11-25 | Media |
| F3 | https://help.cardmarket.com/professional-seller-guide | Ayuda oficial de Cardmarket | 2026-11-25 | Media |
| F4 | https://www.cardtrader.com/en/pages/zero | Web oficial de CardTrader | 2026-11-25 | Media: oficial, pero no confirma comisiones |
| F5 | https://www.es.ebay.com/help/selling/fees-credits-invoices/comisiones-y-tarifas-para-vendedores-profesionales?id=4809 | Ayuda oficial de eBay | 2026-11-25 | Alta |
| F6 | https://sacra.com/research/vinted | Informe sectorial | 2026-11-25 | Baja |
| F7 | https://omr.com/en/cardmarket-trading-card-platform | Medio especializado (entrevista al responsable de Cardmarket) | 2026-11-26 | Media: fuente directa, pero sin cifras de ingresos |
| F8 | https://www.vozpopuli.com/economia/distribucion/la-baja-natalidad-cambia-las-reglas-del-juego-el-30-de-los-juguetes-ya-son-para-adultos.html | Prensa económica (datos de AEFJ y Circana) | 2026-11-26 | Media |
| F9 | https://events.pokemon.com/es-mx/events | Web oficial de Play! Pokémon | 2026-11-26 | Media: apareció citada en pokemongo.com; ⚠️ abrir y comprobar |

## 8. Límites — borrador H2

- Comisiones de CardTrader y de Cardmarket por nivel de vendedor: sin confirmar en fuente oficial.
- La tasa de eBay tiene dos versiones contradictorias (0,35 € por pedido y 0,35 % del total).
- No he encontrado soluciones de código abierto ni datos de demanda de usuarios reales (falta encuesta propia).
- Los datos de mercado son estimaciones de prensa sectorial, no estadísticas oficiales.

---

## Criterios de evaluación que alimenta este documento (texto literal)

- **1a)** Se han clasificado las empresas del sector por sus características organizativas y el tipo de producto o servicio que ofrecen.
- **1c)** Se han identificado las necesidades más demandadas a las empresas.
- **1d)** Se han valorado las oportunidades de negocio previsibles en el sector.
- **1e)** Se ha identificado el tipo de proyecto requerido para dar respuesta a las demandas previstas.
- **1f)** Se han determinado las características específicas requeridas al proyecto.
- **2a)** Se ha recopilado información relativa a los aspectos que van a ser tratados en el proyecto.
- **2b)** Se ha realizado el estudio de viabilidad técnica del mismo.