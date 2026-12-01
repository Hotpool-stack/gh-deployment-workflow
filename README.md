# gh-deployment-workflow
# GitHub Actions Deployment Workflow

A CI/CD pipeline built using **GitHub Actions** to automatically test and deploy a static website to **GitHub Pages** whenever changes are pushed to the `main` branch.

## 🔗 Project & Demo Links
- **Live Website:** [https://github.io](https://github.io)
- **Project Reference:** [https://roadmap.sh](https://roadmap.sh/projects/github-actions-deployment-workflow)

## ⚙️ How It Works
The workflow is defined in `.github/workflows/main.yml` and consists of two main jobs:
1. **`build-and-test`**: Checks out the repository code, displays environment details, and verifies that the required HTML file exists before proceeding.
2. **`deploy-to-pages`**: Runs only if `build-and-test` succeeds on the `main` branch. It packages the site files as an artifact and deploys them directly to GitHub Pages.

## 🚀 How to Run / Reproduce
1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Navigate to the project folder:
   ```bash
   cd gh-deployment-workflow
   ```
3. Make changes to the HTML/CSS files and push to the `main` branch:
   ```bash
   git add .
   git commit -m "Update site content"
   git push origin main
   ```
4. Check the **Actions** tab on GitHub to monitor the automated deployment.
