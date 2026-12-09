# Python for Data Analysts — Version 1.0

A beginner-friendly, analyst-oriented Python study kit. 19 chapters, 230 worked examples and 675 exercises with complete solutions. No web application, build step or backend.

## Start studying

1. Extract the entire archive; do not open `index.html` from inside the ZIP.
2. Double-click `index.html`. Keep `questions/` and `data/` next to it.
3. Study the chapters in order. Run examples in VS Code or Jupyter Notebook. Read the execution traces, and attempt the exercises independently before viewing solutions at the end of each workbook.
4. For Chapters 15–19, open the project folder as your working directory so relative `data/` paths resolve. File-writing examples create or replace separate `practice_*` outputs: do not edit the raw data files.
5. The datasets are synthetic teaching data; see [data documentation](data/README.md).

## Python environment (for running examples, not reading notes)

Python 3.10+ is the intended language baseline. Use a supported Python installation, then optionally create a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

In VS Code choose the `.venv` interpreter. In Jupyter select the matching Python environment/kernel (install Jupyter and ipykernel if needed). NumPy and pandas references in Chapters 1–18 are optional previews; Chapter 19 requires both packages. For exact reproduction of the tested versions use Python 3.13.5 and `requirements-tested.txt`; these pins may not support every older Python version. Error messages can differ by release and operating system.

## If local file features are restricted

The notes remain readable offline. Some browsers restrict clipboard, file links or localStorage on local files. Select code manually if copying fails; open a PDF directly from `questions/` if a link fails. Progress is stored by the browser, not synced. Alternatively, from the extracted folder run `python -m http.server 8000 --bind 127.0.0.1` and open `http://127.0.0.1:8000/` in your own browser. Stop the server with Ctrl+C. This is optional and does not require the internet.

## Contents and publishing

- `index.html`: complete notes; chapter navigation, examples, practice links and revision.
- `questions/`: all 19 workbooks; questions first and answers at the end.
- `data/`: 45 synthetic data files plus a dataset guide.
- `requirements.txt` / `requirements-tested.txt`: library dependencies for code practice.
- [Release notes](RELEASE_NOTES.md) and [GitHub publishing guide](GITHUB_PUBLISHING.md).

The instructor/source edition separately contains LaTeX source, runnable verification tests and the quality assurance reports. The student edition is intended for distribution and GitHub Pages. No job placement or salary outcome is guaranteed.
