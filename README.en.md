# Detecting internal contradictions in court rulings

[Português](README.md) | **English**

Code, artifacts and results of the undergraduate thesis *Detecção Automática de Contradições Internas em Decisões Judiciais por Mineração de Argumentos e Inferência de Linguagem Natural* (Automatic Detection of Internal Contradictions in Court Rulings through Argumentation Mining and Natural Language Inference), Computer Science, UNIPÊ, Brazil, 2026.

The study evaluates whether combining Argumentation Mining (MA, its acronym in Portuguese) and Natural Language Inference (NLI) detects internal contradictions in rulings of Brazil's Superior Court of Justice (STJ) better than a baseline of similarity and rules. The hypothesis was that the approach would reach an F1 of at least 0.75 and outperform the baseline.

**Authors:** Pedro Ernesto de A. K. Vogado, Rafael Andrade Mendes and Anna Carolina Campos de A. V.
**Advisor:** Edkallenn Lima

The rulings are in Portuguese, and so are the prompts, the code comments, the data labels and the documents linked from this page.

## Results at a glance

- **Synthetic contradictions** (400 rulings): the proposed approach (C) reached an F1 of **0.902 at the decision level**, above the target and the baseline (0.495), but **0.412 at the pair level**, below the target. 89.5% of the inserted contradictions fall into two categories (CDF-1 and CE-2), so this result does not generalize to the others.
- **Court label** (200 rulings, decision level only): C reached an F1 of **0.353**, below the 0.667 obtained by flagging every ruling. Of the 100 contradictions recognized by the STJ, only 22 were internal to the ruling.
- **Argumentation Mining:** the pair selection, partly done by rule (structural pairs), keeps 8.6% of all pairs of propositions and reaches the same 175 of the 200 synthetic contradictions that all pairs reach.
- **Human review** of a sample of the outputs on the court corpus: of the 19 contradictions flagged, 6 were considered genuine, 6 partially valid and 7 incorrect.

The hypothesis held only on the synthetic set and at the decision level. The full tables are in [`docs/resultados/`](docs/resultados/), and the limitations are [below](#limitations).

The language models used (Claude Haiku 5.5, Claude Sonnet 5.5, mDeBERTa-v3 and paraphrase-multilingual-mpnet) are listed in [Models used](#models-used).

## How the system works

The pipeline takes the text of a ruling and returns pairs of excerpts that contradict each other, with the category and a justification.

A ruling has four parts, which the code and the data name in Portuguese: the headnote (*ementa*), the report of the case (*relatório*), the reasoning (*fundamentação*) and the operative part, which states the outcome (*dispositivo*).

1. **Preprocessing** ([`src/preprocess.py`](src/preprocess.py)): normalizes encoding and whitespace, removes headers, footers, electronic signatures and the identification of parties and lawyers, and splits the text into sentences.
2. **Segmentation** ([`src/segment.py`](src/segment.py)): separates headnote, report, reasoning and operative part using rules over the section titles of the full text and the closing formulas of the opinion.
3. **Proposition identification** ([`src/argmining.py`](src/argmining.py), prompt [`proposicoes.md`](src/prompts/proposicoes.md)): an LLM extracts from each segment the statements that assert a fact, a thesis, a conclusion or a decision. Positions in the text are computed in code; a proposition that does not appear literally in the segment is discarded.
4. **Pair selection** ([`src/argmining.py`](src/argmining.py), prompt [`pares.md`](src/prompts/pares.md)): the LLM indicates the pairs connected in the judge's reasoning. The selection also includes, by rule, the **structural pairs** required by the taxonomy: conclusions of the reasoning × operative part, and headnote × operative part.
5. **Classification** ([`src/nli.py`](src/nli.py), prompt [`nli.md`](src/prompts/nli.md)): the LLM decides, in batches of 10 pairs, whether each pair is contradictory, with the category and the justification.

The prompts in [`src/prompts/`](src/prompts/) are exactly the ones used in the experiment: the whole file, including its first line, is sent to the model, with `{{categorias}}` and `{{exemplos}}` replaced by the target categories and the few-shot examples. [`nli_v2.md`](src/prompts/nli_v2.md) was used only in the supplementary analysis described in [Results](#supplementary-analysis-prompt-v2).

### Configurations compared

| | System (`--sistemas`) | Pairs classified | Classifier |
|---|---|---|---|
| A | `baseline` | all sentence pairs with similarity above a threshold | negation and antonym rules ([`src/baseline.py`](src/baseline.py)) |
| B | `todos+llm` | among all pairs of propositions, the most similar ones, in the same number that MA selects for each ruling | LLM |
| C | `am+llm` | pairs from Argumentation Mining (proposed approach) | LLM |
| D | `am+nli-local` | same as C | local NLI model, no LLM |

B and C classify the same number of pairs with the same model, which isolates the effect of the selection. C and D use the same pairs, which isolates the effect of the classifier.

## Models used

| Use | Model |
|---|---|
| Proposition identification and pair selection, in B, C and D (in B, the selection only sets how many pairs to classify) | Claude Haiku 5.5 (`claude-haiku-5-5`), Anthropic API |
| Classification, in B and C | Claude Sonnet 5.5 (`claude-sonnet-5-5`), Anthropic API |
| Classification, in D | [`MoritzLaurer/mDeBERTa-v3-base-xnli-multilingual-nli-2mil7`](https://huggingface.co/MoritzLaurer/mDeBERTa-v3-base-xnli-multilingual-nli-2mil7), revision `b5113eb` |
| Similarity, in A and in the selection of B | [`sentence-transformers/paraphrase-multilingual-mpnet-base-v2`](https://huggingface.co/sentence-transformers/paraphrase-multilingual-mpnet-base-v2) |

The LLMs were called with `medium` reasoning effort and up to 16,000 output tokens. These models do not accept the `temperature` parameter, so a new run may give different answers. The numbers in the article come from the responses stored in the local cache of [`src/llm.py`](src/llm.py), which is not published because it contains the texts of the rulings.

## Taxonomy

The categories were defined from arts. 489, § 1, and 1,022 of the Brazilian Code of Civil Procedure (CPC/2015) and from a sample of motions for clarification (*embargos de declaração*) granted because of a contradiction. The full definition, with fictitious examples, is in [`docs/GUIA_ANOTACAO.md`](docs/GUIA_ANOTACAO.md) and in [`src/contratos.py`](src/contratos.py).

| Code | Name | Where it is evaluated |
|---|---|---|
| CDF-1 | Inverted conclusion (reasoning × operative part) | synthetic and court |
| CDF-2 | Incompatible scope (reasoning × operative part) | court; no synthetic base ruling admitted the insertion rule |
| CIF-1 | Fact-law contradiction | out of scope: it is a flaw in the reasoning |
| CIF-2 | Contradiction between premises | synthetic and court |
| CIF-3 | Normative contradiction | synthetic and court |
| CIL-1 | *Non sequitur* | out of scope: it is a flaw in the reasoning |
| CIL-2 | Conditional contradiction | court, decision level only |
| CE-1 | Report × reasoning | synthetic and court |
| CE-2 | Headnote × operative part | synthetic and court |

## Evaluation

There are two evaluations, neither of them with manual annotation of excerpts.

**1. Court label.** 200 rulings challenged by a motion for clarification: 100 in which the STJ recognized the contradiction when deciding the motion, and 100 in which the contradiction was alleged and rejected. The court says whether there was a contradiction, but not where, so this evaluation is at the decision level only.

**2. Synthetic contradictions.** 400 rulings with no alleged contradiction. The base rulings are visited in random order (seed 42) and, until 200 have been altered, each one receives a contradiction of the applicable category used least so far, inserted by a fixed rule ([`src/sintetico.py`](src/sintetico.py)): the rule replaces an expression in the text with an incompatible one, for example "nego provimento" (appeal denied) with "dou provimento" (appeal granted) in the operative part (in CDF-1, the headnote is inverted as well). Base rulings to which no rule applies, and those left over after the 200, stay intact. Since the rule records both excerpts and the category, this evaluation also measures the pair level.

No ruling appears in both evaluations.

### Metrics

The definitions are in [`src/evaluate.py`](src/evaluate.py).

- **Pair level:** a prediction hits an inserted contradiction in two cases, with the excerpts in any order: (1) each predicted excerpt covers at least 50% of the characters of the corresponding gold excerpt; or (2) one side covers at least 50% of the altered sentence and the other is in the conflicting segment, without being the altered sentence itself. Case 1 alone is the strict criterion. Each contradiction matches at most one prediction; a second prediction that hits the same contradiction counts neither as a hit nor as a false positive, and the remaining contradiction predictions are false positives. Precision, recall and F1 are computed overall and by category.
- **Decision level:** a ruling is flagged if it has at least one contradiction prediction. In the synthetic set, it is positive if it received a contradiction; in the court corpus, if the contradiction was recognized. Accuracy is also reported for the court corpus.
- **MA coverage:** the fraction of inserted contradictions that can still be found after pair selection, and the fraction of pairs kept.

### Procedure

- 5-fold stratified cross-validation (seed 42): by category in the synthetic set and by label in the court corpus. The folds are in [`artefatos/`](artefatos/).
- The numbers are the mean and the standard deviation across the test folds. The counts added up over all folds are also in the result files.
- Few-shot examples for the classifier: up to 2 contradictions per category. In the synthetic set, they are drawn only from the training rulings of each fold; in the court corpus, they come from the synthetic set.
- Thresholds of A and D: chosen on the training rulings of each fold, by the highest F1 (by pair in the synthetic set, by decision in the court corpus).
- **Human review:** a legal specialist registered with the Brazilian Bar Association (OAB) reviewed the contradictions that C flagged in a random sample of 10% of the court test rulings (20 rulings, seed 42). C flagged 19 contradictions, in 5 of these rulings. Each one was rated as genuine, partially valid or incorrect, with the full ruling available. The guide used is in [`docs/GUIA_ANOTACAO.md`](docs/GUIA_ANOTACAO.md).
- **Segmentation:** measured by character against the program's own markup corrected by hand by the authors, on 30 rulings with a recognized contradiction, used to fix the rules, and on another 10 drawn outside that sample ([`docs/resultados/segmentacao.md`](docs/resultados/segmentacao.md)).

## Results

### Synthetic contradictions

Mean over the 5 folds; the deviations are in [`ablacao_sintetica.md`](docs/resultados/ablacao_sintetica.md). Flagging every ruling would give F1 = 0.667 at the decision level.

| | P (pair) | R (pair) | F1 (pair) | P (decision) | R (decision) | F1 (decision) |
|---|---|---|---|---|---|---|
| A: baseline | 0.001 | 0.005 | 0.001 | 0.569 | 0.495 | 0.495 |
| B: most similar pairs + LLM | 0.234 | 0.100 | 0.134 | 0.742 | 0.210 | 0.319 |
| C: MA + LLM | 0.274 | 0.840 | **0.412** | 0.905 | 0.900 | **0.902** |
| D: MA + local NLI | 0.098 | 0.775 | 0.173 | 0.532 | 0.985 | 0.690 |

At the pair level, C hit 82 of the 90 CDF-1 contradictions and 86 of the 89 CE-2 ones, and none of the 21 in CIF-2, CIF-3 and CE-1. Under the strict criterion, it found 115 of the 200; under the adopted criterion, 168.

Pair precision is a conservative estimate. Of the 464 false positives of C, 394 touch the altered sentence itself, that is, they repeat the inserted contradiction in pairs that do not meet the hit criterion, and only 33 are in intact rulings. In CDF-1, since the headnote is inverted along with the operative part, a pair between the headnote and the reasoning is also contradictory, but it is not in the gold standard and counts as a false positive. The error analysis by category is in [`erros_am+llm.md`](docs/resultados/erros_am+llm.md) and in the `erros_*.md` files of the other systems.

### Court label

Decision level, mean over the 5 folds ([`ablacao_tribunal.md`](docs/resultados/ablacao_tribunal.md)). Flagging every ruling would give P = 0.500, R = 1.000 and F1 = 0.667.

| | P | R | F1 | Accuracy | Flagged rulings (total) |
|---|---|---|---|---|---|
| A: baseline | 0.487 | 0.950 | 0.643 | 0.475 | 195 of 200 |
| B: most similar pairs + LLM | 0.905 | 0.160 | 0.262 | 0.570 | 18 of 200 |
| C: MA + LLM | 0.619 | 0.250 | 0.353 | 0.545 | 41 of 200 |
| D: MA + local NLI | 0.497 | 0.960 | 0.655 | 0.495 | 193 of 200 |

Each recognized contradiction was classified according to what the ruling on the motion says. The classification was done with the help of an LLM, following fixed rules, and checked by sampling, with no agreement measure. Only 22 of the 100 recognized contradictions were between two excerpts of the ruling itself, which is what the system looks for. Of the other 78, 50 were between the ruling and something outside it (case records, evidence, the appealed decision, another ruling), 8 were clerical errors, 13 were flaws in the reasoning and 7 could not be classified. C flagged 11 of the 22 internal ones ([`erros_tribunal.md`](docs/resultados/erros_tribunal.md)).

### Argumentation Mining

See [`ma.md`](docs/resultados/ma.md).

| Selection | Pairs | Fraction of all pairs | Reachable contradictions |
|---|---|---|---|
| Argumentation Mining | 14,021 | 8.6% | 175 of 200 |
| All pairs of propositions | 163,055 | 100% | 175 of 200 |
| The most similar, in the same number as MA | 14,021 | 8.6% | 23 of 200 |

The right-hand column is the coverage of the selection, that is, the most that classification can hit, and not the detection: of the 175 contradictions reached, C hit 168 (the pair recall of 0.840), and, of the 23, B hit 20 (0.100). The 25 missed contradictions are already lost in proposition identification, mostly in the categories that depend on amounts, dates and deadlines.

### Segmentation

On the 10 rulings drawn outside the sample used to fix the rules, character precision and recall were 1.000 in all four segments. On the 30 rulings of the sample, the result is also 1.000, but it is optimistic, because the rules were fixed using them; with the rules before the fix, measured on 27 of them, the operative part had P = 0.184 and R = 0.821 ([`segmentacao.md`](docs/resultados/segmentacao.md)).

### Human review

Of the 19 contradictions reviewed, 6 were genuine, 6 partially valid and 7 incorrect ([`revisao_am+llm.md`](docs/resultados/revisao_am+llm.md)). The 7 incorrect ones are in rulings on internal appeals (*agravo interno*) in which the opinion transcribes the appealed decision, and the classifier read the denial of the appeal as an inversion of the outcome.

### Supplementary analysis: prompt v2

After the review, configuration C was run again with [`nli_v2.md`](src/prompts/nli_v2.md), which adds two rules about transcribed decisions and internal appeals ([`scripts/nli_v2.py`](scripts/nli_v2.py)). Since the rules were written after seeing test rulings, this analysis does not replace the results above.

In the court corpus, only the 41 rulings that C flagged were reclassified. Assuming the others remain unflagged, F1 would drop from 0.355 to 0.250: v2 removed the 7 incorrect contradictions, but also 4 of the 6 genuine ones. These values aggregate the 200 test rulings: C flagged 41 and got 25 right, which gives P = 0.610 and F1 = 0.355. The court table shows the mean over the 5 folds (P = 0.619 and F1 = 0.353), and the values differ slightly because the number of flagged rulings varies from fold to fold (from 6 to 11). On a sample of 40 synthetic rulings, decision F1 went from 0.905 to 0.947 and pair F1 from 0.416 to 0.464 ([`nli_v2_tribunal.md`](docs/resultados/nli_v2_tribunal.md), [`nli_v2_sintetica.md`](docs/resultados/nli_v2_sintetica.md)).

### Cost

The two evaluations made 7,734 LLM calls and cost US$ 56.54: 2,537 MA calls with Haiku (US$ 2.98) and 5,197 classification calls with Sonnet (US$ 53.56). The supplementary analysis cost another US$ 4.72 (459 calls).

## Limitations

- The synthetic contradictions are inserted by local substitution and tend to be easier to detect than real ones.
- 179 of the 200 synthetic contradictions (89.5%) are CDF-1 or CE-2; CDF-2 received none, and CIF-2, CIF-3 and CE-1 add up to 21. The high F1 at the decision level does not generalize to the other categories.
- Part of the gain of C over B comes from the structural pairs that the selection includes by rule (reasoning × operative part and headnote × operative part). Since CDF-1 and CE-2 set exactly these segments against each other, the synthetic set favors this selection, and the effect of these pairs was not isolated from the pairs indicated by the model.
- The court corpus has 200 rulings, and the deviations across folds are of the same order as the differences between the LLM configurations. The court label also includes contradictions that are not internal to the ruling, and in 9 of the 100 recognized rulings the ruling on the motion dismisses the contradiction and grants the motion because of another defect, but the selection rule took them as positive. The classification of where each contradiction was located was done with the help of an LLM and checked by sampling, with no agreement measure.
- The human review was done by a single specialist and covers 19 contradictions in 5 rulings, so there is no measure of agreement between reviewers.
- The approach depends on proprietary models accessed through an API, with no temperature control.
- The corpus comes from a single court, from 2021 to 2025.

## Data

### Source

The corpus was collected from the [STJ Open Data Portal](https://dadosabertos.web.stj.jus.br), from the datasets "Íntegras de decisões terminativas e acórdãos do Diário da Justiça" (full texts of rulings) and "Espelhos de acórdãos" (ruling summaries), published under a Creative Commons Attribution license. The collection ([`src/collect/stj.py`](src/collect/stj.py)) considers the rulings on motions for clarification from all Sections of the court published from January 2021 to December 2025. Publication days are visited in random order (seed 42) until the targets are met. The target for recognized contradictions was not met, so all the ones in the period that had both texts were included; the rejected and negative ones come from the days drawn. The summaries of the Third and Fourth Panels are used to identify the class of the challenged ruling. The input text is the challenged ruling; the ruling on the motion is the source of the label.

### Selection criteria

- **reconhecida** (recognized): motion granted, with a headnote that states the contradiction in the challenged ruling (court positive);
- **rejeitada** (rejected): motion rejected in which the party alleged a contradiction (court negative);
- **negativa** (negative): motion rejected with no alleged contradiction (base of the synthetic set).

The collection gathered 732 rulings (116 recognized, 116 rejected and 500 negative) and discarded 316 cases without the challenged ruling or without text. For the evaluations, 200 court rulings were drawn, half of each label, along with 400 base rulings for the synthetic set ([`docs/resultados/corpus.md`](docs/resultados/corpus.md)).

### What is published

The rulings are public, but they contain the names of parties and lawyers. For this reason, this repository does **not** include the texts of the rulings, the predictions with justifications (which quote excerpts), the cache of LLM responses, the human review spreadsheet or the segmentation markup. What is in [`artefatos/`](artefatos/) has no ruling text:

- the criterion of each of the 732 rulings collected;
- the 200 court rulings with case number, reporting justice, date, STJ link and label, and the folds;
- the 400 synthetic base rulings with the STJ link, the inserted category, the gold standard (excerpt positions, category and a template sentence) and the folds.

Each ruling has the identifier `STJ-<registro>-<sequencial>`, and the link leads to the case page at the STJ. Each file is described in [`artefatos/README.md`](artefatos/README.md).

## Installation

Requires Python 3.11 or later; the tests run on Python 3.12.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"              # core and tests
pip install -e ".[baseline,local]"   # A and B (embeddings) and D (local NLI); the models come from Hugging Face on the first run
pip install -e ".[demo]"             # local demo
```

To check the installation (no test calls the API):

```bash
pytest
ruff check .
```

## Configuration

Copy `.env.example` to `.env` and fill in the Anthropic API key. `.env` is in `.gitignore`.

| Variable | Use | Value in `.env.example` |
|---|---|---|
| `LLM_API_KEY` | Anthropic API key (`ANTHROPIC_API_KEY` is also accepted) | |
| `LLM_WORKSPACE_ID` | only if the key does not belong to a specific workspace | |
| `LLM_MODEL` | default model, used when a step has no model of its own | `claude-opus-5-5` |
| `LLM_MODEL_MA` | model for proposition identification and pair selection | `claude-haiku-5-5` |
| `LLM_MODEL_NLI` | classification model | `claude-sonnet-5-5` |
| `LLM_TETO_USD` | maximum spend in US$, counting everything in the cache; empty = no cap | `50` |
| `LLM_CACHE_DIR` | folder of the response cache | not set (default `.cache/llm`) |
| `DATA_DIR` | default of `--dados` in the scripts; only works if exported in the terminal, because the scripts do not read it from `.env` | `./data` |

The experiment used `LLM_MODEL_MA` and `LLM_MODEL_NLI` with the values above. The cap is checked before each call: if the recorded spend plus the worst case of the call exceeds it, the run stops without calling. Since the full reproduction costs more than US$ 50, raise the cap before running everything. Every call goes through the disk cache, and repeating a command does not spend again.

## How to reproduce

The commands below redo the experiment from the start. The collection takes a few hours, and the LLM steps cost what is listed in the [Cost](#cost) section. If the STJ portal has not changed, the collection should arrive at the same rulings; the files in [`artefatos/`](artefatos/) can be used to check.

```bash
# 1. Collection (downloads are cached in data/stj/)
python -m src.collect.stj --desde 2021-01 --ate 2025-12 --saida data/decisoes.jsonl

# 2. Preprocessing and segmentation
python -m src.segment data/decisoes.jsonl data/segmentos.jsonl

# 3. The two evaluations: cut, synthetic contradictions and folds
python scripts/preparar_avaliacoes.py data/segmentos.jsonl data/decisoes.jsonl.criterios.jsonl \
    --saida data --max-tribunal 200 --max-sintetico 400 \
    --log data/decisoes.jsonl.log.jsonl --resumo docs/resultados/corpus.md

# 4. Ablation (--estimar only counts the LLM calls, at no cost)
python scripts/experimento.py --dados data/sintetico \
    --sistemas baseline todos+llm am+llm am+nli-local --max-pares-todos am --estimar
python scripts/experimento.py --dados data/sintetico \
    --sistemas baseline todos+llm am+llm am+nli-local --max-pares-todos am
python scripts/experimento.py --avaliacao tribunal --dados data/tribunal --exemplos data/sintetico \
    --sistemas baseline todos+llm am+llm am+nli-local --max-pares-todos am

# 5. Error analysis by category (no cost; repeat with the other systems)
python scripts/erros.py relatorio --sistema am+llm --dados data/sintetico

# 6. Human review: the spreadsheet is written to data/tribunal/revisao/am+llm.csv;
#    the version filled in by the specialist is saved as am+llm_especialista.csv
python scripts/erros.py amostra --sistema am+llm --dados data/tribunal
python scripts/erros.py consolidar data/tribunal/revisao/am+llm_especialista.csv

# 7. Supplementary analysis with prompt v2 (run --estimar first to see calls and cost)
python -m scripts.nli_v2 --avaliacao tribunal --dados data/tribunal --exemplos data/sintetico \
    --revisao data/tribunal/revisao/am+llm_especialista.csv
python -m scripts.nli_v2 --avaliacao sintetica --dados data/sintetico --n 40
```

The results go to `docs/resultados/`, and the predictions to `<dados>/resultados/<sistema>/fold<k>.jsonl`, that is, inside `data/sintetico/` or `data/tribunal/` (outside git). Two tables depend on handmade material that is not published, because it contains excerpts of the rulings: [`segmentacao.md`](docs/resultados/segmentacao.md), measured with [`scripts/gold_segmentacao.py`](scripts/gold_segmentacao.py) and [`scripts/avaliar_segmentacao.py`](scripts/avaliar_segmentacao.py) on the hand-checked markup; and [`erros_tribunal.md`](docs/resultados/erros_tribunal.md), generated by `scripts/erros.py tribunal` from the classification of each recognized contradiction and from a `data/tribunal/decisoes.jsonl` with the 200 court rulings, extracted from `data/decisoes.jsonl`.

To run the pipeline on a single ruling in plain text (uses the API), or to open the local demo:

```bash
python -m src.pipeline path/to/ruling.txt
streamlit run demo.py
```

## Structure

```
src/
  contratos.py     data formats between steps and the taxonomy
  collect/stj.py   collection from the STJ Open Data Portal
  preprocess.py    normalization and sentence splitting
  segment.py       headnote, report, reasoning and operative part
  argmining.py     propositions and pairs (Argumentation Mining)
  nli.py           classification by LLM and by local NLI
  baseline.py      similarity and rules (configuration A)
  sintetico.py     insertion of the synthetic contradictions
  splits.py        cross-validation folds
  evaluate.py      metrics by pair, by decision and by category
  llm.py           API access, cache, cost and spending cap
  pipeline.py      full pipeline for one ruling
  prompts/         prompts used in the experiment
scripts/
  preparar_avaliacoes.py   builds the two evaluations from the collection
  experimento.py           ablation A, B, C and D
  erros.py                 error analysis and human review
  nli_v2.py                supplementary analysis with prompt v2
  gold_segmentacao.py, avaliar_segmentacao.py   segmentation measurement
demo.py            local demo (Streamlit)
tests/             tests, with fictitious rulings in tests/fixtures/
docs/resultados/   tables presented in the article
docs/GUIA_ANOTACAO.md   human review guide and taxonomy
artefatos/         publishable corpus data (no texts)
```

## How to cite

```bibtex
@misc{contradicoesjudiciais2026,
  author       = {Pedro Ernesto de A. K. Vogado and Rafael Andrade Mendes and {Anna Carolina Campos de A. V.}},
  title        = {Detecção Automática de Contradições Internas em Decisões Judiciais por Mineração de Argumentos e Inferência de Linguagem Natural},
  howpublished = {Trabalho de Conclusão de Curso (Ciência da Computação), UNIPÊ, João Pessoa},
  year         = {2026},
  note         = {Orientador: Edkallenn Lima}
}
```

## License

The code is under the MIT license ([`LICENSE`](LICENSE)). The files in `artefatos/` and `docs/resultados/` are under Creative Commons Attribution 4.0 (CC BY 4.0). The rulings belong to the public collection of the STJ.
