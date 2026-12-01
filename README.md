# Table Grid

Given a cropped table image, where are the rows and columns? This notebook compares line and whitespace detection, logistic regression, a convolutional teacher, and two smaller students. One student learns from geometry labels alone. The other also learns from the teacher's responses.

[Open the notebook](table_grid.ipynb) for the geometry, models, experiments, and inference example. It handles upright PNG or JPEG crops containing one rectangular grid without merged cells. Outputs are ordered pixel edges and cell rectangles, or a request for review. A plausible grid can still be wrong. This is a research notebook for grid geometry.

## Run it

Use Python 3.12. The commands below set up a CPU-only environment.

**Windows PowerShell**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install torch==2.12.1 --index-url https://download.pytorch.org/whl/cpu
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab table_grid.ipynb
```

**Ubuntu**

```sh
python3.12 -m venv .venv
.venv/bin/python -m pip install torch==2.12.1 --index-url https://download.pytorch.org/whl/cpu
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m jupyterlab table_grid.ipynb
```

Use the environment's Python 3 kernel. Save your settings, then select **Restart Kernel and Run All Cells**.

- **Fresh smoke.** Set `MODE = "SMOKE"`, `SAVED_RUN = None`, `RUN_EXTERNAL = False`, and `DATA_TERMS_REVIEWED = False`. Smoke uses 48 generated crops and one epoch.
- **Fresh full study.** Change only `MODE` to `"FULL"`. Full mode uses 4,000 training, 800 validation, and 800 internal test crops. Bounded teacher and student probes estimate the schedule before full fitting. The recorded CPU run took about 77 minutes. The limits are two hours per fit and eight hours per neural cycle.
- **Generated evaluation only.** Set `MODE` to the saved run's mode and set `SAVED_RUN` to its printed folder, such as `"artifacts/full-abc123"`. Keep both external flags false. The folder must contain a completed `run.json` from the same notebook protocol and compatible runtime. For a local crop, call `infer_table("my-table.png", method="M4")` after the fit or load.
- **External evaluation only.** Use a saved `FULL` run. Review the dataset terms, acquire the two pinned test archives separately, and place them in `benchmark-cache/`. Set `RUN_EXTERNAL = True` and `DATA_TERMS_REVIEWED = True`, then restart and run all cells. Complete the prediction-blind review template as described in the notebook and rerun the external cell or restart with the same saved fit. [PubTables-1M](https://huggingface.co/datasets/bsmock/pubtables-1m)

Local run folders hold numeric model state, fit metadata, frozen references, and decoded predictions. Older runs without a matching completed manifest require a fresh fit. Missing state, archives, or review decisions stop the relevant path.

## What happened

The notebook shows the completed three-seed CPU study. Its editable default is still the small smoke run. The reported timing comes from one Windows workstation.

At the primary seed, the CNN teacher scored 0.767 mean separator F1 on 800 generated crops, compared with 0.514 for logistic regression. On 168 separately reviewed PubTables-1M crops the scores fell to 0.215 and 0.125. The teacher covered 82.1% of those crops, below the study's 90% transfer threshold. None of the methods recovered an exact grid on that cohort.

The distilled student used 18.3% of the teacher's parameters. Its generated score was close to the same-size student trained directly. On the external cohort, it scored 0.033 F1 lower than that student. The notebook includes paired intervals, failure examples, and the measured CPU latency comparison.

A follow-up tested separate row and column cutoffs on 800 new generated crops. F1 changed by −0.0011 (paired 95% interval −0.0139 to +0.0111). The study keeps the shared cutoff.

[Recompute the scores](EVIDENCE.md) from the recorded predictions without training or model weights. The original external reference is reconstructed from the pinned annotation archive. Project code and documentation are [MIT licensed](LICENSE). The implementation was developed with AI assistance.
