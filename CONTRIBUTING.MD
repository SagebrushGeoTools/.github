# 🤝 Contributing to SagebrushGeoTools

We welcome contributions from everyone—whether you're reporting a bug, suggesting a new feature, or submitting a code change. Your help makes these tools better for the whole geophysical community!

Please take a moment to review this document before contributing.

---

## 🙋 How Can I Contribute?

### 1. Ideas, Suggestions, and Feedback
If you have an idea for a new tool, a major enhancement, or general feedback, please start by opening a **Feature Request** issue.

* **Goal:** To discuss the problem, desired solution, and overall value *before* writing any code.
* **Action:** Head to the [Issues tab](../issues) and select the `✨ Feature Request` template.

### 2. Reporting Bugs
Found something that isn't working as expected? Please let us know!

* **Goal:** To give us the information needed to reproduce and fix the bug quickly.
* **Action:** Head to the [Issues tab](../issues) and select the `🐛 Bug Report` template. Please include clear steps to reproduce the problem and details about your environment.

### 3. Submitting Code Changes (Pull Requests)
We love code contributions! Before you begin writing code, please check the existing Issues or open a new one to discuss your proposed change. This ensures no one is duplicating effort.

#### The Contribution Process:

1.  **Fork** the repository you want to work on (e.g., `AirMagTools`).
2.  **Clone** your fork to your local machine.
3.  Create a new, descriptive **Git Branch** for your work (e.g., `feat/add-gradient-calc` or `fix/aem-data-crash`).
4.  **Write Code** and add any necessary **Unit Tests** to cover your changes. All tests must pass!
5.  Ensure your code follows our style guide (we use [PEP 8](https://peps.python.org/pep-0008/) for Python, and we recommend using a formatter like **Black**).
6.  Update any relevant **documentation** (docstrings, example notebooks, etc.).
7.  **Commit** your changes with clear, descriptive commit messages.
8.  **Push** your branch to your fork on GitHub.
9.  Open a **Pull Request (PR)** against the main `SagebrushGeoTools/[RepoName]` repository's `main` branch.

* **Action:** When opening the PR, fill out the provided `PULL_REQUEST_TEMPLATE.md` completely. This ensures proper tracking and review.

---

## 🛠️ Development Setup (Getting Started)

To start developing locally, you should generally follow these steps:

1.  **Dependencies:** Ensure you have Python **3.10 or higher** installed.
2.  **Install:** Use pip to install the required development packages:
    ```bash
    pip install .
    ```
3.  **Testing:** We use `pytest` for testing. Run the test suite before submitting a PR:
    ```bash
    pytest
    ```

---

## 📝 Code of Conduct
Please note that this project is governed by our **Code of Conduct**. By participating, you are expected to uphold this code. Please report unacceptable behavior to [INSERT CONTACT EMAIL HERE].

*Thank you for helping us build better tools for geophysics!*