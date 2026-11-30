# Caza automática — EN · A huella (tarde; cola vacía, sin nodo para B) — 2026-11-30

Mercado: US, GB, NZ. Corte de cohorte: ads creados antes de 2026-11-23 (≈ ad_creation_time ≤ 1795476800) y activos.

## Shortlist
### Studio Facile (page_id 1272162682644374) — PASA LA VARA
- Vende: libros/guías PDF ilustrados «X Made Visual», «X, finally clear», «explained with drawings» (salud/enfermería, oficios, idiomas, economía, cerveza, IA, etc.) + bundle «3 books, one small price». Creativos: «Flip through before you download» (vista previa de páginas). Moneda USD.
- 311 ads activos (US/GB/NZ). La API devuelve solo los 50 más nuevos por consulta (sin paginado); cohorte reconstruida con consultas angostas por `page_ids` (`Made Visual`, `drawings`, `clear`, `books`, `animated`), deduplicando por id:
  ≥ 30 ads distintos creados antes del corte y aún activos (creaciones desde 1793918760 ≈ 2026-11-05 hasta 1795472997 ≈ 2026-11-22). Cohorte = piso **≥30 / 311 activos**.
- Zombis: creados en ≥ 3 fechas distintas y ≥ 1 en las últimas 24 h → operador vivo.
- Marca personal: no (nombre de marca, sin persona en títulos).
- Embudo: los resultados de la API no traen URL ni cuerpo del copy → no verificado desde la nube. Precio no visible ("3 books, one small price").
- Escalada: lanza un tema nuevo cada pocos días (cerveza, IA, sonido, curas, estocástica, latín, CNC…): fábrica multi-SKU de la misma plantilla visual.

## Veredicto provisorio
ENTRAR / modelar. Fuente EN → destino sugerido IT y DE (también FR, RO): la plantilla «Made Visual» es agnóstica de idioma y el nicho de apuntes ilustrados de examen/oficio escala por tema. Ojo: parte de los temas son físicos-adyacentes (oficios), pero el entregable es PDF.

## Señales (sin tarjeta)
- The Ascent Club (102421131594782): 367 ads activos, 50 muestreados todos creados en las últimas ~3 h; paquetes de planes de clase imprimibles por nicho (yoga nidra, coros, esgrima, ajedrez, NLP, HVAC, STEM…). Cohorte 7+ = 0 en la muestra → ráfaga recién lanzada; re-medir.
- Smarter Guides HQ (1459644813890377): 69 ads, guías de examen ilustradas (CNA/CPT/EMT/PTCE/crane); los 50 vistos creados hace 4-5 días → cohorte 0 todavía; re-medir ~12-12.
- Rovera Studio (110565391940034): 11 ads, plantilla de presupuesto «pay once», creados hace <2 días. Dragon Fire Method (300 plantillas Word/Excel por plataforma de reventa), 11 ads de hace ~1 día. Quiet Days Printables (8 ads), LCSW Strategy (13 ads, solo 3 de 7+ días): no llegan a 10.
- Opening Questions (3 ads, «250 Therapy Questions $19», hoy), Science Proof Health (1 ad), Diane Ross (8, mezcla rara): no pasan.

## Cobertura
| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| instant download | US,GB,NZ | 29191 est. (50) | — | ruido (apps, Pocket FM); Ascent Club, Opening Questions, Science Proof Health |
| printable planner | US,GB,NZ | 601 (50) | — | Quiet Days, planners 2027 de Etsy, Diane Ross |
| gumroad | US,GB,NZ | 1196 (50) | — | todo ads de hoy; ruido |
| payhip | US,GB,NZ | 794 (50) | — | Van & Ledger, Dragon... ruido |
| cheat sheet pdf | US,GB,NZ | 356 (50) | — | Smarter Guides HQ, Studio Facile, The Haircut Map, Leather Academy |
| spreadsheet template | US,GB,NZ | 305 (50) | — | Rovera, Dragon Fire Method, I'm a Planner, Penny By Penny |
| page_ids ×10 (conteo) | US,GB,NZ | varios | — | cohortes arriba |
| Studio Facile: books / animated / Made Visual / drawings / clear | US,GB,NZ | 277 / 22 / 161 / 84 / 38 | — | cohorte ≥30 |

Trampas nuevas: la API ordena por creación descendente y no pagina → para medir cohorte de una página grande hay que partir por palabras del título (`Made Visual`, `drawings`) y deduplicar por id. Huellas anchas (`instant download`, `gumroad`, `payhip`) devuelven solo ads de las últimas 48 h (ruido).
Nodos nuevos propuestos: estudio-visual-pdf, planes-de-clase-instructores, guias-examen-ilustradas, planners-2027.

## Lo que no se pudo verificar
Embudo, precio, landing y snapshots (403 desde la nube; la API no trae el URL). Longevidad por API: ad_delivery_start_time de los más viejos ≈ 2026-11-05. No hay NZ/GB desglosado: se consultó el bloque US+GB+NZ junto; los links por país abajo.
