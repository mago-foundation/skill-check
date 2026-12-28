# Skill Check

**See what every Agent Skill in your repository contains, on every pull request. Free, no keys, no account.**

Part of [Mago SKI](https://github.com/mago-foundation/mago-ski), the Skill Key Infrastructure.

```yaml
# .github/workflows/skill-check.yml
on: [pull_request, push]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: mago-foundation/skill-check@v0.6.0
```

For every Skill (a folder with a `SKILL.md`), the job summary lists the websites its files name, its scripts and shell code, and the programs that code runs. These are computed from the bytes alone, never from what the Skill says about itself.

If a Skill declares its needs in an [OWASP Universal Skill Format](https://github.com/OWASP/www-project-agentic-skills-top-10/blob/main/universal-skill-format.md) `permissions` block, the check **fails** when the declaration does not cover what the files contain. Skills without a declaration pass, with a block to paste. On a pull request the summary also says, in plain words, what the change adds: new websites, a switch to `shell: true`, new scripts.

The check states what the files contain. It does not say a Skill is safe.

## Inputs

| Input | Default | |
|---|---|---|
| `path` | `.` | Folder to search for Skills |
| `require-manifest` | `false` | Fail Skills without a USF declaration |

Use `pull_request`, not `pull_request_target`: the check needs no secrets and no write access. Runs on Linux, macOS and Windows runners. On Windows, check out with `core.autocrlf=false` (or `.gitattributes`) when signing or verifying digests.

## Next steps

- Sign what you release with [Skill Publish](https://github.com/mago-foundation/skill-publish).
- Run the same check locally: `npx @mago-foundation/mago-ski check SKILL_DIR`.
- Full reference: [Skill Check](https://github.com/mago-foundation/mago-ski/blob/main/docs/hosts/skill-check.md).

## License

Apache-2.0. Copyright 2026 The Mago Foundation.
