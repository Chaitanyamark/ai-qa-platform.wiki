## Overview

The platform's browser-check workflow uses Playwright. A previously tested execution flow returned a summary containing total, passed, and failed counts.

## Typical workflow

1. Start the application.
2. Open the local web interface.
3. Provide the target application URL and any required inputs.
4. Submit the execution request.
5. The server-side route invokes Playwright.
6. Review the response and displayed results.

## Playwright setup

Install the browser binaries:

```bash
npx playwright install
```

If a browser launch fails because the executable is missing, install the required browser before retrying.

## Understanding results

A basic execution summary may include:

| Field | Meaning |
|---|---|
| Total | Number of checks executed |
| Passed | Number of checks that passed |
| Failed | Number of checks that failed |

The exact response fields and result detail depend on the current implementation. Check the API route and UI before relying on this table as a complete response schema.

## Debugging failed runs

- Confirm the target URL is reachable from the machine running the Next.js server.
- Check whether the page redirects or requires authentication.
- Review navigation timeout settings.
- Distinguish navigation failures from assertion failures.
- Capture logs and screenshots where supported.
- Make sure browser resources are closed after each run.

A successful page navigation alone is not proof that all business requirements or acceptance criteria have passed. Add explicit assertions for the behaviour being tested.
