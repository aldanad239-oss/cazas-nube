# Cola de caza — el árbol de nichos

Fuente de trabajo del programa de caza automatizado ([[automatizar-la-caza-de-winners]]). Cada sesión
(EN · BR · ES · EU) elige de acá **qué** cazar y en **qué modo**, y al terminar actualiza su nodo.

> ⛔ **Regla madre: el cero no descarta.** Un nodo pasa a `descartado-eje` solo después de (a) 4-5
> keywords nativas, (b) un nivel de subnichos perforado (modo B) y (c) `ad_active_status: ALL` mirado.
> Antes de eso vuelve como `superficial`. Los 🔴 los pone **el dueño**, nunca una sesión automática.

## Estados

| Estado | Significa | Qué hace la sesión con él |
|---|---|---|
| `virgen` | nunca se barrió | **prioridad 1** — modo A o B |
| `superficial` | se barrió con pocas keywords o un solo mercado | **prioridad 2** — modo B (perforar) |
| `profundo` | 4+ keywords nativas por mercado, subnichos mirados | solo modo C (operadores/agenda) |
| `ENTRAR` | hay molde y destino; el producto está en el catálogo o en camino | modo C: vigilar la ventana |
| `propio` | producto nuestro vivo en el nicho | modo C: vigilar competidores |
| `descartado-eje` | ese eje, en esos mercados, no da infoproducto modelable | no se toca; los hermanos sí |
| `🔴` | descarte permanente del dueño | no se toca |
| `🟡 <fecha>` | revisable en fecha | modo C cuando llega la fecha |

**Orden de elección:** `virgen` más viejo → `superficial` más viejo → `🟡` vencido. Dentro del mismo
estado, primero el nodo cuyo mercado coincide con la sesión. Una sesión no repite un nodo que otra
sesión tocó en los últimos 7 días.

---

## El árbol

Cargá acá tus nichos. Un nodo por nicho o subnicho (`nicho/subnicho`). Las keywords literales viven en
la página del nicho de tu wiki; acá va el conteo y la fecha. La columna Mercados dice a qué sesión
le toca (EN · BR · ES · EU). Si el árbol está vacío, las sesiones arrancan en modo A (huella) y lo van llenando con
los nichos que emergen.

| Nodo | Padre | Mercados | Estado | Cobertura | Próxima acción |
|---|---|---|---|---|---|
| recetarios | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| neurokids | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| actividades-para-adultos-mayor | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| manualidades | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| religion | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| relaciones | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| oficios-de-obra-y-taller | — | todas | 🔴 | — | **EXCLUIDO por el dueño (lista «No recomendados para modelar» de Sin Filtros (2026-11-09), pasada el 2026-11-30): no se busca, no se perfora, no se agrega como hijo** |
| juegos-de-mesa-rol-y-misterio | — | todas | 🔴 | — | **EXCLUIDO por el dueño (lista «No recomendados para modelar» de Sin Filtros (2026-11-09), pasada el 2026-11-30): no se busca, no se perfora, no se agrega como hijo** |
| community-manager-y-social-media | — | todas | 🔴 | — | **EXCLUIDO por el dueño (lista «No recomendados para modelar» de Sin Filtros (2026-11-09), pasada el 2026-11-30): no se busca, no se perfora, no se agrega como hijo** |
| musica | — | todas | 🔴 | — | **EXCLUIDO por el dueño (lista «No recomendados para modelar» de Sin Filtros (2026-11-09), pasada el 2026-11-30): no se busca, no se perfora, no se agrega como hijo** |
| reparacion-de-electrodomesticos | — | todas | 🔴 | — | **EXCLUIDO por el dueño (lista «No recomendados para modelar» de Sin Filtros (2026-11-09), pasada el 2026-11-30): no se busca, no se perfora, no se agrega como hijo** |
| reconquista | — | todas | 🔴 | — | **EXCLUIDO por el dueño (lista «No recomendados para modelar» de Sin Filtros (2026-11-09), pasada el 2026-11-30): no se busca, no se perfora, no se agrega como hijo** |
| fitness-generico | — | todas | 🔴 | — | **EXCLUIDO por el dueño (lista «No recomendados para modelar» de Sin Filtros (2026-11-09), pasada el 2026-11-30): no se busca, no se perfora, no se agrega como hijo** |
| running | — | todas | 🔴 | — | **EXCLUIDO por el dueño (lista «No recomendados para modelar» de Sin Filtros (2026-11-09), pasada el 2026-11-30): no se busca, no se perfora, no se agrega como hijo** |
| tai-chi-y-qigong-para-seniors | — | todas | 🔴 | — | **EXCLUIDO por el dueño (lista «No recomendados para modelar» de Sin Filtros (2026-11-09), pasada el 2026-11-30): no se busca, no se perfora, no se agrega como hijo** |
| antiedad-y-cuidado-personal | — | todas | 🔴 | — | **EXCLUIDO por el dueño (lista «No recomendados para modelar» de Sin Filtros (2026-11-09), pasada el 2026-11-30): no se busca, no se perfora, no se agrega como hijo** |
| relojes | — | todas | 🔴 | — | **EXCLUIDO por el dueño (lista «No recomendados para modelar» de Sin Filtros (2026-11-09), pasada el 2026-11-30): no se busca, no se perfora, no se agrega como hijo** |
| ciclismo | — | todas | 🔴 | — | **EXCLUIDO por el dueño (lista «No recomendados para modelar» de Sin Filtros (2026-11-09), pasada el 2026-11-30): no se busca, no se perfora, no se agrega como hijo** |
| literatura | — | todas | 🔴 | — | **EXCLUIDO por el dueño (lista «No recomendados para modelar» de Sin Filtros (2026-11-09), pasada el 2026-11-30): no se busca, no se perfora, no se agrega como hijo** |
| artesania-diy-y-crochet | — | todas | 🔴 | — | **EXCLUIDO por el dueño (lista «No recomendados para modelar» de Sin Filtros (2026-11-09), pasada el 2026-11-30): no se busca, no se perfora, no se agrega como hijo** |
| estudio-visual-pdf | — | EN | superficial | 2026-11-30 · huella (6 kw) + 5 consultas por page_id | Studio Facile ≥30/311 → tarjeta; perforar subnichos (examen, oficios, idiomas) y buscar clones | B perforar |
| planes-de-clase-instructores | — | EN | virgen | apareció por huella 2026-11-30 | The Ascent Club 367 ads, ráfaga nueva; re-medir cohorte tras 07-dic | re-medir |
| guias-examen-ilustradas | — | EN | virgen | apareció por huella 2026-11-30 | Smarter Guides HQ 69 ads, 4-5 días; re-medir ~12-dic | re-medir |
| planners-2027-imprimibles | — | EN | superficial | 2026-11-30 tarde · 8 kw + 3 conteos page_id | micro-anunciantes Etsy, ninguno con 10 de 7+; Atlas Media Group ≥35/70 pero hobby (cruceros, billar, genealogía) | B perforar avatar profesional (enfermería, inmobiliaria, freelancers) |
| plantillas-excel-us | planners-2027-imprimibles | EN | superficial | 2026-12-02 tarde · 3 kw (`bookkeeping spreadsheet template`, `excel templates bundle`, `excel spreadsheet templates`) + 3 conteos page_id | Excelbychris US ≥50/74 → tarjeta (GB/NZ 0); Bi Deals/PLR ignorado; Bright Digital Hub 1/19 (kit contabilidad estudiantes); 12-04: Small Business Bundle 45/45 US (GB 42, NZ 36) → tarjeta; Savvy Sheets Boutique 26/26 posible zombi | B perforar (presupuesto, facturación, inventario; buscar clones GB/NZ y IT/DE); re-medir Excelbychris ~12-09 |
| mapas-mentales-pdf | — | EN | virgen | apareció por huella 2026-11-30 (17:38) | Maestrías Digitales 313 ads, cohorte 0 (≤6 días); re-medir 2026-12-03 | re-medir |
| biblioteca-schede-illustrate-it | — | EU | superficial | 2026-12-01 · 4 kw IT + 3 RO + 9 conteos; apareció por huella 2026-11-30 (tarde) · 2026-12-03 tarde · 7 kw IT + 3 RO + 5 conteos (salud: obstetricia, fisio, farmacología, ECG = 0) | Marco Rinaldi IT 189 activos, cohorte ≥16 «Analisi Cliniche»; perforar subnichos de salud y buscar clones · 12-03: Margot Sinclair IT 18/38 (apuntes de enfermería a mano) → tarjeta; MEDSkill RO 0 activos | B perforar (más ramas IT: OSS, medicina, odontoiatria; RO enfermería sin competidor; re-medir Margot ~12-10) |
| mapas-concursos-publicos-it | — | EU | superficial | 2026-12-01 tarde · 6 kw (4 IT + 2 RO) + 17 conteos page_id; apareció por huella 2026-11-30 (tarde) | La Mappa dell'Allegato A IT 10/18 y Martina Rossi (enfermería) 17/17 → tarjetas; ASMEL 9/12, ASL 5/8, Magistrato 0/13 (ráfaga); Concorsi in Mappe 0/9 | B perforar (ramas: docenti/scuola, enfermería, enti locali; buscar clones FR/DE; ASMEL 7/11 el 12-04, ya no re-medir salvo ráfaga; docenti/OSS/istruttore = 0 o servicios) |
| paquetes-digital-books-ro | — | EU | virgen | apareció por huella 2026-11-30 (tarde) | Digital Books RO ≥41 de 7+ días; producto desconocido | verificar en la PC |
| kits-contables-pdf-excel | — | ES · EU | superficial | apareció por huella 2026-11-30 (tarde 2ª) · 3 kw + 5 conteos; EU 2026-11-30 tarde 2ª: IT Giulia Ferraresi ≥18/169 → tarjeta (Marica Saggesi, Camille Dubois hermanas) | Ebookify 28/38 → tarjeta; Formación Práctica AR ≥30/108 (¿«anillado» físico?); Modopro PE 6/12 (físicos); 12-02: Aula Profesional AR 3/10 (nómina), Aprendia MX multitema, Cuadra 2027 1 ad | B perforar (impuestos autónomos: 0 en 2 keywords, probar con ALL; nómina: re-medir Aula Profesional ~09-dic; estudiantes) |
| mapas-mentais-concursos-br | mapas-mentales-pdf | BR | superficial | 2026-11-30 · huella + 7 consultas por page_id | Mapas Visuais & ilustrados ≥22/187 → tarjeta; perforar materias (concursos, medicina, ENEM) y buscar clones | B perforar |
| guias-prescricao-medicina-br | — | BR | superficial | 2026-12-05 tarde · 7 kw nativas (prescrições, plantão, residência, farmacología, laboratorio, urgencias) + 12 conteos page_id; apareció por huella 2026-11-30 | Isabelly Martins 0/10 (≤5,5 d); Farmácia Mapeada ≥31/50 de 7+ (molde en descartados FR → señal); Lucas Bacca ≥30/50 (persona); Med Ilustrada 0/7, Flavia 0/10, Exames na Prática 0/6 (≤2,5 d) | re-medir ~12-09 Isabelly, ~12-12 Med Ilustrada/Flavia/Exames na Prática; B perforar (ECG con ALL, dermatología, pediatría) |
| fichas-visuales-guias-profesionales | — | ES | virgen | apareció por huella 2026-11-30 (tarde) | Aprende con Guias Profesionales 50+ ads ≤2 días, cohorte 0; re-medir ~08-dic | re-medir |
| seguridad-e-higiene-capacitacion | — | ES | superficial | 2026-12-05 mañana · 8 kw + 7 conteos page_id; apareció por huella 2026-11-30 (tarde) | Higiene y Seguridad Lat. 4/13 (bajó); Red Aplicada CO/MX 5/12 (SG-SST/STPS «ya hechos», ráfaga 12-04); Inspección Lista MX 0/8; Estude.Fy NOM-STPS 5/8; ojo oficios-de-obra | re-medir Red Aplicada e Inspección Lista ~12-12; B perforar (Chile/Perú prevención, NOM-035) |
| concursos-resumos-y-mapas-br | — | BR | superficial | 2026-12-01 tarde · 3 kw + 4 conteos; apareció por huella 2026-11-30 (BR tarde) · Tutoria EAD ≥36/53 → tarjeta;  Revisão Civil 12 ads (0 de 7+), Resumos Odonto 6 (2), Prof Fabio Zouain 15 (4), Clube da Venda 6 (0); ninguno llega a 10 | B perforar (subnichos: concursos, salud/enfermería, ingeniería) |
| reforma-tributaria-2027-br | — | BR | superficial | 2026-11-30 tarde 3ª · 5 kw + 7 conteos page_id | ráfaga de 48 h: Mente Contábil ≥27, Santiago Ferraz ≥24, Facilitaê ≥19, Reforma Sem Confusão 15; cohorte 7+ = 0 en todas; ventana 31/12 | re-medir ~07-12 dic (Mente Contábil, Facilitaê, Santiago Ferraz) |
| atlas-visual-saude-br | — | BR | superficial | 2026-12-04 tarde · 3 kw + 7 conteos page_id; apareció por huella 2026-12-02 | Ana Julia - Anatomia 11/29 → tarjeta; Atlas Medicina 8/8 (a 2 de la vara, re-medir ~12-11); Atlas da Radiografia 0/17 (≤1,5 d, re-medir ~12-11); Biblioteca Prática 1/9 | B perforar (clones: semiología, instrumentación quirúrgica, ECG, enfermería) |
| mapas-revision-por-concurso-br | mapas-mentais-concursos-br | BR | superficial | 2026-12-03 tarde · 2 kw + 7 conteos; apareció al perforar 2026-11-30 tarde 3ª | Resumos Animados 11/39 → tarjeta; Marcelomapas ≥31/88 → tarjeta (derecho ilustrado R$ 17, packs R$ 97); Felipe Resumão ≥50 ads <1 d (CONFEF), Mapas Português 29 ads <1 d: re-medir ~12-10; Canjicayt 1/41, Mineirinho 1/26 | B perforar (clones por edital: policial, OAB, tribunales) |
| mapas-guardas-municipais-br | mapas-mentais-concursos-br | BR | superficial | 2026-12-05 mañana · huella `checklist pdf`/`mapas mentais` + 2 conteos page_id (ACTIVE y ALL) | Mapas da Guarda 27/45 → tarjeta (GCM Santana 416 mapas, Marituba, Campinas); Prof Fabio Zouain 5/15 y Canjicayt 1/41 misma convocatoria | B perforar (clones por edital policial: PM/PC/PRF, guardas de otras ciudades; llevar a IT polizia locale / RO poliția locală) |
| guias-visuais-obra-engenharia-br | — | BR | virgen | apareció por huella 2026-12-05 | Guia de Engenharia 0/24 (≤2,5 d, «150 Fichas Visuais de Elementos de Obra», USD); ojo oficios-de-obra | re-medir ~12-10 |
| mapas-psicopatologia-br | — | BR | superficial | 2026-12-10 mañana · 4 kw + 14 conteos page_id (+ALL); apareció por huella 2026-12-05 | Joneson Paz Psicologia 40/40 → tarjeta (persona, verificar); clones nuevos cohorte 0: Psicopatologia Visual 0/10, Neurosoma 0/32, Mapa Psi 0/7, Mapas de Psico 0/6; Neuroteca 7/16; Psicologia 0/6 (bajó de 20) | B perforar (ramas: neuropsicología, psicofarmacología, avaliação psicológica); re-medir Psicopatologia Visual ~12-14, Neurosoma y Neuroteca ~12-17 |
| ingenieria-calculo-br | — | BR | superficial | 2026-12-02 tarde · 5 kw + 5 conteos page_id; apareció al perforar 2026-11-30 tarde 3ª | Clube do Cálculo 0/≥17 (≤3,5 d); Biblioteca dos Professores 0/21 (Eng. Ambiental/Agronomia); Vórtice Concursos 4/14 (resumos por edital R$ 147); Mapeia 1/~7; Revisão Civil 0/15 | re-medir ~08-dic (Clube do Cálculo, Biblioteca dos Professores); luego B perforar (Eng. Elétrica/Mecânica, perícia) |
| mapas-derecho-concursos-co | mapas-mentales-pdf | ES | superficial | 2026-12-02 tarde · 7 kw + 22 conteos page_id; apareció por huella 2026-12-01 · 4 kw + 8 conteos page_id | Mapas del Derecho 17/40 y Derecho en Mapas 12/39 (CO) → tarjeta; Resúmenes Acelerados 0/20, Mapa Opos 2 ads; buscar clones MX/PE/CL/ES (oposiciones) | B perforar (ramas: civil, penal, laboral, oposiciones ES) |
| mapas-fiscales-mx-co | mapas-mentales-pdf | ES | superficial | 2026-12-03 tarde · 14 consultas (RESICO, impuestos, IVA, renta, monotributo, autónomos, SUNAT, propiedad horizontal) + 8 conteos page_id; apareció por huella 2026-12-01 | Academia Contable (ex «Vida con propósito») ≥15/111 → tarjeta; MX 71 · CO 40; 12-03: 9 de 7+ en los 50 devueltos. Hermanas del mismo molde: Mapa Fiscal MX 15/40 (señal, misma oferta), Reforma tributaria 0/45+ (ráfaga 12-01). Aprende con Guias Profesionales ~1.081 ads multi-nicho (rama fiscal 4/5) | B perforar (autónomos ES y propiedad horizontal CO dan servicios/0; probar CL/PE con `ALL`); re-medir Reforma tributaria ~12-09 |
| mapas-gestion-administracion-ar | mapas-mentales-pdf | ES | superficial | 2026-12-04 tarde · 7 kw (industrial, marketing, visuales gestión, logística, RR.HH., contabilidad, administración empresas) + 10 conteos page_id; apareció por huella 2026-12-01 tarde · 3 kw + 6 conteos | Bibliotecadegestion AR 13/34 → tarjeta (12-04 ≥18 de 7+); hermana «Mapas Visuales de Gestión» 16/16 (misma oferta, va con esa tarjeta); 12-04: sin clones nuevos con 10+; Gabriela Hernández Ruiz 12/24 y Aprende Pro+ PE 12/18 con producto no visible por API | B perforar (clones MX/CO/CL no aparecen; verificar en la PC qué vende Gabriela Hernández Ruiz «solo $150»; re-medir ECC Digital ~12-11) |
| psicofarmacologia-visual-es | — | ES | virgen | apareció por huella 2026-12-01 tarde | Atlas Visual de Psicofarmacología red por país (MX/CO/CL), PharmaSystem 25 ads ≤1 d; cohorte 0 | re-medir ~08-dic |
| fichas-psicologia-visual-es | — | ES | virgen | apareció por huella 2026-12-01 | Ebooks info «Atlas Visual de Psicología» 7 ads de hoy; re-medir ~08-dic | re-medir |
| kits-oficina-laofi-es | — | ES | virgen | apareció por huella 2026-12-01 | LaOfi 12 ads «El kit original» de hoy (USD); re-medir ~08-dic; ¿qué vende? verificar en la PC | re-medir |
| examenes-licencia-visual-us | estudio-visual-pdf | EN | superficial | 2026-12-03 tarde · 10 kw exámenes (PMP, CPA, NCLEX, SHRM, inmobiliaria, CFA…) + 1 conteo; antes 2026-12-01 tarde · 3 kw + 8 conteos | Digital Accademy US ≥44/45 → tarjeta; red «X Made Simple» (Real Estate, US Insurance, Esthetics) <10 válidas; Kit Library 6/31 | B perforar (exámenes: contabilidad, finanzas, HR, derecho, hipotecas; buscar clones GB/NZ) |
| kits-herencia-familia-us | estudio-visual-pdf | EN | virgen | apareció al perforar 2026-12-05 tarde | My Estate Kit US ≥21/≥50 → tarjeta (¿persona 1ª persona?); The Family Folder 0-2/≥50 (ráfaga ≤10 d) | re-medir ~12-10; buscar clones GB/NZ |
| guias-visuales-oficios-us | estudio-visual-pdf | EN | virgen | apareció al perforar 2026-12-01 tarde | Doitvisual 20 ads ≤16 h (soldadura, A&P, ICC, electricidad); World of Technology (ecografía veterinaria) | re-medir ~08-dic |
| ventilacion-mecanica-pdf | estudio-visual-pdf | EU | superficial | 2026-12-05 tarde · 8 kw (IT+RO) + 3 conteos: Impulso Digital IT 12/21 (multitema, ya tarjeta), Salute & Movimento 2, RO hueco con ALL · 2026-11-30 · sesión local con navegador, 6 keywords + 12 conteos | Impulso Digital IT 22/40 → tarjeta; RO con hueco; re-medir FR (Studio Facile entró hoy) ~07-dic | B perforar (otros SKU de UCI: emogasanálisis, ECG) |
| guardia-medica-residentes | estudio-visual-pdf | GR RO FR NL | superficial | 2026-12-01 · sesión local, embudo verificado | Espacio para Crecer GR ≥8/61, RO 4/46, entrando a FR/NL/EN hoy | re-medido 12-05: RO 12-18/45 (tarjeta);  subnichos: pediatría, enfermería, obstetricia de guardia |
| examenes-licencia-profesional-ca | estudio-visual-pdf | CA | superficial | 2026-12-01 · sesión local, embudo verificado | Study Pages Co. 7/27 (OACIQ, Barreau, AMF, LLQP, RIBO, MCCQE) | re-medir 08-dic; buscar examen equivalente en RO/GR/FR |
| mapas-enfermeria-it | mapas-concursos-publicos-it | EU | superficial | apareció al perforar 2026-12-01 tarde | Martina Rossi IT 17/17 «200 Mappe Concettuali di Infermieristica»; Impulso Digital RO 5/9; ¿misma familia que Mappe Infusionali 🔴? | B perforar (SKUs de la página; buscar clones FR/DE) |
| mapas-oposiciones-es | mapas-derecho-concursos-co | ES | superficial | apareció al perforar 2026-12-02 tarde | Maestro del Temario ≥22/111 → tarjeta (Guardia Civil, Justicia, Administrativo, Seg. Social, docente CO); SMS Murcia enfermería 0/14 mismo molde | B perforar (ramas: policía/guardia civil, justicia, sanidad SMS por comunidad, docentes; buscar clones MX/PE/CL) |

---

## Trampas de keyword (no se repiten)

Cada sesión la lee antes de generar keywords y **agrega** las que descubre.

| Keyword / patrón | Por qué falla | Qué usar |
|---|---|---|
| `book` `novel` `read` (EN) | short-dramas (cientos de miles de resultados) | entregable + tema |
| `Google Sheets` / `sheets` | short-dramas | pares: `spreadsheet template`, `planilha controle` |
| keywords idénticas en ES/IT/PT (`farmacologia`, `peptide`, `dietoterapia`) | el mercado parece 3-8× más grande | la palabra que **no** se comparte; leer el idioma de cada creativo |
| siglas cortas (`EKG`) | spam de webnovelas | frase de 3+ palabras |
| préstamos del inglés (`barista`, `latte art`, `Meal Prep`) | traen anunciantes de otros países | la palabra nativa |
| keywords amplias en nichos de churn | solo devuelven las últimas 48 h | **angosto para ver la cola** |
| frases largas en `search_terms` | el matcher es **AND por token** | pares de palabras |
| huellas anchas en 🇧🇷 (`acesso imediato`, `apostila`, `kiwify`, precios) | decenas de miles de ads, los 50 primeros son de hoy: sirven para leer nombres de página, no para medir | barrer → anotar ~30 páginas → contar cada una con `page_ids` + `countries`; rinden `guia prático pdf`, `planilha pronta`, `ebook completo`, `material digital` |
| bloque `es` sin BO / EC / GT | subcuenta a los operadores andinos | `countries: ["MX","CO","AR","PE","CL","BO","EC","GT","ES"]` |
| `ad_creation_time` viejo sin impresiones | ads zombis | abrir el snapshot: «isn't in the Ad Library / no impressions» no cuenta |
| follow ads («Visit Instagram profile») | infl an la longevidad | la longevidad se lee **sobre el ad que vende** |
| `limit: 50` que devuelve 50 ads de hoy | cohorte truncada | reportar como piso, repetir con `page_ids` + `countries` |
| snapshot sin espera | `get_page_text` devuelve solo el encabezado | `wait` 4 s antes de leer |
| landing de operador 🇧🇷 | geo-redirige por idioma | el precio del mercado cazado se mira desde el checkout |
| página que devuelve **0 con `ALL`** | no está pausada: ya no existe | anotarla como desaparecida |
| un whale migra de página sin apagar el negocio | contar solo la página madre lo da por muerto | contar también las páginas hermanas de su ficha |
| página grande en EN (>50 ads) | la API ordena por creación desc. y no pagina: los 50 son todos recientes | partir por palabras del título con `page_ids` (`Made Visual`, `drawings`) y deduplicar por id |
| `planilha pronta` (BR) | short-dramas («Continuar», BlinkDrama) + servicios/consultorías | `mapas mentais`, `material digital pdf` rinden mejor para ver páginas |
| página BR con 50+ ads (Mapas Visuais & ilustrados) | la API devuelve solo los 50 más nuevos y la cohorte parece 0 | partir con `search_terms` (palabra del ad, ej. `mapas mentais`) + `page_ids` para ver los viejos |
| `instant download` `gumroad` `payhip` (EN) | devuelven ads de las últimas 48 h + apps/Pocket FM | usar entregable + tema |
| `planilha pronta` (BR) | arrastra short-dramas («Continuar», «Continue assistindo») | `material digital`, `guia prático pdf` |
| página BR >50 ads con títulos solo de estrellas | los 50 devueltos son todos recientes | `page_ids` + `search_terms` con una palabra que el ad tenga (`mapas mentais`) para ver los viejos |
| `guía de estudio pdf` (ES) | 3.538 resultados: religión, lead magnets, academias | `mapas visuales <materia>`, `flashcards pdf` rinden para ver páginas |
| `cartas resumen examen pdf` (ES) | 0 resultados | `flashcards pdf` |
| `ebook paso a paso` (ES) | 393 mil resultados, basura | entregable + tema |
| `anatomie ilustrată` / `fișe asistenți medicali PDF` (RO) | 0-5 resultados, salud ilustrada casi no existe en RO | `fișe ilustrate` (64) rinde para ver páginas |
| `ghid pdf` (RO) / `guida pdf` (IT) | psicoterapeutas, servicios, apps y lead magnets «Ebook gratuito» ocupan los 50 | entregable + tema: `schede illustrate`, `riassunti schemi pdf`, `pachet digital PDF` |
| `reforma tributária guia` / `IBS CBS` (BR) | traen contadores, consultorías y cursos (servicios) | `reforma tributária mapas`, `reforma tributária ebook` con `ALL` |
| `plantillas contabilidad excel` (ES) | academias y cursos en vivo | `kit contable práctico` rinde |
| `planner pdf` (RO) | trae anuncios en inglés de otros países (muebles, Download Studio, Music Solved) | `fișe ilustrate`, `pachet digital PDF` |
| `te lo envío PDF` (ES) | ráfagas de lead-magnets de hoy («Descarga Ahora», «Recíbelo por WhatsApp», «Recibe primero y paga después») + recetarios y velas | `mapas mentales pdf`, `fichas visuales pdf` rinden para ver páginas |
| página ES con 50+ ads (Academia Contable) y `page_name` que cambia con la misma page_id | la API devuelve solo los 50 más nuevos; contar por page_id | `page_ids` + `search_terms` (`mapas`) para ver los viejos |
| moneda del ad (BRL en ads de CO) | la moneda no dice el país | contar con `countries` de a uno (CO) |
| `ebook completo` / `acesso vitalício` (BR) | ads de hoy: tarot, recetas, cursos con aulas, black friday de influencers | `atlas visual`, `mapas visuais` rinden para ver páginas de fichas |
| `page_ids` con varias páginas + `limit: 50` (BR) | el tope se reparte y esconde los ads viejos de la página grande | una página por consulta cuando pasa de ~25 ads |
| `nómina plantilla excel` (ES) | apps de nómina, SaaS, iglesias | `liquidación sueldos casos resueltos` rinde para ver páginas; `declaración renta autónomos plantilla` y `kit facturación pymes excel` dan 0 con ACTIVE (repetir con ALL) |
| `cálculo resolvidos` / `formulário engenharia pdf` (BR) | arrastra reforma tributária y veterinaria / 3 resultados de servicios | `mapas engenharia`, `resumos engenharia`, `mapas mentais cálculo` rinden para ver páginas; `Clube do Cálculo` con `ALL` da 1590 por tokens: usar `page_ids` |
| `ripasso concorso mappe` (RO) / `search_terms` + `page_ids` con una palabra suelta (`TUEL`) (IT) | 0 resultados | RO `hărți mentale concurs`; IT `riassunti concorso`, `mappe concettuali concorso`; para ver los ads viejos de una página IT usar `ACTIVE` + `page_ids` (los apagados no ocupan el tope de 50) |
| `nurse planner` (EN, ALL) / `printable planner bundle` (EN) | 77.306 resultados de short-dramas y novelas / dominan PLR y «resell rights» (Bi Deals, Printable WITH Lisa) | `nursing planner printable`; para plantillas: `bookkeeping spreadsheet template`, `excel spreadsheet templates` rinden para ver páginas |
| `mapas mentales derecho` (ES) y página con 50+ ads (Maestro del Temario, 111) | los 50 devueltos son todos de ≤3 d y la cohorte parece 0; el filtro `countries` de a uno no cambia el conteo | `page_ids` + `search_terms` con palabra del título (`Justicia`, `docente`, `Guardia Civil`, `Auxiliar`, `Seguridad Social`), deduplicar por id |
| `monotributo guía` / `declaración anual plantilla` / `autónomos modelos trimestrales` / `SUNAT guía pdf` (ES) | gestorías, estudios contables, software de facturación (servicios) o 0-1 resultados | `RESICO guía` y `mapas impuestos` ven la red de mapas fiscales; para aislar un SKU de una página multi-nicho: `page_ids` + `CFDI`/`RESICO` |
| `mapas administración empresas` con ALL / `mapas marketing` / `mapas logística` (ES) | política y medios (101) / agencias y cursos de IA / short-dramas y apps | `mapas visuales gestión`, `mapas ingeniería industrial` rinden para ver páginas; `mapas recursos humanos` trae creativos «solo $150» sin producto visible |
| `guia prático pdf` / `material digital` / `mapas mentais` (BR, 12-05) | hoy traen IA («Claude para advogados»), religión, oficinas de natureza para niños, obra/revestimientos, red de páginas spam con dominios `.com` de título y Sandra Betina (62 ads de hoy) | `checklist pdf` y `mapas mentais` + `page_ids` por página; leer nombres, no medir |
| `prescrições medicina` / `farmacologia mapas mentais` / `residência médica resumos` (BR, 12-05) | médicos con nombre propio, clínicas, SaaS (WeMeds, Memed), cursos de residencia, joyería/ropa («Última unidade»); `ECG guia rápido pdf` da 0 con ACTIVE | `page_ids` por página; leer nombres, no medir; `guia` + `page_ids` para ver los ads viejos de Farmácia Mapeada |
| `mapas psicopatologia` / `psicologia resumos ilustrados` (BR, 12-10) | arrastra concursos de psicólogo (Arlindo Beloni, Br Concursos), Notion y servicios | `page_ids` por página; `psicofarmacologia mapas` y `neuropsicologia fichas` ven la red de fichas; leer nombres, no medir |
| `atlas psicofarmacología` / `atlas visual psicología` (ES, 12-10) | clones de «210 fichas de psicopatología» (PsychAtlas, Psyacademy PT), personas «Dra.» y ráfagas de ≤3 d | `page_ids` por página; leer nombres, no medir |

## Operadores a seguir (modo C)

Fábricas multi-SKU y whales que muestran el próximo producto antes de que aparezca por keyword. Se
enumeran con `page_ids` + `countries`, siempre con el país. Cadencia: quincenal salvo que diga otra cosa.

| Operador | page_id | País | Por qué se lo sigue |
|---|---|---|---|
| Maestrías Digitales | 1242730725591726 | US/GB/NZ | EN: 0/279 el 12-02 (ads de 11-30, ~2 d); «ALL OF <materia> IN 100 MAPS»; re-medir ~12-07 · 12-05: 0/310 (50 devueltos ≤1,2 d; ALL OF MATH IN 120 MAPS, Texas History, Chemistry); re-medir ~12-08 |
| The Ascent Club | 102421131594782 | US/GB/NZ | EN: 0/432 el 12-02; planes de práctica deportiva + guías de diagnóstico (mucho hobby/oficio); re-medir ~12-07 |
| Smarter Guides HQ | 1459644813890377 | US/GB/NZ | EN: 0/55 el 12-02, los más viejos del 11-28; guías «drawn» de examen (RRP, CHHA, CPT, PTCE, dental nurse GB, AAT FAPS); re-medir ~12-06 · 12-05: 0/90 (≤1,6 d; PTCE 5 ads de ~5,9 d); lotes 12-03/04 cumplen 7 d ~12-10 |
| Digital Accademy | 304351576094657 | US | EN: 39/45 con `exam` el 12-02 (tarjeta); tanda nueva de 6 ads (SAFE MLO, EA, CFP) · 12-05: ≥24/92 de 7+ d, 8 ads de hoy; pivota a VA benefits/familia (tarjeta 12-01 sigue vigente) |
| Studio Facile | 1272162682644374 | US/GB/NZ | EN: 169 activos, ≥12/50 de 7+ (piso) el 12-02 (tarjeta); temas nuevos: notary exam, EPA 608, VLOOKUP |
| Resumos Animados | 1454128997777436 | BR | 11/40 el 12-01 (11/39 el 11-30); fábrica de «Mapas de Revisão» por edital, SKUs nuevos Contagem-MG e IFFar (12-01) |
| Mapas Visuais & ilustrados | 1316538911539485 | BR | 187 activos el 12-01 (sin cambio), ráfaga diaria de lotes |
| Mente Contábil | 1392165530655958 | BR | 37 activos «160+ Mapas Visuais da Reforma Tributária», 0 de 7+ el 12-01; el más viejo ~3 d → re-medir ~04-dic |
| Prof Fabio Zouain | 185927154604884 | BR | 5/15 de 7+ el 12-01; fábrica por ciudad (Guarda Municipal), ciudades nuevas Paulínia, Campinas, Salvador |
| Tutoria EAD | 113895654244531 | BR | ≥36/53 de 7+ el 12-01; «Apostila do Concurso de <municipio>» PDF o impressa, WhatsApp; SKUs nuevos Juazeiro do Norte-CE y SEDUC-SP |
| La Mappa dell'Allegato A | 1459330957257632 | IT | 1/6 el 12-02 (cayó desde 10/18 el 12-01, tarjeta); operador con ≥8 páginas «La Mappa <ente> <año>»: ASMEL 1476622288866758 8/17 el 12-02, re-medir ~04-dic |
| Digital Books | 1460770633775833 | RO | 20/40 el 12-02, creativo «⭐ 4,9/5,0» sin copy; qué vende: verificar en la PC |
| Martina Rossi | 782531528270117 | IT | 17/17 «200 Mappe Concettuali di Infermieristica» el 12-01 (tarjeta); 121 ads, multi-SKU |
| Vórtice Concursos | 1143429918843214 | BR | 4/14 de 7+ el 12-02; «Resumos <concurso> 2026 · Engenharia» R$ 147 por edital; re-medir ~12-09 |
| Clube do Cálculo | 1309225238944939 | BR | 0/≥17 el 12-02, creativo único «⭐ 4,9/5,0», ads de ≤3,5 d; re-medir ~12-08 |
| Maestro del Temario | 1434001323126723 | ES/CO | ≥22/111 de 7+ el 12-02 (tarjeta); oposiciones ES (Guardia Civil, Justicia, Administrativo) + docente CO; 12-10: ES 17/26 de 7+, sigue vivo (ads de hoy); re-medir ~12-24 |
| Mapa Fiscal | 1387458961125724 | MX | 15/40 de 7+ el 12-03 (misma oferta que Academia Contable: «Más de 100 páginas del DOF… o un mapa»); solo MX; 12-10: ≥16/50 (75 est.), SKU nuevo «Guía de Causa Raíz» (5 Porqués/Ishikawa/8D) cohorte 0, también en Academia Contable; re-medir ~12-15 |
| Excelbychris | 316333711567922 | US | EN: ≥50/74 de 7+ el 12-02 (tarjeta); «Get 300 Excel Templates (95% OFF)», un solo mensaje, GB/NZ 0, último ad creado 11-24; re-medir ~12-09 · 12-05: ≥50/74 sin cambio, sin lote nuevo desde 11-24 |
| Mapas da Guarda | 1281225235079752 | BR | 27/45 de 7+ el 12-05 (tarjeta); un SKU por edital de Guarda Municipal (Santana, Marituba, Campinas); re-medir ~12-12 |
| Farmácia Mapeada | 105693778467803 | BR | ≥31/50 de 7+ el 12-05 (165 activos, el más viejo ~136 d); «Guia Prático da Dispensação de Controlados 2ª ed. 2026», Portaria 344, mapas EBSERH; molde en descartados (FR 🔴): solo vigilar, sin tarjeta; re-medir ~12-19 |
| Joneson Paz Psicologia | 1076193125583247 | BR | 40/40 de 7+ el 12-10 (tarjeta); «Domine Psicopatologia ⭐ 4,9»; sin ads nuevos desde 12-03; re-medir ~12-17 |

## Rotación vigente

| Día | EN | BR | ES | EU |
|---|---|---|---|---|
| Lun | A huella | B perforar | C operadores | A huella |
| Mar | B perforar | C operadores | A huella | B perforar |
| Mié | C operadores | A huella | B perforar | C operadores |
| Jue | A huella | B perforar | C operadores | A huella |
| Vie | B perforar | C operadores | A huella | B perforar |
| Sáb | C agenda | A huella | B perforar | C agenda |
| Dom | lint de la cola | lint de la cola | lint de la cola | lint de la cola |

La corrida de la tarde siempre es **B perforar** (lo dice `cazas/nube/NUBE.md` §5).

## Bitácora de la cola

Una línea por sesión, la más nueva arriba. La sesión la escribe **antes** de cazar (con «en curso») y
la completa al terminar.

| Fecha | Sesión | Modo | Nodo | Keywords corridas | Resultado | Nodo queda en |
|---|---|---|---|---|---|---|
| 2026-12-10 (mañana, 06:50) | EN | A huella (jueves) | — | en curso | en curso | en curso |
| 2026-12-10 (mañana, 06:45) | ES | C operadores (jueves; Maestro del Temario, Mapa Fiscal + re-medir vencidas ~12-09/12-11) | — | 9 conteos page_id (Maestro del Temario, Mapa Fiscal, Academia Contable, Bibliotecadegestion, Derecho en Mapas, Mapas del Derecho, Red Aplicada, Cuentas Claras, ECC Digital) + atlas psicofarmacología, atlas visual psicología, kit original LaOfi | 0 tarjetas nuevas (todo lo que pasa la vara ya tiene tarjeta); 5 señales (SKU Causa Raíz en Mapa Fiscal/Academia Contable; clones de «210 fichas psicopatología» en ES) | sin cambio de estado; ver RAW `2026-12-10-es-operadores` |
| 2026-12-10 (mañana, 06:40) | BR | B perforar (jueves; todos los nodos BR tocados <7 d; se perfora el virgen más viejo no excluido; guias-visuais-obra-engenharia-br se salta por oficios-de-obra) | mapas-psicopatologia-br | mapas psicopatologia, psicologia resumos ilustrados, neuropsicologia fichas, psicofarmacologia mapas + 14 conteos page_id (+ALL) | 1 tarjeta (Joneson Paz Psicologia 40/40); 5 señales | superficial |
| 2026-12-06 (mañana, 06:45) | ES | lint de la cola (domingo) | — | — (sin búsquedas) | 0 tarjetas; 0 nodos >30 d, 0 🟡; sin re-mediciones vencidas (próximas ~12-08 a 12-12); ver RAW `2026-12-06-es-lint-cola` | sin cambios |
| 2026-12-06 (mañana, 06:40) | BR | lint de la cola (domingo) | — | — (sin búsquedas) | 0 tarjetas; 0 nodos >30 d, 0 🟡; re-medir vencida: Mente Contábil; ver RAW `2026-12-06-br-lint-cola` | sin cambios |
| 2026-12-05 (tarde, 18:50) | EU | B perforar (todos los nodos EU tocados <7 d; Digital Books RO = recetarios 🔴; se perfora ventilacion-mecanica-pdf, otros SKU de UCI) | ventilacion-mecanica-pdf | emogasanalisi guida, ECG schemi pdf, terapia intensiva infermieri, pronto soccorso schemi, mappe visive cardiologia (IT/RO), ghid ECG, terapie intensivă, gazometrie (RO, ALL) + 3 conteos page_id | 0 tarjetas (Impulso Digital 12/21 ya tarjeta; resto <10); 3 señales | superficial |
| 2026-12-05 (tarde, 18:45) | EN | B perforar (nodos EN tocados <7 d; se perfora estudio-visual-pdf, subnichos idiomas/enfermería) | estudio-visual-pdf | language learning cheat sheet pdf (0), grammar visual guide download, nursing study guide printable, estate planning kit family handover, emergency binder + 6 conteos page_id | 1 tarjeta (My Estate Kit US ≥21/≥50); 3 señales | superficial; nodo hijo nuevo |
| 2026-12-05 (tarde, 18:45) | ES | B perforar (todos los nodos ES tocados <7 d; se perfora el superficial más viejo) | kits-contables-pdf-excel | nómina plantilla, contabilidad ejercicios resueltos, declaración autónomos plantilla (ALL), apuntes contabilidad, facturación plantilla excel + 6 conteos page_id | 1 tarjeta (Aprendia MX ≥30/50, fábrica multitema); 5 señales (Ebookify 32/48; Cuentas Claras 0/11) | superficial |
| 2026-12-05 (tarde, 18:40) | BR | B perforar (todos los nodos BR tocados <7 d; se perfora el virgen más viejo) | guias-prescricao-medicina-br | prescrições medicina, plantão médico guia, residência médica resumos, ECG guia rápido pdf (0), farmacologia mapas mentais, exames laboratoriais interpretação guia, protocolos pronto-socorro condutas + 12 conteos page_id | 0 tarjetas (Farmácia Mapeada pasa vara pero molde descartado FR; Lucas Bacca persona); 5 señales | superficial |
| 2026-12-05 (mañana, 06:55) | EU | C agenda (sábado; agenda vencida Espacio para Crecer + semana Study Pages/Master Vault + operadores EU) | — | 5 conteos page_id (Espacio RO, Espacio GR+IT, Master Vault/Study Pages RO, ASMEL IT) | 1 tarjeta (Espacio para Crecer RO 12-18/45, antes 4/46); 4 señales (Master Vault 8/24, ASMEL 5/7) | sin cambio; Master Vault re-medir ~12-09; pendientes Digital Books, Martina Rossi, Clear Steps |
| 2026-12-05 (mañana, 06:50) | EN | C agenda (sábado; agenda del hub sin filas EN, se siguen operadores) | — | 6 conteos page_id (Excelbychris, Small Business Bundle, Digital Accademy, Smarter Guides HQ + PTCE/RRP/CHHA, Maestrías Digitales, Studio Facile `notary exam`) | 0 tarjetas nuevas; 4 señales | sin cambio; Smarter Guides y Maestrías re-medir ~12-08/10 |
| 2026-12-05 (mañana, 06:45) | ES | B perforar (sábado; virgen más viejo libre) | seguridad-e-higiene-capacitacion | charlas de seguridad, capacitación seguridad industrial, prevención riesgos laborales, SG-SST formatos, protección civil, NOM-STPS (ALL), IPERC (ALL), primeros auxilios + 7 conteos page_id | 0 tarjetas (Higiene y Seguridad Lat. 4/13; Red Aplicada 5/12; Estude.Fy NOM-STPS 5/8); 4 señales | superficial |
| 2026-12-05 (mañana, 06:40) | BR | A huella (sábado) | — | guia prático pdf, material digital, checklist pdf, mapas mentais + 21 conteos page_id (+ALL) | 1 tarjeta (Mapas da Guarda 27/45); 6 señales | 2 nodos nuevos |
| 2026-12-04 (tarde, 18:50) | EU | B perforar (todos los nodos EU tocados <7 d; se perfora el superficial con re-medir vencida) | mapas-concursos-publicos-it | mappe concettuali concorso docenti, concorso istruttore amministrativo schemi riassunti, La Mappa concorso 2026, concorso scuola riassunti pdf, concorso OSS schemi pdf, mappe concorso scuola (ALL) (IT); concurs mapă mentală pdf, pachet fișe admitere pdf, hărți mentale examen pdf (RO) + 5 conteos page_id | 0 tarjetas (ASMEL 7/11, Concorsi in Mappe 0/10); 3 señales | superficial |
| 2026-12-04 (tarde, 18:50) | EN | B perforar (todos los nodos EN tocados <7 d; se perfora el superficial con acción pendiente) | plantillas-excel-us | budget spreadsheet template, invoice template excel, inventory tracker spreadsheet, excel templates bundle (GB+NZ), google sheets template small business + 6 conteos page_id | 1 tarjeta (Small Business Bundle 45/45); 3 señales (Savvy Sheets posible zombi, Tidy Sheets, I'm a Planner) | superficial |
| 2026-12-04 (tarde, 18:45) | ES | B perforar (todos los nodos ES tocados <7 d; se perfora el superficial más viejo con acción pendiente) | mapas-gestion-administracion-ar | mapas ingeniería industrial, mapas marketing, mapas visuales gestión, mapas logística, mapas recursos humanos, mapas contabilidad, mapas administración empresas (ALL) + 10 conteos page_id | 0 tarjetas (Mapas Visuales de Gestión 16/16 = misma oferta de Bibliotecadegestion); 5 señales | superficial |
| 2026-12-04 (tarde, 18:40) | BR | B perforar (virgen con re-medir vencida) | atlas-visual-saude-br | atlas visual medicina, atlas enfermagem pdf, atlas anatomia ilustrado + 7 conteos page_id (+ALL) | 1 tarjeta (Ana Julia - Anatomia 11/29); 5 señales | superficial |
| 2026-12-03 (tarde, 18:55) | EU | B perforar (todos los nodos EU tocados <7 d; se perfora el superficial con acción pendiente) | biblioteca-schede-illustrate-it | schede ostetricia, schemi fisioterapia pdf, farmacologia infermieri schemi, infermieri schede pronto soccorso, mappe concettuali infermieristica, ECG guida visiva, appunti scritti a mano infermieristica (IT); fișe farmacologie asistenți, asistenți medicali pachet PDF, notițe scrise de mână asistenți medicali (RO) + 5 conteos page_id | 1 tarjeta (Margot Sinclair IT 18/38); 4 señales | superficial |
| 2026-12-03 (tarde, 18:50) | EN | B perforar (todos los nodos EN tocados <7 d; se perfora el superficial con acción pendiente) | examenes-licencia-visual-us | PMP exam cheat sheet, CPA exam study guide visual, NCLEX study guide pdf, mortgage loan officer exam cheat sheets, real estate license exam study guide pdf, SHRM exam study guide, bar exam outlines, CFA cheat sheets, insurance license exam prep, ATI TEAS + 1 conteo page_id | 0 tarjetas; 3 señales (NurseNessa 4/12; ráfagas ClearPass PMP, CPA ATLAS, Pro Bold NCLEX con cohorte 0) | superficial |
| 2026-12-03 (tarde, 18:45) | ES | B perforar (todos los nodos ES tocados <7 d; se perfora el superficial con acción pendiente) | mapas-fiscales-mx-co | RESICO guía, mapas impuestos, declaración anual plantilla, reforma fiscal 2027 mapas, monotributo guía, autónomos modelos trimestrales, IVA declaración guía pdf, declaración de renta guía visual, SUNAT guía pdf, propiedad horizontal ebook + 8 conteos page_id | 0 tarjetas (Mapa Fiscal MX 15/40 es la misma oferta de Academia Contable → señal); 4 señales | superficial |
| 2026-12-03 (tarde, 18:40) | BR | B perforar (todos los nodos BR tocados <7 d; se perfora el virgen más viejo) | mapas-revision-por-concurso-br | mapas de revisão edital, mapas mentais concurso pdf + 7 conteos page_id (+2 particiones ilustrado/policial) | 1 tarjeta (Marcelomapas ≥31/88); 5 señales | superficial |
| 2026-12-02 (tarde, 18:50) | EN | B perforar (todos los nodos EN tocados <7 d; se perfora el superficial más viejo con acción pendiente) | planners-2027-imprimibles | nursing planner printable, real estate agent planner pdf, freelancer planner template, nurse planner, teacher planner printable, study planner pdf, bookkeeping spreadsheet template, excel templates bundle, excel spreadsheet templates, printable planner bundle + 5 conteos page_id | 1 tarjeta (Excelbychris US ≥50/74, nodo nuevo plantillas-excel-us); 3 señales (Bright Digital Hub 1/19; PLR/MRR ignorado; planners profesionales vacíos) | superficial |
| 2026-12-02 (tarde, 18:45) | ES | B perforar (todos los nodos ES tocados <7 d; se perfora el superficial con acción pendiente) | mapas-derecho-concursos-co | mapas mentales derecho, mapas oposiciones, resúmenes derecho penal + 14 conteos page_id/partición | 1 tarjeta (Maestro del Temario ≥22/111, oposiciones ES + docente CO); 4 señales (Valeria 3/21, SMS Murcia 0/14, Cursoteca 0/7, MayaAprendizagem 0/2) | superficial |
| 2026-12-02 (tarde, 18:40) | BR | B perforar (todos los nodos BR tocados <7 d; se perfora el virgen más viejo sin acción de re-medir) | ingenieria-calculo-br | mapas engenharia, cálculo resolvidos, resumos engenharia, mapas mentais cálculo, formulário engenharia pdf + 5 conteos page_id/ALL | 0 tarjetas (Clube do Cálculo 0/≥17, Biblioteca dos Professores 0/21, Vórtice 4/14); 5 señales | superficial |
| 2026-12-02 (mañana, 07:00) | EU | C operadores (tabla EU con sembrados 12-01) | — | 4 conteos page_id (Allegato A 1/6, ASMEL 8/17, Martina Rossi 17/17 con `infermieristica`, Digital Books RO 20/40) + 2 verificaciones | 0 tarjetas; 3 señales (ASMEL a 2 de la vara; Allegato A cayó; Digital Books sigue sin producto) | sin cambio; ASMEL re-medir ~12-04/05 |
| 2026-12-02 (mañana, 06:55) | EN | C operadores (tabla EN vacía: se siguen las páginas EN de tarjetas/señales) | — | 7 conteos page_id (Maestrías Digitales 0/279, The Ascent Club 0/432, Smarter Guides HQ 0/55, Doitvisual 0/20, Digital Accademy 39/45, Studio Facile ≥12/50) | 0 tarjetas nuevas; 4 señales de re-medición (todas ráfagas ≤3 d) | sin cambio; operadores EN sembrados en la tabla |
| 2026-12-02 (mañana, 06:50) | ES | B perforar (sin nodo ES libre <7 d; se perfora el superficial más viejo) | kits-contables-pdf-excel | kit contable práctico, nómina plantilla excel, liquidación sueldos casos resueltos, declaración renta autónomos plantilla, ejercicios contabilidad resueltos pdf, kit facturación pymes excel + 7 conteos page_id | 0 tarjetas (Formación Práctica ya cubierta; Aula Profesional 3/10; Aprendia cohorte no medible); 4 señales | superficial |
| 2026-12-02 (mañana, 06:40) | BR | A huella | — | guia prático pdf, acesso vitalício, material digital, ebook completo, atlas visual + 25 conteos page_id | 0 tarjetas (Atlas Medicina 8/12 queda a 2 de la vara); 5 señales | 1 nodo nuevo |
| 2026-12-01 (tarde, 18:50) | EU | B perforar (sin nodo EU libre <7 d; se perfora el virgen más viejo, tocado solo por huella) | mapas-concursos-publicos-it | mappe concorso, schemi concorso pdf, riassunti concorso, mappe concettuali concorso (IT); ripasso concorso mappe, hărți mentale concurs (RO) + 17 conteos page_id/ACTIVE/ALL | 2 tarjetas (La Mappa dell'Allegato A 10/18; Martina Rossi enfermería 17/17); 4 señales | superficial |
| 2026-12-01 (tarde, 18:50) | EN | B perforar (sin nodo EN libre: todos tocados <7 d; se perfora el superficial con acción pendiente) | estudio-visual-pdf | made visual, illustrated study guide, exam cheat sheets + 8 conteos page_id/país/ALL | 1 tarjeta (Digital Accademy US ≥44/45 con `exam`); 4 señales | superficial |
| 2026-12-01 (tarde, 18:41) | ES | A huella (sin nodo ES libre: todos tocados <7 d), huellas distintas | — | banco de preguntas pdf, protocolos guía rápida pdf, plantillas excel pymes, flashcards pdf, guía de estudio pdf, mapas visuales herramientas gestión, farmacología fichas pdf + 9 conteos page_id/ALL/país | 1 tarjeta (Bibliotecadegestion AR 13/34); 4 señales | 2 nodos nuevos |
| 2026-12-01 (tarde, 18:36) | BR | B perforar | concursos-resumos-y-mapas-br | mapas mentais concurso, resumos enfermagem pdf, resumos odontologia + 4 conteos page_id/ALL | 1 tarjeta (Tutoria EAD ≥36/53); 4 señales | superficial |
| 2026-12-01 (mañana, 06:55) | EU | B perforar | biblioteca-schede-illustrate-it | schede illustrate, schede infermieristica, anatomia illustrata, tavole illustrate medicina (IT); fișe ilustrate, anatomie ilustrată, fișe asistenți medicali PDF (RO) + 9 conteos page_id | 0 tarjetas; 3 señales (Studio Facile IT ≥22/482 = misma oferta de la tarjeta EN; Fenix Library cohorte 0/98; EmoLab 0 activos) | superficial |
| 2026-12-01 (mañana, 06:45) | ES | A huella | — | mapas mentales pdf, fichas visuales pdf, kit completo plantillas, te lo envío PDF + 14 conteos page_id/país | 2 tarjetas (Mapas del Derecho 17/40 + Derecho en Mapas 12/39 CO; Academia Contable ≥15/111 MX/CO); 5 señales | 4 nodos nuevos (2 superficial, 2 virgen) |
| 2026-12-01 (mañana, 06:40) | BR | C operadores (tabla de operadores y agenda vacías: se siguen las páginas BR de las tarjetas/señales del 11-30) | — | 5 conteos page_id (Mapas Visuais, Resumos Animados, Mente Contábil, Mapeia Estudos, Prof Fabio Zouain) | 0 tarjetas nuevas; Resumos Animados 11/40 estable con 2 editais nuevos; Fabio Zouain 5/15; Mente Contábil 0/37; Mapeia 1/7 | operadores sembrados en la tabla; Mente Contábil re-medir ~04-dic |
| 2026-11-30 (tarde 2ª, 18:50) | EU | A huella (sin nodo EU libre: los 3 tocados hoy) con huellas distintas | — | planner pdf (RO), modelli excel, checklist pdf, kit contabile (IT), fișe ilustrate, șabloane Excel (RO) + 8 conteos page_id | 1 tarjeta (Giulia Ferraresi IT, ≥18/169, nodo kits-contables-pdf-excel); 3 señales (Studio Facile RO 18/20) | kits-contables-pdf-excel sube a IT; 3 nodos EU siguen virgen |
| 2026-11-30 (tarde 2ª, 18:45) | ES | C operadores (sin nodo ES libre: ambos tocados hoy) con huellas distintas | — | apuntes enfermería pdf, plantillas contabilidad excel, kit contable práctico + 5 conteos page_id | 1 tarjeta (Ebookify 28/38; 2º operador Formación Práctica AR); 1 señal | 1 nodo nuevo |
| 2026-11-30 (tarde 3ª, 18:36) | BR | B perforar | reforma-tributaria-2027-br | reforma tributária mapas/guia/ebook, IBS CBS material, mapas mentais contabilidade + 7 conteos page_id | 1 tarjeta (Resumos Animados, 11/39, nodo mapas-mentais-concursos-br); reforma tributária: ráfaga, cohorte 0 en todas | reforma-tributaria-2027-br superficial; 2 nodos nuevos |
| 2026-11-30 (tarde 2ª, 18:34) | EN | B perforar | planners-2027-imprimibles | 2027 planner printable, teacher planner 2027, nurse planner, budget planner, student planner, small business planner pdf, ADHD planner, cruise planner + 3 conteos page_id | 0 tarjetas; 1 señal (Atlas Media Group, hobby) | superficial |
| 2026-11-30 (tarde) | ES | A huella (sin nodos ES en la cola) | — | guía PDF acceso inmediato, plantillas editables pdf, apuntes resumidos pdf, ebook paso a paso, pack digital hotmart, checklist plantilla excel, manual completo ebooks bonos + 9 conteos page_id | 0 tarjetas; 3 señales | 2 nodos nuevos |
| 2026-11-30 (tarde) | EU | A huella (sin nodos EU en la cola) | — | ghid pdf (RO), pachet digital PDF (RO), guida pdf (IT), mappe concettuali (IT), riassunti schemi pdf (IT) + 9 conteos por page_id | 1 tarjeta (Marco Rinaldi · Analisi Cliniche IT); 2 señales | 3 nodos nuevos |
| 2026-11-30 (tarde) | BR | A huella (sin nodos BR en la cola) | — | guia prático pdf, planilha pronta, material digital + 9 conteos por page_id | 1 tarjeta (Mapas Visuais & ilustrados); 4 señales | 2 nodos nuevos |
| 2026-11-30 (tarde, 2ª BR) | BR | A huella (duplicada) | — | mapas mentais, ebook completo + 11 conteos por page_id | 0 tarjetas nuevas; coberturas extra en RAW `-tarde-2` | 2 nodos nuevos |
| 2026-11-30 (tarde) | EN | A huella (cola vacía, sin nodo B) | — | instant download, printable planner, gumroad, payhip, cheat sheet pdf, spreadsheet template + 15 conteos por page_id | 1 tarjeta (Studio Facile); 3 señales | 4 nodos nuevos |
| 2026-11-30 (17:38, pedida por el dueño) | EN | A huella | — | study guide pdf, workbook pdf, checklist bundle + 5 conteos page_id | 0 tarjetas; señal Maestrías Digitales | 1 nodo nuevo |
| | | | | | | |
