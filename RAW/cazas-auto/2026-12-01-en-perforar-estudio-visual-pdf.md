# Caza automática — EN · B perforar · estudio-visual-pdf — 2026-12-01 (mañana)

Mercado: US, GB, NZ (conteos con `countries: ["US","GB","NZ"]` salvo donde se indica). Corte de 7+ días = `ad_creation_time` ≤ 1795525000 (hoy ≈ 1796130000). Todo por API; snapshots y embudos no verificados desde la nube (la API no trae URL de landing).

## Shortlist

### 1. Fenix Library (page_id 1455853117614278) — guías PDF ilustradas de examen/certificación («X, drawn: 58 pages», «+ 2 bonus books»)
- 521 activos. Páginas de 7+ días medidas por consulta angosta (cada consulta ≤50 devueltos):
  - `amateur extra` (US): 15 de 7+ días de 24 (2026-11-18 a 11-19, ~13 días), un solo page_id.
  - `level 3` (GB): ≥12 de 7+ días de 44 (Level 3 AET ×5 a ~8 d; Powerboat/RYA ×4 a 9-10 d; Level 3 ambulance ×2 a ~10 d).
  - Cohorte total ≥ 24 (piso: no se pudo ver el resto de 521 activos). Lanza SKU nuevo cada pocos días (Life & Health exam, A2 CofC, NEBOSH, 18th Edition, sound engineering, Level 6 NVQ H&S, door supervisor, male pelvic floor…).
- Zombi: ≥3 fechas de creación distintas y ≥1 ad de hoy → vivo.
- Marca personal: no (página temática, sin nombre de persona).
- Molde: mismo formato que Studio Facile («flip through before you download», páginas dibujadas, bundle «+2 bonus books»).
- Link por país: US / GB / NZ con view_all_page_id.
- Embudo: no verificado. Score n/e.

### 2. In pictures books (page_id 1354208894450767) — «X Illustrated + 2 free books»
- 147 activos. 7+ días: `fire alarm` → 12 de 22 (Fire Alarm ×9 a 7-11 d, Fire Plans Examiner ×3 a 13 d); `exam illustrated` → D1/D2 ×6 a 8 d. Cohorte ≥ 18 (piso). US solo: ≥9 en una consulta.
- Temas: Elevator Inspector, Fire Plans Examiner, Fire Alarm, CWI (soldadura), Irrigation, Turf, Crop Adviser, Confined Space Rescue, Extrication, Fruit Tree Pruning, D1/D2.
- Marca personal: no. Embudo no verificado. Score n/e.

## Veredicto provisorio
Observar → llevar el molde «guía PDF ilustrada de examen/certificación local + 2 libros bonus» a IT, DE, FR, RO (ya hay tarjeta de Studio Facile con el mismo molde: tres operadores independientes con el mismo formato = molde probado en US/GB). Ojo: varios temas son certificaciones de oficio (soldadura, electricidad 18th Edition); elegir los que no caigan en `oficios-de-obra-y-taller`.

## Cobertura
| Keyword | País | ACTIVE | Qué trajo |
|---|---|---|---|
| made visual | US/GB/NZ | 12 370 est. | short-dramas (ruido) |
| explained drawings | US/GB/NZ | 658 | Made Easy, By Made Simple, Furgo Libre, Studio Facile, Fenix |
| flip through download | US/GB/NZ | 111 496 | basura |
| exam explained drawings | US/GB/NZ | 44 | Fenix, In pictures books, Studio Facile, Zonaebook, Ready Room Academy |
| finally clear pdf | US/GB/NZ | 533 | ruido + Studio Facile |
| illustrated study guide | US/GB/NZ | 550 | Doitvisual, Ready Room Academy, Claire Sullivan, Grace Whitman, Daniel Brooks |
| conteos page_id (Studio Facile, Made Easy, By Made Simple, Furgo Libre, In pictures, Pencraft, Fenix, Zonaebook, Doitvisual, Ready Room) + 12 consultas angostas | — | — | ver arriba |

Otras páginas medidas (ninguna con 10 de 7+): Studio Facile (tarjeta ya en bandeja; muestra de 50 = todos <7 d, re-medir con search_terms), Made Easy 6/44 (guías de precios para negocios de servicio, clon), Furgo Libre 0/27 (clon en EUR, lanzado ≤4.5 d, re-medir ~08-dic), Pencraft Manuals 0/298 (ráfaga de ≤2 d, «X Illustrated + 2 free books», mismo molde que In pictures books), Zonaebook.pro 6+/80 (lesson plans y «Teacher Ready» a ~7 d; re-medir), Doitvisual 0/15, Ready Room Academy 0/54 (≤2 d), Claire Sullivan 0/11, Grace Whitman 0/8, Daniel Brooks 0/4 (≤2 d), Digital Accademy, Visual CDL Exam Guide, Skillsheet Books (pocos ads).
By Made Simple (1335135919689466) 18/42 de 7+ días: guías de precios para oficios de obra (techado, pintura, mampostería) → cae en `oficios-de-obra-y-taller` (excluido); no va a bandeja.

Trampas nuevas: `made visual` / `flip through` (EN) devuelven short-dramas y apps; el filtro útil es `explained drawings`, `exam illustrated`, `fire alarm` con `page_ids`. Páginas con 100+ ads (Fenix, In pictures books): la API devuelve solo los 50 más nuevos, hay que partir con una palabra del título (`amateur extra`, `level 3`, `fire alarm`) para ver los viejos.

Nodos nuevos propuestos: `guias-examen-certificacion-ilustradas` (padre estudio-visual-pdf), `pencraft-manuals` (re-medir ~08-dic).

## Lo que no se pudo verificar
Landing, precio y checkout de cada página (la API no trae URL), snapshots (403 desde la nube), cohorte exacta de Fenix y In pictures books (más de 50 activos; los conteos son piso).
