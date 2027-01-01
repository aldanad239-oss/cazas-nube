# Caza automática — es · B perforar · fichas-visuales-guias-profesionales — 2026-12-31 (tarde)

Nodo elegido: superficial ES libre más viejo (última toca 12-22; kits-contables y seguridad-e-higiene <7 d). Corte de 7 d = `ad_creation_time` ≤ 1798159200 (hoy 1798764000 = 01-01 00:40 UTC). Países: MX, CO, AR, PE, CL, BO, EC, GT, ES.

## Shortlist

### Guias profesionales - aprendia (1379772175208716) — MX, MXN
- **Cohorte:** con `search_terms: fichas` + `page_ids` + `countries` (ACTIVE) la API devolvió 50 de 276 activos; **31 de los 50 tienen 7+ días** (el más viejo 12-21, ≈10,2 d). Es un piso: 276 activos, tope de 50 de la API.
- **Escalonamiento:** 3 lotes de creación distintos (12-22, 12-25 y 12-28/29) + ≥1 ad de los últimos 30 d → operador vivo, no zombi.
- **Oferta:** packs «49 fichas visuales de ecografía obstétrica», «Interpreta el ultrasonido obstétrico paso a paso», «Una guía visual para estudiar ecografía», «Exploración abdominal y pélvica paso a paso» (rama salud del molde «N fichas para explorar <tema>» de la red Aprendia). Precio y entrega: no visibles por API (sin URL en el copy).
- **Tipo de página:** marca de catálogo (sin persona ni cara en los títulos). Sin marca personal.
- **Embudo:** no verificado desde la nube (la API no trae URL).
- **Hook:** «N fichas para explorar X» + «guía visual / paso a paso».
- **Snapshots:** ads 1142320072166661, 1168133856020203, 4556821787898057 (ecografía obstétrica), 3410751862646171, 1896657038021490.
- **Score 3/4**, escalera n/e.
- **Relación con tarjetas previas:** misma fábrica/molde que la tarjeta del 12-22 (Guías Paso a Paso, Guías Técnicas, Aprende Profesional, Aprende Más, Guías Oficiales); esta página **no estaba** entre las medidas ese día y es la de mayor cohorte hasta ahora.

## Veredicto provisorio
ENTRAR (observar embudo en la PC) → MX es fuente; llevar el molde «fichas + guía visual» con **un** tema profesional de salud (ecografía / exploración clínica) a IT y RO (el par IT/RO ya tiene molde de schede visive), luego DE/FR. Nunca DESCARTAR.

## Otras páginas de la red medidas (todas 0 por tope)
| Página | page_id | activos (est.) | De los 50 devueltos | Lectura |
|---|---|---|---|---|
| Aprende Rapido | 1387824311079412 | 248 | 0/50 de 7+ (más viejo ≈2,9 d) | tope; multitema (Python, baterías, IA contable, piques y chimeneas) |
| Aprendia: Guías y Manuales | 1300212443175450 | 153 | 0/50 (más viejo ≈3,4 d); con `fichas` igual | multitema (velas = manualidades, forense/penal, oratoria) |
| Aprende con Guias Profesionales | 1380966491766673 | 694 | 0/50 (más nuevo 12-29) | multitema (microscopía, colorantes, botellas, aeropuerto) |
| Aprendia : Guias profesionales | 1319574141233447 | 292 | 0/50 | cámaras IP, BOP, veterinaria (excluida), perfumes |
| Aprende Fácil con Guías | 1372902832576549 | 204 | 0/50 | perforación, redacción jurídica, bombeo |
| Guias profesionales Aprendia | 1322875314251329 | 226 con `fichas` | 0/50 | climatización, muestreo, recetas/café (excluido) |

## Otros barridos del nodo
- `fichas radiología` → 18 ads: Aprendia (varias páginas), Igor Medeiros (persona, BRL, «radiología dental»), Mundo Salud Perú 4 ads de septiembre, Leto.med: nadie con 10+ por tema.
- `electrocardiograma guía` → 20 ads: ECG Paso a Paso (1298517586680338, BRL, 16 ads históricos, 1 activo en la búsqueda, ~72 d): no llega a 10 activos; Atlas Visual (1090312117500910, BRL) 11 activos, 3 de 7+; Ergomeet cursos (BRL, prueba de esfuerzo) 3 ads; clínicas y centros (servicio).
- `fichas nutrición clínica` → 18 ads: solo Aprendia (dietética hospitalaria, exóticos) + GLP-1 (Estudia Sencillo, Aprende Fácil con Guías) ráfagas; sin cohorte por tema.
- `fichas estadística ejercicios resueltos` → 0 con ACTIVE.
- `ecografía guía visual` → 115: Aprende Ya: Guías Aprendia (1288181344388955) lote de ≤1,9 d, Guía Visual de Estudio (BRL) POCUS ≤1 d, Dra Andrea Barrientos (WA, persona, «Chatea con nosotros»), Laura Martinez (veterinaria, excluida).

## Cobertura
| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| fichas radiología | bloque ES | 18 | — | Aprendia + personas/servicios |
| electrocardiograma guía | bloque ES | 20 | — | clínicas, ECG Paso a Paso (BRL), Atlas Visual |
| fichas nutrición clínica | bloque ES | 18 | — | Aprendia dietética, GLP-1 |
| fichas estadística ejercicios resueltos | bloque ES | 0 | no (el nicho no da con ACTIVE) | vacío |
| ecografía guía visual | bloque ES | 115 | — | red Aprendia, POCUS BRL |
| page_id ×6 (red Aprendia) | bloque ES | ver tabla | — | tope de 50 |
| page_id 1379772175208716 + `fichas` | bloque ES | 276 | — | 31/50 de 7+ |
| page_id 1298517586680338 | bloque ES | — | 16 | ECG Paso a Paso histórico |

Trampas nuevas: con `page_ids` solo, las páginas Aprendia de >150 activos devuelven los 50 más nuevos (0/50) — en 1379772175208716 el tope no lo ocultó porque el lote más viejo tiene ≈10 d; medir siempre con `search_terms: fichas`.
Nodos nuevos propuestos para la cola: ninguno.

## Lo que no se pudo verificar
Landing, precio, checkout vs WhatsApp y si las fanpages Aprendia son un mismo operador (verificar en la PC).
