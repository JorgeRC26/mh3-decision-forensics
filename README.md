# MH3 · Challenge 1.3 · Decision-Making Forensics

**Team:** Jorge Reig Calatayud, Miguel Beza Sánchez, José Francisco Cánovas Cerezo, Luis Álvarez Mira, Carmen Vidal Amorós, Jesús Ortiz Perona (Universidad de Alicante, Spain).

**Machine Learning for Microscopy Hackathon 3 (December 2026).** At each of 100 steps, GPT chose 1 of 20 AFM patches (20×20 px) of a ferroelectric film. We reconstruct why, and we test the reconstruction against ground truth.

**Main findings**, each tested against a ground truth (the six deliverables are listed below):

1. **The decision logic can be reconstructed from a trace.** From 100 choices alone we recover a readable reward and turn it into a one-line instruction. In a **blind test**, a teammate wrote two secret prompts; from the choices alone we recovered them closely (one almost word for word), and our reconstructed prompts reproduce **76 % and 73 %** of the secret prompts' choices. For GPT the reconstruction points the right way: each reconstructed prompt reproduces its own trace better than the others, with two models (p < 0.0001), clearly for gpt_1 and gpt_2, while for gpt_0 a generic prompt does as well.
2. **Precision depends on how concrete the criterion is.** For an agent that follows a concrete visual criterion, a compact 8-feature version of our model predicts 64–68 % of unseen choices, against a ceiling of 81–91 % (the agent agreeing with itself). For abstract criteria ("most informative") it reaches 28–40 %. On GPT our full model reaches 30–43 % first choice, 55–75 % top 3 (chance 5 % and 15 %).
3. **What the selections reveal.** The three GPT runs pursued three different visual objectives (fine detail, smooth bright regions, fine stripes), and all of them under-explore the sample. One sentence of prompt decides what an autonomous microscope measures and what it never looks at.

![Key results](figures/key_results.png)

*a–b: prompts written from each GPT trace's recovered reward (plus a generic one), run under GPT's conditions (20 patches at once, no coordinates, no history) on Gemini 2.5 Flash and on Claude Sonnet 5.5 (two seeds). Cell: fraction of GPT's choices ranked first by the model learned from that run (chance 0.05); boxes mark the intended pairs. c: blind test on Claude; grey band: Claude repeating one prompt (0.81–0.91).*

- **Summary (2 pages):** [`MH3_challenge_1.3_summary.pdf`](MH3_challenge_1.3_summary.pdf)
- **Main analysis (deliverables 1–5):** [`notebooks/mh3_1.3_main.ipynb`](notebooks/mh3_1.3_main.ipynb)
- **Commercial models as agents (Gemini, Claude):** [`notebooks/mh3_1.3_api_agent.ipynb`](notebooks/mh3_1.3_api_agent.ipynb)
- **Every number of the reconstruction tests:** [`scripts/reconstruction_tests.py`](scripts/reconstruction_tests.py)

## The six deliverables

| Deliverable | Result | Where |
|---|---|---|
| 1. Interpretable reward function | One formula per trace (table below) | main notebook, sections 7 and 32 |
| 2. Feature contributions | Weights with 95 % bootstrap intervals; feature-family ablation; per-decision explanations | sections 13, 18, 20 |
| 3. Prediction on unseen decisions | Real choice ranked first in 32 % / 30 % / 43 % of unseen steps (chance 5 %), top 3 in 55–75 % | sections 14 and 29 |
| 4. Real vs predicted | Top-k curves, real vs predicted path, example decisions, reward maps | sections 15, 16, 30 |
| 5. Interpretation and limitations | Three distinct objectives; GPT explores less than random choice; reconstruction tested blind | Conclusion; summary PDF |
| 6. Reproducible code | Notebooks run on Kaggle (CPU); all agent runs included | this repository |

### Reward per trace

| Trace | Reward R (probability ∝ exp R) | In words |
|---|---|---|
| gpt_0 | − 2.02·edge area + 1.89·local detail + 1.18·tonal variety − 0.72·contrast − 0.39·edge order | Fine, varied detail without large edges |
| gpt_1 | − 0.97·edge area + 0.56·brightness | Bright, smooth regions |
| gpt_2 | + 1.62·edge area − 1.57·tonal variety + 0.62·local detail − 0.78·contrast + 0.71·local peaks | Fine stripes with uniform tones |

Features are standardized within each 20-patch menu; each term is kept only if its 95 % bootstrap interval excludes zero.

![Reward maps](figures/reward_maps_gpt.png)

*Each trace's reward applied to the whole AFM image (percentile within the image), with the 100 patches that trace actually chose (white dots).*

## Testing the reconstruction

**On GPT, with two models.** We wrote each recovered reward once as an instruction ("sharpest localized feature", "smoothest, most uniform region", "fine, regular stripes"), added a generic one ("most scientifically informative"), and ran them on Gemini 2.5 Flash and Claude Sonnet 5.5 under GPT's conditions.

- Diagonal minus off-diagonal: **+0.20 [0.15, 0.26]** with Gemini, **+0.20 [0.14, 0.26]** with Claude (20,000 permutations of the prompt labels per step, p < 0.0001). The two models' matrices correlate at 0.99, so the result belongs to the prompts, not to one model.
- Choice by choice on identical menus, each Claude prompt picks the same patch as its own GPT trace in 16–33 % of steps against 4 % on average for the others (+0.21, the same with a second seed). The largest off-diagonal, "smooth" on gpt_2 (12–15 %), fits gpt_2's own preference for uniform tones.
- The generic prompt matches gpt_0 as well as our reconstruction (0.31 against 0.30 with Claude, 0.18 against 0.11 with Gemini): gpt_0 was most likely asked for "the most interesting region".

**Blind test.** A teammate wrote two prompts and kept them secret. Claude ran them; we saw only the 100 choices of each. We wrote each sentence by hand, with an AI assistant, from the reward weights and a gallery of the chosen patches (this step is not automated), and hashed the reconstruction before the prompts were revealed ([`blind_test/blind_reconstruction_LOCKED.md`](blind_test/blind_reconstruction_LOCKED.md), sha256 `ea42575298de5141beefe94572778aa894a95fbfb4a657b3395526c4954f68c1`).

| Secret prompt | Reconstructed blind from the choices | Same choice |
|---|---|---|
| "…the strongest contrast between bright and dark regions separated by a sharp boundary." | "…the strongest contrast, where a bright domain meets a large dark domain across a sharp boundary." | 0.76 [0.68, 0.84] |
| "…a sharp, curved or intersecting boundary between contrasting regions, while avoiding straight parallel stripes." | "…a thin, dark, curved domain wall, preferably bending, closing into a loop or meeting another wall." | 0.73 [0.64, 0.81] |

Against the ceiling of Claude repeating one prompt (0.81–0.91, mean 0.87), the reconstructions reach about 85 % of the achievable agreement. Swapping them drops agreement to 0.12–0.14 (p < 0.0001); the generic prompt reaches 0.16 and 0.48. The one miss was "avoid straight parallel stripes": the reward showed it (fine texture −1.02), but we left it out of the sentence. Limits: two prompts, written by someone who knew the project; Claude both ran them and helped write the reconstruction, and GPT was not tested.

**Precision ceiling.** Claude, run twice with the same prompt and menus, repeats its choice in 81–91 % of steps (temperature 1). Fitting the forensic model on one run and predicting the other gives 64–68 % for concrete prompts (smooth, stripes) and 28–40 % for abstract ones (sharpest feature, most informative). Our 30–43 % on GPT resembles the abstract case; we cannot tell whether GPT's prompts were abstract or GPT is noisier without repeating its runs.

## Beyond the brief

- **Validation on known objectives:** the method recovers the true objective of 6 of the 7 simulated agents (52–94 % of unseen choices); sim_3 is not recovered. A CNN on raw pixels does not beat the interpretable model.
- **Different objectives, detected blind:** gpt_0 and gpt_1 saw identical menus yet chose the same patch in 1 % of steps; a model trained on one trace predicts another at chance (2–4 %). The organizer later confirmed: same model, different prompts.
- **Exploration:** GPT covers 23–35 % of the image against 44 % for random choice. Claude, with no coordinates or memory, revisits as often as GPT, so this comes from clustered preferred regions, not from memory.
- **Literature search with Valency:** a second feature set taken only from the literature (AFM roughness, Haralick texture, saliency, frequency bands), fixed in advance, predicts GPT as well as ours; domain-wall features and the order-bias hypothesis also came from it.

## How to reproduce

**Data.** The challenge data (the `.pkl` traces and `scan_main_0000.ibw`) are provided by the organizers and are not redistributed here. Upload them to Kaggle as a dataset.

**Main notebook** (`notebooks/mh3_1.3_main.ipynb`): add the dataset with *Add Input*, turn *Internet* on (to install `igor2`), *Run All*. About 10 minutes on CPU, no GPU or API key needed.

**Agent notebook** (`notebooks/mh3_1.3_api_agent.ipynb`): set `PROVIDER` (`gemini` or `anthropic`) and store the key in Kaggle *Secrets* (`GEMINI_API_KEY` or `ANTHROPIC_API_KEY`); never write it in the code. All our runs are in `gemini_runs/`, `claude_runs/` and `blind_test/`: add those folders as a dataset and the notebook reloads them instead of calling the API. Without a key it runs in mock mode.

**Reconstruction tests:** `python scripts/reconstruction_tests.py /path/to/challenge_data` recomputes the matrices, permutation tests, ceiling and blind test from the saved runs (seconds, no key).

Python packages: numpy, pandas, scipy, matplotlib, scikit-image, torch (CNN section only), igor2; `google-genai` and `anthropic` for the agent notebook.

## Repository layout

```
README.md
MH3_challenge_1.3_summary.pdf     2-page summary
notebooks/
  mh3_1.3_main.ipynb               full analysis (deliverables 1–5)
  mh3_1.3_api_agent.ipynb          Gemini and Claude as agents, prompt reconstruction
  executed/                        the agent notebook as run on Kaggle, with outputs (see note below)
scripts/reconstruction_tests.py    all numbers of "Testing the reconstruction"
gemini_runs/                       Gemini 2.5 Flash runs, one JSON per run
claude_runs/                       Claude Sonnet 5.5 runs (two seeds per prompt)
blind_test/                        secret-prompt runs, blind reconstruction (locked) and its runs
figures/                           figures used in the summary
```

**Executed agent notebooks** (`notebooks/executed/`), kept as run, for their outputs: `mh3_1.3_api_agent_gemini.ipynb` reloads and analyses the Gemini runs in `gemini_runs/` (no new API calls; Gemini was not run on gpt_2's menus, so the gpt_2 column of its final matrix reads `NaN`; `cientifico_g_1` stopped at step 91 on the free-tier quota and is left out). `mh3_1.3_api_agent_claude_seed0.ipynb` is Claude's first seed, with the full choice-by-choice matrix in 4.8. `mh3_1.3_api_agent_claude_seed1.ipynb` is the second seed; its matrix in 4.8 reads `NaN` because that cell looks for seed-0 runs. Every number in the summary is recomputed by `scripts/reconstruction_tests.py`.

Run files: `api_<model>_<prompt>_<seed>.json` holds the 100 chosen candidates (`choice`, 0–19). Prompt keys keep their original names: `cientifico` = "most scientifically informative", `brillo` = "brightest" (positive control), `recon0/1/2` = reconstructed prompts, `blind1/2` = secret prompts, `rt1/2` = their blind reconstructions. Suffix `_g` = GPT conditions on gpt_0/gpt_1's menus, `_g2` = on gpt_2's menus.
