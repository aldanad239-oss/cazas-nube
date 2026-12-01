# ES 2026-11-30 (tarde 2ª) — modo C operadores con huellas distintas (sin nodo ES libre: los dos virgen se tocaron hoy)

Países: MX CO AR PE CL BO EC GT ES · `ACTIVE` · cohorte = creado hace 7+ días (≤ 1795477200 epoch) y activo. Evidencia: API; snapshot y embudo no verificados desde la nube (los ads no traen URL).

## Tarjeta
**Ebookify (530640753468877)** — «Kit Contable Práctico»: 70 casos de contabilidad por país (México, Guatemala) en PDF + Excel, más calculadoras de IVA/aguinaldo y calendario fiscal SAT 2027; cobro «por transferencia». Cohorte 28 / 38 activos (un page_id, API no truncó: 38 < 50). Creados en ≥ 6 fechas distintas (24-nov a 30-nov), el más viejo ~24 días; 10 ads con 7+ días solo en MX. Sin cara ni nombre de persona (marca de producto). Variantes por país (México, Guatemala, Declaraguate, aguinaldo) = operador que replica el molde país a país.
Segundo operador, misma oferta: **Formación Práctica (1314377845092137)**, «Kit Contable Definitivo – Colección Completa», «Combo Contable», «7 cuadernillos de impuestos 2026», «333 ejercicios con solución», Argentina (Monotributo, Ganancias, Ley 27.802). Cohorte ≥ 30 (piso) / 108 activos. Ojo: un ad habla de «Combo Contable anillado» → posible versión física; verificar en la PC.

## Conteos por page_id
| Anunciante | page_id | Cohorte/activos | Lectura |
|---|---|---|---|
| Ebookify | 530640753468877 | 28 / 38 | pasa la vara |
| Formación Práctica | 1314377845092137 | ≥30 / 108 (piso) | pasa; riesgo de producto físico anillado |
| Doctor PDF | 114914206902993 | 3 / 16 | fichas visuales de enfermería, MXN; no llega |
| Valentina Ríos | 1245937505280284 | ya medida (persona) | — |
| Fármacos a Mano | 1501857749674865 | 0 / 5 | EUR, ráfaga de hoy |

## Cobertura
| Keyword | País | ACTIVE | Qué trajo |
|---|---|---|---|
| apuntes enfermería pdf | bloque ES | 61 | Doctor PDF, Valentina Ríos, Fármacos a Mano, Megapack Digital |
| plantillas contabilidad excel | bloque ES | 65 | Ebookify, Excel Listo, Emprende con Control, Todo Digital; muchos cursos/academias |
| kit contable práctico | bloque ES | 78 | Ebookify, Formación Práctica, Modopro (PE), Contabilidad Fácil Colombia (WA) |
+ conteos por page_id: Doctor PDF, Ebookify (todos y solo MX), Formación Práctica.

Veredicto provisorio: **ENTRAR → RO / IT / FR / DE** (par fuente ES → destino): kit de casos prácticos + plantillas Excel de contabilidad y obligaciones fiscales locales, adaptado a la normativa de cada país. Antes verificar en la PC embudo, precio y si Formación Práctica es físico.
Trampas nuevas: `plantillas contabilidad excel` devuelve academias y cursos en vivo; `kit contable práctico` rinde.
Nodo nuevo propuesto: `kits-contables-pdf-excel` (ES, superficial).

## Lo que no se pudo verificar
Landing y precio (la API no trae URL), snapshots, «anillado» de Formación Práctica.
