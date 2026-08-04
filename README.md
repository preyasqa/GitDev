# 🚀 Developers Assistant Pipeline

Developers Assistant is an automated DevOps pipeline hosted on the **EliteA Platform** designed to eliminate "documentation fatigue". It analyzes codebases, generates clean, modern `README.md` files, and automatically creates a Pull/Merge Request—saving developers hours of manual writing.

---

## 🛠️ Key Features
* 📂 **Static Code Analysis:** Automatically inspects codebase layout, languages, and core manifests (like `package.json`, `requirements.txt`, or `go.mod`).
* 📝 **AI-Generated Documentation:** Produces well-structured Markdown, including badges, directory maps, prerequisite steps, and installation guidelines.
* 🔀 **GitHub Integration:** Automatically creates a new feature branch, commits the updated README, and opens a targeted Pull Request.

---

## ⚙️ How It Works
The pipeline orchestrates a seamless three-stage workflow across specialized AI agents:

[Target Repo] ──> [Github Reader] ──> [Readme Creator] ──> [Merge Request Creator] ──> [Target PR]



1. **Github Reader:** Reads and logs the workspace structure.
2. **Readme Creator:** Compiles a context-aware `README.md` file using the parsed data.
3. **Merge Request Creator:** Commits the generated Markdown and opens a Pull/Merge Request.

---

## 🚀 Getting Started

### Prerequisites
* A workspace deployed on the **EliteA Platform**.
* A GitHub Personal Access Token (PAT) with repository read/write permissions.

### Active Pipeline Inputs
* `github_repo_url`: The URL of the repository (e.g., `https://github.com/username/my-project`).
* `branch_name`: The target base branch (e.g., `main`).

---

## 🤝 Contributing
Contributions are welcome! Please open an issue or submit a pull request if you have ideas to optimize the pipeline nodes.

## 📄 License
This project is licensed under the MIT License.
