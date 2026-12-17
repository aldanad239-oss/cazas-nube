# Caza automática — ES · B perforar · mapas-oposiciones-es — 2026-12-16 (tarde)

Evidencia: API (`ads_library_search`); snapshot y embudo no verificados desde la nube (la API no trae URL de destino). Hoy en UTC = 12-17 00:40; cohorte = ads creados antes de ~12-10 00:40 UTC.

## Shortlist

### Temarios de oposición «en esquemas / N páginas» — FemBooks + Página a Página (ES)
- **FemBooks** (1428908536975654) ES: 457 activos en total (multi-nicho: osteopatía canina/equina, paliativos, LPH, oposiciones). Rama oposiciones (`search_terms: oposición`, ES, ACTIVE): 37 ads, **≥35 con 7+ días** (más viejo ~12 d; lotes creados 12-05 y 12-06 + 1 del 12-12). SKUs: Orientación 56 págs, Infantil 57, Primaria 57, Inglés 57, Tramitación 57, Audición y Lenguaje 59, GACE A2 59 págs de esquemas, Lengua. Moneda USD.
- **Página a Página** (1511541105373298) ES: 86 activos (LatAm 0). Con `temario` 48 ads, 24 con 7+ días; más 4 de «Técnico de Administración General A1, tema a tema» → **≥28/86 verificados**; los 36 que la API no devolvió son más viejos que 12-08 (orden por creación desc.), probable cohorte ≈45. Más viejo: creado 11-21 (~25 d). SKUs: Primaria, Infantil, Educación Física, FOL, Orientación, Tecnología, Lengua, TAG A1, Técnico de Gestión A2, Administrativo (Estado, Junta de Andalucía, Ayuntamientos), Técnico de Hacienda, Trabajador Social, TAI. Moneda USD. Creativos: «mira las páginas», «el temario, en esquemas», «las trampas del tema», «cada tema, en una escena».
- Filtro de zombis por API: ambas con ≥3 fechas de creación distintas y ≥1 ad de los últimos 30 días (Página a Página: lotes 11-21, 11-30, 12-08, 12-10, 12-16; FemBooks: 12-05, 12-06, 12-12 y lotes de otros SKU hasta 12-16).
- Gate: no marca personal (nombres de marca, sin cara visible por API); producto digital (páginas/esquemas); no es nicho excluido (oposiciones ≠ literatura/religión/etc.); no está en descartados. Mismo molde y estética que Fenix Library (`guias-examen-ilustradas`, EN) y Maestro del Temario (tarjeta 12-02): **la misma fábrica «páginas dibujadas» aplicada a oposiciones**. No se sabe si FemBooks, Página a Página y Fenix son un mismo operador (no se suman: la vara se cumple por page_id).
- Embudo: no verificado (sin URL en API). Precio: no visible.

## Veredicto provisorio
ENTRAR (candidato) → **FR** (concours de la fonction publique / CRPE profesores de escuela) e **IT** (ya hay molde `mapas-concursos-publicos-it`; docentes/ATA salió sin cohorte, mirar enti locali/amministrativo); **RO** observar (admitere/titularizare). Par fuente ES (España: oposiciones) → destino FR/IT. Riesgo: oposiciones son un examen nacional muy local, el copy depende de la convocatoria de cada país; el molde (temario esquematizado por oposición) viaja, el contenido hay que producirlo desde cero. DE no aplica (Beamtenprüfung distinto).

## Cobertura
| Keyword / consulta | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| oposiciones policía temario | bloque ES (9) | 88 | — | academias/servicios (Polaris, Davante 25 ads «79 % aprueba», Esfera, Prime Opositores clases en directo): todo servicio, ignorado |
| oposiciones esquemas pdf | bloque ES | 32 | — | FemBooks (12), Página a Página (4 de hoy), Prefortia (guía visual, 1 ad), Guías Técnicas Aprendia MX (multitema) |
| oposiciones enfermería SES | ES | 4 | — | On-enfermería Oposiciones: 4 ads «¡EMPEZAMOS YA!» (academia, ago-sep), servicio |
| oposiciones docentes esquemas | ES | 0 | — | cero (3 palabras = AND) |
| page_ids 1428908536975654 | ES | 457 | — | 50 devueltos todos ≤1,5 d (osteopatía, paliativos, LPH): trampa de página grande |
| page_ids 1511541105373298 | ES | 86 | — | 50 devueltos (9 con 7+ d) |
| page_ids 1511541105373298 + `Administrativo` | ES | 12 | — | 8 con 7+ d, hasta 25 d (Ayuntamientos) |
| page_ids 1511541105373298 + `temario` | ES | 48 | — | 24 con 7+ d |
| page_ids 1511541105373298 | MX CO AR PE CL BO EC GT | 0 | — | solo España |
| temario dibujado | bloque ES | 66 | — | Página a Página, Fenix Library (oficios: carné de gas, transportista, capitán de yate, sonido), FemBooks GACE/Infantil, Rotinavia (1), El Mapa EFA EIP 2027 (GACE, 2) |
| oposición justicia resúmenes pdf | ES | 0 | — | cero |
| concurso docente temario pdf | LatAm (8) | 8 | — | Maestro del Temario (8 ads BRL, el kit Concurso Docente), Mapasyresumenes (COP 31.900 «Todo el temario», 1 ad), Grupo de Estudios Arquimedes PEN (1) |
| page_ids 1428908536975654 + `oposición` | ES | 37 | — | 36 con 7+ d (conteo de la tarjeta) |

Trampas nuevas: `oposiciones policía temario` y `oposiciones enfermería SES` traen academias de oposiciones (servicio, grupos abiertos, clases en directo); `oposiciones docentes esquemas` = 0. Para ver las fábricas «páginas dibujadas»: `oposiciones esquemas pdf`, `temario dibujado` + `page_ids` + término del SKU (`temario`, `oposición`, `Administrativo`).
Nodos nuevos propuestos para la cola: `fabrica-paginas-dibujadas-oposiciones-es` queda como hijo dentro de este nodo (no se crea fila nueva).

## Lo que no se pudo verificar
- Landing, precio, formato real (PDF/impreso) y si FemBooks/Página a Página/Fenix Library son un mismo operador: verificar en la PC.
- FemBooks y Página a Página escalonan lotes de 40-50 ads el mismo día; el riesgo de «apagado de golpe» (lección 22-09) existe: re-medir ~12-19.
- Cohorte de Página a Página: 28 verificados, el resto inferido por el orden de la API.
