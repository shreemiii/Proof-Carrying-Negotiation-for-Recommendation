# PCN-Rec

**AI recommendations that have to prove they followed the rules.** Two AI agents negotiate a top-10 list, and plain code checks every rule before anyone sees it.

**[Read the paper](https://arxiv.org/abs/2601.09771)** · LARS Workshop at ACM TheWebConf 2026 · Aradhya Dixit and Shreem Dixit

## The problem

A language model can write a convincing list of recommendations and still break the rules you gave it, such as "include some lesser-known titles" or "cover at least three genres". Asking it to be careful is not a guarantee.

PCN-Rec keeps the language model for judgment and uses ordinary code for enforcement.

## How it works

```mermaid
flowchart LR
  A[Candidate titles] --> B[User Advocate<br/>argues for relevance]
  A --> C[Policy Agent<br/>argues for the rules]
  B --> D[Mediator writes a list<br/>and a certificate]
  C --> D
  D --> E{Verifier recounts<br/>every rule in code}
  E -- pass --> F[Final list]
  E -- fail --> G[Repair in code] --> F
```

1. A standard recommender (LightFM) picks 80 candidates for each person.
2. Two agents argue, one for the person's taste and one for the rules.
3. A mediator writes the top-10 list and a certificate that says how each rule was met.
4. A verifier ignores the claims and recounts everything itself. If a rule is broken, code repairs the list.

The rules used in the paper: at most 4 very popular titles, at least 2 lesser-known titles, at least 3 genres, and no duplicates.

## Results

MovieLens-100K, for the 551 of 943 people whose 80 candidates could satisfy every rule:

| | Lists that pass every rule |
|---|---:|
| The recommender's own top 10 | 4% |
| **PCN-Rec** | **98.55%** |

Ranking quality (NDCG@10) is 0.403, against 0.424 for a single language model prompt that is not asked to follow the rules. That is a drop of 0.021.

The PCN-Rec and ranking numbers are from the paper. The 4% (22 of 551) is from running this code again in December 2026.

For context, a simple rule-following algorithm with no language model reaches 0.426 on the same people. PCN-Rec's contribution is a checked, readable record of how each list was agreed, not a higher score.

![Share of people with a valid list, by number of candidates](docs/images/feasibility.png)

*More candidates make the rules easier to meet. The paper uses 80, where 58.4% of people have at least one valid list.*

## Run it

You need Python 3.10 and a [Gemini API key](https://aistudio.google.com/apikey). LightFM is an older package, so install it first with the older tools it expects:

```bash
git clone https://github.com/shreemiii/Proof-Carrying-Negotiation-for-Recommendation.git
cd Proof-Carrying-Negotiation-for-Recommendation
python3.10 -m venv venv && source venv/bin/activate
pip install "pip<23.1" "setuptools<60" wheel "numpy<2" scipy requests scikit-learn
pip install --no-use-pep517 lightfm==1.17
pip install -r requirements.txt
export GEMINI_API_KEY=your_key_here
```

**1. Prepare the data** (under a minute, no key needed; MovieLens downloads by itself):

```bash
python scripts/step1_prepare_data.py --run_id exp1
python scripts/step1_train_candidates.py --run_id exp1
python scripts/step1_generate_candidates.py --run_id exp1
```

**2. Run the methods.** Start with `--max_users 50`; leave it out for everyone:

```bash
python scripts/step2_run_sanity_baselines.py --run_id exp1 --max_users 50
python scripts/step2_run_single_llm_baseline.py --run_id exp1 --max_users 50
python scripts/step2_run_pcnrec.py --run_id exp1 --max_users 50
```

**3. Compare them:**

```bash
python scripts/step2_feasibility_report.py --run_id exp1
python scripts/step2_evaluate.py --run_id exp1 --methods mf_topn,constrained_greedy,single_llm,pcnrec
```

Results land in `outputs/exp1/`. Rules, model and window size are set in [`config/config.yaml`](config/config.yaml). For a faster full run or Google Colab, see [USAGE_COLAB.md](USAGE_COLAB.md).

## What's in the repo

| Folder | What you'll find |
|---|---|
| [`src/pcnrec/agents`](src/pcnrec/agents) | The two agents, the mediator and their prompts |
| [`src/pcnrec/verify`](src/pcnrec/verify) | The verifier that recounts every rule |
| [`src/pcnrec/baselines`](src/pcnrec/baselines) | The methods PCN-Rec is compared with |
| [`src/pcnrec/eval`](src/pcnrec/eval) | Metrics and significance tests |
| [`src/pcnrec/analysis`](src/pcnrec/analysis) | Which people have a valid list at all |
| [`scripts`](scripts) | One command per step, plus the paper's figures |
| [`outputs`](outputs/final_ml100k_w80_v2/paper_figures) | Figures from the paper's final run |

## Limits

- One dataset of movie ratings. Other domains are untested.
- For 42% of people, no list within 80 candidates could meet every rule. The pass rate covers the other 58%.
- The language model is a hosted service, so results can shift when its provider updates it.

## Cite

```bibtex
@article{dixit2026pcnrec,
  title   = {PCN-Rec: Agentic Proof-Carrying Negotiation for Reliable Governance-Constrained Recommendation},
  author  = {Dixit, Aradhya and Dixit, Shreem},
  journal = {arXiv preprint arXiv:2601.09771},
  year    = {2026}
}
```
