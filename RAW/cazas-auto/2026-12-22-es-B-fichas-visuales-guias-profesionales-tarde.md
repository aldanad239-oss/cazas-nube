# ES · B perforar · fichas-visuales-guias-profesionales · 2026-12-22 tarde

Corrida de la nube (sin navegador; evidencia por API). `countries` = MX, CO, AR, PE, CL, BO, EC, GT, ES. «Hoy» = 1797986493 (unix). Cohorte 7+ = `ad_creation_time` < 1797381693.

## Hallazgo principal: la «cohorte 0» de la red Aprendia (12-05/12-10) era un artefacto del tope de 50
Con `page_ids` solo, la API devuelve los 50 ads más recientes (todos ≤1,5 d, ráfaga): parece cohorte 0. Con `search_terms: "FICHAS PARA EXPLORAR"` + `page_ids` la rebanada baja de 237-343 activos a 5-31 y aparecen los ads viejos (hasta 61 d), todos activos:

| Página (page_id) | Activos est. | «FICHAS PARA EXPLORAR» devueltos | De 7+ días | Más viejo |
|---|---|---|---|---|
| Aprende Más con Aprendia (1390929764102651) | 343 | 31 | **28/31** | 49 d |
| Guías Paso a Paso Aprendia/Aprendiae (1381808071689792) | 284 | 15 | **15/15** | 55 d |
| Guías Técnicas Aprendia (1329947873543136) | 263 | 17 | **15/17** | 48 d |
| Aprende Profesional (1446593095195719) | 237 | 10 | **10/10** | 58 d |
| Aprendia: Guías Oficiales (1453826204471738) | 284 | 9 | 9/9 (a 1 de la vara) | 56 d |
| Aprende Rapido (1387824311079412) | 296 | 5 | 5/5 | 61 d |
| Guias visuales - Aprendia (1310990752096459) | 238 | 0 | 0 con el término | — |

Todo en MXN, MX. Sin cara de persona. Mismo molde en todas: «54 FICHAS PARA EXPLORAR <tema>» + «<tema> EN UNA GUÍA VISUAL / PASO A PASO». Multitema: lab clínico (espermatograma, histotecnología, citometría, inmunohematología, parasitología), odontología (patología oral, implantología, cefalometría, CBCT, radiología dental), ecografía renal/pulmonar, fisioterapia (vendaje neuromuscular, neurorrehabilitación ACV, linfedema), geofísica, análisis de fallas, obra civil/buceo comercial/ferrocarril/radiocomunicación. Mezcla con excluidos (guitarra/acordes = música; relojería = relojes; traumatología veterinaria = veterinaria en lista negra): no se tocan.
Precio y landing: no verificados (la API no trae URL de destino).

## Barridos de keywords (ACTIVE)
- fichas odontología pdf (48): red Aprendia (Aprende Más, Guías Técnicas, Aprende Rapido, Guías Oficiales: patología oral, implantología, cefalometría, radiología dental); Los Apuntes del Maestro / Manual del Maestro PEN (docentes, hobby-profesión, no medido); Paula Navarro AR («mirá las hojas por dentro», persona, 5 ads visibles, el más viejo ~21 d, no medido); Igor Medeiros / Camille Laurent = BRL/PT fuera de mercado.
- fichas veterinaria pdf (93): FemBooks (1428908536975654) auxiliar veterinaria / ATV / osteopatía canina / fisioterapia canina, **≥44/50 de 7+ (56 activos con `veterinaria`)**, USD, lotes 12-09, 12-13, 12-15, 12-17-19. **Veterinaria está en la lista negra del dueño (descartados.md: Manual Veterinario, Vademécum Perros y Gatos, Véto en 1 Page) y FemBooks ya tiene tarjeta (oposiciones 12-16): solo señal.**
- fichas laboratorio clínico (28): Cuaderno del Laboratorio Clínico (1404666476070959) USD, 4 ads de ≤1,1 d (tubos, toma de muestras) → cohorte 0; red Aprendia (lab); Salud simplificada (1234070333113136) «Ojo Clínico Nutri +100 págs PDF» 1 ad en BRL.
- fichas fisioterapia pdf (149): Dra Andrea Barrientos (983560541510412) USD, ~134 activos, «Chatea con nosotros» (WA) + «Atlas del TUM y Paramédico / Atlas de la Doula y Psicoprofilaxis / Atlas del Paramédico»: todos creados ≤2 d (0/50), nombre de persona, embudo WA sin oferta visible; FisioAtlas (1415853771621211) EUR 1 ad; Fichas de Fisioterapia (1413229658549657) BRL 2 ads (PT); Tu guia digital (441727649034049) COP 3 ads WA de ≤1 d.
- Conteos page_id: Dra Andrea Barrientos 0/50; Cuaderno Lab Clínico 0/4; Aprende Más/Rapido/Profesional/Guías Paso a Paso/Técnicas/Oficiales/Visuales con y sin término (tabla).

## Decisión de tarjeta
1 tarjeta: la rama salud/técnica de la red Aprendia con cohorte medida por término (3 páginas ≥10 por separado, una a 1 de la vara; la tarjeta del 12-05 solo tenía Aprende Más). Embudo no verificado.
Trampa nueva: **cuando `page_ids` solo devuelve ads todos ≤2 d de una página con >200 activos, medir con un `search_terms` del título del molde antes de declarar cohorte 0.**
