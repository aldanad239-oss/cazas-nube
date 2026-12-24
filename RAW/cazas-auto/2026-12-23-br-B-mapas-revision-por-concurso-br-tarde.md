# BR 2026-12-23 (tarde, 18:40) · B perforar · mapas-revision-por-concurso-br

Evidencia: API (`ads_library_search`, `countries: ["BR"]`, ACTIVE); snapshot y embudo no verificados desde la nube (la API no trae URL de landing). Longevidad = hoy − `ad_delivery_start_time`. Hoy ≈ epoch 1798072500; corte de 7 d ≈ creación ≤ 1797467700.

## Keywords nativas (4) + 1 término de molde
- `mapas mentais polícia penal` (90 est.): Mapas PCMG, Doutor Mapas, Professor Mineirinho (PC GO/MG/PM BA/PC TO, 1/26 conocido), oxente_concursos, Revisação, DireitoReverso (juego «Memory Master»), Marina Alves; todo ≤ 4 d salvo lo medido abajo.
- `mapas mentais OAB 1ª fase` (111 est.): Ana Luíza Medeiros (~30 ads, todos ≤ 1 d), Vinicius Mota de Jesus (240 mapas, ≤ 1,2 d), Marcos Vinícius (250 mapas, ≤ 2,8 d, USD), Mapas da Jeh, O Concurseiro Aprova («Edital Ilustrado OAB», ≤ 2 d): ráfagas, cohorte 0.
- `mapas mentais tribunal técnico judiciário` (18 est.): cadernodoconcurseiro, Bizupremium, Mapa do Aprovado, Fernando Silva Drw.
- `resumos INSS concurso pdf` (9 est.): Vida em Ordem (≤ 1 d), Max concurso (Kit SEDES-DF, 1 ad desde ago), Concurso Públicos 2 ads.
- `caderno do concurseiro combo` (367 est.; ojo: trae Donna Coisas e Tal, Atividades Lúdicas, Escolar Explicado = fuera de nicho/hobby/padres).

## Conteos por page_id (BR, ACTIVE) — cohorte 7+ / activos
| Página | page_id | Cohorte/activos | Nota |
|---|---|---|---|
| cadernodoconcurseiro | 112002716972022 | **18/22** | 9 ads «COMBO TRT-8: Técnico Judiciário» (creados 12-10, ~8,4 d) + 9 más viejos (1 de ~81 d); 4 ads nuevos «COMBO PCTO – Oficial Investigador» 12-20 (operador vivo); ≥ 8 fechas de creación distintas → TARJETA |
| Sandra Betina | 105989792477225 | **17/21** | «Toque em Saiba Mais» (≥ 11 d) + 4 nuevos «Saiu o edital da Receita Federal / 116 vagas Analista-Tributário / Sem montar resumo do zero»; producto no identificable por API; nombre de persona → señal |
| Mapa do Aprovado | 1188080441064364 | 8/21 | «Por Apenas R$10,00»; 12 ads ≤ 5,7 d; a 2 de la vara |
| Bizupremium | 945475275308215 | 2/2 | «Combo TRT-8 por R$ 34,90» (revendedor del mismo combo) |
| Revisação | 1487800641075735 | 0/8 | ráfaga ≤ 4,9 d (PCPE, PRF, Auditor Receita, PPPE) |
| DireitoReverso | 158465880680804 | 0/≥100 (piso) | juego «Estude enquanto joga / Memory Master», ráfaga ≤ 2,3 d; app/juego, no PDF |
| Doutor Mapas | 1360559580484985 | 0/2 | «Combo Carreiras Policiais» |
| Fernando Silva Drw. | 108507688763846 | 0/5 | «R$10,00», 2,7 d |

## Descartado en el barrido
Vida em Ordem (ráfaga), Max concurso (1 ad), clones OAB (ráfagas ≤ 3 d), DireitoReverso (juego/app), Donna Coisas e Tal / Atividades Lúdicas / Escolar Explicado (hobby/padres/otro nicho).

## Cobertura
4 kw nativas + 1 término de molde, 9 conteos por page_id (ACTIVE). Rama policial/OAB/tribunales mirada: el molde «Combo por edital» de Caderno do Concurseiro es el único con cohorte ≥ 10. No se corrió `ALL` (hay cohorte positiva).
