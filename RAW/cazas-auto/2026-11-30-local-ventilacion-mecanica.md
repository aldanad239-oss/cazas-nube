# Caza local (PC, con navegador) — 2026-11-30 noche · nodo `ventilacion-mecanica-pdf`

Sesión local pedida por el dueño: «que cases un producto ganador en base a los parámetros que ya estamos
manejando». A diferencia de las rutinas, esta corrida **tuvo navegador**: se verificaron embudos y precios.
Vara del repo: gate (no marca personal, embudo verificado, nicho no excluido) + cohorte ≥10 ads con 7+ días
de un solo page_id en el país cazado. Hora de corte para la cohorte: 2026-11-23 ~21:00 UTC.

## 1. Re-verificación de lo que dejó la nube hoy

| Candidato (nube) | page_id · país | Qué se encontró con navegador | Queda |
|---|---|---|---|
| Digital Books | 1460770633775833 · RO | cohorte ≥40/50 (8·9·12·16 d), **pero vende recetarios** (150 rețete finger food, bucătărie chinezească) en Impultienda | ⛔ nicho excluido (recetarios 🔴) |
| Studio Facile | 1272162682644374 · US | web: ≥53 de 7+ días entre los 70 de más impresiones / ~200 activos; el más viejo 17-oct (44 d). Fábrica multi-SKU «X Made Visual». Embudo: landing con páginas reales → checkout propio (`/cassa`), **19,90 €** en IT (Farmacologia Illustrata, 83 p. + 2 bonus, garantía 30 d). QUILLSTONE DIGITAL LLC (Miami). | válido, pero **ya está en RO (20), DE (45), FR (~74) e IT (página 1232011766670582, 482 activos)** → whale dominante en los 4 destinos |
| Mapas Visuais & ilustrados | 1316538911539485 · BR | los 50 ads más nuevos por API tienen ≤3 días; la cohorte ≥22 no se pudo reproducir por API (corte de 50) | sin cambio: verificar en la web |
| Marco Rinaldi (Analisi Cliniche) | 1438754135979298 · IT | los 50 visibles ≤3 días y mezclan **«250+ Schede di Riparazione degli Elettrodomestici»** (nicho 🔴) + acquariofilia | ojo: la fábrica toca nicho excluido |

## 2. Hallazgo: el SKU que sobrevive en varios mercados

Dentro de Studio Facile, el producto que aparece vivo en más mercados es **ventilación mecánica**
(US «Mechanical Ventilation Made Visual» 7/8-nov; DE «Beatmung in Bildern» 12-nov ×5 duplicados; RO
«Ventilația mecanică în imagini» 12-nov; FR «Enfin comprendre le respirateur» lanzado hoy). Buscando la
keyword por mercado salió un **segundo operador, mono-producto**:

### Impulso Digital — page_id 1200804286458567

- **IT:** 40 activos (web ~40). Cohorte 7+ = **22 / 40**, escalonada: 2 ads a 8 d · 7 a 11 d · 5 a 16 d ·
  3 a 19 d · 5 a 23 d. Churn: 18 ads creados el 28-30 nov.
- **DE:** 23 activos; cohorte 4 (8 d ×2, 18 d, **40 d** — «PEEP 8, FiO₂ 40 % – passt das?»).
- También corre en hebreo (IL) y turco (TR). FR: ads del 11 al 21-nov («Comprends enfin la ventilation
  mécanique», ×7 «PEEP, plateau, FiO₂») que **no aparecen como activos** por keyword → probablemente pausados.
- **Embudo verificado:** `impulsodigital.live/ebookventimec` (contenido en iframe) → botón «Voglio il manuale»
  → checkout **Impultienda** `ventilacion-italia.impultienda.ar/o/manuale-ventilazione-meccanica`.
  **11,00 € pago único**, IVA incluida, garantía 7 días. PDF 57 páginas, 9 capítulos + 8 capítulos extra,
  6 casos clínicos, tablas/checklists, glosario + 2 autoevaluaciones; 3 bonus (ficha rápida de parámetros,
  emogasanálisis en 4 pasos, guía de curvas de asincronías).
- **Marca:** fantasma (Impulso Digital, sin cara ni nombre de persona). Slugs en español («ventihebrero»,
  «ebookventimec») → operador hispano que exporta a mercados no hispanos.
- **Ángulo ganador:** caso clínico con números en el hook («PEEP 8, FiO₂ 40 % – va bene così?», «EtCO₂ 52»,
  «Il ventilatore suona e non sai da dove partire?») + promesa «capisci la ventilazione in 57 pagine e
  inquadra ogni allarme in 30 secondi», consultable en el turno desde el celular.
- **Duplicados a modelar primero:** «📘 Nuovo in terapia intensiva? Parti da qui» ×5 (16 d):
  [3346590065732022](https://www.facebook.com/ads/library/?id=3346590065732022) ·
  [1783769106035729](https://www.facebook.com/ads/library/?id=1783769106035729) ·
  [1444574787805383](https://www.facebook.com/ads/library/?id=1444574787805383); «PEEP 8, FiO₂ 40%» (23 d):
  [1775427136846713](https://www.facebook.com/ads/library/?id=1775427136846713) ·
  [1492983279479834](https://www.facebook.com/ads/library/?id=1492983279479834).

## 3. Competencia por destino (keyword nativa, ACTIVE)

| Destino | Quién vende ventilación mecánica en PDF | Lectura |
|---|---|---|
| 🇷🇴 RO | solo Studio Facile, **1 ad** (12-nov, sigue vivo). `ventilație mecanică` = 5 resultados; `terapie intensivă` = clínicas y ruido | **hueco** |
| 🇫🇷 FR | Studio Facile lanzó 3 ads hoy; Impulso con ads 11-21 nov aparentemente pausados | ventana abierta pero se está cerrando |
| 🇮🇹 IT | Impulso (22/40) | ocupado por el molde |
| 🇩🇪 DE | Impulso (4/23) + Studio Facile (Beatmung ×5) | ocupado |

## 4. Score (skill cazar)

Gate ✅ (fantasma · embudo verificado · salud/profesional, no excluido). ① longevidad 45+: no (máx. 40 d en
DE, 23 d en IT) · ② 50+ en cohorte: no (22) · ③ duplicado 10+: no (×5) · ④ hueco de arbitraje: **sí (RO)**.
**1/4** en la escala estricta de la skill; **pasa la vara del repo** (≥10 de un solo page_id) con margen y
lo respaldan dos operadores independientes en 6 idiomas. Veredicto: **ENTRAR en RO** (luego FR), modelando
desde IT.

## Cobertura

- Conteos por `page_ids`+`countries`: Digital Books RO · Studio Facile US/IT/FR+DE+RO/RO/DE · Studio Facile IT
  (1232011766670582) · Mapas Visuais BR · Marco Rinaldi IT · Impulso Digital IT/DE/RO(ALL)/FR(ALL)/resto.
- Keywords: `Studio Facile` IT · `ventilazione meccanica` IT · `ventilație mecanică` RO · `Beatmung` DE ·
  `terapie intensivă` RO · `ventilation mécanique` FR.
- Navegador: Ads Library web (Digital Books RO, Studio Facile US, Impulso IT) · studiofacilebook.com ·
  cna.studiofacilebook.com · impulsodigital.live/ebookventimec (+ link de checkout).
- Trampa nueva: `ventilazione meccanica` en IT trae VMC de casas (ventilación de edificios); usar
  `ventilatore polmonare`, `PEEP`, `terapia intensiva`. Landings de Impulso cargan el contenido en un iframe:
  `get_page_text` devuelve vacío, leer `iframe.contentDocument`.
