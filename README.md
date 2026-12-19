# Ruby Rails API Implementation

An Agent Skill for building and fixing Ruby on Rails APIs. It covers scoped authorization, explicit serializers, service and model boundaries, PostgreSQL migrations, retry-safe jobs, OpenAPI contracts, and RSpec with FactoryBot (formerly FactoryGirl).

## Install with one command

With Node.js 22.20 or newer, run:

```sh
npx skills add mhussain654/ruby-rails-coding-skills --skill ruby-rails-api-implementation -a claude-code codex github-copilot -g -y
```

Keep only the agent identifiers you use. Remove `-g` and run from the Rails project root for a project-local install. The installer fetches the [skill definition](SKILL.md) from GitHub. See the [skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md).

| Client | Invoke the skill |
| --- | --- |
| Claude Code | `/ruby-rails-api-implementation` followed by the API change. |
| VS Code with GitHub Copilot | Select `/ruby-rails-api-implementation` in Copilot Chat and describe the change. |
| Codex CLI or IDE | `$ruby-rails-api-implementation` followed by the API change. |

## Install in Claude or ChatGPT on the web

Download [ruby-rails-api-implementation.zip](ruby-rails-api-implementation.zip). In Claude, open **Plugins → Skills → Upload a skill** and enable it. In ChatGPT, open **Plugins → Skills → Add → Upload from your computer**. Ask the assistant to use `ruby-rails-api-implementation` when submitting the task.

## Examples

- Add a tenant-scoped export endpoint with a serializer, an idempotent job, and focused request specs.
- Fix an N+1 in the orders endpoint and verify query growth using the existing RSpec conventions.
- Implement the PR review findings while preserving the existing API and checking the affected clients.

## Related Rails skills

- [Ruby Rails Code Review](https://github.com/mhussain654/ruby-rails-code-review-skills) — Review a PR, branch, or diff.
- [Ruby Rails API Architecture](https://github.com/mhussain654/ruby-rails-api-architecture) — Design an API system, its modules, and production controls.
- [Ruby Rails API Architecture Review](https://github.com/mhussain654/ruby-rails-api-architecture-review) — Audit an API system across infrastructure, authentication, abuse controls, and application structure.
