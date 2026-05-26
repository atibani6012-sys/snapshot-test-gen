# snapshot-test-gen

> Creates snapshot tests for API responses and UI components with auto-update on intentional changes

## Installation

```bash
pip install snapshot-test-gen
# or
git clone https://github.com/atibani6012-sys/snapshot-test-gen.git
cd snapshot-test-gen
pip install -r requirements.txt
```

## Usage

```bash
python main.py --help
python main.py /path/to/project
python main.py /path/to/project --output report.json
```

## Features

- ✅ Creates snapshot tests for API responses and UI components with auto-update on intentional changes
- ✅ Built with Windsurf using GPT-4o
- ✅ JSON and text report output
- ✅ Configurable analysis depth
- ✅ CI/CD integration ready
- ✅ Cross-platform support

## How It Works

This tool uses AI-powered analysis to generate comprehensive test suites from code analysis.

### Architecture

```
snapshot-test-gen/
├── main.py          # Main entry point
├── analyzer.py         # Core analysis engine
├── reporter.py         # Report generation
├── utils.py            # Utility functions
├── requirements.txt    # Dependencies
└── README.md           # This file
```

## Requirements

- Python 3.8+
- See `requirements.txt` for dependencies

## License

MIT License

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## Screenshots

### Code Analysis
![Code Analysis](screenshots/code.png)

### CLI Output
![CLI Output](screenshots/output.png)

### Report
![Report](screenshots/report.png)
