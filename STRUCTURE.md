# Structure

| Folder | What it holds |
| --- | --- |
| `constitution/` | The Constitution of the Republic of The Gambia, 1997 |
| `acts/<year>/<NNN>-<slug>/` | An Act of the National Assembly (or an earlier Act, Ordinance or Decree), by its year and number, e.g. `acts/2004/010-copyright/` is the Copyright Act, 2004 (Act No. 10 of 2004); `acts/<year>/<slug>/` when the number is not known |
| `subsidiary/<year>/<NNN>-<slug>/` | Subsidiary legislation (regulations, rules, orders), by year and Legal Notice number, e.g. `subsidiary/1978/036-wildlife-conservation-regulations/` |

Each folder holds one file per section (`sec-012.md` is section 12) and per schedule (`schedule-1.md`), and a
`README.md` with the source and the section headings. No folder holds more than 1,000 entries.

## Dates

Each version is one commit, dated 12:00 Africa/Banjul on the day it came into operation, which its `In-force:`
trailer repeats. `In-force-basis:` says where that day comes from:

- `commencement`: the day the Act itself fixes;
- `gazette-publication`: the day of the Gazette issue printed on the copy ("Supplement ... to The Gambia Gazette No. N
  of <day>"). An Act comes into operation on its publication in the Gazette unless it postpones that day
  (Constitution, section 100(7));
- `gazette-record`: the day of the Gazette issue that FAOLEX's (or, for the Constitution's 2018 consolidation, WIPO
  Lex's) record of the text cites ("The Gambia Gazette No. N of <day>"), when the copy prints no Gazette line of its
  own; the same rule as `gazette-publication`;
- `secondary-record`: the entry into force recorded by WIPO Lex or FAOLEX, when the copy prints no day of its own.

An Act whose commencement is left to an Order or notice that is not online, or whose copy and records give no day,
is held, not dated. The assent day, when printed, is kept in an `Assented:` trailer; it is never used as the in-force
day, because an Act is not in operation before its publication. Before 1970, which git cannot store, commits are dated
1 January 1970 with the real day in `In-force:`. No date in this repository is the day we downloaded anything.

## Sources and tags

Official copies (National Assembly, Ministry of Justice) come first. Copies from WIPO Lex and FAOLEX carry
`Source-status: secondary copy (...)`. Most Gambian Act PDFs online are scans; only PDFs with a text layer are used,
and no OCR is run by us. A text layer the publisher made from a scan carries `Text-source: publisher OCR`.
