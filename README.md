# meobtis-en

English translations of Buddhist Sanskrit texts, shown on [MEOBTIS](https://meobtis.github.io/translations/). The site
reads the Markdown from this repository.

## Layout

- `en/` — the English translations.
- `interlinear/` — the Sanskrit with grammatical analysis, word-by-word gloss and translation. A file has the same name
  as its translation in `en/`; that is how the site pairs them.

## Front matter

| Field | Use |
| --- | --- |
| `title` | Sanskrit title. It gives the page address, and is shown if no edition is matched. |
| `english_title` | English title. Without it the site takes the text in parentheses at the end of the `#` heading. |
| `edition` | The Sanskrit edition translated, as `<source>:<id>` (for example `nagarjuna:mulamadhyamakakarika-ye-2011`). |
| `book_id` | DSBC book number, used when `edition` is absent. |
| `gretil_id` | GRETIL text identifier, used when `edition` and `book_id` are absent. |
| `source_url` | Address of the original source. |

The site reads these fields from the file in `en/`. Other fields describe the source text.

## Interlinear format

Each unit is four lines, and units are separated by an empty line:

```markdown
1.2 evaṃ mayā śrutam |  
⏏️(evam) *️⃣👆⚧⨀③(asmad) 🚻⨀①🔽(ta)(śruta)  
thus | by me | heard  
Thus heard by me.
```

1. Reference (`chapter.unit` or `section.unit`) and Sanskrit.
2. Analysis: one tag with its lemma for each word, separated by spaces.
3. Gloss: one item for each analysis tag, separated by `|`. Punctuation that has an analysis item has a gloss item.
4. Translation. It may run over several lines, or cover several units and stand under the last of them.

End the lines of a unit with two spaces so that GitHub keeps the line breaks. A line that is not part of a unit (a
heading or a note) stands alone between empty lines.

## Analysis symbols

| Group | Symbols |
| --- | --- |
| Gender | 🚹 masculine, 🚺 feminine, 🚻 neuter, ⚧ without gender |
| Number | ⨀ singular, ⨁ dual, ⨂ plural |
| Case | ① nominative, ② accusative, ③ instrumental, ④ dative, ⑤ ablative, ⑥ genitive, ⑦ locative, ⓪ vocative |
| Voice | 🟢 active, 🔵 middle, 🔴 passive |
| Person | 👆 first, 🤘 second, 🤟 third |
| Tense and mood | ▶️ present, ⏭ future, ⏩ periphrastic future, ↩️ imperfect, ⏮ aorist, 🔄 perfect, ⏯ optative, ⏹ imperative, 🔀 conditional |
| Other | *️⃣ pronoun, ⏏️ indeclinable, 🆎 compound (members joined by `+`), 🔽 suffix, given in parentheses |

In compounds the negative prefix is written `na` (🆎(na+utpanna) for *anutpanna*).
