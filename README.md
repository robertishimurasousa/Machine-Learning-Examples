# Machine Learning Examples

A collection of hands-on Python notebooks for learning machine learning. Each study works through a practical problem, from exploring the data to training and evaluating a model.

## Studies

- [Gaussian Naive Bayes on the MAGIC Gamma Telescope dataset](Supervised/NaiveBayes/gaussian-naive-bayes-magic.ipynb) — a study in progress on classifying simulated telescope events as gamma-ray signal or hadronic background.

## Datasets

- [MAGIC Gamma Telescope on Hugging Face](https://huggingface.co/datasets/robertishimurasousa/magic-gamma-telescope) — Parquet version of the original UCI dataset used in the Gaussian Naive Bayes study.

## Getting started

### VS Code Dev Container

1. Start Docker and open this repository in VS Code with the Dev Containers extension installed.
2. Run **Dev Containers: Reopen in Container** from the Command Palette. The [container configuration](.devcontainer/devcontainer.json) creates `dev-machine-learning-examples` from the [Python Data Science image](https://github.com/robertishimurasousa/dev-environments) (`latest`) and installs `requirements.txt` on creation.
3. Open the notebook. Under **Select Kernel → Python Environments**, choose `/opt/venv/bin/python` (Python 3.12). Run all cells with an internet connection to load the dataset from Hugging Face.

Each new container checks GHCR for the latest image with `--pull=always`. To update an existing container, save your work and run **Dev Containers: Rebuild Container**. Reopening the same container keeps its current image.

After changing `requirements.txt`, run `python -m pip install -r requirements.txt` in the container terminal or select **Dev Containers: Rebuild Container**.

### Local virtual environment (optional alternative)

From the repository root, create and activate a virtual environment, then install the project dependencies.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Open the notebook in your editor and select `.venv` as the Python kernel.

## License

The original code and notebook text are licensed under the [MIT License](LICENSE). The [MAGIC Gamma Telescope dataset](https://doi.org/10.24432/C52C8B) is provided by the UCI Machine Learning Repository under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).