# Skill: Python dependency management (venv + requirements.txt)

## Systematic procedure — 5 steps

### 1. Justify the dependency
- Answer before adding: what problem cannot be solved with stdlib or existing packages?
- Verify if a package already present covers the need.
- Never a dependency for a few lines implementable by hand (`ponytail`): it is the signal that the need does not exist.

### 2. Project constraints
- Read the Python version in `pyproject.toml`, `setup.py`, or CI config: verify that the package (and its version) supports this Python version.
- If the project has pure business features: their `models.py` stays at **zero external dependency**. Never a new dependency imported by business feature models.
- Use `venv` for isolation: `python -m venv .venv && source .venv/bin/activate`.

### 3. Declare with minimal pins
- Pin to compatible versions: `package>=x.y,<next_major` or exact `package==x.y.z` for critical deps.
- Avoid `package` (unpinned) and `package>=latest`.
- Dev dependencies in `requirements-dev.txt` or a separate section (pytest, mypy, ruff, etc.).

### 4. Install and verify
```bash
pip install -r requirements.txt
python -c "import <package>"
pytest
mypy src/
ruff check src/
```
- `requirements.txt` is committed: include it in the commit.
- Verify that no existing package version was bumped along the way (`pip freeze | diff` before/after).

### 5. Document in requirements.txt
- Group by role with comments, as existing (`# Database`, `# MCP SDK`, `# Testing`...).
- Keep `requirements.txt` sorted within each group.

## Forbidden anti-patterns

- Adding a package "just in case" or for a single trivial function implementable in a few lines.
- Unpinned dependencies (`package` without version) in production requirements.
- Updating unrelated packages in the same commit.
- Introducing a dependency that forces business feature models.
