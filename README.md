DevHealth

AI-powered developer environment health checker. DevHealth scans your setup, gives it a health score out of 100, explains problems in plain language, and can fix many of them automatically.

FEATURES
- Environment scan: checks Node.js, Python, Git, Docker, environment variables, and project dependencies
- Health score: 0-100 score with grades from A+ to F
- AI Doctor: uses the Claude API to explain why each issue would break your project
- One-click fix: automatically fixes common problems
- Team lock file: a shared .devhealth.lock file catches machines that don't match the team setup
- Watch mode: re-checks your environment as things change
- Git pre-commit hook: blocks commits from a broken setup
- JSON export: save results for reports or CI
- Cross-platform: works on Windows, macOS, and Linux

TECH STACK
- Python
- Click (CLI)
- Claude API (Anthropic)

INSTALLATION
    git clone https://github.com/Roshna671GitHub/DEVHEALTH2.git
    cd DEVHEALTH2
    pip install -r requirements.txt

CONFIGURATION
To use the AI Doctor, set your Claude API key:
    export ANTHROPIC_API_KEY=your_key_here

On Windows (PowerShell):
    $env:ANTHROPIC_API_KEY="your_key_here"

USAGE
Scan your environment:
    python devhealth.py check

Get an AI explanation of issues:
    python devhealth.py doctor

Automatically fix problems:
    python devhealth.py fix

Create a team lock file:
    python devhealth.py lock

Watch mode:
    python devhealth.py watch

Export results as JSON:
    python devhealth.py check --json

HOW IT WORKS
1. DevHealth scans installed tools, versions, env vars, and dependencies.
2. Each check adds or removes points to produce the health score.
3. The AI Doctor sends the issues to the Claude API and returns plain-language explanations.
4. The lock file records the team's expected setup so mismatches are flagged.
5. The pre-commit hook runs a check before every commit.

PROJECT STRUCTURE
DEVHEALTH2/
  devhealth.py
  checks/
  requirements.txt
  README.md

FUTURE IMPROVEMENTS
- Support for more languages and tools
- CI/CD integration
- Web dashboard for team health

