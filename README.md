# Morning and Evening

![Source License](https://img.shields.io/badge/original%20text-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A clean, searchable Markdown edition of *Morning and Evening*, the beloved twice-daily devotional by nineteenth-century British preacher Charles Haddon Spurgeon (1834–1892), widely known as the "Prince of Preachers." Combining Spurgeon's companion volumes *Morning by Morning* (1865) and *Evening by Evening* (1868), this repository provides 732 Christ-centered meditations—one morning and one evening reading for every day of the calendar year, including leap day February 29—each anchored in a Scripture verse and written in Spurgeon's doctrinally rich, Puritan, and poetic prose (~310–565 words per reading), formatted in UTF-8 Markdown with Hugo-compatible YAML front matter for daily reading, reflection, study, and digital publishing.

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | Charles Haddon Spurgeon (1834–1892) |
| **Composition Date** | 1865–1868 (*Morning by Morning*, pref. Dec. 1865; *Evening by Evening*, pref. May 1868) |
| **Original Language** | English |
| **Edition / Translator** | Combined Daily Readings (*Morning by Morning* & *Evening by Evening*; Markdown digital edition) |
| **Repository Type** | Primary Text |

## File Structure

All 366 calendar days (732 individual morning and evening readings) are organized by month at the repository root (`379` Markdown content files excluding `README.md`: `13` `_index.md` files—root plus 12 months—and `366` daily reading files including leap day `february-29.md`):

```text
.
├── .gitattributes
├── CITATION.cff
├── LICENSE
├── README.md
├── _index.md
├── january/                     # 31 daily files (62 readings) + _index.md
│   ├── _index.md
│   ├── january-1.md
│   └── ... (january-31.md)
├── february/                    # 29 daily files (58 readings; includes leap day) + _index.md
│   ├── _index.md
│   ├── february-1.md
│   └── ... (february-29.md)
├── ...                          # march/ through november/
└── december/                    # 31 daily files (62 readings) + _index.md
    ├── _index.md
    ├── december-1.md
    └── ... (december-31.md)
```

## Original Sources

* **Primary Source Edition:** Charles H. Spurgeon, *Morning by Morning; or, Daily Readings for the Family or the Closet* (London: Passmore & Alabaster, 1865 [pref. Dec. 1865; initial title-page printings 1865–1866]) and *Evening by Evening; or, Readings at Eventide for the Family or the Closet* (London: Passmore & Alabaster, 1868 [pref. May 1868]); subsequently issued together in combined *Morning and Evening* editions (CCEL LCCN `BV4811 .S6669`).
* **Digital Facsimile / Upstream Corpus:** [Christian Classics Ethereal Library (CCEL) — *Morning and Evening: Daily Readings*](https://ccel.org/ccel/spurgeon/morneve/morneve) (CCEL ThML v1.0, converted June 24, 2001 from Logos Research Systems electronic source; ISBN `1-57799-914-2`).

## Editorial & Transcription Methodology

* **Digitization Method:** Derived from the public-domain CCEL electronic edition of *Morning and Evening: Daily Readings* (converted from Logos Research Systems and cross-checked against 19th-century Google Books print facsimiles) and formatted into structured UTF-8 Markdown with Hugo-compatible YAML front matter.
* **Spelling & Punctuation:** Preserves predominantly British English orthography from the original London editions (e.g., *Saviour*, *honour*, *fulness*, *labour*, *favour*, *endeavour*, *centre*, *armour*, *neighbour*, *behaviour*, *worshipped*, *colour*, *skilful*), alongside KJV archaic forms (*thou*, *thy*, *thee*, *hath*, *remaineth*) and CCEL's editorial normalizations de-hyphenating *today* / *tonight* and joining *forever* (as well as *judgment*, *realize*, *recognize*). Uses typographic curly quotation marks and apostrophes (`“`, `”`, `‘`, `’`) throughout, ASCII hyphens (`-`) in compound words, and the HTML entity `&mdash;` for Scripture-quote attributions (`732` occurrences) and prose/verse dashes (`1,386` total `&mdash;` occurrences across daily files).
* **Pagination & Line Numbers:** Original print page numbers and line numbers are not retained; readings are indexed by calendar month and day (`<month>/<month>-<day>.md`, January 1 through December 31 including February 29), with morning and evening meditations paired inside each daily file.
* **Omissions & Alterations:** Includes all `366` daily files (`732` meditations, averaging ~356 words per reading / ~719 words per day, including all `137` inset hymn/poetic stanzas formatted as blockquotes) without prose or verse abridgment, adding Hugo YAML front matter, `# <Month> <Day>` / `## Morning` / `## Evening` headings, and blockquoted opening Scripture verses. Original print prefaces and the CCEL front-matter epigraphs (Isa. 50:4; Ps. 63:5–6) are not included in this Markdown edition.

## Encoding & Structural Conventions

* **Format:** UTF-8 Markdown (CommonMark / GFM) with Unix (`LF`) line endings and Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `weight`, plus `meta`, `author`, `year`, `cascade`, `group`, and `listStyle` on `_index.md` files).
* **Reference System:**
  * Twelve lowercase month directories (`january/`–`december/`), each containing `_index.md` (`weight: 1`–`12`) and daily files `<month>-<day>.md` (`weight: 1`–`29`/`30`/`31`) spanning all `366` calendar days including `february/february-29.md`.
  * Every daily file follows a uniform heading hierarchy: `# <Month> <Day>` with two level-2 sections, `## Morning` and `## Evening` (`366` each = `732` total). Each section opens with a single-line blockquoted Scripture text and citation (`> “<Verse text>” &mdash; <Reference>`), followed by Spurgeon's meditation prose.
* **Annotations & Apparatus:**
  * `> ...` blockquotes frame all `732` opening Scripture verses (two per daily file) as well as all `137` inset hymn/poetic stanzas across `118` daily files (`869` blockquote blocks total), using two-space hard line breaks on non-final verse lines.
  * Numbered lists (`1.`, `2.`, ...) appear in `4` files (`april/april-7.md`, `august/august-14.md`, `august/august-17.md`, `december/december-17.md`) where Spurgeon enumerates points in his meditation.
  * `[...]` editorial square brackets appear once (`february/february-9.md`: `[or, the evil one]`, carried over from the source text).
  * `&mdash;` HTML entities appear in all `366` daily files (`1,386` total occurrences).
  * No Markdown footnotes (`[^1]`), Markdown hyperlinks, bold formatting (`**...**`), raw HTML tags, or inline page comments are used (italics `*...*` appear only in root `_index.md`).

## Citation

If you use this repository in research or another project, please cite both the repository and the underlying source edition:

```text
LyteWord. (2026). Morning and Evening (Digital Edition). GitHub.
https://github.com/lyteword/chspurgeon-mae
```

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Licensing & Public Domain Status

* **Original Text:** The underlying historical works (*Morning by Morning*, 1865, and *Evening by Evening*, 1868, by Charles H. Spurgeon, d. 1892) are in the **Public Domain** worldwide (published prior to 1931 in the United States and author deceased more than 70 years ago under life+70 copyright terms).
* **Repository Contributions:** All formatting, markup, metadata, and editorial work created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, OCR artifact, or broken link?
* Open an **Issue** with the file path, line number (or section heading), the incorrect text, and a screenshot or link to the corresponding page in the original source.
