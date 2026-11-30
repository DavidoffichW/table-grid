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

Use the environment's Python 3 kernel and select **Restart Kernel and Run All Cells**. The default smoke run uses 48 generated crops and one training epoch per neural method. It checks the complete generated-data path without accessing the external benchmark. For a local crop, run `infer_table("my-table.png", method="M4")` after fitting. Smoke weights are useful for testing the interface.

Set `MODE = "full"` for 4,000 training, 800 validation, and 800 internal test crops. The four-thread CPU probe estimates the cost before full fitting. Allow for hours and a multi-GiB environment. Two hours per fit and eight hours for the neural fitting cycle are abort limits. Runtime and memory depend on the workstation. Leave `RUN_EXTERNAL = False` for development. The [external evaluation section](table_grid.ipynb) gives the pinned PubTables-1M test-only acquisition procedure, integrity checks, and isolation rules. The two optional archives total about 2.72 GB.

Current evidence covers the local smoke run. Full multi-seed training and external comparisons are pending. The notebook cites the dataset and methods. The implementation was developed with AI assistance.
