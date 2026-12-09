# ECG Interpretation AI

An educational and research project for learning ECG image preprocessing and, incrementally, ECG interpretation. It is not a clinically validated diagnostic product.

## Current focus

The first development milestone is ECG image preprocessing: grayscale conversion and thresholding, HSV-based colour separation, comparing grid-removal methods, and visualizing intermediate results. Preserve the original image and compare preprocessing methods so waveform morphology is not silently lost.

## Set up the environment

Python 3.9 or newer is required. From the repository root, create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

Run the test suite with:

```bash
pytest
```

## Project layout

```text
src/ecg_ai/          Python package
  preprocessing/     ECG image preprocessing work
tests/               Automated tests
.github/             Repository-wide Copilot instructions
```

Keep ECG images, datasets, model weights, and generated outputs out of Git. Check dataset licenses and intended use before using external data.

## Research and clinical scope

This project is for research and education. Model outputs must communicate uncertainty and input quality. Clinical use would require appropriate validation, professional review, privacy controls, and regulatory assessment.
