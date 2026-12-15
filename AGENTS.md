# Notes for agents working on the ClockIt API docs

> Before any Mintlify task, run `npx mint@latest instructions`. It prints current guidance for this CLI version. Check Mintlify's own docs (https://www.mintlify.com/docs/llms.txt) before you use a component. Never write component syntax from memory.

## About this project

- Public docs for the ClockIt API, built on [Mintlify](https://mintlify.com).
- Pages are MDX files with YAML frontmatter. Every page needs `title` and `description`.
- Site settings and navigation live in `docs.json`.
- The **API reference** tab is generated from `api-reference/openapi.yaml`.
- Readers are developers at ClockIt's customers. They know HTTP and JSON. They do not know ClockIt's code.

## Source of truth

- **The ClockIt backend code is the only source of truth.** Repo: `clockit-web-2`. Read it, never edit it.
- **Never use** the old Apiary docs (`clockit.docs.apiary.io`) or the `openapi/` folder in `clockit-web-2`. They are out of date.
- Every fact on a page must trace to a file and line in the code. If you cannot prove it, leave it out.

Where to look:

| Topic | File in `clockit-web-2` |
|---|---|
| Routes | `config/routes.js` (`/api/public/ping` and `/api/v1/app/:appId/*`) |
| Which checks run | `config/policies.js`, `PublicController` block |
| Key and header checks | `api/policies/apiKey.js` |
| Billing block | `api/policies/billing.js`, `api/responses/locked.js` |
| Error body shape | `api/responses/handler.js` |
| Error codes and messages | `config/errors.js`, `config/strings.js` |
| Input checks per endpoint | `api/services/PublicService.js` |
| Reply fields and formats | `api/repositories/PublicRepository.js` |
| Key create, view, delete | `api/controllers/ApiKeyController.js`, `api/repositories/ApiKeyRepository.js` |
| Key screen, classic web app | `assets/app/views/accountSettings/api_keys.html`, `assets/app/views/base/header.html` |

## Facts that are easy to get wrong

- Header: `Authorization: Bearer YOUR_API_KEY`. `Bearer` is case sensitive.
- The App ID is in the path. Ping has no App ID in its path and needs `?appId=`.
- Any call that is not `GET` or `HEAD` needs `Content-Type: application/json`.
- A billing block returns HTTP 423, code 1.
- **There is no rate limit.** The code for it is commented out. Never say rate limits exist.
- Times come back in the employee's local time, with no offset. Not UTC.
- Never document `GET /api/v1/users_count`. Never mention it.

## Writing style

- Plain 8th grade English. Short words, short sentences.
- Bullets over paragraphs. Tables over long lists.
- Explain why, not just what.
- Use active voice and second person ("you").
- Use sentence case for headings.
- Bold for UI elements: click **Company Settings**. Use the exact names from the app code. Never invent a menu name.
- Code formatting for paths, fields, headers and commands.
- **Never use an em dash.** Use an en dash (–) or rewrite the sentence.
- Example values must look fake: `YOUR_API_KEY`, `YOUR_APP_ID`, Jane Doe.
- No TODOs and no "for now".

## Check before you finish

```bash
npx -y mint@latest validate
npx -y mint@latest broken-links
grep -rnP '\x{2014}' *.mdx README.md AGENTS.md
```

The `grep` must print nothing.
