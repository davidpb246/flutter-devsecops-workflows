## 1. Prerequisites

- [x] 1.1 Create `.github/workflows` directory in target Flutter project
- [x] 1.2 Configure GitHub Secrets for Veracode API ID, API Secret, SonarQube Token, JFrog API Key, JFrog URL

## 2. Reusable CI Workflow

- [x] 2.1 Create `.github/workflows/flutter-ci-reusable.yml` with `workflow_call` trigger
- [x] 2.2 Add Flutter environment setup step (install Flutter, Dart)
- [x] 2.3 Add Veracode SAST scan step using `veracode/veracode-scan-action`
- [x] 2.4 Add Veracode SCA scan step
- [x] 2.5 Add Dart unit test step (`flutter test`)
- [x] 2.6 Add SonarQube analysis step using `sonarsource/sonarqube-scan-action`
- [x] 2.7 Configure workflow to fail on any check failure
- [x] 2.8 Test reusable workflow with sample Flutter project

## 3. Release Workflow

- [x] 3.1 Create `.github/workflows/flutter-release.yml` with `release` event trigger (type: created)
- [x] 3.2 Add same DevSecOps checks as CI workflow (Veracode, tests, SonarQube)
- [x] 3.3 Add step to extract version from release tag
- [x] 3.4 Add step to build Flutter package artifact with release version
- [x] 3.5 Add step to publish artifact to JFrog Artifactory using JFrog CLI
- [x] 3.6 Configure workflow to fail on any check or publish failure
- [x] 3.7 Test release workflow with sample release

## 4. Repository Configuration

- [x] 4.1 Set CI workflow as required status check for main branch merge
- [x] 4.2 Verify all secrets are correctly configured
