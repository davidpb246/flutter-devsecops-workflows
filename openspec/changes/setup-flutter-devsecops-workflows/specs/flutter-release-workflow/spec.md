## ADDED Requirements

### Requirement: Release workflow triggers on GitHub release creation
The release workflow SHALL trigger when a new GitHub release is created.

#### Scenario: Release workflow runs on release creation
- **WHEN** a GitHub release with event type `created` is published
- **THEN** the release workflow executes all checks and publishing steps

### Requirement: Release workflow runs same DevSecOps checks as CI
The release workflow SHALL run Veracode SAST/SCA scans, Dart unit tests, and SonarQube analysis identical to the CI workflow.

#### Scenario: Security checks run on release
- **WHEN** the release workflow executes
- **THEN** Veracode SAST/SCA, unit tests, and SonarQube analysis are run

### Requirement: Release workflow builds Flutter package artifact
The release workflow SHALL build the Flutter package artifact using the release version.

#### Scenario: Artifact is built with release version
- **WHEN** the release workflow runs, and the release has a tag (e.g., `v1.0.0`)
- **THEN** the Flutter package is built with the version from the release tag

### Requirement: Release workflow publishes artifact to JFrog Artifactory
The release workflow SHALL publish the built Flutter package artifact to a JFrog Artifactory pub repository with the release version.

#### Scenario: Artifact published to Artifactory
- **WHEN** the release workflow runs and checks pass
- **THEN** the artifact is uploaded to the configured JFrog Artifactory pub repository with the release version as the artifact version
