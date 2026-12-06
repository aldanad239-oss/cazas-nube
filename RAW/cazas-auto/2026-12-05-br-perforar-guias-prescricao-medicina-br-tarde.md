# BR · B perforar · guias-prescricao-medicina-br · 2026-12-05 tarde

Evidencia: API (`ads_library_search`, countries BR); snapshot y embudo no verificados desde la nube (la API no trae URL de landing). Cohorte = ads con `ad_delivery_start_time` de 7+ días y activos.

## Shortlist
| Página (page_id) | Oferta | Cohorte 7+/activos | Veredicto |
|---|---|---|---|
| Isabelly Martins (904757272722592) | «Guia de prescrições para estudantes de medicina», «Plantão sem travar», «O que mais cai no SUS-SP / SES-DF» | 0/10 (el más viejo ~5,5 d; ALL = 10, mismo conteo) | no llega; re-medir ~12-09 (cumplen 7 d el 12-07/08). Página = nombre de persona: juzgar marca personal en la PC |
| Farmácia Mapeada (105693778467803) | «Guia Prático da Dispensação de Controlados · 2ª edição 2026», «Portaria 344 inteira esquematizada», mapas EBSERH (farmacia) | ≥31/50 devueltos (165 activos; con `guia` 97 activos, ≥40/50 de 7+) · el más viejo ~136 d · creados hasta hace ~3 d | pasa la vara, pero **molde en `descartados.md`** («Le Corps en Circuits, molde Farmácia Mapeada», FR 🔴): no va como tarjeta; señal |
| Lucas Bacca Enfermeiro (296098396917443) | «Descomplicando medicamentos e diluições», «Acesso Venoso Descomplicado», «Anotação e Evolução Descomplicada», «Matrículas abertas» | ≥30/50 devueltos (132 activos; piso) · más viejo ~20 d · ≥5 fechas, ads de hoy | pasa volumen, **marca personal** (nombre de persona + profesión como página; «Matrículas abertas» = curso) → no tarjeta; señal |
| Med Ilustrada (1498821439971400) | «Resumos Ilustrados», 12x R$ 6,93 | 0/7 (más viejo ~2,5 d) | re-medir ~12-12 |
| Flavia tipo 1 (304623469403651) | «Resumos para Residência Médica» | 0/10 (≤2 d) | re-medir ~12-12; nombre de persona |
| Sofia Bellini (1281725115035239) | mapas mentais farmacologia (⭐4,7/5, USD) | 1/16 | no llega; persona |
| Exames na Prática (1335892152944614) | «Revise os 150 remédios que mais saem no balcão» (mapas, USD) | 0/6 (≤2 d) | clon del molde Farmácia Mapeada; re-medir ~12-12 |
| Isabela Fontana (1064362960097158) | «+250 Materiais de Análises Clínicas» | 5/5 (~15 d), solo 5 ads | no llega a 10 |
| Dra. Larissa Rangel (1447707528433402) | «143 condutas com receita pronta» | 1/2 | no llega; médica con nombre propio |
| Enfermagem em Foco (1330037696859354) | «200+ Mapas Mentais para Concursos de Enfermagem» | 0/2 (ads de hoy) | re-medir ~12-12 |

## Veredicto provisorio
Ninguna tarjeta. La única página que pasa vara sin ser persona (Farmácia Mapeada) corre un molde ya descartado por el dueño en FR; destino IT/RO/DE no está cubierto por esa fila, pero la regla de NUBE/br.md dice que los moldes de `descartados.md` no vuelven como tarjeta. Queda como señal para que el dueño decida si quiere reabrir el molde para otro destino (la Portaria 344 es normativa solo brasileña).

## Cobertura
Keywords (BR, ACTIVE): `prescrições medicina` (180), `plantão médico guia` (68), `residência médica resumos` (56), `ECG guia rápido pdf` (0), `farmacologia mapas mentais` (184), `exames laboratoriais interpretação guia` (17), `protocolos pronto-socorro condutas` (11) = 7 kw nativas. Conteos por page_id: Isabelly Martins (ALL), Med Ilustrada, Lucas Bacca, Farmácia Mapeada (+ `guia`), Larissa Rangel, Flavia tipo 1, Sofia Bellini, Mapas Mentais/Anatomia (1319177867952647, 4 ads), Exames na Prática, Isabela Fontana = 12 conteos. Subnivel mirado: prescripción/plantón, residencia, farmacología, laboratorio, urgencias. `ECG` dio 0 (con ACTIVE; no repetido con ALL: ECG ya figura como clon pendiente).

## Lo que no se pudo verificar
Entregable (PDF vs plataforma), precio y checkout de todas las páginas; marca personal de Isabelly Martins y Flavia tipo 1. Cohorte de Farmácia Mapeada y Lucas Bacca es un piso (límite 50 de la API).
