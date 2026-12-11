# dislocation-speech-translation-fr-en

Data and code companion to the M2 thesis *Dislocation under Translation: A Corpus
Study of Whisper and XLS-R on Spontaneous Spoken French* (Zoé de Vries, Université
Paris Cité, 2026; supervised by Prof. Ballier).

## Question

Spontaneous spoken French often dislocates a constituent to the edge of the clause
(*moi ma voiture elle est garée dans la rue*), a construction written English barely
allows. The thesis asks how two offline end-to-end speech-translation systems, Whisper
and XLS-R, handle left and right dislocation when translating spontaneous French into
English, and what their behaviour reveals about the metrics used to evaluate them.

## Main findings

- Both systems normalise the dislocated source into canonical English word order.
- Surface and semantic metrics diverge in a fixed direction: the more fluent the
  normalisation, the more BLEU and chrF penalise it against the calque reference, while
  COMET stays high. When COMET is low, BLEU agrees; when COMET is high, BLEU varies widely.
- The thesis therefore treats COMET as the measure of adequacy and reads BLEU and chrF
  as indices of structural fidelity, neither sufficient on its own.
- XLS-R's mean TER (above 490) reflects runaway repetition and hallucinated material,
  not verbose paraphrase.

Mean scores over the 79 dislocations (Whisper per-segment: 78, one empty output):

| Metric | Reference | Whisper per-segment | Whisper continuous | XLS-R |
|---|---|---|---|---|
| BLEU | calque | 18.23 | 18.77 | 9.99 |
| BLEU | idiomatic | 21.72 | 21.16 | 9.47 |
| chrF | calque | 42.10 | 48.77 | 34.25 |
| chrF | idiomatic | 44.72 | 51.14 | 34.14 |
| COMET | calque | 0.66 | 0.70 | 0.52 |
| COMET | idiomatic | 0.67 | 0.69 | 0.50 |
| TER | calque | 78.86 | 82.41 | 493.68 |
| TER | idiomatic | 79.60 | 92.35 | 536.22 |

## Two references

Each dislocation is scored against two English references that carry the same content:

- **CALQUE** keeps the dislocated structure of the source (L01: *me my car it is parked
  in the street*).
- **IDIOMATIC** resolves it into canonical English word order (L01: *my car is parked in the
  street*).

Comparing scores across the two shows which metrics reward fidelity to the source
structure and which reward meaning.

## Pipeline

`01_whisper` → `02_xlsr` → `03_align` → `04_score`

1. **01** transcribes/translates the CFPP2000 recording with Whisper and defines the
   874-segment canonical grid (`segment_translations.csv`, columns `whisper_en_per_seg`,
   `whisper_en_cont`).
2. **02** runs XLS-R (CTC ASR + direct FR→EN ST) on the same grid, adding `xlsr_en`.
3. **03** aligns the 79 annotated dislocations to their segment span.
4. **04** scores each output against the CALQUE and IDIOMATIC references
   (BLEU, chrF, TER via sacrebleu; COMET via `Unbabel/wmt22-comet-da`).

Models: Whisper `large-v3`; XLS-R `jonatasgrosman/wav2vec2-large-xlsr-53-french` (ASR)
and `facebook/wav2vec2-xls-r-1b-21-to-en` (direct FR→EN speech translation).

## Running it

```bash
pip install -r requirements.txt
```

Then run the notebooks in order. Notebook 01 was run on a local CUDA GPU; notebook 02
on Google Colab (single T4, Drive storage, checkpointed so it resumes after a disconnect). The CFPP2000 recording (Anita Musso, 11e) is downloaded at run time from
<http://cfpp2000.univ-paris3.fr/data/public/11eme/Anita_MUSSO_F_46_11e/Anita_MUSSO_F_46_11e.wav>.

## Data (`data/`)

| File | Rows | Content |
|---|---|---|
| `dislocation_test_set.csv` | 79 | annotated dislocations + references (gold) |
| `segment_translations.csv` | 874 | canonical grid + Whisper/XLS-R per-segment outputs |
| `dislocation_translations.csv` | 79 | dislocations + model outputs over their span |
| `dislocation_scores.csv` | 79 | 24 metric scores (3 hyps × 2 refs × 4 metrics) |

**Provenance.** `dislocation_translations.csv` and `dislocation_scores.csv` are the
hand-verified, thesis-canonical artefacts. Notebook 03 documents the alignment
*method*; re-running it reproduces the spans but may differ from the committed
dislocation-level outputs (notably `whisper_en_cont`), finalised in a spreadsheet
workflow. The committed CSVs are canonical.

The audio is **not** redistributed; notebooks download it at run time from the public
CFPP2000 URL.

## Licence

Code (`notebooks/`): MIT, see `LICENSE`. Data (`data/`): CC BY-NC-SA 4.0, the
licence of the CFPP2000 corpus they derive from, see `data/LICENSE`.

## AI-assistance disclosure

Explanatory comments and markdown were drafted with
LLM assistance and reviewed by the author.
