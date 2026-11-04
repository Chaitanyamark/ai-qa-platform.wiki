## High-level view

The project uses a Next.js application with a React/TypeScript user interface and a server-side API route for test execution.

```text
User
 |
 v
Next.js UI
(src/app/page.tsx)
 |
 | execution request
 v
Next.js API route
(src/app/api/execute/route.ts)
 |
 v
Playwright
 |
 | execution outcome
 v
API response
 |
 v
UI displays summary/results
```

## Main areas

### User interface

The main page has been located at:

```text
src/app/page.tsx
```

It provides the interface for entering test inputs and reviewing execution output.

### API layer

The execution route has been located at:

```text
src/app/api/execute/route.ts
```

This route is the server-side entry point for the execution workflow.

### Shared code

A `src/lib/` directory has been used for shared application code. Consult the current repository to confirm its modules and responsibilities.

### Browser automation

Playwright is used to launch a browser and perform automated browser checks. Browser binaries must be installed in the development or deployment environment.

## Design considerations

- Keep browser automation on the server side when it is invoked through the API.
- Validate user-provided URLs before navigation.
- Apply explicit navigation and action timeouts.
- Close browser resources in cleanup logic, including when a test fails.
- Avoid exposing secrets or internal stack traces in API responses.
- Restrict which URLs the service can access to reduce server-side request forgery (SSRF) risk.

## Verify before updating this page

The diagram is a conceptual representation of the known application flow. Update it if the current source code uses additional services, queues, databases, AI providers, or separate workers.
