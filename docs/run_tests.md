# Running the test suite with OpenAPI options

Use the following example command to run the test suite against a running mock server.

```bash
pytest --openapi=http://localhost:8000 \
  --openapi-no-strict-example-checking \
  --openapi-markdown-output=report.md \
  --openapi-no-stdout \
  --openapi-timeout=60 \
  -vv
```

- `--openapi`: OpenAPI base URL to test against.
- `--openapi-no-strict-example-checking`: relaxes strict example validation.
- `--openapi-markdown-output=FILENAME`: path for a markdown report.
- `--openapi-no-stdout`: disable plugin stdout output (useful in CI).
- `--openapi-timeout`: request timeout in seconds.
- `--openapi-request-interval=SECONDS`: minimum time between two requests to the API (default `0`, no throttle). Use it when the server forwards work to a rate-limited upstream, such as an LLM provider that allows 1 request per second: the generated cases then arrive no faster than the upstream accepts them.
- `-v`: verbose mode (shows full test names)
- `-vv`: very verbose mode (shows truncated request/response, 50 chars)
- `-vvv`: very very verbose mode (shows full request/response without truncation)

You can also use the included helper script in `scripts/` to run the same command.

See other documentation pages for configuration and advanced usage.
