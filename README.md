<p align="center"><img src="docs/readme/logo.svg" width="88" height="88" alt="Codifier Logo"></p>

<h3 align="center">
  <picture>
    <source media="(max-width: 720px)" srcset="docs/readme/title-narrow.svg">
    <img src="docs/readme/title.svg" alt="Codifier: Python Code Quality Scanner">
  </picture>
</h3>

<p align="center"><strong>Catch Issues Before You Commit.</strong></p>

<p align="center"><img src="docs/readme/python.svg" alt="Python 3.11+" height="31">&ensp; <img src="docs/readme/ruff.svg" alt="Ruff Lint" height="31">&ensp; <img src="docs/readme/terminal.svg" alt="CLI Local" height="31">&ensp; <img src="docs/readme/githubactions.svg" alt="GitHub Actions" height="31"></p>

<p align="center"><img src="docs/readme/html5.svg" alt="HTML Report" height="31">&ensp; <img src="docs/readme/json.svg" alt="JSON Export" height="31">&ensp; <img src="docs/readme/report.svg" alt="SARIF Export" height="31">&ensp; <img src="docs/readme/license.svg" alt="License MIT" height="31"></p>

<p align="center">Scan a Python project, inspect findings in an offline report and see what changed since your last scan.</p>

<p align="center"><sub><strong>Read-Only By Default</strong> &ensp; Codifier reads your source without running it. You decide which fixes to make.</sub></p>

<p align="center"><a href="#demo">Watch&nbsp;Demo</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#start">Quick&nbsp;Start</a>&emsp; &emsp;<a href="docs/beginner-guide.md">Beginner&nbsp;Guide</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://github.com/ahmetrida/codifier/releases/latest">Latest&nbsp;Release</a></p>

## <a name="demo"></a>Product Demo

<img src="docs/readme/codifier.gif" width="960" alt="An offline scan finds three issues in a sample Python project. After manual edits, a second scan passes and shows three resolved findings.">

<sub>27 Seconds &ensp;·&ensp; Python Scan &ensp;·&ensp; Sample Project</sub>

## Key Architectural Features

<details open>
<summary><strong>1. Python Checks</strong></summary>

Find syntax errors, unused imports, complex functions and repeated code. Selected Ruff rules flag potential bugs and security issues for review.

</details>

<details open>
<summary><strong>2. Reports & Privacy</strong></summary>

Search, filter and expand findings offline. Reports can include file paths, project names, Git details and scan times. Review them before sharing.

</details>

<details open>
<summary><strong>3. Quality Gates</strong></summary>

A completed scan can fail the gate. The default allows zero errors and warnings. Exit codes are `0` for pass, `1` for fail and `2` for an incomplete or invalid scan.

Use an existing coverage report to require a minimum percentage.

```sh
codifier scan . --coverage coverage.xml --min-coverage 80
```

</details>

<details open>
<summary><strong>4. Baseline Comparison</strong></summary>

Run the first command before editing and the second after your changes. Keep the folder, rules and tool versions consistent.

```sh
codifier scan . --format json --output baseline.json
codifier scan . --baseline baseline.json --format html --output comparison.html
```

Add `--gate-new-findings` with a baseline to apply error and warning limits only to new findings.

</details>

<details open>
<summary><strong>5. Dependency Advisories</strong></summary>

Default scans stay offline. The optional `--check-advisories` flag sends package names and exact PyPI pins to the [Public OSV API](https://google.github.io/osv.dev/api/). Use it only for dependencies you can share.

</details>

## Technology Stack

| Layer | Technology |
| --- | --- |
| Scanner | Python, Ruff, packaging |
| Reports | Terminal, HTML, JSON, SARIF |
| Tests | Python unittest and GitHub Actions |

## Project Structure

| Path | Purpose |
| --- | --- |
| `src/codifier/` | Scanner, rules, quality gates and reports |
| `tests/` | Command and report checks |
| `docs/` | Guides, limits and continuous integration |
| `pyproject.toml` | Package requirements and CLI entry point |

## <a name="start"></a><a name="quick-start"></a>Quickstart & Installation

### Option A · Scan A Project

Use Python 3.11 or later in a virtual environment. Run these commands from the project you want to scan.

```sh
python -m pip install https://github.com/ahmetrida/codifier/archive/refs/heads/main.zip
codifier scan .
codifier scan . --format html --output report.html
```

Open `report.html` in a browser. If the file already exists, choose a new output name.

<details open>
<summary><strong>Option B · Preview A Report</strong></summary>

```sh
codifier view report.html
```

Open the printed local address. Keep the port private. Press `Ctrl+C` to stop the viewer.

</details>

<details open>
<summary><strong>Project Settings</strong></summary>

Place this table in the scanned project’s `pyproject.toml`. Explicit command-line thresholds take precedence.

```toml
[tool.codifier]
exclude = ["generated", "src/legacy.py"]
select = ["E9", "F", "C90", "S"]
max_errors = 0
max_warnings = 2
```

</details>

<details open>
<summary><strong>Development</strong></summary>

From a checkout of Codifier, install the package and run the tests.

```sh
python -m pip install .
python -m unittest discover -s tests -v
```

</details>

## Report Navigation & Guides

[Supported Features And Limits](docs/support.md) &nbsp;·&nbsp; [GitHub Actions Example](docs/ci.md) &nbsp;·&nbsp; [CI Checks](https://github.com/ahmetrida/codifier/actions/workflows/python-tests.yml)

[Technical Specification](docs/design.md) &nbsp;·&nbsp; [Changelog](CHANGELOG.md) &nbsp;·&nbsp; [Report Bug](https://github.com/ahmetrida/codifier/issues)

## License

Distributed under the [MIT License](LICENSE).

## Contact

**Codifier · Built By [Ahmet Rida](https://ahmetrida.com)**<br>
*Python • Ruff • Offline Reports*

[Website · ahmetrida.com](https://ahmetrida.com) &nbsp;·&nbsp; [Contact · contact@ahmetrida.com](mailto:contact@ahmetrida.com) &nbsp;·&nbsp; [Support · support@ahmetrida.com](mailto:support@ahmetrida.com)
