## ADDED Requirements

### Requirement: Reusable Flutter CI workflow supports DevSecOps checks
The reusable GitHub Actions CI workflow SHALL run Veracode SAST/SCA scans, Dart unit tests, and SonarQube analysis for Flutter/Dart projects.

#### Scenario: CI workflow runs on pull request
- **WHEN** a pull request is opened or updated targeting the main branch
- **THEN** the reusable CI workflow is triggered, runs all checks, and reports status

#### Scenario: Veracode SAST scan executes
- **WHEN** the CI workflow runs
- **THEN** Veracode SAST scan is executed using project source code

#### Scenario: Veracode SCA scan executes
- **WHEN** the CI workflow runs
- **THEN** Veracode SCA scan is executed to detect vulnerable dependencies

#### Scenario: Dart unit tests execute
- **WHEN** the CI workflow runs
- **THEN** Dart unit tests are executed with `flutter test`

#### Scenario: SonarQube analysis executes
- **WHEN** the CI workflow runs
- **THEN** SonarQube analysis is executed for Dart/Flutter code

#### Scenario: CI workflow is required for merge
- **WHEN** a pull request is ready to merge
- **THEN** the CI workflow status check SHALL be passing as a required condition

### Requirement: Reusable CI workflow uses workflow_call trigger
The CI workflow SHALL use the `workflow_call` trigger to allow reuse across multiple Flutter projects.

#### Scenario: Workflow is callable
- **WHEN** another workflow references this CI workflow
- **THEN** the workflow executes with provided inputs (e.g., Flutter version, Veracode profile)
