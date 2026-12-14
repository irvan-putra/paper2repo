# Development Guide

## Setup

### Prerequisites
- Python 3.11+
- Git
- AWS credentials, optional, for the Bedrock path (the AWS CLI is one way to set them)

### Local Development
```bash
# Clone repository
git clone https://github.com/irvan-putra/paper2repo.git
cd paper2repo

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# There is no hand-written test suite; see the Testing section below
# Run a conversion on a paper you have
python pdf_to_code.py your_paper.pdf
```

### AWS Integration (Optional)
```bash
# Configure AWS credentials
aws configure
# or export AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY

# Enable Bedrock models in AWS Console
# - Claude 3 Sonnet
# - Claude 3 Haiku

# Run a conversion with the Bedrock path on
python pdf_to_code.py your_paper.pdf
```

No run against a real AWS account is recorded in this repository. The one committed
sample, `outputs/1805.10616v4/`, matches the heuristic path.

## Code Structure

```
paper2repo/
├── app.py                  # Flask demo: upload a PDF, see the generated files
├── templates/index.html    # The one page the demo serves
├── run_demo.sh             # Makes a virtualenv, installs, starts the demo
├── pdf_to_code.py          # The conversion pipeline
├── requirements.txt        # Dependencies
├── docs/                   # Documentation
├── examples/               # One committed sample output, no sample papers
│   ├── README.md
│   └── sample_output/      # analysis, structure, model, tests, requirements
├── outputs/                # Committed runs, e.g. outputs/1805.10616v4/
├── future/                 # Backend sketches for a larger service, not imported
│   └── backend/            # paper2repo_aws_ai.py, paper2repo_models.py
└── old-details.md          # Earlier repo details, kept for the record
```

Planned, and not in the tree because it does not exist: a FastAPI backend, a React
frontend, a PostgreSQL schema, and Docker or Kubernetes configuration. The two files
under `future/backend/` are sketches of the first two and are imported by nothing.

## Key Classes

### `DemoPaper2Code`
Main conversion class with methods:
- `extract_pdf_text()`: PDF text extraction
- `analyze_paper()`: Content analysis
- `generate_repo_structure()`: Module planning
- `generate_code()`: Code generation
- `generate_tests()`: Test creation
- `save_output()`: File export

## Testing

### What exists

There is no hand-written test suite in this repository. `requirements.txt` installs
pytest, black and flake8, and `python -m pytest` from the root collects the two
generated sample tests, `examples/sample_output/test_model.py` and
`outputs/1805.10616v4/test_model.py`. Both import `torch`, so they run only where
PyTorch is installed, and both test generated code rather than this repository's own.

### A real run
```bash
# Convert a paper you have
python pdf_to_code.py your_paper.pdf

# Look at what it wrote, then run the generated tests
ls generated_your_paper/
python generated_your_paper/test_model.py
```

## Contributing

### Code Style
- Use Black for formatting: `black pdf_to_code.py`
- Use flake8 for linting: `flake8 pdf_to_code.py`
- Add type hints where possible
- Write docstrings for all functions

### Pull Request Process
1. Fork the repository
2. Create feature branch: `git checkout -b feature/new-feature`
3. Make changes and add tests
4. Run tests: `python -m pytest`
5. Format code: `black .`
6. Commit: `git commit -m "Add new feature"`
7. Push: `git push origin feature/new-feature`
8. Create Pull Request

### Adding New Features

#### New AI Provider
1. Work in `pdf_to_code.py`: `_call_bedrock()` is the only place a model is called
   today, and `_analyze_with_bedrock()`, `_generate_structure_with_bedrock()` and
   `_generate_code_with_bedrock()` are the three places its output is used.
2. Keep the heuristic fallback working, since it is what runs when no credentials
   are found.
3. Add the provider's configuration beside the `use_aws` flag in `DemoPaper2Code`.

#### New Output Format
1. Write the new format in `save_output()`, beside the files it writes today: `analysis.json`,
   `structure.json`, the main module, `test_model.py`, `requirements.txt` and `README.md`.
2. Extend `main()` if the format needs an argument. It takes one today, the PDF path.
3. There is no hand-written test suite to add to, so a test for the new format would be the
   first one, beside the generated tests pytest already collects.

## Debugging

### Common Issues
1. **PDF parsing fails**: PyPDF2 is the only PDF library installed. pdfplumber and pymupdf are commented out in `requirements.txt`, so using one means uncommenting it and installing again.
2. **AWS credentials**: Check `aws sts get-caller-identity`
3. **Generated code errors**: Review paper analysis quality
4. **Import errors**: Verify all dependencies installed

### Logging

The converter prints its progress to stdout; there is no logging configuration in the
code, so setting one up would mean adding it to `pdf_to_code.py`.

### Profiling
```bash
# Profile performance
python -m cProfile -o profile.stats pdf_to_code.py paper.pdf
python -c "import pstats; pstats.Stats('profile.stats').sort_stats('cumulative').print_stats(10)"
```

## Roadmap

### Phase 1: Core MVP ✅
- [x] PDF text extraction
- [x] Basic code generation
- [x] Test suite creation
- [x] Repository export

### Phase 2: AI Integration 🚧
- [x] AWS Bedrock integration in the code: `pdf_to_code.py` calls Bedrock with Claude when its `use_aws` flag is on, and falls back to the heuristic analysis when the flag is off or a call fails. No run against a real AWS account is recorded in this repository, and the one committed sample matches the heuristic path. Running it and recording a real run is what remains. Tracked as issue #1.
- [ ] Improved paper analysis
- [ ] Better code quality
- [ ] Provenance tracking

### Phase 3: Web Interface
Built: `app.py` is a Flask app serving one page, `templates/index.html`: upload a PDF,
read the generated files, download them as a ZIP. `run_demo.sh` starts it on port 5000.

Planned:
- [ ] Three-pane layout (issue #2)
- [ ] Real-time processing
- [ ] Interactive debugging
- [ ] React frontend

### Phase 4: Production 📋
- [ ] Sandboxed execution (issue #4)
- [ ] Multi-user support
- [ ] A documented, versioned API: `app.py` already serves `/`, `/upload`, `/download/<path>` and `/status`, so what is missing is a contract around those routes rather than any endpoint at all
- [ ] Cloud deployment
