# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v0.1.0-beta] - 2026-01-30

### Beta Release
- Initial beta release for GitHub Marketplace testing
- Uses qBraid staging API environment
- Ready for early adopters and testing
- Full deployment pipeline implemented
- Security scanning and validation included

### Environment
- **API Endpoint**: `api-v2.qbraid.com`
- **Status**: Beta - Not for production use
- **Support**: Community feedback encouraged

### Usage
```yaml
uses: qBraid/upload-course-action@v0.1.0-beta
```

## [Unreleased]

### Security
- Bumped `certifi` to 2026.10.23 in `uv.lock` to fix GHSA-6q48-6c7w-9gw2 (Dependabot alert 13)
- Bumped `black` to 26.10.1 in `uv.lock` to fix CVE-2026-114134 (Dependabot alert 12)
- Bumped `urllib3` to 2.8.0 in `uv.lock` to fix CVE-2026-97687 and CVE-2026-97688 (Dependabot alerts 10, 9)
- Bumped `pylint` to 4.1.4 (and `astroid` to 4.3.4) in `uv.lock` to fix CVE-2026-114608 (Dependabot alert 14)
- Added minimum versions for `certifi` (2026.10.18) and `urllib3` (2.8.0) in `pyproject.toml`. The action installs from `pyproject.toml`, so these minimums now protect the action at run time

### Fixed
- Report invalid mapping JSON arrays and scalars as CLI validation errors without tracebacks or file changes.
- Preserve `chapterQuestions` and `sectionQuestions` in deployment payloads instead of dropping them, so the API receives the references declared in `course.json`.
- Fixed JSend response parsing in deploy and polling scripts to support `{status, data}` envelope format
- Added guard in `action.yml` to fail early with a clear error when `course_custom_id` is empty after create/update step
- Replaced silent `pass` with warning logs when API response parsing fails
- Failed kernel deployment polling immediately on terminal API errors instead of retrying until timeout
- Made the deploy-kernel wrapper reuse the shared Dockerfile validator implementation

### Changed
- Treat active pre-existing kernels as a successful deploy outcome for rerun-safe custom kernel workflows

### Added
- Add `prepare_question_copy.py` to apply a saved MCP copy mapping to destination notebooks and derive matching course question references, with preview, write, and check modes.
- Unit tests for JSend response handling in course creation and polling
- Forward the optional `certificateSettings` object (`enabled`, `criteria`, `templateId`) from `course.json` to the deploy payload, so an author can enable certificates and pick the certificate design (`qbraid`, `quera` or `qct`) at deploy time. Previously the validate step's model round-trip silently dropped it. An unknown template, an unknown key (such as `templateID`), a non-boolean `enabled`, a `criteria.value` that is a string, a boolean, infinite or negative, a completion value above 100, or an explicit `null` for `certificateSettings`, `criteria` or `templateId` fails validation with a field-level message naming the field; an absent object is omitted from the payload rather than sent as `null`, which the qBraid API refuses. The partner designs `quera` and `qct` need a grant on the course's organization, set by qBraid staff; without it the API answers `403 CERTIFICATE_TEMPLATE_NOT_ALLOWED` and the deploy fails
- README section documenting `certificateSettings`: the fields, the available `templateId` values (`qbraid`, `quera`, `qct`) and which organizations may use each, and what an omitted field does on redeploy
- Forward the optional `durationWeeks` field (author-declared course length in weeks, integer 1-52) from `course.json` to the deploy payload; previously the validate step's model round-trip silently dropped it. An out-of-range or non-integer value (including a numeric string such as `"3"`) now fails validation with a clear message, and an absent field serializes as `null`, which the qBraid API treats as not declared
- Unit tests for shared deploy payload/response handling in `deploy_common.py`
- Action inputs to configure polling limits (`max-poll-attempts`, `poll-interval-seconds`, `max-consecutive-errors`)
- Comprehensive pytest testing infrastructure with unit and E2E tests
- Test markers for easy filtering (`@pytest.mark.unit`, `@pytest.mark.e2e`)
- Shared test fixtures in `test/conftest.py` for mocking and GitHub Actions simulation
- CI/CD workflow with automated testing on push/PR
- Coverage reporting with pytest-cov
- Edge case E2E tests for "nasty" inputs (spaces, newlines, unicode, etc.)
- Workflow checks with actionlint and zizmor
- GitHub Actions runner simulation fixtures (`github_output`, `github_env`, `runner_filesystem`)
- Automated CI workflow for formatting (Black, isort), linting (Pylint), spell checking, action metadata linting, and pytest matrix testing
- PR changelog guard workflow that requires `CHANGELOG.md` updates when code-related files change
- Typos configuration file to ignore generated artifacts and allow project-specific terms (`qbraid`, `qbook`)

### Changed
- Increased default polling attempts to 20 (from 10)
- Updated CI coverage upload to Codecov to support token upload with OIDC fallback when `CODECOV_TOKEN` is unavailable
- Updated test infrastructure to use pytest exclusively
- Improved test organization with markers and shared fixtures
- Enhanced Makefile with coverage commands
- Added configurable polling controls via environment variables:
  `QBRAID_MAX_POLL_ATTEMPTS`, `QBRAID_POLL_INTERVAL_SECONDS`,
  and `QBRAID_MAX_CONSECUTIVE_ERRORS`
- Updated default `QBRAID_MAX_POLL_ATTEMPTS` to `15`
- Documented polling environment configuration in `README.md` and `WORKFLOW_GUIDE.md`
- Increased default qBraid API request timeout from 5s to 30s for course deployment steps
- Added configurable request timeout via `QBRAID_REQUEST_TIMEOUT_SECONDS` (positive integer)
- Documented timeout/environment configuration in `README.md` and `WORKFLOW_GUIDE.md`

## [Unreleased]
### Planned for v1.0.0 (Stable)
- Production API integration
- Performance optimizations
- Additional user feedback improvements
- Full documentation updates

## [0.1.0-beta] - 2026-01-30

### Added
- Initial release of Deploy Course Action
- API key validation
- Course JSON structure validation
- Notebook file verification and security scanning
- Image reference validation
- Course creation via qBraid API
- Progress polling for course processing
- Deployment notifications via commit comments
- Support for course and blog article types
- Optional force duplicate questions flag
- Environment variable override for API base URL (`QBRAID_API_BASE_URL`)

### Security
- API key validation before operations
- Notebook content security scanning (XSS, script injection, credential detection)
- File size limits (5MB for notebooks, 15MB for images)
- Secure repository access via GitHub tokens
- No credentials stored in action code

[v1.0.0]: https://github.com/qBraid/upload-course-action/releases/tag/v1.0.0 (planned)

[Unreleased]: https://github.com/qBraid/upload-course-action/compare/v0.1.0-beta...HEAD
[v0.1.0-beta]: https://github.com/qBraid/upload-course-action/releases/tag/v0.1.0-beta
