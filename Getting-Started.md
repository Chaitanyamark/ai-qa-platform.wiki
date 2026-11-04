This guide describes how to run the project locally.

## Prerequisites

Install the following:

- Node.js and npm
- Git
- A supported browser installed by Playwright

Use the Node.js version declared by the repository (for example, in `.nvmrc` or `package.json`) if one is specified.

## Clone the repository

```bash
git clone https://github.com/Chaitanyamark/ai-qa-platform.git
cd ai-qa-platform
```

## Install dependencies

```bash
npm install
```

## Install Playwright browsers

```bash
npx playwright install
```

If your project uses only a specific browser, you can install that browser instead, for example:

```bash
npx playwright install chromium
```

## Start the development server

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

## Useful commands

| Command | Purpose |
|---|---|
| `npm install` | Install project dependencies |
| `npm run dev` | Start the local development server |
| `npx playwright install` | Install Playwright browser binaries |

Other scripts may be available in `package.json`. Check that file before relying on commands not listed here.

## Environment variables

If the application requires API keys or other configuration, check the repository's environment example file and source code for the exact variable names.

- Do not commit `.env` files or secrets.
- Keep local credentials out of screenshots and logs.
- Do not invent variable names; use the names defined by the application.
