# Caza local (PC, con navegador) — 2026-11-30 noche · 5 mercados fuente → Rumania

Pedido del dueño: «hagamos una caza por Brasil, por Colombia, por Estados Unidos, por Reino Unido, por Francia. Y
analicemos qué productos puedo modelar con el modelador supremo y mejorar la oferta y ofrecerla en Rumania».
Colombia (hispano) se cazó porque lo pidió el dueño. Vara del repo: gate + cohorte ≥10 ads con 7+ días de un solo
page_id en el país cazado. Corte de cohorte: 2026-11-23 ~21:00 UTC. Siempre `cohorte 7+ / activos`.

## Shortlist para Rumania (pasaron gate + vara)

| # | Página · país fuente | page_id | Cohorte 7+ / activos | Escalonamiento | Producto · precio · embudo | Competencia en RO |
|---|---|---|---|---|---|---|
| 1 | **Atril Estudio** · CO | 1282575998279080 | **≥133 / ~230** (web, 149 cargados) | 7·12·13·16·19·24·26·28·31·32·34·36·39·40 d | «Psicología en Mapas»: 220 fichas visuales DSM-5-TR (248 p.) + 6 bonus, PDF. **US$ 17** pago único (ancla US$ 67), garantía 30 d. Landing directa `psicologia.atrilestudio.com` → checkout | `psihopatologie` = **1 resultado** (cursos Telepsy) → **hueco** |
| 2 | **Impulso Digital** · IT | 1200804286458567 | 22 / 40 | 8·11·16·19·23 d | Manual de ventilación mecánica, 57 p. + 3 bonus, **11 €**, Impultienda (ver informe `2026-11-30-local-ventilacion-mecanica.md`) | solo Studio Facile, 1 ad → **hueco** |
| 3 | **Entraînements de Football** · FR | 1246158188579242 | **34 / 34** | 20·30·35·41·46·90·92·93·98·145 d | «500 séances d'entraînement» PDF imprimible. **US$ 14,90** (escalera 29/39/49,90/99,90). Landing Lovable → **Hotmart** (operador BR) | `antrenamente fotbal`: escuelas, ropa y allenatore.net (plataforma IT, no PDF) → **hueco para PDF** |
| 4 | **Sosseguinho** · BR | 122649551106387 | 35 / 46 | 18·104·167-187·229·267-299 d | «Bebê dormindo bem em 10 dias» mini-curso grabado. **R$ 17** (ancla R$ 197). `sono.sosseguinho.com.br` → **Hotmart** | `somnul bebelușului`: **Terapeuta Ale Gabayet** (operador latino, USD) testeando 4 ads de ~1-7 d + Somnorila HUB (lead magnet) → ventana abierta pero **se está cerrando** |

Todas: página fantasma / de producto, sin gurú a cámara, front-end que se sostiene solo.

## Validan la vara pero con reparo

- **Carla Figurinhas** · BR · 973418882530327 — **≥43 / 56**, 11 a 110 d escalonado. Pack de +15.000 stickers para
  Stories, **R$ 5,99-14,99**, `figurinhaspro.online` → Wiapy. Reparo: roza el nicho excluido
  *community-manager-y-social-media* y el ticket es muy bajo para RO. **Decide el dueño.**
- **ElloCursos Psicologia** · BR · 100707588155691 — **≥42 / 169** (el más viejo visto a 171 d). Kit de +120
  documentos para psicólogos. Reparo: atado a las resoluciones del CFP brasileño; en RO habría que rehacerlo para el
  Colegiul Psihologilor. Observar.

## Por debajo de la vara (testers)

- **Espacio para Crecer** · FR · 1123168470875944 — ~10 / 42, máx. 10 d. «Urgences Sans Hésiter», guía PDF para
  médicos de urgencias, Impultienda. Mismo molde que Impulso (operador hispano → Europa). Re-cazar en 2 semanas.
- **APH Profissional** · BR · 1148441765021814 — 7 / 7 (18-172 d). Apostilas de primeros auxilios. Chico.
- **Mental Pro Cr** (991907243995878, 8 activos) y **Psicologia en Mapas** (1361687783703062): clones de Atril.

## Lectura de molde

El patrón que se repite en 4 mercados: **material visual de estudio para profesionales y estudiantes de salud**
(fichas de una página, tablas, casos clínicos), PDF a 11-19 €, página fantasma, operadores hispanos o brasileños
exportando a idiomas no hispanos (Studio Facile, Impulso Digital, Atril Estudio, Espacio para Crecer). En RO
todavía no hay casi nadie.

## Cobertura

- BR (sesión anterior): `"acesso imediato"`, `ebook`, `"guia prático"`, `"material digital"`, `"pdf"`, `"planilha"`,
  `"pagamento único"` + conteos por page_id (Sosseguinho, Carla, ElloCursos, APH).
- CO: `"acceso inmediato"`, `"pago único"` + web de Atril Estudio + búsqueda `fichas visuales DSM-5-TR`.
- US: `"instant access" pdf`; GB: `"instant download"` — **mercados difusos**, ningún page_id llegó a 5 en el
  barrido; no salió candidato. Queda pendiente un barrido más fino (la rutina EN los cubre).
- FR: `"accès immédiat"`, `"guide pdf"` + conteos (Entraînements de Football, Espacio para Crecer).
- RO: `antrenamente fotbal`, `psihopatologie`, `somnul bebelușului`.
- Embudos abiertos con navegador: psicologia.atrilestudio.com · entrainementsdefootball.trainingfootball.online ·
  sono.sosseguinho.com.br · figurinhaspro.online.
- Trampa: `page_ids` con el id numérico del slug de la web (6157…) devuelve 0; sacar el page_id real con
  `search_terms` = frase del creativo.
