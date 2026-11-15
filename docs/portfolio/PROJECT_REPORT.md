# Void CDS Lite

## Guideline grounded evidence retrieval for type 2 diabetes

**Project report | Team Void | [GitHub repository](https://github.com/nayra-ahmedaraby/void-cds-lite)**

Void CDS Lite is a Streamlit prototype that answers questions against diabetes guidelines and shows the source passage, section, and page behind each answer. It combines dense semantic search with BM25 keyword retrieval, then checks quoted excerpts against the retrieved text. The system is designed for guideline level reference. It does not diagnose, score an individual patient's risk, or provide doses.

The public repository currently contains two World Health Organization sources and a 93 chunk index. The evaluation report records an earlier three source run that also included NICE NG28. Its benchmark figures are useful project evidence, but they are not reproducible from the two source public build alone.

## Application in dark mode

![A retrieved WHO passage and its page citation in the dark mode application](assets/answer-citation-focus.png)

The screenshot shows a local session without a generation API key. In that configuration the app quotes retrieved passages directly. The sidebar states that the semantic topic gate is off, so results from this local fallback should not be confused with the provider backed benchmark below.

## What the system does

The prototype addresses a practical retrieval problem: a plausible answer is difficult to trust when a reviewer cannot trace it to the source. Void CDS Lite makes the evidence visible before the answer is generated, keeps citations tied to source chunks, and refuses selected unsafe, out of scope, or unsupported questions.

The workspace contains seven pages: Ask, Evidence library, Evaluation, Guardrails, Units, Architecture, and History. The Ask page presents retrieved evidence beside the answer. A citation can open its source PDF at the cited page. History is session scoped and stores questions rather than patient records.

## Request pipeline

1. **Classify scope and safety.** R1, R3, and R4 are decided before retrieval for unsafe or urgent content, populations outside the indexed group, and topics outside the frozen project scope.
2. **Normalize units.** The index and incoming query normalize common glucose and HbA1c units. Published value pairs take precedence over arithmetic when the source provides them.
3. **Retrieve evidence.** BGE small dense embeddings find semantic matches while BM25 catches exact numbers, terms, and recommendation language.
4. **Fuse and filter.** Reciprocal rank fusion combines the retrieval lists. Population metadata and a similarity floor are applied before the top passages are shown.
5. **Generate or extract.** With a configured provider key, the model returns claims that point to chunk IDs and verbatim excerpts. Without a key, the app uses an extractive fallback.
6. **Verify citations.** Each excerpt is checked against its source chunk. Unsupported excerpts are dropped rather than presented as citations.

![The architecture page shows the safety, retrieval, evidence floor, generation, and verification stages](assets/architecture-focus.png)

The system separates safety checks that depend on the question from evidence checks that depend on retrieval. Dense search helps with paraphrases; BM25 helps with exact values such as diagnostic thresholds. The fused ranking is intended to retain both kinds of evidence.

## Safety and evidence boundaries

![The guardrails page shows the four refusal tiers and why an evidence floor alone is insufficient](assets/guardrails-focus.png)

| Tier | Decision | When it applies |
| --- | --- | --- |
| R1 | Refuse before retrieval | Unsafe or urgent requests |
| R2 | Refuse for insufficient evidence | No retrieved passage clears the evidence checks |
| R3 | Refuse for population | The requested population is outside the indexed guidelines |
| R4 | Refuse for topic scope | The question is outside the project's declared topic |

The app is guideline grounded, not diagnostic. It has no patient record, individual risk score, or dosing flow. The public build indexes WHO HEARTS-D (2020) and the WHO second and third line medicines guideline (2018). NICE NG28 is deliberately absent from the public repository under the project's restricted handling policy; its PDF, index, and extracted text should not be added to public assets.

## Evaluation snapshot

The repository's 39 question evaluation report records these results:

| Measure | Reported result | Reading |
| --- | ---: | --- |
| Recall at 5, dense retrieval | 0.56 | Baseline retrieval mode |
| Recall at 5, hybrid retrieval | 0.74 | Dense plus BM25 with rank fusion |
| Answers citing a labelled gold passage | 20 / 23 (87%) | Passage retrieval and answer attribution |
| Citation resolves to the quoted chunk | 51 / 51 (100%) | Citation wiring check |
| Mean faithfulness | 0.95 | Provider backed evaluation answers |
| False answers on negative questions | 0 / 12 | Full evaluation run with the topic gate active |
| Over refusals on positive questions | 2 / 25 | Reported alongside the negative result |
| Mean change in P@5 across unit variants | 0.040 | Evaluation target was at most 0.05 |

These figures come from the historical three source evaluation described in [`eval/report.md`](../../eval/report.md), which includes WHO HEARTS-D, WHO 2018, and NICE NG28. That report identifies Gemini as the answer provider. The current public build contains the two WHO sources only, so cross source questions and results that depend on NICE cannot be reproduced from this checkout. The report also notes that most generation responses were replayed from cache.

The retrieval ablation and evaluation harness are in [`src/evaluate.py`](../../src/evaluate.py). The report keeps metrics by question class rather than hiding weaker categories in a pooled average. It calls out cross source retrieval and multi document retrieval as areas for improvement.

## Implementation

| Layer | Implementation |
| --- | --- |
| Interface | Streamlit, custom light and dark themes, seven workspace pages |
| Ingestion | PyMuPDF extraction, section aware chunking, metadata and unit normalization |
| Embeddings | BAAI/bge-small-en-v1.5 |
| Retrieval | NumPy cosine search, in process BM25, reciprocal rank fusion, population filtering |
| Vector store | NumPy by default; Chroma is an optional backend |
| Generation | Anthropic, Gemini, or Groq when configured; extractive fallback without a provider key |
| Verification | Quoted excerpts re-read from their cited source chunks |

The implementation is organized around [`src/pipeline.py`](../../src/pipeline.py), with retrieval, generation, safety, and PDF page viewing in separate modules. The public source registry and redistribution handling are documented in [`sources.json`](../../sources.json). The project architecture and measured tradeoffs are in [`ARCHITECTURE.md`](../../ARCHITECTURE.md).

## Running the demo

From the repository root:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:PYTHONUTF8 = '1'
.\.venv\Scripts\python.exe -m streamlit run app.py
```

The current local capture has no answer provider key, so it runs in extractive mode. Provider keys belong in a local `.env` file or deployment secrets. Never commit `.env` or paste API keys into a public issue or README. The BGE model must be available in the local Hugging Face cache or downloadable on first use.

## Sources and project links

- [WHO HEARTS-D 2020](https://www.who.int/publications/i/item/who-ucn-ncd-20.1)
- [WHO second and third line medicines guideline 2018](https://apps.who.int/iris/handle/10665/272433)
- [Architecture and design decisions](../../ARCHITECTURE.md)
- [Evaluation report and dataset](../../eval/report.md)
- [Project repository](https://github.com/nayra-ahmedaraby/void-cds-lite)

**Clinical scope:** guideline reference only. This prototype supports clinical judgment and does not replace it.
