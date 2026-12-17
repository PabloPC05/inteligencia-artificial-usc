# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

University AI assignment (Práctica 3.3, "Aprendizaxe en RNA por retropropagación", Intelixencia Artificial G4012328, USC, 2026/27; teacher Nicolás Vila Blanco). It is a guided Jupyter notebook on neural networks with scikit-learn: `MLPRegressor` on the housing dataset (underfitting, min-max normalisation, overfitting, several hidden layers, learning rate), then `MLPClassifier` on handwritten digits (accuracy, confusion matrix). It has 8 questions and is assessed by a test in the interactive session.

This folder is `Practica3.3/` inside the course repo, whose git root is the parent `IA/` folder (GitHub `PabloPC05/inteligencia-artificial-usc`). Each finished practice has its own section in `../README.md`, its `.venv/` listed in `../.gitignore`, and a `requirements.txt`. Earlier practices are only in git (`git show HEAD:Practica3.2/CLAUDE.md`); their folders (P0, P1, P2, Practica3.1, Practica3.2) are deleted from the local disk, so `git status` shows hundreds of deletions. Never stage those (`git add` only the paths you mean to commit).

## Current state

The environment is ready (2026-11-16). On 2026-11-22 the Pregunta 1 answer (biases count as weights: 3·(1+1) + (3+1) = 10) and the name `Pablo Pardo Cotos` (cell 1) were written in both notebooks, worded by the user and Claude together, and the Pregunta 2 answer (min/max from train only, no leakage, per-variable ranges) went into cell 101. The user wants answers very short. On 2026-11-23 all 8 answers were reworded at the user's request, and later edits should keep this style: plain typography (`-`, `x`, `*`, `5%`, no thousands separator), code names always in backticks and no bold, about half as many colons as before, and varied shapes and lengths (Pregunta 2 has two paragraphs, Pregunta 6 is a three-item list, Preguntas 4 and 8 are two sentences). No answer has any odd symbol left. Later on the user also asked to drop exact figures the reader cannot see in the plots or that sound forced: no ranges (75-281, 51-507, 0,05-0,50) in Pregunta 2, no «casa de 242 m²» in Pregunta 3 (the plot does not label it), and no «5,5 veces» or «5%» in Pregunta 5. The Pregunta 3 answer (the three lines of the cell 48 plot, with their ECMs) went into cell 102 the same day. The Pregunta 4 answer (the blue «1» nodes are the biases: 3 for the hidden layer, 1 for the output, i.e. `intercepts_`) went into cell 103. The Pregunta 5 answer (lr 0.00018 vs 0.001: 13 756 vs 7257 iterations, about twice the time, ECM 1894 vs 1999; a lower rate is not always better) went into cell 104, without exact seconds because the times change between runs. The Pregunta 6 answer (5 layers: 784 input, three hidden of 20 set by `hidden_layer_sizes`, 10 output; input and output sizes come from X's columns and Y's classes) went into cell 105 on 2026-11-23. The Pregunta 7 answer (`coincidencias` = 600 True/False, `acertos` = 529, `total` = 600, accuracy 0.88 = 88 % of unseen images) and the Pregunta 8 answer (diagonal 529/600; best 0 at 48/49 and 1 at 61/63, worst 2 at 50/63 and 8 at 49/60; most frequent confusions 9→4, 9→7, 3→5, 2→6 at 4 each, 4→9 at 3) went into cells 106 and 107 the same day, so all 8 answers are written. On 2026-11-23 the user's cell 30 line `ecm(vivendas_test_Y, predicions_1)` was copied into the Galician notebook too, and the deliverable was built in `entrega/` (see Deliverable): it runs without errors and is ready to upload. There is no free-choice exercise, so the zip holds only the notebook and the HTML. On 2026-11-21 the first two `COMPLETA` cells (12: load + split; 16: X/Y) were filled in both notebooks at the user's request, in the 3.1 style (`pd.read_csv(..., delimiter=',', header=0)`, `.loc[:, :'superficie'].astype(float)`, `.loc[:, 'prezo']`); everything up to `model_vivendas_1` and its 10 weights now runs. On 2026-11-22 cell 39 (the four `_n` X/Y splits + `model_vivendas_2`) was also filled at the user's request; its test ECM is 2050.70, against 10462.63 for `model_vivendas_1`. Cell 30 (the `ecm` exercise, test ECM 10462.63) is the user's own work. Cell 43 (`model_vivendas_3`, 53 neurons, 30000 iterations, plus `predicions_3` denormalised like cell 41) followed the same day: test ECM 3691.66, train ECM 1040.77 (the overfitting the statement expects), and the three-model plot (cell 48) now runs. Cell 56 (`model_vivendas_4`, `[2, 4, 3]`, 10000 iterations, evaluated with `print('ECM test:', ecm(...))` before the provided `plotMLP` line) was filled the same day at the user's request: test ECM 8402.09, train ECM 1022.64. It overfits: between about 200 and 245 m² its curve dives to −448, so the 210 m² test house is predicted at −145 and the 242 m² one at 197. With that, both notebooks run end to end without errors. The teacher's material, `material_practica_P3.3 2026.7z`, is extracted flat into this folder, because the notebook opens `vivendas.csv`, `dixitos.csv`, `rede-simple.png` and `scikit_plot.py` by relative path. The `.7z` is kept as the untouched original. There is no `7z` on this Mac; `bsdtar` reads it:

```bash
bsdtar -xf "material_practica_P3.3 2026.7z" --strip-components 1
```

Nothing of this practice is committed yet.

Update (2026-12-16 / 2026-12-17): `Practica3.3_RNA_ES.ipynb` was expanded as a study copy (all 38 code cells commented and all 8 answers made much more explicit), leaving `Practica3.3_RNA 2026.ipynb` and `entrega/` untouched. The interactive-session test was completed on 2026-12-17 and saved in `test/Test_P3.3_resultado.jpg`. Everything (including `../README.md`) is committed and pushed to GitHub, and the local `Practica3.3/` folder was removed afterwards like the earlier practices.

Files:
- `Practica3.3_RNA 2026.ipynb`: the statement notebook, in **Galician**, with blank `### COMPLETA O SCRIPT ###` cells and the 8 questions. Its JSON is minified on one line (Colab format). The only change to it so far is the `norm_num` fix below.
- `Practica3.3_RNA_ES.ipynb`: the Spanish working copy (2026-11-16), with the same 109 cells. Markdown, code comments, `print` strings and the plot labels `"precio"` and `'Ajuste correcto'` are translated. Data column names in code (`'prezo'`), identifiers, and the statement's `modelo_vivendas_3` typo are kept. Its code was checked token for token against the Galician notebook, and both runs give the same outputs. It is not submitted.
- `P33.pdf`: the teacher's slides (`pdftotext P33.pdf -`). They are short: perceptron, MLP, activation functions, backpropagation, links to the `MLPRegressor`/`MLPClassifier` docs.
- `scikit_plot.py`: `plotMLP(model, figsize)` draws a fitted MLP with its weights. Bias nodes are blue with a "1", which is what Preguntas 1 and 4 are about (3 hidden neurons → 10 weights, counting biases).
- `vivendas.csv`: 73 rows, `superficie` and `prezo`. Identical to the one in Prácticas 3.1 and 3.2.
- `dixitos.csv`: 2000 rows × 785 columns, no header. Column 0 is the label (0–9), and the rest are 28×28 pixels in 0–255.

## Workflow from the previous practices

Prácticas 3.1 and 3.2 were done this way. Follow it unless the user says otherwise:
1. Keep a Spanish working copy (`…_ES.ipynb`) for reading. Its markdown, comments and labels are translated, and its identifiers and code are identical to the Galician notebook. The Galician one is submitted, and its statement text stays in Galician.
2. Answers go in Spanish in the "Respostas ao cuestionario" cells (`**Pregunta 1**` … `**Pregunta 8**`), identical in both notebooks. The second cell gets the name `Pablo Pardo Cotos`.
3. Answers are short and simple, and are justified with the notebook's own outputs and the slides. Code uses only the functions and styles the notebook already uses. Do not modify the provided code except in the `COMPLETA O SCRIPT` cells or where a version incompatibility forces it (one line, with a comment).

## Filling in the notebook

Later provided cells depend on these exact names, so the blank cells must create them:
- First cell: `vivendas` (the full DataFrame, used by the plot cell), `vivendas_train` and `vivendas_test` (70/30, `train_test_split(..., test_size=0.3, random_state=SEED_VALUE)`; `SEED_VALUE = 20` is already set).
- `vivendas_train_X`, `vivendas_train_Y`, `vivendas_test_X`, `vivendas_test_Y`. X must be 2-D (`[['superficie']]`) and Y a Series (`['prezo']`).
- After `norm_min_max`: `vivendas_train_X_n`, `vivendas_train_Y_n`, `vivendas_test_X_n` (and `vivendas_test_Y_n`), plus `model_vivendas_2`, with the same hyperparameters as `model_vivendas_1`.
- `model_vivendas_3` (53 hidden neurons, `max_iter=30000`) and `predicions_3`, denormalised to euros the same way as `predicions_2`. The statement text says `modelo_vivendas_3`, but the provided cells use `model_vivendas_3`.
- `model_vivendas_4`, with `hidden_layer_sizes=[2, 4, 3]`, evaluated with `ecm`.

Every blank cell needs `np.random.seed(SEED_VALUE)` before `train_test_split`/`fit`/`predict` and `random_state=SEED_VALUE` in the constructors. The statement requires it.

Things that are easy to get wrong:
- `ecm` divides by `2*m`, as in 3.1. It is half the usual MSE.
- `norm_min_max` takes the min and max from **train only**, and the denormalisation uses `vivendas_train`'s min and max. This is the point of Pregunta 2.
- The `ConvergenceWarning`s are expected: `n_iter_no_change=float('inf')` disables early stopping on purpose. The plot cell predicts on a plain NumPy array, so models fitted on DataFrames also print a "does not have valid feature names" warning, which is harmless.
- The digits part reproduces the statement's figures exactly in this environment. The first test example gets 63.01 % for an 8 (36.99 % for a 9), and 529 of 600 are correct (accuracy 0.8817).
- The intro mentions an optional final exercise on a problem of your choice, and the deliverable lists its data file, but the notebook has no section for it (it ends at Pregunta 8). Ask the user before adding one.

## Version incompatibility (verified)

The provided `norm_num` (digits preprocessing) does `df.loc[:, cols] = df.loc[:, cols] / 255.0` on int64 columns:
- pandas 3.x (tested on 3.1.1) raises `TypeError: Invalid value … for dtype 'int64'`.
- pandas 2.x only emits a `FutureWarning` for each column.

This is fixed in the notebook. The line is now `df[columnas_numericas] = df.loc[:, columnas_numericas] / 255.0`, preceded by a two-line `# NOTA:` comment in Galician, like 3.2's `algorithm='lloyd'` note. It replaces the columns as float64 and leaves `dixitos` untouched. The Spanish copy must carry the same line. `n_iter_no_change=float('inf')` still works on scikit-learn 1.9.1. The notebook metadata says Python 3.9.7 with kernel `python3`, which in practice is the venv's kernel.

## Environment and commands

`.venv/` is a uv venv with CPython 3.13.18 (arm64). `requirements.txt` is a copy of Practica3.2's, so the environment is the same: pandas 3.1.1, numpy 2.5.4, scikit-learn 1.9.1, scipy 1.18.1, matplotlib 3.10.9, Jupyter 1.1.1 (notebook 7.6.5, jupyterlab 4.6.6, ipykernel 7.4.0, nbconvert 7.17.2), and no seaborn. `Practica3.3/.venv/` is in `../.gitignore`. `.vscode/settings.json` (copied from 3.2) points VS Code at `.venv` and runs notebooks from this folder. To recreate the venv:

```bash
uv venv --python 3.13.18
uv pip install -r requirements.txt
```

Run a notebook headless from this folder, writing outside the project while checking:

```bash
.venv/bin/jupyter nbconvert --to notebook --execute --allow-errors "Practica3.3_RNA 2026.ipynb" --output-dir <scratch dir> --output run.ipynb
```

For the deliverable, drop `--allow-errors` and write into `entrega/`. The whole notebook runs in under a minute. The digits `MLPClassifier` trains in about 3 s of CPU, although the statement warns of 1–2 minutes.

With the blank cells still unfilled, the run fails only in the housing part, with `NameError`s that cascade from the blanks (plus `coefs_` missing on the unfitted `model_vivendas_1`). Everything from "Recoñecemento de díxitos" on runs cleanly.

## Deliverable

`APELIDOS_NOME_RNA.zip`, i.e. `PARDO_COTOS_PABLO_RNA.zip`, built in `entrega/` like the previous practices. At its root it holds:
- `PARDO_COTOS_PABLO_RNA.ipynb`: the Galician notebook, executed with `nbconvert --execute`.
- `PARDO_COTOS_PABLO_RNA.html`: its HTML export, with the answers at the end.
- The data file of the free-choice problem, if there is one.

Export the HTML with images embedded, because the markdown shows `rede-simple.png` by relative path and a plain `nbconvert --to html` of `entrega/…ipynb` leaves it as an external link that breaks inside the zip. `--HTMLExporter.embed_images=True` alone does not help, as it looks for the image next to the notebook in `entrega/`. From this folder:

```python
nb = nbformat.read("entrega/PARDO_COTOS_PABLO_RNA.ipynb", as_version=4)
body, _ = HTMLExporter(embed_images=True).from_notebook_node(nb, resources={'metadata': {'path': '.', 'name': 'PARDO_COTOS_PABLO_RNA'}})
```

After any change to the notebook, rebuild all of it.
