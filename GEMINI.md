# Code Review Guidelines

When reviewing Pull Requests in this repository:
- Focus on bugs, security vulnerabilities (hardcoded secrets, command injection, unsafe permissions), and error handling.
- Skip minor formatting nitpicks unless they hurt readability.
- For shell scripts, Dockerfiles, or IaC (Terraform/CloudFormation/Kubernetes), flag missing `set -euo pipefail`, unpinned image tags, or overly broad IAM/RBAC permissions.
- Keep comments concise and provide concrete, copy-pasteable fixes.