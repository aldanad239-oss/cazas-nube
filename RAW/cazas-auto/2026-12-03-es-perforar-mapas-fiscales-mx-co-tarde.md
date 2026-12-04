# Caza automática — ES · perforar · mapas-fiscales-mx-co — 2026-12-03 (tarde)

## Shortlist
Ninguna tarjeta nueva. La única página que pasa la vara es la del mismo molde que ya tiene tarjeta (Academia Contable, 12-01).

- **Mapa Fiscal** (page_id 1387458961125724) MX: 40 activos, **15 de 7+ días** (3 de 11,9 d, 6 de 9,9 d, 6 de 9,0 d), lotes en ≥6 fechas y el último del 12-01. Creativo «Más de 100 páginas del DOF… o un mapa», «Mapa Fiscal 2027 en tu celular», «47 páginas y 7 bonos sobre 2027», RESICO 2027, IVA 16 %/7 %. Solo MX (CO/AR/PE/CL/BO/EC/GT/ES = 0). Mismo creativo que Academia Contable y «Reforma tributaria»: es la misma oferta con tres fanpages hermanas. Va como señal, no como tarjeta, porque la oferta ya tiene tarjeta pendiente.
- **Academia Contable** (1118542624667712), re-medida con `mapa`: la API devuelve 50 de 77; en esos 50 hay 9 de 7+ días (piso; el 12-01 se midió ≥15/111). El lote «La reforma 2027 / Los impuestos de 2027, en mapas» (creado 11-27) cumple 7 días mañana. Lotes nuevos creados 11-30 y 12-01 («Mapa Fácil del RESICO», «Guía visual de Derecho Administrativo», «Independiente: la renta 2027 en mapas»).
- **Reforma tributaria** (1394329377105320), hermana: 45+ ads, casi todos creados el 12-01 (~2 d), cohorte 0; anuncios «Miré este cálculo de Ganancias» (AR) y «Normas eternas… o un mapa». Re-medir ~12-09.
- **Aprende con Guias Profesionales** (1380966491766673) MX: estimado 1.081 ads; catálogo multi-nicho de fichas (ECG, ISR, RESICO, solar, redes de gas, lubricación industrial, macramé, velas, recetas, punto de cruz) → casi todo cae en nichos excluidos (oficios, manualidades, recetarios). Rama fiscal: 5 ads con `CFDI`/`RESICO` (4 de 7+, el más viejo ~49 d) y 5 con `declaración de renta` (0 de 7+): no llega a 10. Marca como ruido de nichos excluidos.

## Veredicto provisorio
Observar. Par fuente → destino: mapas fiscales por país (calendario fiscal, régimen de autónomos) MX → IT/FR/DE/RO; el molde ya está cubierto por la tarjeta de Academia Contable. Nada para DESCARTAR.

## Cobertura
| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| RESICO guía | bloque ES (9) | 163 | — | Academia Contable, Reforma tributaria (hermanas); cesarramirezrdz, Tucasofiscalmx (despachos/servicios) |
| mapas impuestos | bloque ES (9) | 145 | — | mismo grupo + Cuadra 2027 (EUR, 7 ads de hoy), H2 Media (VND, ruido) |
| declaración anual plantilla | bloque ES (9) | 20 | — | JJGACADEMY (EC, software ATS, servicio/app), Mi Agenda Contable MX (1), Educa Store PE (1) |
| reforma fiscal 2027 mapas | bloque ES (9) | 145 | — | mismo grupo |
| monotributo guía | bloque ES (9) | 25 | — | estudios contables y gestorías (servicios), MX Contabilidad Digital (1 ad «E-book Monotributo 2026»), Alderwell (1) |
| autónomos modelos trimestrales | bloque ES (9) | 1 | — | asesoría ES (servicio) |
| IVA declaración guía pdf | bloque ES (9) | 11 | — | Reforma tributaria, Aprende con Guias Profesionales, Mapa Fiscal (1) |
| `mapa` + page_id Academia Contable | bloque ES (9) | 77 | — | 9 de 7+ en los 50 devueltos |
| page_id Aprende con Guias (sin término / `CFDI` / `RESICO`) | bloque ES (9) | 1.081 / 5 / 5 | — | catálogo multi-nicho |
| page_id Mapa Fiscal | bloque ES (9) / sin MX | 40 / 0 | — | 15 de 7+ (solo MX) |
| page_id Reforma tributaria + `ganancias` | bloque ES (9) | 5 | — | ráfaga del 12-01 |
| declaración de renta guía visual | bloque ES (9) | 5 | — | Aprende con Guias (ISR) |
| SUNAT guía pdf | bloque ES (9) | 16 | — | Digital bliblioteca PE (5 ads «GUÍA COMPLETA», sin dato de oferta), Informática Contable, ApiFacturacion (servicios) |
| propiedad horizontal ebook | bloque ES (9) | — | 9 | Claudia Zuluaga (CO, revisora fiscal PH: servicio, ads de abril) |

Trampas nuevas: `monotributo guía` y `declaración anual plantilla` solo traen gestorías y estudios contables (servicios); `RESICO guía` queda dominado por la red Academia Contable / Reforma tributaria / Mapa Fiscal. Los términos `CFDI`/`RESICO` + page_id sirven para aislar el SKU fiscal de una página multi-nicho (Aprende con Guias Profesionales).
Nodos nuevos propuestos para la cola: ninguno (Mapa Fiscal y Reforma tributaria quedan como hermanas en `mapas-fiscales-mx-co`).

## Lo que no se pudo verificar
Snapshots y landing (la API no trae URL); si las tres fanpages son el mismo operador (mismo creativo, mismas fechas de lotes: casi seguro); si «Reforma tributaria» corre en AR por «Ganancias» (el creativo lo sugiere, el filtro por país no lo confirmó).
