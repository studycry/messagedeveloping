# requirement-service

## Project description

Build a simple document service for project requirements.

- Every project has one `requirements.md`. It is the root rule set for that
  project, and all code for the project must follow it.
- A human can edit `requirements.md`.
- An AI can only read `requirements.md`. It cannot change it.
- The AI must also write all requirements into `agents/llm.md` in the project's
  own repository. Then `requirements.md` + `agents/llm.md` can be sent to
  another LLM to implement the project.

## Shared documents

Some documents are shared by all projects. They live in the same GitHub
repository, and each one has a single purpose.

- `shared/auth.md` — login rules. Every project must follow it.

## Repositories

This project uses two remote repositories. They have different jobs.

| Repository | Job | Stores |
| ---------- | --- | ------ |
| GitHub (`MessageMiracle/messagedevelopping`) | Requirement container for all projects | Every project's `requirements.md` |
| GitLab (`studyfly/requirement-service`) | Source code of this project | The app code and `agents/llm.md` |

- The GitHub repo is shared by all projects. It is not the source code.
- The GitLab repo is only for this project. It is not where requirements are edited.

## Environment

We will build a simple Cloudflare Pages site.

- Bind a GitHub account (token + account id).
- The binding happens after the site is deployed.
- After that, humans have a page where they can browse the repository file tree and create, edit or delete any file.
- Share the raw URL with the AI. The AI can only read it.

## How it works

1. Write the code (in GitLab).
2. Deploy the site (Cloudflare Pages).
3. Bind the GitHub account and repo to the deployed site.
4. Humans browse the file tree and create, edit or delete any file through the site.
5. AI reads `requirements.md` through the raw URL only.

## Authentication

- Every page and every API route requires login, except the login page.
- The editor follows the shared login rules in `shared/auth.md`:
  one owner, one password.
- Two different credentials exist:
  - the owner password is typed by the human to open the site;
  - the GitHub id and GitHub access token are bound at deploy time. They let the
    server list, read and write files in the GitHub repo. They are server
    secrets and never reach the browser.
- The AI does not use this site and does not log in. It reads files from the
  GitHub raw URL, which is read-only:
  https://raw.githubusercontent.com/MessageMiracle/messagedevelopping/main/...
- The site has no public route.
- Session lifetime: 365 days. No brute-force protection.

## Rules

- `requirements.md` is written by humans only.
- `agents/llm.md` is written by the AI and lives in the project's source repo.
- If `requirements.md` and `agents/llm.md` disagree, `requirements.md` wins.
