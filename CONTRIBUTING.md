# Contributing to Breezil

First off: thank you. Breezil only works because people like you pitch in, and we mean
that. This guide covers everything across the org, so once you have read it you can
contribute to any of our projects.

## Ways to help

You do not need to write code to make a difference.

- 🐛 **Report bugs** through the issue form on the relevant repo.
- 💡 **Suggest ideas** in [Discussions](https://github.com/orgs/Breezil/discussions) or as a feature request.
- 📝 **Improve docs.** Typos, unclear steps, and missing examples are all fair game.
- 🧑‍💻 **Write code.** Start with issues labeled [`good first issue`](https://github.com/search?q=org%3ABreezil+label%3A%22good+first+issue%22&type=issues).
- 💬 **Help others** in the [Discord](https://discord.gg/7SxbNMYQNa) or in Q&A.

## Development setup

```bash
# Fork the repo on GitHub, then clone your fork
git clone https://github.com/YOUR_USERNAME/<repo>.git
cd <repo>

# Install dependencies
npm install

# Run the test suite to confirm a clean baseline
npm test
```

Most Breezil projects use TypeScript on Node.js `>=20`. Check the repo README for anything
project specific.

## Making a change

1. Create a branch from `main`: `git checkout -b feat/short-description`
2. Make your change. Keep it focused. One topic per pull request.
3. Add or update tests where it makes sense.
4. Run the checks locally:
   ```bash
   npm run lint
   npm test
   ```
5. Commit using [Conventional Commits](https://www.conventionalcommits.org):
   - `feat: add pagination to the list command`
   - `fix: handle an empty response from the API`
   - `docs: clarify the setup steps`
6. Push and open a pull request. Fill in the template so reviewers have context.

## Pull request expectations

- Describe **what** changed and **why**.
- Link the issue it closes with `Closes #123`.
- Keep the diff readable. Split unrelated changes into separate PRs.
- Be patient and kind during review. We review in our spare time, and so might you one day.

## Style

- Follow the existing code style. `npm run lint` is the source of truth.
- Prefer clear names over clever ones.
- Comment the why, not the what.

## A note on third-party platforms

If a project talks to a third-party API or platform (Discord, GitHub, and so on), it must
respect that platform's terms of service. We do not accept contributions that abuse a
platform, evade rate limits maliciously, or are designed to get accounts banned. When in
doubt, ask first.

## Questions?

Open a [Discussion](https://github.com/orgs/Breezil/discussions) or ask in the
[Discord](https://discord.gg/7SxbNMYQNa). No question is too small. 💙

