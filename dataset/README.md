---
language:
- akl
- en
- tl
license: cc0-1.0
task_categories:
- translation
- text-generation
pretty_name: Akeanon (Aklanon) Sentences and Vocabulary Dataset
tags:
- akeanon
- aklanon
- philippines
- low-resource-language
- aklan
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: train
    path: akeanon_dataset_akl.jsonl
- config_name: sentences
  data_files:
  - split: train
    path: akeanon_sentences_akl.csv
- config_name: vocabulary
  data_files:
  - split: train
    path: akeanon_vocabulary_akl.csv
---

# Akeanon (Aklanon) Sentences and Vocabulary Dataset

A parallel collection of **238 sentences and 271 vocabulary entries (509 records)** in Akeanon (Aklanon, ISO 639-3 `akl`), English, and Filipino (tagged `tl` in this card). Akeanon is the language of Aklan, Philippines, and is distinct from Tagalog, Hiligaynon, Cebuano, and Kinaray-a. For example, Akeanon uses `siin` for "where".

- **Source:** [https://akeanon.github.io/](https://akeanon.github.io/), retrieved December 29, 2026 (source site last modified December 27, 2026).
- **Author:** Antoniño F. Tolentino, Aklan, Philippines.
- **License:** [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/), public domain. Anyone may use, copy, change, and train AI on this collection without permission or credit.

## Files

| File | Contents |
| --- | --- |
| `akeanon_sentences_akl.csv` | 238 sentences |
| `akeanon_vocabulary_akl.csv` | 271 vocabulary entries |
| `akeanon_dataset_akl.jsonl` | All 509 records, one JSON object per line |
| `writing_and_coding_prompts_akl.md` | 25 separate Writing & Coding starter prompts, open for community review |

All dataset files are UTF-8. Source spelling, capitalization, hyphenation, and punctuation are preserved as published. The sentence IDs `akl_s_001`–`akl_s_238` correspond to the source sentence IDs 1–238. Vocabulary entries keep the order of the source CSV. Missing notes are stored as empty strings.

## Fields

| Field | Description |
| --- | --- |
| `id` | Unique record identifier |
| `record_type` | `sentence` or `vocabulary` (JSONL only) |
| `category` | The source topic for sentences; `Vocabulary` for vocabulary entries in JSONL |
| `akeanon`, `english`, `filipino` | The original text in each language |
| `note` | Original note, such as a usage example, alternative spelling, or an item marked "Not yet confirmed". All 70 sentence notes and 103 vocabulary notes are preserved in JSONL. The vocabulary CSV follows a compact schema without a note column. |
| `iso_639_3` / `language` | `akl`; named `iso_639_3` in CSV and `language` in JSONL |
| `license` | `CC0-1.0` |
| `source` | Original website URL (JSONL only) |
| `author` | Antoniño F. Tolentino (JSONL only) |
| `provenance` | Source attribution for each sentence: `speaker` or `AI-written, approved by the speaker`. Empty for vocabulary because the source does not provide this field per word. |
| `second_speaker_check` | `no` for all sentences, as recorded by the source; empty for vocabulary |

## Provenance and limitations

- **212 sentences** come from one Akeanon speaker, Antoniño F. Tolentino.
- **26 sentences** were drafted by AI from his words and checked and approved by him (`akl_s_211`–`akl_s_236`: two short stories and four additional sentences).
- The collection is **awaiting review by a second native speaker**.
- Some English and Filipino translations were written with AI; see the individual notes. The source credits Antoniño F. Tolentino and Claude (AI).
- This is a small starter collection. Use notes and provenance when filtering or training, and take special care with entries marked "Not yet confirmed". Do not mechanically change every `l` to `e`: some Akeanon words retain `l`, such as `tulay` and `linog`.

The separate file [`writing_and_coding_prompts_akl.md`](writing_and_coding_prompts_akl.md) contains 25 AI-drafted prompts published with Antoniño F. Tolentino's approval. These prompts are open to review and correction by Akeanon speakers and are excluded from the three dataset files.

## Suggested citation

Antoniño F. Tolentino. *Akeanon sentence collection*. Aklan, Philippines, December 2026. https://akeanon.github.io/. Credit is optional under CC0 1.0.

## Loading the dataset

Install the library with `pip install datasets`.

```python
from datasets import load_dataset

# Load from a local copy of these files
data = load_dataset("json", data_files="akeanon_dataset_akl.jsonl", split="train")
sentences = data.filter(lambda row: row["record_type"] == "sentence")
vocabulary = data.filter(lambda row: row["record_type"] == "vocabulary")

print(len(data), len(sentences), len(vocabulary))  # 509 238 271
print(data[0])

# CSV files can also be loaded directly
sentences_csv = load_dataset("csv", data_files="akeanon_sentences_akl.csv", split="train")
```

After uploading to the Hugging Face Hub, load it with `load_dataset("YOUR-USERNAME/YOUR-DATASET")`, or pass `name="sentences"` or `name="vocabulary"` for the CSV configurations. The `train` split is the default Hub split; no separate validation or test split is provided.

## Send a correction

Kun may bukon it tama, [isueat ro tama](https://docs.google.com/forms/d/e/1FAIpQLSfS_U_qZTC6fu5lyptyWZuMbFEbobYfIPnc6acmeHH4nn1Ekg/viewform).
