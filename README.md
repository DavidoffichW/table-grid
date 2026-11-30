# Table Grid

Given a cropped table image, where are the rows and columns? This notebook compares line and whitespace detection, logistic regression, a convolutional teacher, and two smaller students. One student learns from geometry labels alone. The other also learns from the teacher's responses.

[Open the notebook](table_grid.ipynb) for the geometry, models, experiments, and inference example. It handles upright PNG or JPEG crops containing one rectangular grid without merged cells. Outputs are ordered pixel edges and cell rectangles, or a request for review. A plausible grid can still be wrong.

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

Use the environment's Python 3 kernel. Keep `MODE = "SMOKE"` and leave the three external switches false. Select **Restart Kernel and Run All Cells**. Smoke uses 48 generated crops and one training epoch to exercise the integration. For a local crop, call `infer_table("my-table.png", method="M4")` after fitting.

For the full generated-data study, set `MODE = "FULL"`, leave all three external switches false, save, and restart and run all cells. Full mode uses 4,000 training, 800 validation, and 800 internal test crops. Its four-thread CPU probe estimates cost before full fitting. Allow for hours and a multi-GiB environment. Two hours per fit and eight hours for the neural fitting cycle are abort limits. Checkpoints and histories go to local `artifacts/`.

After reviewing the dataset terms and protocol, follow the notebook's external evaluation section. The two pinned structure-test archives total about 2.72 GB. Use local archives or enable `DOWNLOAD_EXTERNAL` for that run. Default runs use generated data only. [PubTables-1M](https://huggingface.co/datasets/bsmock/pubtables-1m)

The current notebook is unexecuted. Training, timing and external results for this revision are pending. The notebook cites the dataset and methods. The implementation was developed with AI assistance.
