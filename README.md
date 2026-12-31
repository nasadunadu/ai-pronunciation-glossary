# Tech & AI Pronunciations 407 · Five-Locale Open Lexicon & IPA Reference

An open, flat CSV and JSON dataset of **407 AI, developer infrastructure, semiconductor, robotics, smart hardware, quantitative finance, and industrial CAD terms** with verified General American IPA transcriptions, stressed American respellings, Japanese katakana and Tokyo pitch-accent types, Korean Hangul readings, verified acronym expansions, official pronunciation provenance notes, and five-locale canonical audio pages.

Built for software engineers, ML researchers, technical writers, and international teams who read documentation and papers silently every day—then hesitate when saying `Qwen`, `vLLM`, `SGLang`, `FAISS`, `Nebius`, `Dario Amodei`, `Shadcn`, `Godot`, `Dirichlet`, `CoWoS`, `EBITDA`, or `Abaqus` aloud in a standup or review.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-0F5132?style=flat-square)](https://creativecommons.org/licenses/by/4.0/)
[![How to pronounce vLLM: vee-el-el-EM — SayAI](https://img.shields.io/badge/Pronounced-vee--el--el--EM-0F5132?style=flat-square)](https://hhd.mykkai.com/en/pronounce/vllm/)
[![How to pronounce FAISS: FAYSS — SayAI](https://img.shields.io/badge/Pronounced-FAYSS-0F5132?style=flat-square)](https://hhd.mykkai.com/en/pronounce/faiss/)
[![How to pronounce Godot: guh-DOH — SayAI](https://img.shields.io/badge/Pronounced-guh--DOH-0F5132?style=flat-square)](https://hhd.mykkai.com/en/pronounce/godot/)

---

## Five-Locale Live Audio Editions & Pillar Hubs

- **English (SayAI & Tech)**: https://hhd.mykkai.com/en/ · [Top 50 Cheat Sheet](https://hhd.mykkai.com/en/top-50/) · [24 Confusable A vs B Pairs](https://hhd.mykkai.com/en/compare/)
- **Japanese (ヨミカタ AI & Tech)**: https://hhd.mykkai.com/ja/ · [Top 50 早見表](https://hhd.mykkai.com/ja/top-50/) · [24組 比較一覧](https://hhd.mykkai.com/ja/compare/)
- **Korean (바로발음)**: https://hhd.mykkai.com/ko/ · [Top 50 요약표](https://hhd.mykkai.com/ko/top-50/) · [24쌍 비교](https://hhd.mykkai.com/ko/compare/)
- **Traditional Chinese (好好讀)**: https://hhd.mykkai.com/zh-tw/ · [Top 50 速查表](https://hhd.mykkai.com/zh-tw/top-50/) · [24組易混詞對照](https://hhd.mykkai.com/zh-tw/compare/)
- **Simplified Chinese (好好读)**: https://hhd.mykkai.com/ · [Top 50 速查表](https://hhd.mykkai.com/top-50/) · [24组易混词对比](https://hhd.mykkai.com/compare/)

### Dataset Files in This Repository

- **[tech-pronunciations-407.csv](./tech-pronunciations-407.csv)** — 407 data rows (408 lines with header), strict RFC-4180 UTF-8 CSV, 18 columns covering 5-locale canonical URLs and provenance.
- **[tech-pronunciations-407.json](./tech-pronunciations-407.json)** — Structured JSON bundle with dataset statistics, 8 partition descriptors, and all 407 rich term records.
- **[DATASET_CARD.md](./DATASET_CARD.md)** — Hugging Face Datasets card with YAML metadata and schema notes.
- **[ai-pronunciation-321.csv](./ai-pronunciation-321.csv)** — Preserved legacy v1 snapshot (321 rows) for backward compatibility.

---

## Corpus Breakdown: 407 Terms × 5 Locales × 8 Active Partitions

- **Total Canonical Terms**: **407** (**2,035** localized word detail pages across `en`, `ja`, `ko`, `zh-tw`, and `zh-cn`, within a **2,220-page** static multilingual reference including 8 partition hubs, 24 `A vs B` comparison pairs + index, Top 50 hubs, and core index routes).
- **Verified Acronyms vs Non-Acronyms**: **81** verified technical initialisms/acronyms carry `full_name` expansions; **326** brands, researcher surnames, and metaphors set `is_acronym=false` with zero fabricated backronyms.
- **Official Pronunciation Provenance**: **353 / 407** entries carry explicit `pronunciation_source` citations (creator talks, official FAQs, engineering conventions), and **86 / 407** entries link directly to primary keynote or interview videos via `reference_video_url`.

| Partition (`primary_topic`) | Localized Labels (ZH / JA / KO) | Primary Terms (Total) | Five-Locale Partition Hubs |
| :--- | :--- | :--- | :--- |
| **AI & Agents** (`ai-agents`) | 大模型与智能体 / 生成AI・エージェント / AI·에이전트 | **187** (248 incl. cross-listed) | [EN](https://hhd.mykkai.com/en/topics/ai-agents/) · [JA](https://hhd.mykkai.com/ja/topics/ai-agents/) · [KO](https://hhd.mykkai.com/ko/topics/ai-agents/) · [ZH-TW](https://hhd.mykkai.com/zh-tw/topics/ai-agents/) · [ZH-CN](https://hhd.mykkai.com/topics/ai-agents/) |
| **Robotics & Embodied AI** (`embodied-robotics`) | 具身智能与机器人 / 身体性AI・ロボティクス / 로보틱스·피지컬 AI | **7** (14 incl. cross-listed) | [EN](https://hhd.mykkai.com/en/topics/embodied-robotics/) · [JA](https://hhd.mykkai.com/ja/topics/embodied-robotics/) · [KO](https://hhd.mykkai.com/ko/topics/embodied-robotics/) · [ZH-TW](https://hhd.mykkai.com/zh-tw/topics/embodied-robotics/) · [ZH-CN](https://hhd.mykkai.com/topics/embodied-robotics/) |
| **Chips & Deep Tech** (`chips-frontier`) | 芯片算力与前沿硬科技 / 半導体・先端ハード / 반도체·딥테크 | **23** (31 incl. cross-listed) | [EN](https://hhd.mykkai.com/en/topics/chips-frontier/) · [JA](https://hhd.mykkai.com/ja/topics/chips-frontier/) · [KO](https://hhd.mykkai.com/ko/topics/chips-frontier/) · [ZH-TW](https://hhd.mykkai.com/zh-tw/topics/chips-frontier/) · [ZH-CN](https://hhd.mykkai.com/topics/chips-frontier/) |
| **Hardware & EVs** (`hardware-ev`) | 智能硬件与新造车 / ハード・次世代EV / 하드웨어·모빌리티 | **8** (14 incl. cross-listed) | [EN](https://hhd.mykkai.com/en/topics/hardware-ev/) · [JA](https://hhd.mykkai.com/ja/topics/hardware-ev/) · [KO](https://hhd.mykkai.com/ko/topics/hardware-ev/) · [ZH-TW](https://hhd.mykkai.com/zh-tw/topics/hardware-ev/) · [ZH-CN](https://hhd.mykkai.com/topics/hardware-ev/) |
| **Dev & Open Infra** (`dev-infra`) | 开发与开源基建 / 開発・OSS基盤 / 개발·오픈 인프라 | **114** (128 incl. cross-listed) | [EN](https://hhd.mykkai.com/en/topics/dev-infra/) · [JA](https://hhd.mykkai.com/ja/topics/dev-infra/) · [KO](https://hhd.mykkai.com/ko/topics/dev-infra/) · [ZH-TW](https://hhd.mykkai.com/zh-tw/topics/dev-infra/) · [ZH-CN](https://hhd.mykkai.com/topics/dev-infra/) |
| **Tech & Fintech Brands** (`tech-brands`) | 新锐科技与商业品牌 / テック企業・金融 / 테크·핀테크 브랜드 | **39** (59 incl. cross-listed) | [EN](https://hhd.mykkai.com/en/topics/tech-brands/) · [JA](https://hhd.mykkai.com/ja/topics/tech-brands/) · [KO](https://hhd.mykkai.com/ko/topics/tech-brands/) · [ZH-TW](https://hhd.mykkai.com/zh-tw/topics/tech-brands/) · [ZH-CN](https://hhd.mykkai.com/topics/tech-brands/) |
| **Finance & Quant** (`finance-quant`) | 金融与量化 / 金融・クオンツ / 금융·퀀트 | **14** (14 incl. cross-listed) | [EN](https://hhd.mykkai.com/en/topics/finance-quant/) · [JA](https://hhd.mykkai.com/ja/topics/finance-quant/) · [KO](https://hhd.mykkai.com/ko/topics/finance-quant/) · [ZH-TW](https://hhd.mykkai.com/zh-tw/topics/finance-quant/) · [ZH-CN](https://hhd.mykkai.com/topics/finance-quant/) |
| **Industrial & CAD** (`industrial-cad`) | 工业工程与 CAD / 工業設計・CAD / 산업공학·CAD | **15** (15 incl. cross-listed) | [EN](https://hhd.mykkai.com/en/topics/industrial-cad/) · [JA](https://hhd.mykkai.com/ja/topics/industrial-cad/) · [KO](https://hhd.mykkai.com/ko/topics/industrial-cad/) · [ZH-TW](https://hhd.mykkai.com/zh-tw/topics/industrial-cad/) · [ZH-CN](https://hhd.mykkai.com/topics/industrial-cad/) |

---

## 25 High-Friction Tech & AI Terms Engineers Mispronounce Most Often

| Term | IPA | US Stressed Respelling | JA Katakana / KO Hangul | Common Mispronunciation Trap to Avoid | Five-Locale Audio & Breakdown Pages |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Qwen** | `/kwen/` | `KWEN` | クウェン / 퀜 | QUEEN (/kwiːn/) or spelling Q-W-E-N | [EN](https://hhd.mykkai.com/en/pronounce/qwen/) · [JA](https://hhd.mykkai.com/ja/pronounce/qwen/) · [KO](https://hhd.mykkai.com/ko/pronounce/qwen/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/qwen/) · [CN](https://hhd.mykkai.com/pronounce/qwen/) |
| **Claude** | `/klɔːd/` | `KLAWD` | クロード / 클로드 | CLOUD (/klaʊd/) or CLOD (short o) | [EN](https://hhd.mykkai.com/en/pronounce/claude/) · [JA](https://hhd.mykkai.com/ja/pronounce/claude/) · [KO](https://hhd.mykkai.com/ko/pronounce/claude/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/claude/) · [CN](https://hhd.mykkai.com/pronounce/claude/) |
| **Anthropic** | `/ænˈθrɑːpɪk/` | `an-THROP-ik` | アンソロピック / 앤스로픽 | AN-tro-pik or hard t instead of th | [EN](https://hhd.mykkai.com/en/pronounce/anthropic/) · [JA](https://hhd.mykkai.com/ja/pronounce/anthropic/) · [KO](https://hhd.mykkai.com/ko/pronounce/anthropic/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/anthropic/) · [CN](https://hhd.mykkai.com/pronounce/anthropic/) |
| **Dario Amodei** | `/ˈdɑːrioʊ ˌæməˈdeɪi/` | `DAR-ee-oh am-uh-DAY-ee` | ダリオ・アモデイ / 다리오 아모데이 | am-oh-DEE (dropping the final ee) | [EN](https://hhd.mykkai.com/en/pronounce/dario-amodei/) · [JA](https://hhd.mykkai.com/ja/pronounce/dario-amodei/) · [KO](https://hhd.mykkai.com/ko/pronounce/dario-amodei/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/dario-amodei/) · [CN](https://hhd.mykkai.com/pronounce/dario-amodei/) |
| **Nebius** | `/ˈnebiəs/` | `NEB-ee-us` | ネビウス / 네비우스 | NEE-bee-us (long ee start) | [EN](https://hhd.mykkai.com/en/pronounce/nebius/) · [JA](https://hhd.mykkai.com/ja/pronounce/nebius/) · [KO](https://hhd.mykkai.com/ko/pronounce/nebius/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/nebius/) · [CN](https://hhd.mykkai.com/pronounce/nebius/) |
| **vLLM** | `/viː el el ˈem/` | `vee-el-el-EM` | ブイ・エル・エル・エム / 브이엘엘엠 | VELLUM or VLUM as one word | [EN](https://hhd.mykkai.com/en/pronounce/vllm/) · [JA](https://hhd.mykkai.com/ja/pronounce/vllm/) · [KO](https://hhd.mykkai.com/ko/pronounce/vllm/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/vllm/) · [CN](https://hhd.mykkai.com/pronounce/vllm/) |
| **SGLang** | `/ˌes dʒiː ˈlæŋ/` | `es-jee-LANG` | エス・ジー・ラング / 에스지랭 | SLANG or S-G-long | [EN](https://hhd.mykkai.com/en/pronounce/sglang/) · [JA](https://hhd.mykkai.com/ja/pronounce/sglang/) · [KO](https://hhd.mykkai.com/ko/pronounce/sglang/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/sglang/) · [CN](https://hhd.mykkai.com/pronounce/sglang/) |
| **FAISS** | `/feɪs/` | `FAYSS` | フェイス / 페이스 | FYCE (rhyming with ice) or F-A-I-S-S | [EN](https://hhd.mykkai.com/en/pronounce/faiss/) · [JA](https://hhd.mykkai.com/ja/pronounce/faiss/) · [KO](https://hhd.mykkai.com/ko/pronounce/faiss/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/faiss/) · [CN](https://hhd.mykkai.com/pronounce/faiss/) |
| **Kaggle** | `/ˈkæɡəl/` | `KAG-ul` | カグル / 캐글 | KAY-gul (long a) or KAH-gul | [EN](https://hhd.mykkai.com/en/pronounce/kaggle/) · [JA](https://hhd.mykkai.com/ja/pronounce/kaggle/) · [KO](https://hhd.mykkai.com/ko/pronounce/kaggle/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/kaggle/) · [CN](https://hhd.mykkai.com/pronounce/kaggle/) |
| **Supabase** | `/ˈsuːpəbeɪs/` | `SOO-puh-bayss` | スーパーベース / 수퍼베이스 | SUP-uh-bayss (short u like supper) | [EN](https://hhd.mykkai.com/en/pronounce/supabase/) · [JA](https://hhd.mykkai.com/ja/pronounce/supabase/) · [KO](https://hhd.mykkai.com/ko/pronounce/supabase/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/supabase/) · [CN](https://hhd.mykkai.com/pronounce/supabase/) |
| **Shadcn** | `/ʃæd siːˈɛn/` | `shad-see-EN` | シャッドシーエヌ / 섀드씨엔 | SHAD-kin, SHAD-sen, or SHADE-can | [EN](https://hhd.mykkai.com/en/pronounce/shadcn/) · [JA](https://hhd.mykkai.com/ja/pronounce/shadcn/) · [KO](https://hhd.mykkai.com/ko/pronounce/shadcn/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/shadcn/) · [CN](https://hhd.mykkai.com/pronounce/shadcn/) |
| **Kubectl** | `/ˌkjuːbkənˈtroʊl/` | `kyoob-kun-TROL` | キューブコントロール / 큐브컨트롤 | koo-BEK-tul (awkward literal spelling) | [EN](https://hhd.mykkai.com/en/pronounce/kubectl/) · [JA](https://hhd.mykkai.com/ja/pronounce/kubectl/) · [KO](https://hhd.mykkai.com/ko/pronounce/kubectl/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/kubectl/) · [CN](https://hhd.mykkai.com/pronounce/kubectl/) |
| **PostgreSQL** | `/ˈpoʊstɡres kjuː el/` | `POHST-gres kyoo-EL` | ポストグレスキューエル / 포스트그레스큐엘 | post-GREE-skwul (extra ee vowel) | [EN](https://hhd.mykkai.com/en/pronounce/postgresql/) · [JA](https://hhd.mykkai.com/ja/pronounce/postgresql/) · [KO](https://hhd.mykkai.com/ko/pronounce/postgresql/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/postgresql/) · [CN](https://hhd.mykkai.com/pronounce/postgresql/) |
| **OAuth** | `/ˈoʊɔːθ/` | `OH-awth` | オーオース / 오오스 | oh-OWTH (rhyming with mouth) | [EN](https://hhd.mykkai.com/en/pronounce/oauth/) · [JA](https://hhd.mykkai.com/ja/pronounce/oauth/) · [KO](https://hhd.mykkai.com/ko/pronounce/oauth/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/oauth/) · [CN](https://hhd.mykkai.com/pronounce/oauth/) |
| **Nginx** | `/ˈendʒɪn eks/` | `EN-jin EKS` | エンジンエックス / 엔진엑스 | EN-jinks or n-GINKS (classic slip) | [EN](https://hhd.mykkai.com/en/pronounce/nginx/) · [JA](https://hhd.mykkai.com/ja/pronounce/nginx/) · [KO](https://hhd.mykkai.com/ko/pronounce/nginx/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/nginx/) · [CN](https://hhd.mykkai.com/pronounce/nginx/) |
| **Godot** | `/ɡəˈdoʊ/` | `guh-DOH` | ゴドー / 고도 | GO-dot (pronouncing the silent t) | [EN](https://hhd.mykkai.com/en/pronounce/godot/) · [JA](https://hhd.mykkai.com/ja/pronounce/godot/) · [KO](https://hhd.mykkai.com/ko/pronounce/godot/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/godot/) · [CN](https://hhd.mykkai.com/pronounce/godot/) |
| **Vite** | `/viːt/` | `VEET` | ヴィート / 비트 | VYTE (rhyming with bite or byte) | [EN](https://hhd.mykkai.com/en/pronounce/vite/) · [JA](https://hhd.mykkai.com/ja/pronounce/vite/) · [KO](https://hhd.mykkai.com/ko/pronounce/vite/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/vite/) · [CN](https://hhd.mykkai.com/pronounce/vite/) |
| **YAML** | `/ˈjæməl/` | `YAM-ul` | ヤムル / 야믈 | YAH-mul or spelling Y-A-M-L | [EN](https://hhd.mykkai.com/en/pronounce/yaml/) · [JA](https://hhd.mykkai.com/ja/pronounce/yaml/) · [KO](https://hhd.mykkai.com/ko/pronounce/yaml/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/yaml/) · [CN](https://hhd.mykkai.com/pronounce/yaml/) |
| **Parquet** | `/pɑːrˈkeɪ/` | `par-KAY` | パーケ / 파케이 | PAR-ket (pronouncing the silent t) | [EN](https://hhd.mykkai.com/en/pronounce/parquet/) · [JA](https://hhd.mykkai.com/ja/pronounce/parquet/) · [KO](https://hhd.mykkai.com/ko/pronounce/parquet/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/parquet/) · [CN](https://hhd.mykkai.com/pronounce/parquet/) |
| **arXiv** | `/ˈɑːrkaɪv/` | `AR-kyve` | アーカイブ / 아카이브 | AR-ksiv or A-R-X-I-V (classic slip) | [EN](https://hhd.mykkai.com/en/pronounce/arxiv/) · [JA](https://hhd.mykkai.com/ja/pronounce/arxiv/) · [KO](https://hhd.mykkai.com/ko/pronounce/arxiv/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/arxiv/) · [CN](https://hhd.mykkai.com/pronounce/arxiv/) |
| **LaTeX** | `/ˈleɪtek/` | `LAY-tek` | ラテック / 레이텍 | LAY-teks (like latex paint or gloves) | [EN](https://hhd.mykkai.com/en/pronounce/latex/) · [JA](https://hhd.mykkai.com/ja/pronounce/latex/) · [KO](https://hhd.mykkai.com/ko/pronounce/latex/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/latex/) · [CN](https://hhd.mykkai.com/pronounce/latex/) |
| **Euler** | `/ˈɔɪlər/` | `OY-ler` | オイラー / 오일러 | YOO-ler (classic spelling trap) | [EN](https://hhd.mykkai.com/en/pronounce/euler/) · [JA](https://hhd.mykkai.com/ja/pronounce/euler/) · [KO](https://hhd.mykkai.com/ko/pronounce/euler/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/euler/) · [CN](https://hhd.mykkai.com/pronounce/euler/) |
| **Dirichlet** | `/ˌdɪrɪˈʃleɪ/` | `deer-ih-SHLAY` | ディリクレ / 디리슐레 | dih-RIK-let (pronouncing hard t) | [EN](https://hhd.mykkai.com/en/pronounce/dirichlet/) · [JA](https://hhd.mykkai.com/ja/pronounce/dirichlet/) · [KO](https://hhd.mykkai.com/ko/pronounce/dirichlet/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/dirichlet/) · [CN](https://hhd.mykkai.com/pronounce/dirichlet/) |
| **SwiGLU** | `/ˈswɪɡluː/` | `SWIG-loo` | スウィグルー / 스위글루 | swee-jee-el-YOO (spelling GLU) | [EN](https://hhd.mykkai.com/en/pronounce/swiglu/) · [JA](https://hhd.mykkai.com/ja/pronounce/swiglu/) · [KO](https://hhd.mykkai.com/ko/pronounce/swiglu/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/swiglu/) · [CN](https://hhd.mykkai.com/pronounce/swiglu/) |
| **CoWoS** | `/ˈkoʊwɑːs/` | `KOH-woss` | コウォス / 코워스 | KOW-ohs (like cow) or C-O-W-O-S | [EN](https://hhd.mykkai.com/en/pronounce/cowos/) · [JA](https://hhd.mykkai.com/ja/pronounce/cowos/) · [KO](https://hhd.mykkai.com/ko/pronounce/cowos/) · [TW](https://hhd.mykkai.com/zh-tw/pronounce/cowos/) · [CN](https://hhd.mykkai.com/pronounce/cowos/) |

---

## CSV Schema (`tech-pronunciations-407.csv`)

Every row in `tech-pronunciations-407.csv` follows strict RFC-4180 CSV escaping with **18 columns**:

| Column | Type | Description |
| :--- | :--- | :--- |
| `slug` | `string` | Canonical lowercase URL slug (`anthropic`, `vllm`, `dario-amodei`, `abaqus`) |
| `term` | `string` | Official display casing (`Anthropic`, `vLLM`, `Dario Amodei`, `Abaqus`) |
| `ipa` | `string` | General American IPA transcription enclosed in slashes |
| `us_respelling` | `string` | Syllable-broken phonetic guide with `UPPERCASE` primary stress |
| `ja_katakana` | `string` | Practical Japanese katakana reading used in technical discussions |
| `ja_accent_type` | `string` | Tokyo pitch-accent classification (`頭高型`, `中高型`, `平板型`, etc.) |
| `ko_hangul` | `string` | Practical Korean Hangul reading aligned with developer usage |
| `primary_topic` | `string` | Active 8-partition slug (`ai-agents`, `dev-infra`, `tech-brands`, `chips-frontier`, `industrial-cad`, `finance-quant`, `hardware-ev`, `embodied-robotics`) |
| `category` | `string` | High-level 4-way grouping (`models`, `agents`, `companies`, `infra`) |
| `is_acronym` | `boolean` | `true` strictly for verified technical acronyms/initialisms (`81` terms); `false` otherwise |
| `full_name` | `string` | Verified expansion when `is_acronym=true`; empty string when `false` |
| `pronunciation_source` | `string` | Explicit official pronunciation provenance note (`353` terms populated) |
| `reference_video_url` | `string` | Primary keynote, founder interview, or official talk URL (`86` terms populated) |
| `en_url` | `string` | English audio & stress breakdown page (`https://hhd.mykkai.com/en/pronounce/<slug>/`) |
| `ja_url` | `string` | Japanese katakana & pitch-accent audio page (`https://hhd.mykkai.com/ja/pronounce/<slug>/`) |
| `ko_url` | `string` | Korean Hangul stress & audio page (`https://hhd.mykkai.com/ko/pronounce/<slug>/`) |
| `zhtw_url` | `string` | Traditional Chinese audio & guide page (`https://hhd.mykkai.com/zh-tw/pronounce/<slug>/`) |
| `zhcn_url` | `string` | Simplified Chinese audio & guide page (`https://hhd.mykkai.com/pronounce/<slug>/`) |

---

## Quick Usage (Python & Node.js)

```python
import csv

with open("tech-pronunciations-407.csv", encoding="utf-8") as f:
    lexicon = {row["slug"]: row for row in csv.DictReader(f)}

item = lexicon["faiss"]
print(item["term"], item["ipa"], item["us_respelling"], item["pronunciation_source"])
# FAISS /feɪs/ FAYSS ...
```

```javascript
import fs from 'node:fs';

const data = JSON.parse(fs.readFileSync('./tech-pronunciations-407.json', 'utf8'));
console.log(data.stats.totalTerms, data.partitions.length);
// 407 8
```

---

## License & Attribution (CC BY 4.0)

This dataset (`tech-pronunciations-407.csv`, `tech-pronunciations-407.json`, and accompanying documentation) is licensed under the **Creative Commons Attribution 4.0 International License ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))**.

You are free to share, adapt, and build commercial or open-source developer tools, Slack/Discord bots, IDE hover extensions, ASR/TTS evaluation scripts, and onboarding handbooks upon this data, provided you include clear attribution linking back to **SayAI & Tech / 好好读 (https://hhd.mykkai.com/)** (or the corresponding locale edition such as https://hhd.mykkai.com/en/ or https://hhd.mykkai.com/ja/).

Recommended attribution line:

> Pronunciation & IPA data from **SayAI & Tech / 好好读** (https://hhd.mykkai.com/en/), licensed under CC BY 4.0.
