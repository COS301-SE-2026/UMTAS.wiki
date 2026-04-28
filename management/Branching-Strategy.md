# Branching Strategy

This project follows a [e.g. GitFlow / Trunk-based] branching strategy to ensure code quality and stable releases.

---

## 🌿 Branches

*   **`main`**: Reflects the production-ready state. Merged only before Demos.
*   **`setup`**: Current active development and infrastructure stabilization.
*   **`feature/*`**: Individual feature development.
*   **`fix/*`**: Bug fixes.

---

## 🔄 Workflow

1.  Create a branch from `setup` (or `main`).
2.  Implement changes following the **Brand Style Guide**.
3.  Ensure tests pass locally.
4.  Open a Pull Request.
5.  Review and merge.

> **Note:** All commits must use the system Git CLI as per project requirements.
