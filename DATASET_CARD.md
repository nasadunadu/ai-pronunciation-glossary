---
license: cc-by-4.0
pretty_name: "SayAI & Tech 407-Term Five-Locale Pronunciation & IPA Lexicon"
size_categories:
  - n<1K
task_categories:
  - text-to-speech
  - automatic-speech-recognition
language:
  - en
  - ja
  - ko
  - zh
tags:
  - pronunciation
  - ipa
  - glossary
  - lexicon
  - ai-terms
  - developer-tools
  - katakana
  - hangul
configs:
  - config_name: default
    data_files:
      - split: train
        path: tech-pronunciations-407.csv
---

# Dataset Card for Tech & AI Pronunciations 407 (SayAI · ヨミカタ AI · 바로발음 · 好好讀 · 好好读)

## Dataset Summary

**Tech & AI Pronunciations 407** is an open, human-curated **CC BY 4.0** pronunciation lexicon covering **407 high-friction technology terms** across **5 languages** (`en`, `ja`, `ko`, `zh-TW`, `zh-CN`) and **8 active technical partitions**.

Modern technical vocabulary blends Greek and Latin roots (`Anthropic`, `arXiv`, `LaTeX`), French and German surnames (`Dirichlet`, `Poisson`, `Euler`, `Fourier`, `Dassault`), mixed-mode engineering initialisms (`vLLM`, `SGLang`, `FAISS`, `CoWoS`, `EBITDA`), and coined product brands (`Qwen`, `Supabase`, `Nebius`, `Abaqus`). General-purpose English dictionaries and standard G2P (grapheme-to-phoneme) pipelines frequently fail or disagree on these entries.

Each record pairs a General American **IPA transcription** with an **American stressed respelling**, **Japanese katakana + Tokyo pitch-accent pattern**, **Korean Hangul reading**, **strict acronym verification** (zero fabricated backronyms), **official pronunciation provenance**, and **five-locale canonical web reference URLs** with playable female/male 1x and 0.75x audio.

- **Canonical Web Reference (EN)**: https://hhd.mykkai.com/en/
- **Canonical Web Reference (JA)**: https://hhd.mykkai.com/ja/
- **Canonical Web Reference (KO)**: https://hhd.mykkai.com/ko/
- **Canonical Web Reference (ZH-TW)**: https://hhd.mykkai.com/zh-tw/
- **Canonical Web Reference (ZH-CN)**: https://hhd.mykkai.com/

---

## Verified Corpus Statistics

| Metric | Verified Count | Notes |
| :--- | :--- | :--- |
| **Total Canonical Terms** | **407** | 1:1 aligned with `tech-pronunciations-407.csv` and `tech-pronunciations-407.json` |
| **Supported Locales** | **5** | English (`/en/`), Japanese (`/ja/`), Korean (`/ko/`), Traditional Chinese (`/zh-tw/`), Simplified Chinese (`/`) |
| **Active Domain Partitions** | **8** | All 407 primary terms partitioned with zero unassigned entries |
| **Verified Technical Acronyms** | **81** | Carry verified `full_name` expansions; remaining **326** entries have `is_acronym = false` |
| **Explicit Pronunciation Provenance** | **353 / 407** | Verbatim source notes citing creator talks, official FAQs, or domain standards |
| **Primary Video Reference Links** | **86 / 407** | Direct keynote, founder interview, or engineering talk URLs |

### Eight Active Partitions (`primary_topic`)

| Partition Slug | English Name | Primary Terms | Total (incl. Secondary) | Canonical Hub (EN) |
| :--- | :--- | :---: | :---: | :--- |
| `ai-agents` | AI & Agents | 187 | 248 | https://hhd.mykkai.com/en/topics/ai-agents/ |
| `embodied-robotics` | Robotics & Embodied AI | 7 | 14 | https://hhd.mykkai.com/en/topics/embodied-robotics/ |
| `chips-frontier` | Chips & Deep Tech | 23 | 31 | https://hhd.mykkai.com/en/topics/chips-frontier/ |
| `hardware-ev` | Hardware & EVs | 8 | 14 | https://hhd.mykkai.com/en/topics/hardware-ev/ |
| `dev-infra` | Dev & Open Infra | 114 | 128 | https://hhd.mykkai.com/en/topics/dev-infra/ |
| `tech-brands` | Tech & Fintech Brands | 39 | 59 | https://hhd.mykkai.com/en/topics/tech-brands/ |
| `finance-quant` | Finance & Quant | 14 | 14 | https://hhd.mykkai.com/en/topics/finance-quant/ |
| `industrial-cad` | Industrial & CAD | 15 | 15 | https://hhd.mykkai.com/en/topics/industrial-cad/ |

---

## Supported Tasks & Intended Use Cases

1. **TTS & G2P Lexicon Overrides**: Prevent speech synthesis pipelines from misreading `FAISS` as `F-A-I-S-S` (instead of `/feɪs/`), `vLLM` as `vlum`, `Vite` as `vyte`, or `Abaqus` as `ab-uh-kwus`.
2. **ASR Custom Vocabulary & Post-Correction**: Benchmark or bias speech-to-text models on technical meetings where homophones and near-homophones (`Groq` vs `Grok`, `Claude` vs `Cloud`, `Qwen` vs `Queen`) collide.
3. **Multilingual Localization & Transliteration**: Map English developer terms consistently to Japanese katakana + pitch accent and Korean Hangul in technical documentation and subtitles.
4. **Developer Onboarding & IDE Tooling**: Power CLI lookups, Raycast/Alfred workflows, Slack slash-commands, or documentation hover cards.

---

## Data Structure & Field Specification

The repository provides both flat tabular CSV (`tech-pronunciations-407.csv`, 18 columns) and hierarchical JSON (`tech-pronunciations-407.json`).

| Field | CSV / JSON | Type | Description |
| :--- | :---: | :--- | :--- |
| `slug` | Both | `string` | Unique URL-safe identifier (`anthropic`, `dario-amodei`, `faiss`) |
| `term` | Both | `string` | Canonical display casing (`Anthropic`, `Dario Amodei`, `FAISS`) |
| `ipa` | Both | `string` | General American IPA enclosed in slashes (`/feɪs/`) |
| `us_respelling` | Both | `string` | Intuitive American respelling with uppercase primary stress (`FAYSS`) |
| `ja_katakana` | Both | `string` | Standard Japanese katakana technical reading (`フェイス`) |
| `ja_accent_type` | Both | `string` | Tokyo pitch-accent category (`頭高型`, `中高型`, `平板型`) |
| `ko_hangul` | Both | `string` | Standard Korean Hangul technical reading (`페이스`) |
| `primary_topic` | Both | `string` | One of the 8 active partition slugs |
| `secondary_topics` | JSON only | `string[]` | Optional cross-listed partition slugs |
| `category` | Both | `string` | Coarse 4-way domain (`models`, `agents`, `companies`, `infra`) |
| `is_acronym` | Both | `boolean` | `true` if verified acronym/initialism; `false` otherwise |
| `full_name` | Both | `string / null` | Official expansion when `is_acronym` is `true` |
| `etymology_en` | JSON only | `string` | Concise naming origin and domain context in English |
| `pronunciation_source` | Both | `string` | Official pronunciation provenance note |
| `reference_video_url` | Both | `string` | Primary speaker talk or keynote URL when available |
| `en_url` .. `zhcn_url` | CSV (`urls.*` in JSON) | `string` | Canonical 5-locale web audio & breakdown URLs on `hhd.mykkai.com` |

---

## Loading with Hugging Face `datasets`

```python
from datasets import load_dataset

ds = load_dataset("csv", data_files="tech-pronunciations-407.csv", split="train")
print(len(ds))  # 407
print(ds[0]["term"], ds[0]["ipa"], ds[0]["en_url"])
```

---

## Curation Methodology & Limitations

- **Primary-Source Priority**: Pronunciations prioritize founder/author self-pronunciations in keynotes and interviews (e.g., Dario Amodei, Anthony Goldbloom on `Kaggle`, Cornell `arXiv` FAQ, Meta AI `FAISS` README, Dassault SIMULIA on `Abaqus`), followed by established etymological norms (Greek `chi`, French silent final `t`, German `eu`).
- **Descriptive Variants**: A small subset of developer terms have two widely accepted engineering pronunciations in daily practice (such as `SQL` as *sequel* vs *S-Q-L*, or `kubectl` as *cube-control* vs *cube-cuttle*). The dataset records the primary standard in `ipa` / `us_respelling` while individual web pages document secondary community variants.
- **Audio Hosting Scope**: This dataset distributes text transcriptions, structured metadata, and canonical reference URLs; audio playback and interactive self-testing are served directly on the linked static pages without login walls.

---

## License & Citation

Released under **Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))**. When reusing this dataset in papers, benchmarks, repositories, or applications, please attribute **SayAI & Tech / 好好读** with a link to https://hhd.mykkai.com/en/.

```bibtex
@misc{sayai_tech_pronunciations_407,
  title        = {Tech & AI Pronunciations 407: Five-Locale Open Lexicon and IPA Reference},
  author       = {{SayAI & Tech (HaoHaoDu)}},
  howpublished = {\url{https://hhd.mykkai.com/en/}},
  note         = {Licensed under CC BY 4.0}
}
```
