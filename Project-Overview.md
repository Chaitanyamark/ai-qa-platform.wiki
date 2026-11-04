## What is AI QA Platform?

AI QA Platform is a QA-focused web application designed to make it easier to initiate and review automated browser checks.

The planned workflow brings together test input, coverage selection, browser execution, and execution results.

## Intended workflow

1. Enter the application URL to test.
2. Select the target environment, for example QA or UAT.
3. Choose the desired coverage types:
   - Positive scenarios
   - Negative scenarios
   - Edge cases
4. Submit the request.
5. Execute browser checks using Playwright.
6. Review the execution summary and individual results.

## Current implementation notes

The project has previously been run locally as a Next.js application and has used a Playwright execution API route. A basic execution flow has returned pass/fail summaries.

Do not assume every planned capability is complete. In particular, verify Jira integration, AI-generated test cases, authentication, persistence, and reporting against the current source code before describing them as production-ready features.

## Future enhancements

- Jira integration for reading ticket acceptance criteria.
- AI-assisted test scenario generation.
- Reusable test suites and configurable assertions.
- Rich execution history and downloadable reports.
- CI/CD integration.
