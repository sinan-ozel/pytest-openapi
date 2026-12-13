# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.1]

### Fixed
- Test collection no longer hangs on string fields with a `pattern` that
  has a huge (or effectively infinite) number of matches, such as
  `^[0-9a-f]{32}$`. The generator built the list of every match before
  keeping the first three; it now takes the first three lazily.

## [0.4.0]

### Added
- `--openapi-request-interval SECONDS` throttles the generated requests:
  at least this many seconds pass between two requests to the target API.
  The default is `0` (no throttle). It helps when the server under test
  calls a rate-limited upstream service, since the generated cases no
  longer arrive in a burst. A negative value exits with code 2.

## [0.3.1]

### Added
- Retry logic for fetching `/openapi.json`: the plugin now retries up to 3 times (4 total attempts) before failing, with a warning printed on each failed attempt.
- **Format-based negative test generation** for string fields annotated with
  `format: email`, `uri`, `ipv4`, `ipv6`, `hostname`, `idn-hostname`, or
  `uuid`. When the OpenAPI spec documents a `400` response for an endpoint,
  the plugin automatically generates one request body per required
  format-constrained field that contains a deliberately invalid value. The
  server is expected to return 400 or 422; the plugin additionally requires
  the response body to contain at least one non-whitespace string (a
  human-readable error message) — an empty `{}` body causes the test to fail.
- Eight new mock servers and corresponding integration tests covering all
  supported formats plus URL port-range edge cases (port 0 and ports > 65535
  are invalid; ports 1–65535 are valid).
- OpenAPI compatibility table added to `README.md` showing 3.0.x vs 3.1.x
  feature support (as of v0.3.0).
- Format validation documented in `docs/how-it-works/test-cases.md`.

## [0.3.0] - 2026-03-26

### Added
- **OpenAPI 3.1.x support** via a new `schema.py` module:
  - `$ref` resolution with sibling keyword merging (required by OpenAPI 3.1.x semantics)
  - `allOf` schema composition: properties and required lists from all sub-schemas are merged into a single flat schema
  - Nullable types via `type: ["string", "null"]` (replaces the OpenAPI 3.0 `nullable: true` extension)
  - `const` keyword support for fixed-value validation
  - `primary_type()` helper that extracts the primary non-null type from a multi-type array
- **Path parameter substitution for GET endpoints**: paths like `/users/{userId}` are now resolved to type-appropriate defaults (e.g. `/users/1` for integer params) before making requests. Previously only DELETE and POST/PUT had this behaviour.

### Fixed
- In `-vvv` mode, streaming responses now show the actual collected response content instead of the opaque placeholder `[Streaming response: ...]`. SSE (`text/event-stream`) chunks are parsed from `data:` lines and NDJSON (`application/x-ndjson`, `application/stream+json`) chunks are parsed line by line; both are displayed as structured JSON arrays.
- Schema-generated object test cases no longer include invalid enum values in individual property slots. Invalid values are still generated for simple (non-object) schemas but are excluded when building Cartesian-product combinations for object bodies, preventing false-positive 400 responses from invalidating generated tests.
- Exception handling narrowed from bare `except Exception` to specific exception types (`ValueError`, `re.error`, `OverflowError`) in the schema-generation and JSON-parsing code paths.

## [0.2.2] - 2026-02-28

### Added
- Streaming response support: POST endpoints returning `text/event-stream`, `application/x-ndjson`, or `application/stream+json` are now detected by `Content-Type` header and validated by status code only, without attempting to parse the body as JSON
- 422 Unprocessable Entity is now accepted alongside 400 Bad Request as a valid server response when testing invalid enum values
- Verbose `JSONDecodeError` logging: when response parsing fails, diagnostic details (endpoint, status code, headers, response text) are printed before re-raising the exception
- Support for POST (and PUT) endpoints with no request body: the plugin now generates and runs a test with an empty body for such endpoints, instead of silently skipping them
- Path parameter resolution in POST endpoint tests using response example values (consistent with existing PUT behavior)

### Fixed
- POST endpoints that take only path parameters (no `requestBody` in the OpenAPI spec) were previously untested; they are now exercised correctly

## [0.2.1] - 2026-02-09

### Changed
- **BREAKING**: OpenAPI tests now appear as individual pytest test items that are collected and executed like regular tests, instead of running all at once during plugin initialization
- Verbose contract report output to stdout is now suppressed by default; a markdown report is written to a file instead (configure location with `--openapi-markdown-output=<filename>`)

## [0.1.5] - 2026-01-31

### Added
- `--openapi-timeout=SECONDS` flag to set a timeout for both OpenAPI spec fetching and individual test requests
- Documentation for running tests (`docs/run_tests.md`) and timeout configuration (`docs/pytest_timeout.md`)

### Fixed
- Bug where tests were failing but failures were not showing in the report output
- Examples in documentation updated for accuracy

### Changed
- GitHub release workflow now only creates releases for stable versions

## [0.1.4] - 2026-01-30

### Added
- `--openapi-markdown-output=FILENAME` flag to write a Markdown test report to a file and a Markdown report generator producing fenced JSON blocks, summary statistics, and test case origin tracking
- `--openapi-no-stdout` flag to suppress all report output to stdout (useful for CI)
- `--openapi-ignore=REGEXP` flag to completely ignore endpoints matching the provided regular expression (useful to skip known-broken or auth-protected paths)
- Enum validation support: generate invalid enum values for negative tests and detect invalid enum values in requests; includes a mock enum validation test server and integration tests
- Integration tests for output formats and new test servers (`tests/test_output_formats.py`, `tests/test_servers/enum_validation_test`)
- Documentation and example Markdown report; `docs-validate` Docker files and CI/docs updates

### Changed
- Reports now indicate test case origin (`example` vs `generated`) and include the Markdown report alongside the existing plain-text report
- Improved lenient-mode handling for documented 404 responses

### Fixed
- Fix nullable field validation for OpenAPI 3.0 and 3.1
- Fix 404 handling in lenient mode

## [0.1.3] - 2026-01-23

### Added
- New `--openapi-markdown-output=FILENAME` flag to generate test reports in Markdown format
- New `--openapi-no-stdout` flag to suppress all output to stdout (useful for CI/CD)
- Markdown report generator with formatted code blocks, summary statistics, and test case origin tracking
- Server state reset functionality (POST /reset endpoint) to ensure test isolation
- Documentation for markdown output and stdout suppression features

### Changed
- Tests now execute in method-grouped order (GET → POST → PUT → DELETE) to avoid state pollution
- PUT endpoints now only use example-based tests (skip schema-generated tests) to avoid issues with path parameters that reference specific resource IDs
- Server state is reset at test start if /reset endpoint is available
- `pytest_unconfigure` hook added to prevent conflicts with pytest-depends plugin

### Fixed
- PUT endpoint testing improved by removing schema-generated tests that don't work well with path parameters
- IndexError in pytest-depends plugin interaction resolved by adding cleanup hook

### Removed
- Removed completed TODO items from README (description requirement toggle, 400 message checks)

## [0.1.2] - 2026-01-18

### Added
- New `--openapi-no-strict-example-checking` flag for lenient example validation
- Schema-based validation function `validate_against_schema()` for proper JSON Schema checking
- Hybrid validation approach: strict matching for examples, schema validation for generated tests
- Test tracking to distinguish between example-based and schema-generated test cases
- Lenient comparison mode that validates structure and types without enforcing exact values

### Changed
- Example-based tests now support both strict (default) and lenient validation modes
- Schema-generated tests now use proper JSON Schema validation instead of example comparison
- Improved array validation to check element types without enforcing exact lengths in lenient mode

### Fixed
- Example values no longer incorrectly fail when structure matches but values differ (with lenient mode)
- Array length mismatches in examples now properly handled in lenient mode

## [0.1.1] - 2026-01-18

### Added
- Support for accepting 501 (Not Implemented) status codes when documented in OpenAPI spec
- Test coverage for 501 responses (both documented and undocumented scenarios)

### Fixed
- Fixed missing return statement in `make_request()` function that caused NoneType errors
- Contract tests now properly accept documented 501 responses as valid

### Changed
- Contract validation now only accepts success codes (200/201/204) and documented 501 responses
- Other documented error codes (400, 404, 422, etc.) are still treated as test failures

## [0.1.0] - 2025-12-23

### Added
- Initial release of pytest-openapi
- Automatic contract testing against OpenAPI specifications
- Support for GET, POST, PUT, and DELETE endpoints
- Schema-based test case generation
- Nested object and array validation
- Example-based testing
- Command-line interface via `--openapi` flag
- Comprehensive error reporting with detailed diff output
