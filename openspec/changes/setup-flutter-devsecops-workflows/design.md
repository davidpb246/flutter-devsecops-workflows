## Context

Flutter/Dart projects currently lack automated DevSecOps checks and artifact publishing. Need reusable GitHub Actions workflows to standardize CI/CD for Flutter packages, including security scanning (Veracode SAST/SCA), unit tests, SonarQube analysis, and automated publishing to JFrog Artifactory on release.

## Goals / Non-Goals

**Goals:**
- Create reusable GitHub Actions CI workflow for Flutter/Dart with Veracode, unit tests, SonarQube
- Create release workflow to build and publish Flutter artifacts to JFrog Artifactory
- Enforce CI workflow as required status check for merge
- Use reusable workflows for consistency across Flutter projects

**Non-Goals:**
- Support for non-Flutter Dart projects
- Deployment to app stores (Google Play/Apple App Store)
- Integration with other Artifactory types (only pub repositories)

## Decisions

1. **Reusable CI Workflow**: Use `workflow_call` trigger for CI workflow to allow reuse across multiple Flutter projects. Rationale: Reduces duplication, enforces consistent checks. Alternatives considered: Single standalone workflow per project (more duplication).
2. **Veracode Scanning**: Use official Veracode GitHub Action (`veracode/veracode-scan-action`) for SAST and SCA. Rationale: Official support, integrates directly with Veracode platform. Alternatives considered: CLI tool (more complex setup).
3. **SonarQube Analysis**: Use `sonarsource/sonarqube-scan-action` for Dart/Flutter analysis. Rationale: Official action, supports Dart language plugin.
4. **Artifact Publishing**: Use JFrog CLI in release workflow to publish to Artifactory pub repo. Rationale: Official JFrog tool, supports versioned publishing. Alternatives considered: REST API (more complex).
5. **Release Trigger**: Use `release` event with `types: [created]` to trigger publishing. Rationale: Aligns with GitHub release process, uses release tag as version.

## Risks / Trade-offs

- [Veracode scan failures] → Ensure Veracode credentials are correctly configured as GitHub Secrets; add scan failure to workflow failure conditions
- [JFrog publish failures] → Validate Artifactory credentials and repo permissions before release; add publish step failure to workflow failure
- [Reusable workflow versioning] → Pin workflow versions to specific commit SHAs to avoid breaking changes
