# Paper2Repo

Proof of concept: turn a research paper's PDF into a runnable Python repository. The target is under 10 minutes per paper; this is early-stage and not everything works end to end yet - see **Current Status** below.

## 🚀 Quick Demo

### Web Interface (Recommended)
```bash
# Clone and setup
git clone https://github.com/irvan-putra/paper2repo.git
cd paper2repo

# Start web demo
./run_demo.sh

# Visit http://localhost:5000 in your browser
# Upload a PDF and see the magic happen!
```

### Command Line
```bash
# Convert a paper to code
python pdf_to_code.py your_paper.pdf

# Results in generated_your_paper/ folder
cd generated_your_paper/
python model.py  # Run the generated model
python test_model.py  # Run tests
```

## ✨ Features

- **PDF to Code**: Extract ML methods and generate runnable Python implementations
- **Automated Testing**: Generate smoke tests for validation
- **AWS Integration**: an Amazon Bedrock path with Claude that switches on when AWS credentials are found, with the heuristic generator as the fallback
- **Complete Repos**: export with a README, tests, requirements, and the analysis and structure as JSON

## 🎯 Goals

- >60% of papers compile and pass tests in <10 minutes
- <30 lines of user corrections needed
- Clear provenance linking between code and paper
- Support for simple to moderate ML papers

## 🏗️ Architecture

```
PDF Upload → Parser → Planner → Generator → Export
     ↓         ↓        ↓          ↓         ↓
  Storage   Analysis  Structure  Code, tests  Repo
```

## 🛠️ Tech Stack

Everything below is in the repository; there is no other service behind it.

- **Backend**: Python and Flask 3.0 (`app.py`, `requirements.txt`)
- **Frontend**: one Jinja template, `templates/index.html`, with Tailwind CSS loaded from a CDN
- **PDF parsing**: PyPDF2 3.0.1 (`pdf_to_code.py`)
- **AI**: Amazon Bedrock with Claude through `boto3` when AWS credentials are found, otherwise the heuristic analysis and the template generator (`pdf_to_code.py`)
- **Generated code**: PyTorch and NumPy, the two the generated templates import
- **Storage**: files on disk under `uploads/` and `outputs/`; no database
- **Running it**: `./run_demo.sh` makes a virtualenv, installs `requirements.txt` and starts Flask on port 5000. There is no Dockerfile.

## 📝 Example Output

From paper "Dynamic Network Model from Partial Observations", the committed run in `outputs/1805.10616v4/`:

```python
class NeuralNetworkModel(nn.Module):
    """
    Implementation of Neural Network from paper: Dynamic Network Model from Partial Observations
    
    Architecture: Recurrent neural network with memory cells
    """
    
    def __init__(self, input_dim=784, hidden_dim=256, output_dim=10):
        super().__init__()
        self.fc1 = nn.Linear(input_dim, hidden_dim)
        self.fc2 = nn.Linear(hidden_dim, hidden_dim)
        self.fc3 = nn.Linear(hidden_dim, output_dim)
        # ... rest of implementation
```

## 🚀 Getting Started

After cloning, run `sh ci/install-hooks.sh` once, so the identity check runs
before every commit.

### Prerequisites
- Python 3. No interpreter version is pinned in the repository: `requirements.txt` pins the packages, not Python.
- AWS credentials, only if you want the Bedrock path
- Git

### Installation
```bash
git clone https://github.com/irvan-putra/paper2repo.git
cd paper2repo
pip install -r requirements.txt
```

### Basic Usage
```bash
# Convert a paper (demo mode)
python pdf_to_code.py paper.pdf

# With the Bedrock path on (needs AWS credentials)
export AWS_ACCESS_KEY_ID=your_key
export AWS_SECRET_ACCESS_KEY=your_secret
python pdf_to_code.py paper.pdf
```

## 📚 Documentation

- [Architecture Overview](docs/architecture.md): the pipeline, the two paths and the demo as they are today
- [Development Guide](docs/development.md): setup, testing, code structure and the roadmap

Plans for a larger service, none of them built here: [paper2repo_architecture.md](docs/paper2repo_architecture.md), [paper2repo_complete_spec.md](docs/paper2repo_complete_spec.md), [paper2repo_task_plan.md](docs/paper2repo_task_plan.md), [paper2repo_v1_plan.md](docs/paper2repo_v1_plan.md).

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Roadmap

### 📊 Current Status


✅ **Proof of Concept Complete**
- PDF text extraction working
- Basic code generation functional
- Test suite generation
- Complete repository export

💡 **Ideas**
- AWS Bedrock integration for better AI. Tracked as issue #1.
- Web UI with three-pane layout. Tracked as issue #2.
- Advanced provenance tracking. Tracked as issue #3.
- Sandboxed code execution. Tracked as issue #4.

- [#5 The download route zips any filesystem path it is given, and the demo runs a debug server open to the network](https://github.com/irvan-putra/paper2repo/issues/5)

## 📄 License

This project is licensed under the GNU Affero General Public License v3.0 - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Inspired by NotebookLM's multi-panel, source-grounded UX
- Research baselines: Paper2Code, PaperCoder

## 📞 Contact

- **Issues**: [GitHub Issues](https://github.com/irvan-putra/paper2repo/issues)

---

**Target: a runnable repository in under 10 minutes per paper.** 🎯

---

Built with AI assistance (Instinct, AWS Kiro, Amazon Q Developer and others). Not everything has been reviewed by Irvan.
