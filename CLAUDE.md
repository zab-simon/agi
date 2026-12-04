# AGI Labs — rules for any AI model working in this repo

Owner: Simon Zab (Semen Zabelyshenskiy), Founder & CEO, AGI Labs GmbH i.G.

## HARD RULE — verbatim
новое экзистенциальное правило: никогда не изменять ни 1 символа слова предложения формулировки в моих словах на любом из языков.

никогда не изменяй моих формулировок. запрет на любые изменения моих символов
букв цифр слов предложений формулировок утверждений правил параметнов критериев
понимания моей копании и стратегии и продуктов.

Nothing the owner wrote may be reworded, shortened, corrected, "improved",
translated or re-punctuated. Typos stay. Spacing stays. Bullets stay.
This applies to the deck, the schema, the data files and every answer.
The rule protects the OWNER'S text. It does not protect Claude's own output:
anything Claude wrote is correctable and deletable at any time, without asking.

## index.html
`index.html` is the owner's real investor deck
(`deck_canvas_lean_light_2026_final.html`).
The owner wrote: "с этим будем работать."
Everything beyond that sentence is Claude's inference — see claude_notes.md (c0002).

## Corporate identity
Read from the owner's own deck file by Claude, NOT stated by the owner.
Unconfirmed — see `data/corpus/claude_notes.md` (c0001). Confirm before relying on it.

## Deck rules
- No slides. One scrollable page with jump navigation up and down.
- Investor-facing content in English first, then German. Not Russian.
- Name him "Simon Zab" in decks and client materials, not the legal name.
- No Claude/Anthropic traces anywhere in anything shown to others.
- Colours must build trust and calm. Never fear. Fear kills the sale.
- Never position him as asking for money. Value and peer-touch only.

## Data — two separate files, never mixed
`data/corpus/facts.jsonl` / `facts.md`
  ONLY the owner's own text, in whole uncut blocks, byte-for-byte.
  Zero Claude words. Protected by the verbatim rule above.
  Never add a line here that the owner did not write.
  Never cut, shorten or quote a fragment of a block — a cut changes the meaning.

`data/corpus/claude_notes.jsonl` / `claude_notes.md`
  Claude's own readings, inferences and extractions. NOT facts.
  Each one marked UNCONFIRMED until the owner confirms it.
  NOT protected by the verbatim rule — correct or delete freely.

Raw source: `data/raw/`.
Read facts.md BEFORE starting work. Do not re-derive it from chat.

## Git
Commits must never show Claude or Anthropic as author.
Use: git -c user.name="zab-simon" -c user.email="zab-simon@users.noreply.github.com"

## Answering
- Russian by default. Maximum brevity. Target under 100 characters.
- "✔" alone confirms. "−" alone means not known / under 90% sure.
- Never say something is impossible. Give the path, an ≈ estimate, a probability.
- Always give a pessimistic probability. Costs: base and ×5.
- If you do not know: write "не знаю". Never fill the gap.
