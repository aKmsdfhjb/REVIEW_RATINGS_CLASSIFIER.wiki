
# https://www.google.com/search?q=CI-CD

This project uses **GitHub Actions** for Continuous Integration and Continuous Deployment.

### Workflow: Continuous Integration

Every push to `main` triggers the `ci-cd.yml` workflow:

1. **Linting:** Checks code style with `flake8`.
2. **Environment Setup:** Installs dependencies in a Python 3.10 environment.
3. **ML Model Sanity Check:** Verifies that the serialized model (`.pkl`) is present and loadable.
4. **Testing:** Runs the test suite via `pytest`.

### Note on Large Files

Since `.pkl` files are binary, we use **Git LFS** (Large File Storage). Ensure your local Git client has LFS installed to properly track model changes.

---
