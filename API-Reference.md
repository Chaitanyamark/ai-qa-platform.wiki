## Execution endpoint

The project has used the following Next.js API route:

```text
POST /api/execute
```

Source file:

```text
src/app/api/execute/route.ts
```

## Purpose

The endpoint is responsible for starting the browser-based execution workflow.

## Request and response contract

The exact request body, required fields, status codes, and response schema must be taken from the current implementation in `src/app/api/execute/route.ts`.

They are intentionally not specified here because the complete current contract has not been verified.

When documenting the contract, include:

- Required and optional request fields
- Example request with safe sample values
- Successful response schema
- Validation error responses
- Execution failure responses
- Timeout behaviour
- Authentication and authorization requirements, if any

## Example request template

The following is a placeholder only. Replace it with the exact fields accepted by the current route before using it:

```bash
curl -X POST http://localhost:3000/api/execute \
  -H "Content-Type: application/json" \
  -d '{ }'
```

## API safety

- Validate and normalize incoming URLs.
- Block localhost, private network, link-local, and cloud metadata destinations unless explicitly required and safely controlled.
- Set execution time limits and resource limits.
- Avoid returning secrets, environment variables, or full internal stack traces.
