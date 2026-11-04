## Playwright browser executable is missing

**Symptom:** Playwright cannot launch a browser because the executable is missing.

**Fix:**

```bash
npx playwright install
```

If needed, install a specific browser:

```bash
npx playwright install chromium
```

## Navigation timeout

**Symptom:** A navigation such as `page.goto()` times out while waiting for the page to load.

**Possible causes:**

- The target site is slow or unavailable.
- The page never reaches the configured load state.
- A redirect or network request is taking too long.
- The environment blocks access to the target.

**What to try:**

- Open the target URL manually from the same machine.
- Check the URL and network connectivity.
- Choose an appropriate Playwright wait condition for the application.
- Set a realistic timeout.
- Capture diagnostic logs.

Do not increase timeouts indefinitely; identify the underlying cause.

## Screenshot timeout

**Symptom:** Screenshot capture times out.

**Possible causes:**

- The page is still loading.
- Animations or dynamic content prevent a stable capture.
- The page is unusually large.

**What to try:**

- Wait for the specific content needed for the screenshot.
- Consider disabling animations for test screenshots.
- Review screenshot timeout settings.

## API returns HTTP 500

**What to check:**

1. Read the Next.js terminal output.
2. Inspect the browser launch and navigation errors.
3. Confirm Playwright and its browser binaries are installed.
4. Validate the request body.
5. Ensure browser instances and pages are cleaned up correctly.

## TypeScript or dependency errors

Run:

```bash
npm install
```

Then review the exact TypeScript error and the versions in `package.json`. Avoid changing dependency versions without checking compatibility.

## Still blocked?

When reporting an issue, include:

- The command or action that failed
- The full error message (remove secrets)
- The operating system and Node.js version
- Whether the issue is reproducible
- Relevant logs or screenshots
