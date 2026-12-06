# Browser Agent with Stagehand

A JavaScript-based browser assistant that uses AI and browser automation to help with three common tasks:

- browse websites and answer questions about the pages it visits;
- extract and summarize text from PDF documents; and
- prepare feedback forms so a person can review and submit them manually.

The project is built with Node.js and [Stagehand](https://stagehand.dev/), a browser automation library that lets software interact with web pages using natural-language actions such as “click Continue” or “enter the answer.”

> The assistant prepares and validates form information. It does not submit the form automatically. The final review and submission remain with the user.

## How the project works

The application contains several small modules rather than one large program. Each module has a separate responsibility:

1. **Receive a task** — The user provides a browser task, a PDF address, or runs the form workflow.
2. **Ask an AI model** — When a decision or document summary is needed, the program sends a structured request through `src/nauip.mjs`.
3. **Control the browser** — Stagehand reads the page and performs actions such as opening links, entering text, or choosing answers.
4. **Validate the result** — Browser actions and form fields are checked before the workflow continues.
5. **Keep a person in control** — The browser stays open for form review, and the user makes the final consent and submit decisions.

## Main features

### 1. Website browsing

`src/agent.mjs` runs an instruction-based browsing loop. The assistant sends a task to the model, asks for an allowed browser action, performs that action, reads the result, and repeats until it has an answer.

`src/safety.mjs` checks requested actions and addresses so that the agent does not run outside the approved workflow.

### 2. PDF and OCR document reading

`src/ocr-pdf.mjs` handles PDF options and report output. `src/ocr.mjs` first tries to read selectable text from the PDF.

If a scanned page contains no readable text, the project uses the configured image-reading model to recognize it. The assistant can also answer a question or produce a summary after extracting the document text.

### 3. Feedback-form preparation

`src/stagehand-form.mjs` starts the guided form workflow. It uses Stagehand actions to open the form, fill fields, and verify the prepared response.

`src/nmc-form.mjs` contains the form structure and default answers used during guided filling. `src/review-session.mjs` keeps the page available so the user can inspect and correct every value before submission.

### 4. CAPTCHA support

The project supports:

- **Arithmetic CAPTCHA:** reads expressions such as `5 + 2 =` and calculates the answer locally; and
- **Alphanumeric CAPTCHA:** uses the configured OCR model to read an image challenge and enters a reviewed result.

The CAPTCHA code is a preparation helper, not an automatic submission mechanism. Manual CAPTCHA completion is also supported.

## Project structure

| Path | Purpose |
| --- | --- |
| `src/agent.mjs` | Browser task and action loop |
| `src/nauip.mjs` | API connection, model requests, and retries |
| `src/safety.mjs` | Safety checks for browser actions and addresses |
| `src/ocr-pdf.mjs` | PDF command handling and report generation |
| `src/ocr.mjs` | Text extraction and scanned-page OCR |
| `src/stagehand-form.mjs` | Guided form entry workflow |
| `src/nmc-form.mjs` | Form fields and default answers |
| `src/stagehand-model.mjs` | Model adapter for Stagehand actions |
| `src/captcha.mjs` | Arithmetic validation and alphanumeric CAPTCHA handling |
| `src/captcha-ocr.mjs` | Sends CAPTCHA images to the OCR model |
| `src/review-session.mjs` | Keeps the browser open for manual review |
| `src/stagehand-captcha.mjs` | Uses Stagehand to enter CAPTCHA values |
| `src/stagehand-runtime-compat.mjs` | Compatibility fixes for the installed Stagehand runtime |
| `env.example` | Example of the required environment variables |
| `package.json` | Project scripts and dependencies |

## Setup

### 1. Install Node.js

Install a recent LTS version of Node.js, then open this project in a terminal.

### 2. Install dependencies

```bash
npm ci
```

### 3. Configure the AI service

Copy `env.example` to `.env`:

```bash
cp env.example .env
```

Set these values in `.env`:

- `NAUIP_API_KEY`: API key for the configured model service.
- `NAUIP_API_BASE_URL`: API base URL.
- `NAUIP_MODEL`: model used for browser decisions and document questions.
- `NMC_OCR_MODEL`: model used to recognize scanned documents or image CAPTCHA challenges.

Never commit `.env` or share your API key.

## Essential commands

Run these commands from the project directory:

| Command | Purpose |
| --- | --- |
| `npm start -- "YOUR TASK"` | Ask the browser assistant to complete a website task |
| `npm run models` | List the models available through the configured service |
| `npm run ocr -- "PDF_URL"` | Extract text from a PDF |
| `npm run ocr -- --ask "Summarize this document" "PDF_URL"` | Extract text and ask the AI to summarize it |
| `npm run form` | Prepare the feedback form and leave it open for review |
| `npm run form:check` | Check or prepare the form in headless mode without submission |

Press `Ctrl+C` to stop a running command.

## Typical workflows

### Website browsing

1. Enter a task, such as finding and comparing information on a website.
2. The model proposes the next browser action.
3. The safety and browser modules validate and perform the action.
4. The result is returned to the model.
5. The process repeats until the assistant produces a final answer.

### PDF reading

1. The PDF is downloaded or opened from the supplied address.
2. The program extracts selectable text when available.
3. Scanned pages are sent to the OCR model.
4. Extracted text is saved in a report.
5. If requested, the model summarizes the text or answers a question.

### Form preparation

1. The workflow opens the form in a browser.
2. Guided actions enter the prepared answers.
3. Arithmetic or alphanumeric CAPTCHA information is handled according to the configured mode.
4. The browser remains open for manual review.
5. The user checks the consent statement and clicks **Submit** personally.

## Safety and privacy

- API keys remain in the local `.env` file and should not be committed.
- Form data can contain personal information; keep it private.
- Browser and form actions are designed for transparency and manual control.
- Generated reports and browser output are created during runs and should not be shared unless reviewed first.
