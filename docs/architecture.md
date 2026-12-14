# Paper2Repo Architecture

`pdf_to_code.py` turns one PDF into one Python repository on disk, and `app.py` is a small
Flask page in front of it. Everything below is in those two files. Where something is
planned rather than built, it is under "Planned" at the end.

## The pipeline

`DemoPaper2Code.convert_paper()` runs six steps in this order and stops after the last:

```
PDF -> extract text -> analyse -> plan the structure -> generate code -> generate tests -> write the files
```

`python pdf_to_code.py paper.pdf` runs it once from the command line. `app.py` runs the
same method from its `/upload` route, then reads the written files back to show them in
the page.

1. **Extract** (`extract_pdf_text`): PyPDF2 reads every page and the text is joined into one
   string. No section, equation, arXiv or DOI parsing, and no other input than a file path.
2. **Analyse** (`analyze_paper`): six fields come out, title, abstract, main method,
   architecture, key equations and implementation hints. How each is produced depends on
   which path is on, below.
3. **Plan** (`generate_repo_structure`): a list of module names, the main module
   (`model.py`), a dependency list, and a one-line purpose for each module.
4. **Generate code** (`generate_code`): one Python module, `model.py`.
5. **Generate tests** (`generate_tests`): one fixed pytest file, `test_model.py`, the same
   for every paper. Five smoke tests build the model, run a forward pass, predict, try
   other sizes, and call `get_features`.
6. **Write** (`save_output`): `analysis.json`, `structure.json`, `model.py`,
   `test_model.py`, `requirements.txt` and `README.md`.

Only the main module is written. The other modules the plan names, `train.py`, `utils.py`
and method-specific ones such as `attention.py`, appear in `structure.json` and are never
created.

## The two paths

`DemoPaper2Code.__init__` sets `use_aws` by calling `_check_aws_credentials()`, which
builds a boto3 session and asks STS who the caller is. If that succeeds, three steps go to
Bedrock; if it fails, or any Bedrock call raises, those three steps fall back to the
heuristics.

**The Bedrock path** uses `bedrock-runtime` in `us-east-1` and the model
`anthropic.claude-3-sonnet-20240229-v1:0`. The paper's first 8,000 characters are sent for
the analysis, and the structure and code prompts carry the analysis fields forward. If a
reply is not parseable JSON it is kept under `raw_response` and the step carries on. No run
against a real AWS account is recorded in this repository.

**The heuristic path** is what runs with no credentials, and it is what produced the
committed sample in `outputs/1805.10616v4/`. The title is the first line between 10 and 100
characters among the first 20, skipping lines that start with "abstract" or "introduction".
The abstract is up to about 300 characters after the first line containing "abstract". The
method comes from a table of eleven keywords, the architecture from four keyword checks,
and the implementation hints from four more. Key equations is one fixed sentence. The
structure follows the method name, and the code is a single PyTorch template, three linear
layers with dropout and xavier init, plus `create_model`, `train_step` and `evaluate`
helpers, with the paper's title and method in the class docstring.

## The web demo

`app.py` is Flask. `GET /` serves `templates/index.html`. `POST /upload` accepts one PDF up
to 16 MB, saves it under `uploads/`, converts it into `outputs/<name>/`, and returns the
written text files as JSON. `GET /download/<path>` zips a directory. `GET /status` reports
the version and whether the Bedrock path is on. There is no database: `uploads/` and
`outputs/` are ordinary directories. `run_demo.sh` creates a virtualenv, installs
`requirements.txt` and starts the app on port 5000.

## What is not here

- Nothing runs the generated code. No sandbox, no compilation check, no test execution: the
  pipeline ends when the files are written.
- Nothing links generated code back to a passage in the paper. The class docstring names the
  paper's title and method, and that is all.
- No accounts, no database, no queue, no cache, no async processing, no container.
- No HTTP API beyond the four demo routes above.

## Planned

Tracked as issues, none of them built: a run of the Bedrock path against a real account
(#1), a three-pane web layout (#2), provenance links from generated code back to the paper
(#3), and sandboxed execution of generated code (#4). The four documents beside this one,
`paper2repo_architecture.md`, `paper2repo_complete_spec.md`, `paper2repo_task_plan.md` and
`paper2repo_v1_plan.md`, describe a larger service with a FastAPI backend, a PostgreSQL
schema, a React frontend and Docker; none of that exists in the repository.
