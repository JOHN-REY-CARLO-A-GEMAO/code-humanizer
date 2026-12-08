# code-humanizer

[![skills.sh](https://skills.sh/b/JOHN-REY-CARLO-A-GEMAO/code-humanizer)](https://skills.sh/JOHN-REY-CARLO-A-GEMAO/code-humanizer)

An Agent Skill for AI coding agents that helps make code clearer and more
maintainable while preserving behavior and following the project's existing
conventions.

Modeled after [blader/humanizer](https://github.com/blader/humanizer) (text
humanizer), but for code instead of prose.

## What it fixes

- Comments or docstrings that repeat the code
- Redundant nested error handling
- Fabricated or unnecessary boilerplate headers
- Style mismatches with the surrounding codebase
- Unnecessary abstraction or repeated structure
- Noisy log wording, when it can be changed without breaking a contract
- Redundant type annotations, when project tooling permits

## Safety checks built in

- **Security-aware**: preserves input validation, parameterized queries, authentication, and other security controls.
- **Test-aware**: preserves boundary cases and error behavior that tests or callers may rely on.
- **Tooling-aware**: follows formatter, linter, and type-checker configuration.
- **Scaffolding-aware**: preserves generated files, required notices, and metadata.

## Install

Install from [skills.sh](https://www.skills.sh/) with the Skills CLI:

```sh
npx skills add JOHN-REY-CARLO-A-GEMAO/code-humanizer
```

The Skills CLI installs this standard `SKILL.md` for a supported coding agent. The
skill itself is plain Markdown with no runtime dependencies. For Claude-specific setup,
see the [Claude Agent Skills documentation](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview).

## Usage

Try prompts like:

- “Remove comments that just restate this code. Keep behavior unchanged.”
- “Align this file with the surrounding code; preserve its API, tests, and security checks.”

The skill works across languages, including Python, PHP, JavaScript, and Java.

## Evaluation scenarios

`evals/evals.json` contains representative prompts and expected behavior for
security, tests, style conventions, and responsible-use boundaries. These are
evaluation scenarios, not an automated test runner.

## Responsible use

Use the skill for readability and maintainability, not to conceal AI involvement
or evade detection. Follow the disclosure and attribution rules that apply to
your school or workplace.

## Validate locally

List the skill with the Skills CLI without installing it, and validate the eval JSON:

```sh
npx skills add . --list
python -m json.tool evals/evals.json > /dev/null
```

## License

MIT
