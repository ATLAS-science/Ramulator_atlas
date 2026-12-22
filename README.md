# Ramulator & DRAM Bender Authors Atlas

**Open the atlas: https://atlas-science.github.io/Ramulator_atlas/**

A map of the people of **Ramulator & DRAM Bender, the Workshop and Tutorial on Ramulator and DRAM Bender**: a meeting on two free tools for studying computer memory: Ramulator imitates a memory in a program, DRAM Bender tests real memory chips.

- Every circle is a person who took part in Ramulator & DRAM Bender.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at Ramulator & DRAM Bender.
Type a name or a word of a title in the search box.

## A workshop with several hosts

Ramulator & DRAM Bender has its own organizers. It met four times in 2026: with ASPLOS, ISCA, ICS (the International Conference on Supercomputing) and MICRO.

| Host | Conference | Years in this atlas |
|---|---|---|
| ASPLOS | The ACM International Conference on Architectural Support for Programming Languages and Operating Systems | 2026 |
| ISCA | The International Symposium on Computer Architecture | 2026 |
| ICS | The ACM International Conference on Supercomputing | 2026 |
| MICRO | The IEEE/ACM International Symposium on Microarchitecture | 2026 |

## Where the data come from

- The programme comes from the pages of the workshop (https://events.safari.ethz.ch/), the papers of the third edition also stand in dblp. Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- Every known edition is here.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
