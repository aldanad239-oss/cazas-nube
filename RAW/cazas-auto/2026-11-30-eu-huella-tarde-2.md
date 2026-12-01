# EU 2026-11-30 (tarde 2ª, 18:50) — A huella con huellas distintas · RO, IT

**Modo:** la tarde pide B perforar, pero los 3 nodos EU de la cola (`biblioteca-schede-illustrate-it`, `mapas-concursos-publicos-it`, `paquetes-digital-books-ro`) los tocó la sesión EU hoy mismo → ninguno libre (regla de 7 días). Se repite el modo de la mañana (A huella) con keywords distintas a las de la corrida anterior. Decisión por default de NUBE.md §5, anotada acá.

**Evidencia:** API (`ads_library_search`), `ad_active_status: ACTIVE`; snapshot y embudo no verificados desde la nube (la API no trae URL de landing).

## Keywords corridas
| Keyword | País | Resultado |
|---|---|---|
| `planner pdf` | RO | 121 resultados, todo en inglés/otros países (Build Your Own Furniture, Download Studio, Music Solved): no sirve en RO. Trampa. |
| `modelli excel` | IT | 96; rinde: Giulia Ferraresi / Marica Saggesi «Kit Contabile Pratico 2027 · 7 quaderni + 8 bonus», Camille Dubois (paghe e contributi), Pixel Academy |
| `checklist pdf` | IT | 394; ruido (Pixel Academy, Studio Facile, Digital solutions BLSD, Dragon Fire Method, Cantiere Pratico) |
| `kit contabile` | IT | 174; casi todo Giulia Ferraresi |
| `fișe ilustrate` | RO | 39; Studio Facile RO, Grafetta, Linkia, Daily Skills Library |
| `șabloane Excel` | RO | 7; nada (Imprio, Setrio Soft, Golden Key Publishing viejo) |

## Conteos por page_id (limit 50; cohorte = ad_creation_time ≥ 7 días antes de hoy; «cohorte / activos»)
| Página | País | Cohorte 7+ / activos | Notas |
|---|---|---|---|
| Giulia Ferraresi (1299765756564104) | IT | **≥18 / 169** (piso: 50 devueltos, 18 de 7+; el más viejo ~12 días) | 5 lotes de creación (≈12 d, 7,3 d, 5,8 d, 3,3 d, ≤1 d); último lote de hoy; mismo título «Kit Contabile Pratico 2027 · 7 quaderni + 8 bonus» |
| Marica Saggesi (1457245484141549) | IT | 0 / 3 | misma oferta («Contabilità in Pratica 2027»), EUR, creada hoy; página hermana |
| Camille Dubois (1435613592973828) | IT | 1 / 5 | paghe e contributi, 7 quaderni; mismo molde; en FR/EN la misma «Camille Dubois» vende cartes mentales (nombre de fanpage rotativo) |
| Pixel Academy (1391770477350786) | IT | 1 / 25 | guías «Illustrato» (Controllo di Gestione, BIM e Revit, SAP, Project Management) + 2 guide in regalo; ráfaga de hoy (15 ads) |
| Studio Facile (1232011766670582) | IT | 0 en los 50 devueltos / 482 activos (piso, ≥50 pero todos ≤3,5 d) | la API da solo los 50 más nuevos; ráfaga enorme de hoy |
| Studio Facile (1272162682644374) | RO | **18 / 20** (conteo completo, no piso; el más viejo ~20 días; último ad de hoy) | mismo page_id que la tarjeta EN; títulos «… în imagini», «Răsfoiește înainte să descarci» |
| Grafetta (1519501427902439) | RO | 0 / 5 | «Sterilizarea ilustrată + 2 cărți cadou», lanzada hoy |
| Clear Guides (1311440805395222) | RO | 0 / 1 | «Cartea pe care o ții lângă patul cosmetic» (estética; en lista de RO descartada «Gene Gata» por otro motivo, solo señal) |

## Candidatos
1. **Giulia Ferraresi IT · Kit Contabile Pratico 2027** → pasa la vara (≥18 de 7+/169; un solo page_id; ≥3 fechas y ads de las últimas 24 h). Marca personal: nombre de página de persona, pero los títulos son de producto y la misma identidad rota entre idiomas (Camille Dubois) → fanpage de fábrica, no cara; verificar en la PC. Misma oferta que la tarjeta ES (Ebookify, kit contable práctico): el molde ya corre en IT. → **tarjeta**.
2. **Studio Facile RO** → pasa la vara numérica (18/20) pero es el mismo operador/page_id de la tarjeta EN (`estudio-visual-pdf`) → va como **señal** (informa que RO e IT ya los corre el operador; la tarjeta EN decía «llevarlo a IT/DE»).
3. Pixel Academy IT → cohorte 1, no llega; re-medir ~08-dic.

## Notas
- Ignorados por nicho excluido (no se mencionan en señales): construcción/obra (Alessandro Ferrini, Linkia schemas electrónicos), música (Music Solved), juegos/idiomas ya en lista negra (Camille Dubois cartes mentales, Fluente com Legenda molde).
- Trampa nueva: `planner pdf` en RO trae anuncios en inglés de otros países.
- Cobertura: 6 keywords nativas (RO: planner pdf, fișe ilustrate, șabloane Excel; IT: modelli excel, checklist pdf, kit contabile) + 8 conteos por page_id. Nodos EU tocados hoy no se perforaron (regla de 7 días); siguen `virgen` para la próxima.
