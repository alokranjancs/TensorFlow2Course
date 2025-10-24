# TensorFlow 2 Course (16‑Week Curriculum)

A hands‑on learning path for TensorFlow 2.x with Keras 3. The repo is organized into weekly folders with seven daily notebooks each. Content focuses on clear, runnable examples with simple explanations, links to docs, and reproducibility.

## Project Structure
- `notebooks/` – Week folders (`week-01` … `week-16`) with daily notebooks (`day-0N_<topic>.ipynb`)
- `src/` – Reusable Python modules
- `tests/` – Pytest suite (mirror `src/`)
- `data/` – Datasets (`raw/`, `processed/`) — not committed
- `models/` – Saved models/checkpoints — not committed
- `experiments/` – Runs, metrics, TensorBoard logs
- `assets/` – Images/diagrams
- `AGENTS.md` – Contributor guidelines for this repo

Quick links:
- Week 01: notebooks/week-01/README.md
- Week 02: notebooks/week-02/README.md
- Week 03: notebooks/week-03/README.md
- Week 04: notebooks/week-04/README.md
- ... up to Week 16 in `notebooks/`

## Getting Started
1) Create and activate a virtual environment
```
python3 -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows (PowerShell)
# .venv\Scripts\Activate.ps1
python -m pip install -U pip
```
2) Install essentials (add more as needed per notebook)
```
pip install jupyter numpy pandas matplotlib seaborn
# TensorFlow (CPU):  pip install tensorflow
# GPU on Linux:      pip install "tensorflow[and-cuda]"
```
3) Launch Jupyter and open Week 01 Day 01
```
jupyter lab
```
Start with `notebooks/week-01/day-01_setup_python_env.ipynb`.

## TensorBoard
Some notebooks log to TensorBoard (e.g., Week 04 Day 05).
```
tensorboard --logdir experiments/tensorboard
```

## Contributing
- Follow AGENTS.md for structure, naming, and notebook quality (simple English, runnable cells, short “Explanation” after code, seeds for reproducibility, references).
- Use Conventional Commits and open focused PRs with a brief summary, screenshots/metrics where relevant.

Notes
- `outline.md` is ignored by Git and used locally for planning.
- Data and model artifacts are kept out of version control.

