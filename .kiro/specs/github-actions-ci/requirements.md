# Requirements Document

## Introduction

This feature extends the existing GitHub Actions CI workflow (`.github/workflows/ci.yml`) to enforce Rust code quality on every pull request. Specifically, it adds a `cargo clippy -- -D warnings` step to catch lints as errors, ensures `cargo fmt --check` coverage is consistent and visible, and adds CI status badges to the README so contributors can see build health at a glance.

The project is a Stellar token factory with a Rust/Soroban smart contract in `contracts/` and a React/TypeScript frontend in `frontend/`. The existing CI already has a `contract-fmt` job running `cargo fmt -- --check` in the `contracts/` workspace, but there is no clippy job. The contract source already contains `#![cfg_attr(not(test), deny(clippy::unwrap_used))]` and similar deny attributes, indicating clippy cleanliness is expected.

## Glossary

- **CI_Workflow**: The GitHub Actions pipeline defined in `.github/workflows/ci.yml`
- **Clippy**: The official Rust linter (`cargo clippy`), used to catch common mistakes and enforce code style
- **Rustfmt**: The official Rust formatter (`cargo fmt`), used to enforce consistent code formatting
- **PR**: A GitHub pull request targeting the `main` branch
- **Contracts_Workspace**: The Rust workspace rooted at `contracts/` containing the `token-factory` crate
- **Status_Badge**: A Markdown image link in `README.md` that displays the live pass/fail state of a CI job
- **Deny_Warnings**: The `-D warnings` flag passed to clippy, which causes any warning to be treated as a compile error

## Requirements

### Requirement 1: Clippy Enforcement on Every PR

**User Story:** As a contributor, I want clippy to run automatically on every PR, so that lint regressions are caught before code is merged.

#### Acceptance Criteria

1. WHEN a pull request targets the `main` branch, THE CI_Workflow SHALL run `cargo clippy -- -D warnings` against the Contracts_Workspace.
2. WHEN `cargo clippy -- -D warnings` produces any warning or error, THE CI_Workflow SHALL fail the PR check.
3. WHEN `cargo clippy -- -D warnings` produces no warnings or errors, THE CI_Workflow SHALL pass the clippy check and allow the PR to proceed.
4. THE CI_Workflow SHALL install the `clippy` component via `dtolnay/rust-toolchain` before running the clippy step.
5. THE CI_Workflow SHALL use `Swatinem/rust-cache` for the clippy job to avoid redundant dependency compilation.

### Requirement 2: Consistent Rustfmt Coverage

**User Story:** As a contributor, I want `cargo fmt --check` to run on every PR, so that formatting regressions are caught before code is merged.

#### Acceptance Criteria

1. WHEN a pull request targets the `main` branch, THE CI_Workflow SHALL run `cargo fmt -- --check` against the Contracts_Workspace.
2. WHEN `cargo fmt -- --check` detects any unformatted file, THE CI_Workflow SHALL fail the PR check.
3. THE CI_Workflow SHALL install the `rustfmt` component via `dtolnay/rust-toolchain` before running the fmt check step.
4. THE CI_Workflow SHALL set `working-directory: contracts` for the fmt check step, consistent with the existing `contract-fmt` job.

### Requirement 3: README CI Status Badges

**User Story:** As a contributor or maintainer, I want to see CI status badges in the README, so that I can quickly assess the health of the main branch without opening GitHub Actions.

#### Acceptance Criteria

1. THE README SHALL display a status badge for the clippy CI job that reflects the current pass/fail state of the `main` branch.
2. THE README SHALL display a status badge for the Rust formatting CI job that reflects the current pass/fail state of the `main` branch.
3. THE README SHALL display a status badge for the contract build CI job that reflects the current pass/fail state of the `main` branch.
4. THE README SHALL display a status badge for the contract tests CI job that reflects the current pass/fail state of the `main` branch.
5. WHEN a user clicks a status badge, THE README SHALL navigate the user to the corresponding GitHub Actions workflow run page.
6. THE README SHALL place all CI status badges in a dedicated section near the top of the document, below the project title and above the feature list.

### Requirement 4: Existing Clippy Warnings Resolved

**User Story:** As a maintainer, I want the existing contract source to pass `cargo clippy -- -D warnings` without suppressions, so that the new CI gate is immediately green on merge.

#### Acceptance Criteria

1. THE Contracts_Workspace SHALL produce zero clippy warnings when `cargo clippy -- -D warnings` is executed against the `token-factory` crate.
2. IF a clippy warning cannot be resolved by fixing the code, THEN THE Contracts_Workspace SHALL suppress it with a targeted `#[allow(...)]` attribute accompanied by a comment explaining why the suppression is necessary.
3. THE Contracts_Workspace SHALL NOT use a blanket `#![allow(warnings)]` or `#![allow(clippy::all)]` attribute to silence warnings.
