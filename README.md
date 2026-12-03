# Filagora shared workflows

Reusable GitHub Actions workflows (and the scripts they use) for the Filagora packages.
Each package's `ci.yml` calls these, so a fix here reaches every repository.

| Workflow | What it does |
| --- | --- |
| `tests.yml` | Installs the package into a Testbench app and runs Pest on a real MariaDB service. Inputs: `php-version`, `laravel`, `testbench`, `prefer`, `mariadb-version`, `meilisearch-version` (optional; starts Meilisearch on port 7700 with key `testing-master-key`, exported as `MEILISEARCH_HOST` and `MEILISEARCH_KEY`) |
| `lint.yml` | The README layout check (see below), `composer validate --strict`, Pint (check only), Larastan, `composer audit` |
| `leak-scan.yml` | Scans tracked files for private details (patterns from the `LEAK_PATTERNS` secret, any IPv4 literal, any email address not on the allow-list) and runs gitleaks |
| `release.yml` | On a tag, creates a GitHub release from the matching `CHANGELOG.md` section, with a **Database migrations** section on top when the release adds or changes migrations (see [docs/migration-safety.md](docs/migration-safety.md)) |
| `actionlint.yml` | Lints the workflows in this repository on every push and pull request |

## Using them

```yaml
jobs:
  tests:
    uses: filagora/filagora-shared/.github/workflows/tests.yml@workflows-v1
  lint:
    uses: filagora/filagora-shared/.github/workflows/lint.yml@workflows-v1
  leak-scan:
    uses: filagora/filagora-shared/.github/workflows/leak-scan.yml@workflows-v1
    secrets: inherit

  # Tag a release only once the three jobs above have passed on this push.
  tag:
    needs: [tests, lint, leak-scan]
    if: github.event_name == 'push' && github.ref == 'refs/heads/master'
    permissions:
      contents: write
    uses: filagora/filagora-shared/.github/workflows/tag.yml@workflows-v1
```

`workflows-v1` is a tag, not a branch: a ruleset on this repository stops a `workflows-*` tag from being moved or
deleted, so what a package runs changes only when its own pull request changes the reference. A change here that
should reach the packages gets a new tag (`workflows-v2`), and each package takes it in a reviewed pull request.
The scripts the workflows fetch come from the same commit as the workflow (`github.job_workflow_sha`), never from
`master`. Third-party actions are pinned to a full commit.

`leak-scan.yml` fetches `scripts/leak-scan.sh` from this repository at run time. Email
addresses on the domains reserved for documentation and testing (RFC 2606, for example
`example.com` or `*.test`) are ignored, because they cannot belong to anyone.

A repository can list paths its own `LEAK_PATTERNS` skip in `.github/leak-scan-ignore` (one extended regex per
line, matched against the whole path; `#` starts a comment). Only the custom patterns honour it: the address, email
and gitleaks checks always cover every file.

## README layout

The docs site builds each package's page from its `README.md`, so `lint.yml` fails unless the
README's `##` headings are exactly: What it provides, Requirements, Install, Configuration,
Extending, Testing, Local development (DDEV), Licence. Under *What it provides* the `###`
headings are exactly: Overview, Tables, Commands, Events, Access, Using it (keep a heading and say
so in one line when a package has none of it). Anything else goes under *Using it* as a `####`
heading. `scripts/check-readme-layout.sh` does the check; the package
skeleton's README shows the layout.

## Migrations

A code rollback cannot undo a migration, so release migrations follow expand-then-contract: see
[docs/migration-safety.md](docs/migration-safety.md).

## Changing a workflow

`master` is protected: open a pull request, wait for `actionlint` and get an approval. Callers use the tag
`workflows-v1`, so a merged change reaches them only when a new tag is made and each package's pull request moves
to it: no change takes effect everywhere at once. Never move or delete a `workflows-*` tag; make the next one.

## Licence

MIT. See [LICENSE](LICENSE).
