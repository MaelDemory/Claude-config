---
name: human-writing
description: Writes or proofreads French prose so it does not read as LLM-generated, using a pattern catalogue, a signal-word scan and review passes repeated until clean. Use when drafting or reviewing reports, specs (cahier des charges), notes, emails or any text that must sound written by the user.
when_to_use: "Exemples : « que ça ne fasse pas IA », « reprends mon style », « relis ce texte et enlève les patterns LLM », « rédige le rapport / le cahier des charges », « make it sound human »."
---
# Human Writing

Produce text in the user's voice, then hunt LLM patterns in passes until a full pass finds nothing. The catalogue is in `references/patterns.md`: read it before the first draft.

## 1. Voice profile (before writing)

- Ask for, or locate, 1 to 3 texts the user wrote **without** AI help. A text that says it was reformulated by an AI is not a voice sample: use it as a pattern example instead.
- Note the user's connectors, verbs and turns of phrase, plus the median sentence length. When two samples exist (with and without AI), compare word frequencies per 1 000 words to see which markers the AI removed and which it added.
- Without samples, use the default profile at the end of `references/patterns.md` and say so.

## 2. Drafting rules

- Facts first: names, numbers, dates, examples taken from the sources. Never invent a figure, a standard, a study or a name; mark a real gap as `[À COMPLÉTER : …]` and list it in the report.
- Simple verbs (être, avoir, faire, gérer, permettre, servir à) instead of noble verbs; few adjectives; no emphasis.
- Vary sentence length (median 15 to 22 words, some short ones). No em dash « — », French quotes « », French dates (« 7 décembre 2026 ») and spaces (« 10 h 25 », « 1 000 »).
- Requirements are measurable: each one has a criterion and a level.
- Keep the user's markers in moderation; never copy their typos.

## 3. Review passes (loop until clean)

Run the passes in order, fix what they find, then run them all again. Stop only when a complete round finds nothing new.

1. **Signal words** — run on the file, or on the PDF text extracted with a tool:
   ```bash
   grep -n -o -i -E "s'inscri|s'articul|se décline|constitu|résid|s'appui|mobilis|garanti|fiabilis|renforc|pérenn|l'ensemble|l'intégralité|l'essentiel|véritable|essentiel|crucial|primordial|structurant|stratégique|précieu|pleinement|précisément|particulièrement|désormais|sensible|au cœur|au fil|au-delà|à l'échelle|de bout en bout|à part entière|pilier|levier|dynamique|écosystème|socle|vecteur|plus-value|valeur ajoutée|synergie|enjeu|c'est dans|c'est pourquoi|c'est pour cette|c'est précisément|pas une simple|non seulement|tant sur|aussi bien|que ce soit|sur le plan|à l'instar|à la faveur|dévolu|d'autant|signe d|triple|double|nettement|tout en|quant à|enfin|—|JJ/MM|TODO" <file>
   ```
   A hit is a passage to reread, not an automatic fault: a technical term (« moteur d'optimisation ») stays. Density matters more than one occurrence.
2. **Syntax and structure** — reread against sections B and C of the catalogue (cleft sentences, negation-correction, tricolons, evaluative tails, paragraph-closing morals, meta-discourse, identical paragraph shapes).
3. **Content** — section D and F: every figure traced to a source, no vague quantifier, no forgotten placeholder, requirements measurable, out-of-scope stated.
4. **Typography** — section E, including text inside images or slides you produced.
5. **Words you added** — compare with the sources: any word, value or claim that appears in no source is removed or flagged.

## Required output template

```markdown
## Texte produit
- <file path or "inline">

## Passes de relecture
| Passe | Ce qui a été trouvé | Correction |
|---|---|---|
| 1 | <patterns / « rien »> | <fix> |
| … | … | … |
| <n> | rien | arrêt |

## Points à valider
- <[À COMPLÉTER] restants, hypothèses, chiffres non sourcés>
```
