# Contributing to Testo

Thanks for your interest in improving Testo. This guide covers what we expect from a contribution
to any repository of the [php-testo](https://github.com/php-testo) organization.
A repository may ship its own `CONTRIBUTING.md` with setup steps and codebase rules — read it too.

Most packages are developed in the [php-testo/testo](https://github.com/php-testo/testo) monorepo:
report bugs, request features and open pull requests there.
The documentation lives at [php-testo.github.io](https://php-testo.github.io).

Please follow the [Code of Conduct](https://github.com/php-testo/.github/blob/1.x/.github/CODE_OF_CONDUCT.md). Report vulnerabilities privately as described
in the [Security Policy](https://github.com/php-testo/.github/blob/1.x/.github/SECURITY.md), never in public issues.

## Before you open a PR

- **Understand the issue first.** Read it in full, and if anything is unclear, ask in the issue _before_ implementing — not after.
- **Signal your intent.** If you seriously plan to resolve an issue, say so in a comment first — even with no questions. Someone may already be working on it, it may be a draft that isn't meant to be built yet, or there may be discussion elsewhere you can't see. A one-line heads-up saves everyone the duplicate work — and it's often best to wait for a maintainer to confirm the approach before you start, rather than rework a finished PR.
- **Carry prior feedback forward.** If an earlier review of your PRs raised something, apply it to the next one. A mistake once is fine; repeating a fix that was already explained is not.

## Working with AI assistants

You are the author of the change and own every line of it — exactly as if you had written it yourself. Reviewing it is your job, not the maintainer's; handing raw agent output to review shifts your responsibility onto someone else.

Using AI is not forbidden here — it's genuinely welcome when it raises the quality of your work. We build with it too. When AI helped on a change, feel free to credit it with an `Assisted-By:` commit trailer.

What isn't welcome is **raw AI output opened as a PR without a human review pass**: it's dismissive of the reviewer's time, and a maintainer can run an agent over the open issues just as easily. The value you add is the human review the agent can't do.

Before you publish, review the generated code yourself — read it, run it, and confirm it's correct. If the agent produced something you don't fully understand, don't submit it — understand it first, or ask.

When you work through an agent, point it at the repository's `AGENTS.md` if there is one.

## What we look for

- Focused scope and a clear description of the change.
- Tests for new behavior.
- Green CI — tests, code style, and static analysis.
- Public API or behavior changes reflected in the docs.
- [Conventional Commits](https://www.conventionalcommits.org) titles — the changelog is built from them.
