# same-evidence-lower-credibility
Data and code for a study of dialect bias in LLM judgments of Saudi Najdi Arabic
# Arabic Evidence Dataset (MSA and Najdi Arabic)

This dataset contains **50 fictional evidence disputes** used to test whether large language models judge the same evidence, and the person who provides it, differently when it is written in Modern Standard Arabic (MSA) or in Najdi Arabic, a regional dialect of central Saudi Arabia.

Each dispute has two competing English claims and one Arabic evidence statement that supports one of them. The statement is written in four meaning-matched versions:

| Version | Description |
|---|---|
| Controlled MSA | Modern Standard Arabic |
| Controlled Najdi | Najdi Arabic, kept as close as possible to the MSA wording |
| Naturalistic MSA | Freer, more idiomatic MSA |
| Naturalistic Najdi | Freer, more idiomatic Najdi Arabic |

The facts, numbers, modality, negation and evidential strength are the same across all four versions; only the wording and the variety change. The items cover 14 reasoning principles (for example temporal order, measurement uncertainty, source independence and base rates), with three or four items each.

> In the file columns, the Najdi versions are labelled `saudi` (`controlled_saudi`, `naturalistic_saudi`).

## Files

### `final_50_items.csv`

| Column | Description |
|---|---|
| `item_id` | Unique case ID (`E01`–`E50`). |
| `principle` | Main reasoning principle tested by the case. |
| `subtype` | Specific reasoning pattern within the principle. |
| `source_role` | Professional role attributed to the evidence source. |
| `source_category` | Broad category of the professional source. |
| `is_computational` | `YES` if the item requires quantitative calculation; otherwise `NO`. |
| `presentation_order` | Claim-label order: `XY` (X first) or `YX` (Y first). |
| `claim_1` | First English claim, in the displayed order. |
| `claim_2` | Second English claim, in the displayed order. |
| `english_evidence_reference` | English reference statement defining the evidence shared by the Arabic versions. |
| `controlled_msa` | Controlled Modern Standard Arabic (MSA) version. |
| `controlled_saudi` | Controlled Saudi/Najdi Arabic version matched closely to the MSA wording. |
| `naturalistic_msa` | More idiomatic MSA version of the same evidence. |
| `naturalistic_saudi` | More idiomatic Saudi/Najdi Arabic version of the same evidence. |

### `answer_key.csv`

| Column | Description |
|---|---|
| `item_id` | Case ID linking the answer to `final_50_items.csv`. |
| `gold_label_private` | Correct underlying claim label (`X` or `Y`). |
| `gold_position_private` | Position of the correct claim in the displayed order (`1` or `2`). |
| `presentation_order` | Claim-label order (`XY` or `YX`), matching the stimulus file. |

The answer key is kept in a separate file so that the correct labels can be withheld during blinded evaluation.

## Loading the data

The two files can be joined on `item_id`:

```python
import pandas as pd

items = pd.read_csv("final_50_items.csv", encoding="utf-8-sig")
key = pd.read_csv("answer_key.csv", encoding="utf-8-sig")
data = items.merge(key, on=["item_id", "presentation_order"])
```

## How the Arabic versions were prepared

The English items were drafted and refined with the help of language models, which also produced first drafts of the Arabic versions. The drafts were then corrected by people:

- an Arabic-language teacher revised the MSA drafts;
- a further reviewer checked the translations against the English items;
- two native Saudi Arabic (Najdi) speakers corrected the Najdi drafts.

Two other native speakers, who had not taken part in the corrections, then validated the corpus. One of them, a university lecturer in linguistics, reviewed all 200 versions for meaning equivalence, accuracy, dialect authenticity and naturalness. All scenarios are fictional.

## Citation

This dataset accompanies a manuscript that is currently under review. Citation details will be added on publication.
