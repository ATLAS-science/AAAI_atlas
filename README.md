# AAAI Authors Atlas

**Open the atlas: https://atlas-science.github.io/AAAI_atlas/**

A map of the people of **AAAI, the Conference on Artificial Intelligence**: one of the oldest and largest
yearly meetings on artificial intelligence, that is, how to make a computer do what people need their mind for: plan a journey,
answer a question, find a face in a picture. Until 2006 its name was *National Conference on Artificial Intelligence*.

- Every circle is a person who took part in AAAI.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's AAAI papers and co-authors.
Type a name or a word of a title in the search box.

## What is inside

All 40 conferences, from the first one in 1980 to AAAI-26 (there was none in 1981, 1985, 1989, 1995, 2001, 2003 and 2009).

- **Papers**: the papers of the proceedings. Since 2010 the person card names the section, for example "Machine Learning III".
- **Student abstracts, doctoral and undergraduate consortium** (shown as posters), **demonstrations** and robot exhibitions,
  **journal papers** presented at the conference, and **invited** talks of the parts *New Faculty Highlights*, *What's Hot* and *Spotlight*.
- **Workshops**: 53 workshops that were held only together with AAAI, and the education symposium **EAAI** (since 2010), are atlases
  of their own, because they have their own organizers and committees. The list is in [WORKSHOPS.md](WORKSHOPS.md). Workshops
  that were also held with other conferences are in [ML-Workshops_atlas](https://github.com/ATLAS-science/ML-Workshops_atlas)
  and [NLP-Workshops_atlas](https://github.com/ATLAS-science/NLP-Workshops_atlas).
- Two conferences that met with AAAI have repositories of their own: [IAAI_atlas](https://github.com/ATLAS-science/IAAI_atlas)
  (artificial intelligence in use) and [AIES_atlas](https://github.com/ATLAS-science/AIES_atlas) (ethics).

The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

## Where the data come from

- [dblp](https://dblp.org/db/conf/aaai/), the computer science bibliography (dump of 2026-12-28, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles.
- [AAAI Press](https://ojs.aaai.org/index.php/AAAI/issue/archive), the publisher: the contents pages of all volumes of 2010-2026 were
  compared with dblp on 2026-12-28. Of about 25,000 works dblp lacked three; they were added (`data/sources/extra.tsv`).
- The workshops: their books in dblp, [PMLR](https://proceedings.mlr.press/) and [CEUR](https://ceur-ws.org/); the organizers are the editors of
  the books or are named in the yearly workshop reports of the [AI Magazine](https://ojs.aaai.org/aimagazine/).

## What is missing

- The keynotes and most invited talks, the tutorials, panels and session chairs: the proceedings do not list them.
- The sections of 1980-2008. The parts of 1993-2008 (student abstracts, demonstrations, IAAI papers) were told apart by the pages of the book.
- The papers of most workshops before 2010 and after 2019, which have no open book.
- The 274 workshop papers of 2017 and 2018: dblp lists them in one heap, without the names of the workshops.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/AAAI_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/` | the web page and its data |
| `data/programs/aaai<year>.txt` | the papers of one conference, one line each, with the sections of the proceedings |
| `data/workshops.yaml` | the list of conferences: number, dates, place |
| `data/sources/parts.tsv` | which works belong to AAAI, their kind and section |
| `data/sources/extra.tsv` | the works dblp lacks |
| `data/sources/workshop-*.tsv`, `hosts.tsv` | the workshops and what was given there |
| `<workshop>/data/`, `docs/<workshop>/` | the data and the page of one workshop |
| `tools/import_workshops.py`, `tools/build_workshops.sh` | write and build the workshops |
| `tools/import_dblp.py` | writes the programme files |
| `tools/build_atlas.py`, `tools/check_atlas.py` | build and check the atlas (the same in all [conference atlases](CONFERENCE-ATLAS.md)) |

To rebuild: `pip install -r requirements.txt`, then `python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
