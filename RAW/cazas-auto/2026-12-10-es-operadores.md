# Caza automática — ES · C operadores · (sin nodo) — 2026-12-10

Corrida de la mañana, jueves. Evidencia: API (`ads_library_search`); snapshot y embudo no verificados desde la nube. Cohorte 7+ = `ad_creation_time` anterior a 2026-12-03 ~06:40 MX, ads todavía activos. Todos los conteos por `page_ids` + `countries`.

## Shortlist
Ninguna tarjeta nueva. Todo lo que pasa la vara (10+ de 7+ de un solo page_id) ya tiene tarjeta pendiente en la bandeja o es la misma oferta de una tarjeta pendiente.

| Operador | page_id | País | Cohorte 7+ / activos | Cambio vs. última medición |
|---|---|---|---|---|
| Maestro del Temario | 1434001323126723 | ES | 17/26 | ≥22/111 el 12-02 (medición distinta, sin país único); hoy solo ES 17/26 (CO no medido hoy). Tarjeta vigente (12-02). Cohortes a 7·8·9·10·12·14·18·21·25 d. Creativos de hoy «4 plazos de 10 días: uno no es hábil», «¿SUMAR.SI o SUMAR.SI.CONJUNTO?» (Excel/ofimática, bloque del Auxiliar). |
| Mapa Fiscal | 1387458961125724 | MX | ≥16/50 (75 estimados) | 15/40 el 12-03. Misma oferta que Academia Contable (tarjeta 12-01). **SKU nuevo:** «Guía de Causa Raíz: 5 Porqués, Ishikawa y 8D» (calidad industrial) con 10 ads de 12-08, cohorte 0. Ráfaga «Lo que cambia el 1 de enero» (~25 ads de 12-07/09). |
| Academia Contable | 1118542624667712 | MX | ≥16/50 (85 estimados) | ≥15/111 el 12-03. Tarjeta 12-01. SKUs de la misma red: Guía de Causa Raíz (8 ads, 12-05/08, cohorte 0), Contabilidad Gubernamental (5 ads, 7+), Plantilla Mis Finanzas en Orden 2027 (3 de 7+), Mapa Fácil del RESICO (3), Papeles de trabajo de auditoría en Excel, Contabilidad de Clínicas y Hospitales (4, 6,6 d), Guía de Escáner Automotriz (5, hoy). |
| Bibliotecadegestion | 1307491202444261 | AR | 16/42 | ≥18 de 7+ el 12-04 (13/34 el 12-01). Tarjeta 12-01. Creativos nuevos: «Llegá al parcial con todas las cartas» y «Lo que te van a pedir, en un mapa» (ángulo universitario: parciales). |
| Derecho en Mapas | 1356269490904663 | CO | 18/28 | 12/39 el 12-01. Sube a 18 de 7+. Tarjeta 12-01. Mapas por rama: penal, administrativo, CGP, CPACA, laboral, disciplinario. |
| Mapas del Derecho | 1404914672699239 | CO | 18/21 | 17/40 el 12-01. Tarjeta 12-01. Mismas ramas. |
| Red Aplicada | 1456831944173279 | CO+MX | 5/11 | 5/12 el 12-05. Ráfaga nueva de SARLAFT + PTEE (COP) de hoy; sin llegar. |
| Cuentas Claras | 1471543899379249 | ES | 0/15 | 0/11 el 12-05; el más viejo ~5 d; cumple 7 d ~12-12. |
| ECC Digital Solutions | 988699721002950 | ES | 0/33 | 0/36 el 12-04; todos de 12-04 (~6 d); cumplen 7 d ~12-11. «Tácticas Policiales en Mapas +216» (escenarios para policías). |

## Veredicto provisorio
Sin candidatos nuevos. Observar. Par fuente → destino de lo ya carded sin cambios (ES/MX/CO/AR fuente → IT/RO/FR/DE destino, ver tarjetas).

Señal de cierre de ventana: el molde «210 fichas visuales de psicopatología» (tarjeta BR Joneson Paz Psicologia 12-10) ya corre en ES: PsychAtlas (1528155877040015) 3 ads «210 fichas visuales de psicopatología» de ~2 d, y Psyacademy (944317715424068) 4 ads en portugués de ~1 d. Ambos cohorte 0.

## Cobertura
| Consulta | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| page_id Maestro del Temario | ES | 26 (17 de 7+) | — | ver tabla |
| page_id Mapa Fiscal | MX | 75 est., 50 devueltos (≥16 de 7+) | — | piso; SKU Causa Raíz |
| page_id Academia Contable | MX | 85 est., 50 devueltos (≥16 de 7+) | — | piso; multi-SKU |
| page_id Bibliotecadegestion | AR | 42 (16 de 7+) | — | |
| page_id Derecho en Mapas | CO | 28 (18 de 7+) | — | |
| page_id Mapas del Derecho | CO | 21 (18 de 7+) | — | |
| page_id Red Aplicada | CO+MX | 11 (5 de 7+) | — | |
| page_id Cuentas Claras | ES | 15 (0) | — | |
| page_id ECC Digital Solutions | ES | 33 (0) | — | |
| `atlas psicofarmacología` | bloque ES (9) | 22 | — | Atlas Visual de Psicofarmacología (1380801565124948) 10 ads de ~1,9 d, cohorte 0; Dra Elena Neuro (persona «Dra.») ATLAS VISUAL + 9 BONOS ~24 ads de 2-3 d, cohorte 0; PsychAtlas; Psyacademy; IA Programas |
| `atlas visual psicología` | bloque ES (9) | 43 | — | mismos nombres; Maria Rocha (WhatsApp «ENTREGA INSTANTÁNEA»; 4 ads, producto no visible); Mente Académica 1 ad neuroanatomía BRL de ~47 d |
| `kit original LaOfi` | bloque ES (9) | 4 | — | 0 de LaOfi (ya no corre); resultado de belleza coreana y clínica |

Trampas nuevas: `atlas psicofarmacología` y `atlas visual psicología` en ES traen clones de psicopatología BR/ES de hoy y personas; para medir usar `page_ids`.

## Lo que no se pudo verificar
Snapshots y embudos (403 desde la nube). Producto de Maria Rocha (WA, sin precio en el copy); creativos «solo $150» ya anotados antes.
