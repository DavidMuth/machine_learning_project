# Student Dropout Prediction

Lab project: predicting student dropout and academic success.

## Setup

Requires Anaconda or Miniconda with a recent conda (tested with 26.7). From the repo root:

```bash
conda env create -n student-dropout -f conda-lock.yml
conda activate student-dropout
jupyter lab
```

In VS Code, choose `student-dropout` as the notebook kernel.

If conda does not recognise `conda-lock.yml`, install the lockfile plugin:
`conda install -n base conda-lockfiles`.

The lockfile covers macOS (Apple Silicon), Windows (x64) and Linux (x64).

## Changing dependencies

`environment.yml` lists the packages we use directly; `conda-lock.yml` is generated
from it and pins everything. Do not edit the lockfile by hand.

1. Edit `environment.yml`, using an exact version that exists on all three platforms.
2. Rebuild the environment and the lockfile (macOS/Linux shell, or Git Bash):

   ```bash
   conda env remove -n student-dropout
   conda env create -f environment.yml
   CONDA_OVERRIDE_GLIBC=2.28 CONDA_OVERRIDE_WIN=10.0.17763 conda export -n student-dropout \
     -O -c https://repo.anaconda.com/pkgs/main --file conda-lock.yml --override-platforms \
     --platform osx-arm64 --platform win-64 --platform linux-64
   ```

3. Commit both files. Everyone else then removes the environment and repeats the setup.

## Notebook diffs (optional)

[nbdime](https://nbdime.readthedocs.io/) is included and makes notebook diffs and
merges readable. Enable it once per clone, with the environment active:

```bash
nbdime config-git --enable
```

`git diff` then uses nbdime for notebooks, and `nbdiff-web` shows diffs in the browser.
Run git with the environment active, otherwise it cannot find nbdime.
