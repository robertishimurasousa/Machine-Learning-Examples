# Machine Learning Examples

Use this repository's Dev Container for Python, Jupyter, tests and dependency installs. Keep project dependencies in `requirements.txt`.

From the host, run these commands at the repository root. On macOS, the VS Code extension also provides the CLI in `$HOME/Library/Application Support/Code/User/globalStorage/ms-vscode-remote.remote-containers/cli-bin`.

```sh
devcontainer up --workspace-folder .
devcontainer exec --workspace-folder . python -m pip check
```

Inside the container, use `/opt/venv/bin/python` directly. Validate notebook changes by running the affected notebook in order with a fresh kernel. Keep saved notebook outputs unchanged unless requested. The MAGIC study downloads its dataset from Hugging Face.
