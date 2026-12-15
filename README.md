# ClockIt API docs

The public docs for the ClockIt API, built with [Mintlify](https://mintlify.com).

The ClockIt API lets a customer's own code read their company's time, attendance, schedule and leave data, and add punches. Customers sign in with one API key per company.

## What is in this repo

| Path | What it is |
|---|---|
| `docs.json` | Site settings and navigation. |
| `index.mdx` | Home page: what the API is for, the endpoint groups, the base URL. |
| `quickstart.mdx` | Get a key, make a first call, read the reply. |
| `authentication.mdx` | The header, the App ID, the key lifecycle, the billing block. |
| `dates-and-times.mdx` | Date format, ranges, time zones, formats returned. |
| `errors.mdx` | The error body and every error code. |
| `api-reference/openapi.yaml` | The OpenAPI spec behind the **API reference** tab. |
| `logo/`, `favicon.ico` | Brand files. |

## Where the facts come from

- The only source of truth is the ClockIt backend code (`clockit-web-2`): `config/routes.js`, `config/policies.js`, `api/controllers/PublicController.js`, `api/services/PublicService.js`, `api/repositories/PublicRepository.js`, `api/policies/apiKey.js`, `api/policies/billing.js`, `config/errors.js`, `config/strings.js`.
- Do not copy from the old Apiary docs or from the `openapi/` folder in `clockit-web-2`.
- When the backend changes, check these pages against the code again.

## Preview locally

Install the Mintlify CLI:

```bash
npm i -g mint
```

Run it from the repo root, where `docs.json` is:

```bash
mint dev
```

Open `http://localhost:3000`.

## Check before you push

```bash
npx -y mint@latest validate
npx -y mint@latest broken-links
grep -rnP '\x{2014}' *.mdx README.md AGENTS.md
```

- The first two must pass.
- The `grep` must print nothing. These docs never use an em dash.

## Publishing

Mintlify deploys the site from the default branch once its GitHub app is installed for this repo.
