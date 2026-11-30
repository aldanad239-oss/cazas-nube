# Caza automática — EU · A huella (tarde, sin nodos EU en la cola) — 2026-11-30

Fecha/hora: 2026-11-30 ~17:40 America/Mexico_City. Corte de cohorte 7+ días = creados antes del 2026-11-23 17:40.
Evidencia: solo API (`ads_library_search`); snapshot y embudo NO verificados (facebook.com no resuelve desde la nube; WebFetch falló con ENOTFOUND).

## Shortlist
**1. «La Biblioteca delle Analisi Cliniche» — página «Marco Rinaldi» (page_id 1438754135979298) · IT**
- Cohorte: ≥16 ads de 7+ días, creados 2026-10-31 (≈30 días) y aún activos (todos el mismo lote, hallados por keyword `riassunti schemi pdf`). Página con 189 activos; los 50 que devuelve el conteo por page_id son todos de los últimos 4-5 días (2026-11-26/27): la cohorte real es mayor, 16 es piso.
- Fábrica multi-SKU de «schede illustrate»: «400+ Schede Illustrate di Acquariofilia», «250+ Schede di Riparazione degli Elettrodomestici» (nicho excluido, se ignora), «Prima di cambiare il pezzo, testalo», «La Biblioteca delle Analisi Cliniche». Operador vivo (lanza SKUs nuevos cada pocos días).
- Marca personal: el nombre de página es una persona pero los títulos venden biblioteca/schede, sin cara ni «io» en los títulos → no se descarta; verificar en la PC.
- Debilidad: los 16 ads de 30 días son un solo lote de creación (misma fecha) → la regla «≥3 fechas distintas» se cumple a nivel página, no a nivel SKU.
- Embudo/precio: no verificados desde la nube. Moneda del ad USD (operador hispano/extranjero en IT).

## Señales (sin tarjeta)
- Digital Books (page_id 1460770633775833) · RO: ≥41 ads de 7+ días / 50 activos (piso) creados 11-14 · 11-19 · 11-21 · 11-22 + 10 de hace 4 días; mismo creativo «⭐⭐⭐⭐⭐ (4,9/5,0)» (sin copy visible por API). Producto desconocido (apareció con `ghid pdf`) → no hay gate. En IT 10 ads de 4-5 días (churn). Familia de páginas USD genéricas: Digital Shop (1432996986566831, 3 ads), Biblioteca Profesional (948030185069933, 2 ads, «psihologie într-un singur pachet»), Edu Digital (100629922105479, 1 ad), Impara con Metodo IT (1400512686476300, 5 ads de 4 días). Verificar en la PC qué vende Digital Books en RO.
- La Mappa ASMEL 2026 (1476622288866758) IT: 12 activos, cohorte 3 (11-14/11-18/11-22); hermanas La Mappa Assistente ASL 2027 (1492168480635775) y La Mappa dell'Allegato A («Tutto in 120 mappe», 17,90 € · garantía 30 días; 1459330957257632); Concorsi in Mappe (133896043148377, «250 Mappe del TUEL»). Molde de mapas mentales para concursos públicos, mismo molde que Maestrías Digitales (señal EN). Cohortes < 10 por página.
- Algor Education (105954051336495) IT: 3 ads activos hoy («Sbobine / materiali su misura» = herramienta IA, no infoproducto).
- Accademia Docenti (100363796181451) IT: 1 ad («Mappe e quiz 9,90 € · Pacchetto 24,90 €»), cohorte 0. Libro Digital AG (1316463328227875) IT: 3 ads (slide de Biología/lecciones, moneda CLP).

## Cobertura
| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| ghid pdf | RO | 166 (50 devueltos) | — | Digital Books, Digital Shop, Nova Kits (220 lecții), Fenix Library (audio, musica → ignorado), Sofia Maren (tipare) |
| pachet digital PDF | RO | 8 | — | Biblioteca Profesional, Detective Dossier (descartado, juego parejas), Edu Digital |
| guida pdf | IT | 1743 (50 devueltos) | — | basura: «Ebook gratuito» (Massimiliano Sechi, lead magnet), Metodo Zero (fitness), Missione Inglese (50 missioni 14,90 €, 1 ad) |
| mappe concettuali | IT | 120 | — | Algor, Accademia Docenti, La Mappa ×3, Libro Digital AG, Master Vault |
| riassunti schemi pdf | IT | 23 | — | Marco Rinaldi (16 ads de 30 días), Concorsi in Mappe, Alice Ferrari (contabilità 250 mappe, 2 ads) |
| conteos por page_id | IT/RO | — | — | ASMEL 12, Master Vault IT 27 (todos <6 días, cohorte 0), Digital Books RO 50+/IT 10, Libro Digital AG 3, Digital Shop 3, Marco Rinaldi IT 50+ |
No se corrió `ALL`: hubo resultados en todas las keywords. Barrido superficial (5 keywords nativas: RO 2, IT 3; faltan formatos fuera de «guía/mapas»).

Trampas nuevas: `guida pdf` (IT) devuelve lead magnets «Ebook gratuito» y fitness; `ghid pdf` (RO) trae psicoterapeutas locales, servicios y apps. Páginas con 189 ads: el conteo por page_id devuelve solo los 50 más nuevos; la cohorte vieja aparece solo con keywords angostas del producto.
Nodos nuevos propuestos: `biblioteca-schede-illustrate-it` (Marco Rinaldi), `mapas-concursos-publicos-it`, `paquetes-digital-books-ro`.

## Veredicto provisorio
Marco Rinaldi / Analisi Cliniche: observar / SUBNICHO · fuente IT → destino RO, FR, DE (IT ya tomada por el operador). Digital Books RO: observar hasta saber qué vende.

## Lo que no se pudo verificar
Snapshots, landing y precio de todos; qué vende Digital Books; si «Marco Rinaldi» muestra cara; mix real de la cohorte de Marco Rinaldi (>50 activos).
