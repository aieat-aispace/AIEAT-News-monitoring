# Release Checklist

This checklist is for publishing official releases from the org repository.

## 1. Pre-Release Validation

- Confirm all intended changes are merged to main.
- Update CHANGELOG.md with the new version and date.
- Run local smoke checks:
  - pip install -r requirements.txt
  - python -m compileall app run_ui.py
- Verify the app starts locally with python run_ui.py.

## 2. Versioning

- Use semantic version tags: vMAJOR.MINOR.PATCH
- Examples:
  - v1.0.1 for bug fixes
  - v1.1.0 for backward-compatible features
  - v2.0.0 for breaking changes

## 3. Publish Release

- Create and push an annotated tag:
  - git tag -a vX.Y.Z -m "Release vX.Y.Z"
  - git push origin vX.Y.Z
- The GitHub Actions release workflow will:
  - Build Windows artifact from build_app.spec
  - Upload zip artifact to the release
  - Generate release notes

## 4. Post-Release

- Validate release page contains:
  - Correct tag and notes
  - Downloadable asset(s)
- Announce the release internally.
- Open follow-up issues for known problems or deferred work.