# Understanding the data: documentation, literature and EDA (phases A and B)

Contents: 1 Reading the documentation and the literature · 2 Goals of the EDA · 3 EDA checklist ·
4 From insights to decisions · 5 Output of the phase

The plan is only as good as the understanding of the data behind it. Metrics, splits, preprocessing, loss, augmentation,
baselines and even the framing of the task are chosen *after* this phase, from what it found. A plan written before it
is a guess.

## 1. Reading the documentation and the literature

Read, in depth, everything the user provides and the primary sources of the dataset, and write a short summary in the
user's documents (what each source says that matters for the project, with the exact wording when it defines a label).

- **The dataset paper and datasheet**: how the data were collected, the acquisition settings, the splits, known noise
  sources and limitations, what the authors measured and how.
- **The annotation protocol**: what counts as a positive, how borderline cases are treated, who annotated and how many
  times, how outlines were drawn. These define what the labels can and cannot mean; every later statement about the
  labels must stay within them.
- **Metadata files**: what is recorded per image or record (acquisition, subject, annotator, round, source), what is
  missing.
- **The query or the filters that built the dataset**, for data downloaded from a database (release, evidence
  levels, inclusion and exclusion criteria): they define the labels as much as an annotation protocol does, in
  particular what a negative is. Record them verbatim.
- **Prior work on the same data**: methods, metrics, matching criteria, post-processing and the reported numbers. Check
  how their metrics are computed (read their code when it is public) before comparing with them: differences in the
  matching rule or the counting formula can make numbers incomparable.
- **The domain**: what the signal is physically or biologically (e.g. what a marker stains and why intensity varies),
  which errors matter in practice.

Example (cell-segmentation project, illustration only): the protocol said that borderline cells require "subjective
judgment" and "a conservative approach", and the datasheet named "the intrinsic subjectivity" of the task as the main
source of noise. This later explained why most remaining errors were yes/no decisions on faint cells.

Example (signal-peptide project, illustration only): the negatives were proteins with an experimentally verified
localisation outside the secretory pathway. The flag for a transmembrane helix near the N-terminus, a known
look-alike of a signal peptide, was kept as a column; it later became a guard metric.

## 2. Goals of the EDA

The EDA is not a set of default plots. Its goal is to extract as many insights as possible that change a decision:

- what the task really is (what is labelled, at which unit, with which difficulty);
- where the signal is and how it varies;
- how the labels behave (consistency, conventions, defects, regularities);
- what will make the task hard (imbalance, size, crowding, artefacts, domain shifts);
- what the metric and the evaluation protocol must account for.

Write each insight as a sentence with its number, and next to it the decision it supports.

## 3. EDA checklist

Run these, adapt them to the data type, and show the numbers to the user.

- **Inventory and pairing**: counts per split, every input with its label and vice versa, orphans, duplicates, file
  formats and value ranges.
- **Label integrity**: cross-check against independent sources (official counts, metadata, polygons against masks);
  defects (fragments, overlaps, holes) with an impact table per split before and after cleaning; connectivity and other
  conventions that change the number of objects.
- **Label statistics**: class balance at the levels that matter (pixels, objects, images, subjects); objects per image;
  object size and shape distributions (smallest and largest objects decide crop size, receptive field, minimum area);
  for sequences, the length distribution and where the signal lies along the sequence (they decide the input window).
- **Signal**: which channels or features carry the information, intensity of objects against background, variability
  across images and acquisition sessions (it sets normalisation and augmentation ranges).
- **Regularities and conventions in the labels**: e.g. objects at the image border, minimum size, how touching objects
  are separated. Measure them; whether to exploit them is a decision for the user.
- **Difficulty**: crowding (distance between objects), faint or borderline cases, artefacts, examples of each.
- **Leakage and shift**: same subject in several splits, differences between splits or acquisition settings.
  Near-duplicates and homologues (sequences, molecules, documents) leak as much as a repeated subject: a model scored
  on items similar to its training items measures memory, not generalisation. Cluster them before splitting and keep
  one representative per cluster, or assign whole clusters to one split (for proteins, e.g. MMseqs2 at 30% identity
  and 40% coverage). The clustering parameters define what "new" means for the test set: record them in
  `HYPERPARAMETERS.md`. For pretrained models, ask whether their pre-training data may contain the evaluation items.
- **Confounders and look-alikes**: groups whose share differs between the classes (source, species, site, scanner),
  which a model could learn instead of the signal; negatives that resemble positives for a known reason. Keep the
  variables that identify them: they become subgroup analyses and guard metrics.
- **Visual review**: random samples with labels overlaid, at the same scale, plus the extremes of each distribution
  (for sequences: logos of the aligned functional region, composition against a background).

Keep the EDA in a notebook with simple code and analytical text; each section ends with its insight and decision.

## 4. From insights to decisions

Close the phase with a table, copied into `HYPERPARAMETERS.md` and `DECISIONS.md`:

| Insight (with number) | Decision it supports |
|---|---|
| Objects cover 0.6% of the pixels | Loss that is insensitive to imbalance (e.g. BCE + soft Dice) |
| Objects 18–48 px in diameter | Crops of 512 px, receptive field above ~2× the largest object, minimum area |
| Signal only in the green channel, brightness varies ×0.7–1.5 across images | One global normalisation; brightness augmentation in that range |
| Up to 67 objects per image, median 12 | Splits stratified by objects per image; object-level metric with per-image resampling |
| Borderline cases are subjective (protocol) | Report the share of errors on borderline cases; do not attribute them to the model alone |

The same table on sequence data:

| Insight (with number) | Decision it supports |
|---|---|
| Signal peptides 14–83 residues long, median 22 | Input window of the first 100 residues |
| One positive for eight negatives | MCC as main metric; accuracy not reported |
| 6% of the negatives have a transmembrane helix near the N-terminus, a look-alike of the signal | Guard metric: false positive rate on that subgroup |
| Animals are 79% of the positives and 51% of the negatives | Errors reported by kingdom, descriptively |
| Homologous sequences in the downloaded set (22 555 proteins) | Clustering at 30% identity before splitting (9728 left) |

(The rows of both tables are illustrations from past projects.)

The metrics are chosen here or in the plan, from these insights and from the use of the output — not before.

## 5. Output of the phase

- The EDA notebook and, if needed, the cleaned labels with their impact table.
- A summary of the documentation and literature (with exact quotes for label definitions).
- The insight → decision table in `HYPERPARAMETERS.md` and the decisions in `DECISIONS.md`.
- A list of open questions for the user. Then stop for review before planning.
