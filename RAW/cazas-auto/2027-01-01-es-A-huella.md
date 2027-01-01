# ES · A huella · 2027-01-01 (viernes, mañana)

Países: MX, CO, AR, PE, CL, BO, EC, GT, ES. Evidencia: API (`ads_library_search`); snapshot y embudo no verificados desde la nube (la API no trae URL de landing). Corte de 7 d: ad_creation_time ≤ 1798202400 (≈ 12-25 12:40 UTC).

## Shortlist
| Página (page_id) | Cohorte 7+ / activos | Oferta | Lectura |
|---|---|---|---|
| Aprendamos Inglés (1207522275785331) | **AR ≥34/50** (piso; 89 activos estimados; el más viejo ≈27 d, creado 12-05; lotes 12-05, 12-12, 12-19, 12-22, 12-26, 12-29, 12-31) | «180 mapas + 5 bonos a $18.990», «Pagás una vez y es tuyo para siempre» (mapas de inglés, pago único, voseo AR) | TARJETA 1. MX 0, CL 0 (contados de a uno) |
| Mis Plantillas Premium (1452617851275757) | **10/47** con `agendas` (47 devueltos = estimado 47); MX 78, AR 71, CO 77 activos totales pero los 50 devueltos son de ≤2 d (cohorte invisible sin filtro) | «PACK AGENDAS 2027 + BONOS» y «PACK CALENDARIOS 2027 + BONOS» (agendas/calendarios imprimibles) | TARJETA 2, en el límite (10 exactos, el más viejo ≈8,7 d) y estacional |
| Plantillas Premium (1434763969725651) | 0/14 (todos ≤2 d) | «+30 colecciones Mini Yesitos + 5 bonos» | señal: mismo molde «+ bonos», posible hermana |
| Fenix Library (1455853117614278) | 0/50 (todo de hoy) | fichas dibujadas (legionela, emergencias sanitarias, hidráulica) | señal, ya anotada en cola 12-25/29 |
| Academia Contable (1118542624667712) | no medido | «Cientos de páginas… o un mapa» | ya tiene tarjetas |
| SomosBrota (1289866787545031) | 0/6 (≤2 d) | Planner Digital | <10 |
| Luciana Morales (295270423675594) | 0/5 | planner con 5 regalos | persona (marca personal), no pasa |

## Veredicto provisorio
- Aprendamos Inglés: ENTRAR → llevar a RO/IT/FR/DE como «mapas de inglés» para hispanohablantes no aplica; el molde transferible es «N mapas + bonos, pago único» aplicado a idioma local (inglés para rumanos/italianos). Observar precio real (ARS 18.990 ≈ piso bajo) y verificar embudo en la PC.
- Mis Plantillas Premium: observar; estacional (2027), re-medir ~01-08 para ver si el lote de 12-24/25 sigue vivo.

## Cobertura
| Huella | Países | ACTIVE | Qué trajo |
|---|---|---|---|
| plantillas editables pdf acceso inmediato | bloque ES | 66 | Mis Plantillas Premium, Plantillas Premium, ConstruyePro (oficios, excluido), Teach Luma, Tubibliotecajuridica |
| guía visual pdf | bloque ES | 6.575 | Fenix Library, Publicidad RYD (religión, excluido), Aprendamos Inglés, Academia Contable |
| planner imprimible pdf | bloque ES | 25 | SomosBrota, Luciana Morales, El rinconcito digital, Digitales Quinn, Tienda Emefé, Kairom Papelería |
| page_id agendas (Mis Plantillas Premium) | bloque ES | 47 | 10 de 7+ |
| page_id SomosBrota | bloque ES | 6 | 0 de 7+ |
| page_id Aprendamos Inglés | bloque ES / CL / MX / AR | 89 (50 devueltos) | 34 de 7+ en AR; CL 0 con `mapas`; MX 0 |
| page_id Mis Plantillas Premium | MX / AR / CO | 78 / 71 / 77 | 50 devueltos, todos ≤2 d |

Trampas nuevas: `guía visual pdf` (6.575 resultados, religión y lotes de hoy); página con 70+ activos y todo creado ≤2 d (Mis Plantillas Premium): filtrar con `search_terms` del SKU (`agendas`) para ver los 7+; `UY` en `countries` devuelve lo mismo que AR (no contar).
Nodos nuevos propuestos: `mapas-ingles-es` (virgen→superficial), `agendas-calendarios-2027-es` (superficial, estacional).

## Lo que no se pudo verificar
Precio y embudo de ambos (API solo trae título); si $18.990 es ARS; si Plantillas Premium y Mis Plantillas Premium son el mismo operador.
