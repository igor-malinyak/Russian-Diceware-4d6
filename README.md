English | [Русский](README.ru.md)

<img width="430" src="docs/images/russian-diceware-4d6-poster.webp" alt="Four dice cast a shield-shaped shadow in a beam of light">

# Russian Diceware 4d6

Russian Diceware 4d6 is a dictionary of 1296 Russian words for generating passphrases. The project contains the wordlist, usage instructions, source data, selection results, and build and publication tools.

The project is based on [Arnold Reinhold's Diceware method](https://www.theworld.com/~reinhold/diceware.page.html): independent, uniform selection of words from a fixed list using six-sided dice. The Diceware FAQ explains [security when the wordlist and generation method are known](https://theworld.com/~reinhold/dicewarefaq.html#someoneknows) and [how to calculate passphrase entropy](https://theworld.com/~reinhold/dicewarefaq.html#calculatingentropy).

## Purpose and features

The dictionary was developed for Russian speakers who find it easier to form mnemonic associations using familiar Russian vocabulary. The list was limited to 1296 words to avoid having to include large numbers of rare, specialized, or semantically overlapping words.

This size corresponds to the `6⁴` combinations of four dice. Under independent, uniform selection, each word contributes `log₂(1296) ≈ 10.34` bits of entropy, compared with `log₂(7776) ≈ 12.92` bits for a five-dice list. The trade-off for a smaller dictionary is a longer passphrase at comparable entropy.

Alongside the Russian word, each entry contains:

- **A fixed transliteration** to meet password requirements.
- **A unique three-letter abbreviation** to reduce the length of the password entered. Fixed-length, unique abbreviations preserve unambiguous encoding of word sequences.
- **A numeric code**, if the word belongs to the 1000-word subset. Codes `000`–`999` let words serve as mnemonic labels for three-digit blocks, including for PIN generation.

Instructions for generating passwords and PINs are included in the PDF. The sections below cover selection criteria, the dictionary preparation pipelines, and instructions for subsequent editing and building.

## Releases

Published releases are distributed through [GitHub Releases](https://github.com/igor-malinyak/Russian-Diceware-4d6/releases). Using the dictionary does not require running the build pipeline.

| Artifact | Purpose |
| --- | --- |
| `russian-diceware-4d6.pdf` | Dictionary with a description and usage instructions |
| `russian-diceware-4d6-booklet.pdf` | Print edition: two actual-size A5 pages per landscape A4 side, ordered for folding into a booklet |
| `russian-diceware-4d6.csv`, `russian-diceware-4d6.tsv` | Dictionary data in CSV and TSV formats for programmatic use. Fields: `Dices`, `Word`, `Transliteration`, `Abbreviation`, `Numeric code` |
| `release.json` | Release metadata: version, checksums, and source information |

**Printing the booklet.** For the `russian-diceware-4d6-booklet.pdf` file, select A4 landscape, actual size (100%), one PDF page per side, and duplex printing with a short-edge flip. Turn off booklet mode, multiple pages per sheet, and scaling to the printable area. Each pair of consecutive PDF pages is the front and back of one sheet.

## How the dictionary was built

### Selection criteria

The main objectives of selection were to support mnemonic associations and reduce the risk of confusing words when recalling a phrase. The following criteria were formulated for this purpose:

- **Common usage.** Contemporary vocabulary familiar to a broad audience was preferred. Rare, specialized, and archaic words were undesirable.
- **Imageability.** Words were selected for a literal, distinct image: an object, creature, action, sensory property, or scene. Abstract and complex concepts had low priority. Parts of speech were chosen for imageability and naturalness of form.
- **Distinctiveness.** Semantic overlap was minimized. Checks covered related derivatives, synonyms, and combinations of a general concept with its specific instances, such as “дерево” (tree) alongside “дуб” (oak), “береза” (birch), and “сосна” (pine). Such combinations could make precise recall harder.
- **Emotional tone.** Profane vocabulary was excluded, and clearly negative words received lower priority.
- **Brevity.** Shorter words received an advantage in the preliminary ranking. The length factor was removed from the score for final selection.

### Finding familiar vocabulary and grouping by roots

Corpus frequency was used to find candidates, on the assumption that frequent words would be more likely to be familiar to a broad audience. Frequency served as a proxy for familiarity, while each word's suitability as a memory aid was assessed separately.

Nouns, verbs, adjectives, and adverbs were taken from the frequency dictionary of modern Russian by S. A. Sharov and O. N. Lyashevskaya, together with their `IPM` values, or occurrences per million words. Data provenance is documented in the [source reference](data/external/README.md).

To diversify the selection and make words sharing a root and similar meanings easier to exclude, lemmas were grouped into root “buckets”. This required the [root identification pipeline](pipelines/roots/README.md). Kuznetsova's dictionary data supplied the reference system, with Tikhonov's data extending coverage. LLM-assisted analysis was used for ambiguous cases and words not covered by the dictionary data. Normalization accounted for alternations and distinctions between homonymous roots.

For each root, the `IPM` values of lemmas containing it were summed. This allowed the prevalence of a whole family to inform the search for a suitable representative. Root groups helped identify related words, while synonymy and other semantic overlaps were checked during subsequent selection.

### Candidate scoring

The [word attribute assignment pipeline](pipelines/attributes/README.md) was prepared to assess imageability, emotional tone, and profanity. Its working subset covered the 5000 most frequent roots: up to ten of the most frequent lemmas per root, supplemented with eligible lemmas from the overall top 5000. The main subset was limited to single-root lemmas. Frequent multi-root words were added separately as candidates during selection.

An LLM filled three attributes using defined scales: `imageability`, `emotional_valence`, and `is_profane`. Individual assessments were corrected manually. Additional lemmas selected outside the main subset were assessed separately using the same scales.

In the [word selection pipeline](pipelines/selection/README.md), `ranking_score` was calculated to order candidates. It combined the geometric mean of word and root frequency, an imageability bonus and factor, and factors for emotional tone, profanity, and length. Imageable and shorter words received an advantage, negative emotional tone reduced the score, and profanity reduced it to zero. The formula and coefficients are documented in the pipeline description.

### Manual selection and entry preparation

Up to five leading candidates from each root group were prepared for the initial review. Suitable representatives were selected manually, with other words added where needed. The number of representatives from each root group was determined manually, taking differences in meaning into account.

The chosen words were reordered by `final_ranking_score`, calculated without the length factor. A 1296-word list and its 1000-word subset for numeric codes were then selected manually.

Final candidate review considered semantic conflicts, relationships between general and specific concepts, and the choice of part of speech and word form. Phonetic similarity between words was also considered. These decisions required comparing words with one another and were not determined by individual candidate scores.

In the [wordlist preparation pipeline](pipelines/wordlist/README.md), spellings were refined, transliterations generated, and unique abbreviations filled in manually. After sorting, words were assigned dice combinations and numeric codes. The completed list became input to the [dictionary build and publication pipeline](pipelines/dictionary/README.md), which combines dictionary data with the instructions and PDF layout.

## Preparation and build pipelines

```text
External frequency and morpheme data
  → roots       lemmas with normalized roots and root frequencies
  → attributes  working subset and semantic assessments
  → selection   ranking and manual lists of 1296 and 1000 words
  → wordlist    final spellings, transliterations, abbreviations, and codes
  → dictionary  PDF, CSV, TSV, and release metadata
  → GitHub Releases
```

Scripts perform data transformations and validation. LLM attribute completion, manual selection, and editing are separate steps. Their results are stored in `data/`, so routine maintenance can start with the wordlist preparation pipeline or the dictionary build and publication pipeline.

| Pipeline | Role and main outputs |
| --- | --- |
| [Root identification](pipelines/roots/README.md) (`roots`) | Reconciles morpheme sources and LLM decisions. Produces `dictionary-source-with-roots.csv` and `root-ipm.csv` |
| [Word attribute assignment](pipelines/attributes/README.md) (`attributes`) | Prepares the subset and collects and validates LLM assessments. Produces `dictionary-top-with-attributes.csv` and `extra-lemmas-with-attributes.csv` |
| [Word selection](pipelines/selection/README.md) (`selection`) | Combines attributes with root data, ranks candidates, and supports manual selection. Outputs are `final-candidates-selected-1296.csv` and `final-candidates-selected-1000.csv` |
| [Wordlist preparation](pipelines/wordlist/README.md) (`wordlist`) | Prepares final spellings, transliterations, abbreviations, and codes. Produces `data/wordlist/wordlist.csv` |
| [Dictionary build and publication](pipelines/dictionary/README.md) (`dictionary`) | Builds the bundle in `data/dictionary/output/`, determines its version, and separately publishes the verified result |

## Maintenance and development

The following scenarios cover dictionary editing and release preparation. Each identifies the files to change and the required pipeline steps. Detailed commands and dependencies are documented in each pipeline's README.

### Correct text, instructions, or layout

1. Edit the [text](data/dictionary/dictionary.tex) or [A5 layout](data/dictionary/dictionary-layout.tex). The [print layout](data/dictionary/dictionary-booklet.tex) controls placement on A4.
2. Build and verify the result using the [dictionary build and publication pipeline instructions](pipelines/dictionary/README.md).
3. With unchanged dictionary data, the release receives the next revision of the same edition.

There is no need to rerun the wordlist preparation pipeline for these changes.

### Correct spelling, transliteration, or an abbreviation

Use the [wordlist preparation pipeline](pipelines/wordlist/README.md):

1. To change spelling, edit `word` in `data/wordlist/edited-words.csv`, preserving `Number`. To change transliteration rules, update `transliterate` in `pipelines/wordlist/lib.ts` and the documented rules. After changing spellings or rules, run `03-build-word-metadata-input.ts` to update sorting and transliteration.
2. Reconcile `data/wordlist/word-metadata-completed.csv` with the new input file. For rows with the same `Number` value, retain previously completed abbreviations. Review changed words and adjust their abbreviations.
3. If only an abbreviation or an individual transliteration changes, edit that field directly in `word-metadata-completed.csv`. Preserve such manual exceptions separately from automatically calculated values during later regeneration.
4. Run `05-build-final-wordlist.ts`, review the changes in `data/wordlist/wordlist.csv`, then proceed to the dictionary build and publication pipeline.

`Number` is a lemma identifier preserved throughout dictionary preparation. Row order in `word-metadata-completed.csv` determines dice combinations and numeric codes, so it must remain consistent with the sorted input. A spelling change can shift other words' codes as well.

### Replace words or change the wordlist for PINs

1. Revise the manual lists in the [word selection pipeline](pipelines/selection/README.md). The main list must retain exactly 1296 words and the subset exactly 1000. Every subset `Number` must be present in the main list.
2. When replacing words, run `01-build-selected-words.ts` from the [wordlist preparation pipeline](pipelines/wordlist/README.md), carry the changes into `edited-words.csv`, then update metadata and build the final CSV. Preserve previous manual edits for unchanged identifiers.
3. If only the membership of the 1000-word subset changes, update `final-candidates-selected-1000.csv` and run `05-build-final-wordlist.ts` with the existing metadata.
4. Review the entire final CSV and build a new bundle through the dictionary build and publication pipeline. Numeric codes are reassigned in the order words appear in the dictionary.

If a desired candidate is not yet in the ranked data, first prepare its data through the word attribute assignment and word selection pipelines. Revising frequency sources, root groups, or the ranking formula requires returning to the corresponding earlier pipeline and reviewing downstream manual selection again.

### Verify and publish a release

Scripts use Node.js 24 with npm. Install dependencies with `npm ci` separately in each required pipeline directory. PDF generation also requires TeX Live, LuaLaTeX, and latexmk. Publication requires GitHub CLI and configured repository access. Full setup is documented in the [dictionary build and publication pipeline instructions](pipelines/dictionary/README.md).

1. Review data and source changes. Both the wordlist preparation pipeline and the dictionary build and publication pipeline provide `npm test` and `npm run typecheck` in their respective directories.
2. Before release, commit the sources and push them to `main`. Build the bundle with `node 01-build-dictionary.ts` from `pipelines/dictionary/`.
3. Open both PDFs and manually review their text and layout.
4. After the final build, prepare the release notes file `data/dictionary/output/release-notes.md` describing the changes. Rebuilding replaces the entire `output/` directory, so review and release-note preparation must be repeated afterward.
5. From a clean `main` branch, run `node 02-publish-release.ts` in `pipelines/dictionary/`. It publishes the verified bundle without rebuilding, creates a tag and GitHub Release, then updates the release record in a separate commit and pushes it to `main`.

A normal build does not publish files, create a tag, or change the last-release record.

## Versioning

The dictionary uses two version levels: **edition** (`ed`) and **revision** (`rev`). Release tags look like `ed1-rev1`.

- A **new edition** is required whenever the wordlist, dice mappings, transliterations, abbreviations, or numeric codes change. Even correcting one such value changes compatibility.
- A **new revision** may change layout, visual design, descriptions, and instructions, but preserves all dictionary data. Any revision of the same edition can be used to recover a password.

Numbering starts at 1. Each new edition resets the revision number to 1. Recovering a password requires a dictionary of the same edition.

The build chooses the version automatically using the [last published release record](data/dictionary/last-release.json) and a fingerprint of dictionary-data content and order:

- before the first publication — `ed1-rev1`
- dictionary data matches the last release — next revision
- dictionary data differs — next edition with `rev1`

Repeated builds before publication retain the same version. Release history is available in GitHub Releases. The local record contains only the last published release. See [version selection and publication](pipelines/dictionary/README.md) for details.

## Repository structure

```text
/
├── data/
│   ├── external/     external frequency and morpheme data, fonts, and licenses
│   ├── roots/        roots and their frequencies
│   ├── attributes/   semantic assessments and manual corrections
│   ├── selection/    rankings and manual selection results
│   ├── wordlist/     editable words, metadata, and final CSV
│   └── dictionary/   text, layout, release record, and local output
└── pipelines/
    ├── roots/
    ├── attributes/
    ├── selection/
    ├── wordlist/
    └── dictionary/
```

`data/` stores data, including intermediate outputs and manual decisions. `pipelines/` contains scripts, prompts, configuration, and detailed instructions. Published releases live in GitHub Releases.

## Terms of use and sources

The dictionary, code, and project working materials are published under [CC0 1.0 Universal](LICENSE). Third-party data is documented in the [source reference](data/external/README.md), and fonts in a [separate reference](data/external/fonts/README.md). Third-party materials are distributed under their respective licenses.
