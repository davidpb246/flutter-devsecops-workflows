## Why

Need automated DevSecOps pipeline for Flutter/Dart projects to enforce security validation (SAST/SCA via Veracode), code quality (SonarQube), and unit tests before merge, plus automated artifact publishing to JFrog Artifactory on release.

## What Changes

- Create reusable GitHub Actions CI workflow for Flutter/Dart projects with:
  - Veracode SAST and SCA scanning
  - Dart unit test execution
  - SonarQube analysis
  - Required status check for merge
- Create GitHub Actions release workflow triggered on GitHub release creation:
  - Runs same security/quality checks as CI
  - Builds Flutter package artifact
  - Publishes artifact to JFrog Artifactory pub repository with release version

## Capabilities

### New Capabilities
- `flutter-ci-workflow`: Reusable GitHub Actions CI workflow for Flutter/Dart with DevSecOps checks
- `flutter-release-workflow`: GitHub Actions release workflow for Flutter/Dart artifact publishing to JFrog Artifactory

### Modified Capabilities

## Impact

- `.github/workflows/` directory: new workflow files
- Requires Veracode, SonarQube, JFrog Artifactory credentials configured as GitHub Secrets
- Affects merge requirements (CI workflow must pass)
- Affects release process (automated artifact publishing)
