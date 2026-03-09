# Getting Started

## 1. Install dependencies

Create a virtual environment and install the packages:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 2. Run the local docs server

```bash
mkdocs serve
```

Then open the local address shown in your terminal.

## 3. Build the static site

```bash
mkdocs build
```

The generated files will be placed in the `site/` directory.
