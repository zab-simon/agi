# AGI Labs — Data Dictionary

Structured data for the dynamic investor deck, for reuse by any future model/tool.

## /data/team/
- `core.json` — core team members: name, role, wins (career facts), link, photo.
- `advisory.json` — advisory board members, same shape.
- `clients.json` — clients/engagements: name, preNDA, engagement stage, status, value_c.

## /data/objectives/
- `objectives_vector_space.json` — founder's success criteria I–VI (speed, term sheet, control, monopoly target, investor-as-champion, structure/timing). Verbatim-preserved; do not reword.

## /data/market/
- `market.json` — market sizing (tam_v/sam_v/som_v), target segment, monopoly target %;
  `ask` (round_i, valuation_v, equity, instrument, votes/board control, valuation scenarios);
  `fundDistribution` (reserves split, deploy breakdown %).

## /data/product/
- `products.json` — product lines (name, oneLiner, status) + `thesis` (AGI 1st / ASI 1st / RSI / Swarm Intelligence spine, claims, proof, numbers, edge vs incumbents).

## /data/schema/
- `deck.schema.json` — full canonical schema (single source of truth); everything above is derived from it. Keep this as the file to edit; regenerate the per-topic files from it.

## Conventions
- Money fields end in `_v` (valuation), `_c` (contract/payment), `_i` (investment) — one-letter suffix per founder's rule.
- `TODO` string marks an unfilled field — never delete, fill in or leave as-is.
- Dates: ISO `YYYY-MM-DD`.
- Source deck (visual/HTML): `index.html` in github.com/zab-simon/agi, same folder tree's sibling repo.
