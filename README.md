# Commit-Message-PR-Scope-Analyzer
Commit Message &amp; PR Scope Analyzer  The Commit Message &amp; PR Scope Analyzer is a Python-based developer productivity tool designed to improve the quality, consistency, and clarity of Git commit messages and GitHub Pull Request (PR) descriptions. In software development, clear commit messages and well-structured PR descriptions play an important role
🔍 Commit Message & PR Scope Analyzer

📌 Project Overview

Commit Message & PR Scope Analyzer is a developer productivity tool designed to analyze Git commit messages and Pull Request (PR) descriptions.

The tool helps developers maintain clean GitHub repositories by checking commit message formats, identifying unclear descriptions, detecting missing information, and ensuring that Pull Requests properly explain their changes.

It aims to improve code collaboration, maintainability, and consistency in software development projects.

🎯 Objectives

* Improve Git commit message quality.
* Analyze Pull Request descriptions.
* Identify unclear or incomplete commit messages.
* Detect missing PR information.
* Encourage consistent commit message formatting.
* Improve collaboration among developers.

✨ Key Features

1. Commit Message Analysis
    * Check commit message length.
    * Identify empty or unclear messages.
    * Validate Conventional Commit formats.
    * Suggest improvements.
2. Pull Request Analysis
    * Check PR title and description.
    * Identify missing sections.
    * Detect vague descriptions.
    * Verify whether the scope of changes is explained.
3. Quality Scoring
    * Generate a commit quality score.
    * Evaluate PR description quality.
    * Display warnings and improvement suggestions.
4. Developer-Friendly Output
    * Show analysis results.
    * Highlight potential issues.
    * Provide recommendations for better documentation.

🛠️ Technologies Used

* Python
* Git
* GitHub
* Regular Expressions (Regex)
* GitHub REST API (optional integration)

📂 Project Structure

Commit-PR-Analyzer/
│
├── src/
│   ├── commit_analyzer.py
│   ├── pr_analyzer.py
│   └── utils.py
│
├── tests/
│   └── test_analyzer.py
│
├── examples/
│   └── sample_commits.txt
│
├── main.py
├── requirements.txt
├── README.md
└── LICENSE

⚙️ Installation

Step 1: Clone the repository

git clone https://github.com/your-username/Commit-PR-Analyzer.git

Step 2: Navigate to the project

cd Commit-PR-Analyzer

Step 3: Install dependencies

pip install -r requirements.txt

▶️ How to Run

Run the main Python program:

python main.py

📝 Example

Input Commit Message:

fix: resolve login authentication issue

Expected Analysis:

Commit Message Analysis
Status: Valid
Type: Fix
Description: Resolve login authentication issue
Quality: Good

Invalid Commit Example:

updated some files

Expected Analysis:

Status: Needs Improvement
Issue: Unclear commit message
Suggestion: Use a meaningful description.

Examples illustrate the intended output; actual results depend on implementation.

🔮 Future Enhancements

* Integrate directly with GitHub repositories.
* Automatically analyze Pull Requests.
* Add AI-powered commit message suggestions.
* Generate detailed quality reports.
* Build a web-based dashboard.
* Integrate with GitHub Actions for automatic PR checks.

🎓 Project Domain

Software Development | Developer Tools | GitHub Automation

📜 License

This project is intended for educational and development purposes.

⸻

Developed by: Sai Naveen

University: Dayananda Sagar University
