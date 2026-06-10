# Deep Agent

A small Python project demonstrating the use of the `deepagents` and `langchain` ecosystems to build agent-driven workflows.

## Project Overview

`deep-agent` includes a simple runnable Python entrypoint and a demo notebook showing how to work with deep agents.

## Features

- Minimal Python app scaffold with a `main.py` entrypoint
- Demo notebook located in `deep_agents_demo/1-basicdeepagent.ipynb`
- Uses `deepagents`, `langchain`, `langchain-groq`, and related libraries

## Requirements

- Python 3.12 or newer
- Dependencies listed in `pyproject.toml` and `requirements.txt`

## Installation

1. Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

## Running the Project

Run the main application:

```powershell
python main.py
```

You should see:

```text
Hello from deep-agent!
```

## Demo Notebook

Open `deep_agents_demo/1-basicdeepagent.ipynb` in Jupyter or VS Code to explore a basic example of a deep agent workflow.

## Development

- Update dependencies in `pyproject.toml`
- Use the demo notebook as a reference for agent integration

## License

This project does not include a license file. Add one if you want to make the project open source.
