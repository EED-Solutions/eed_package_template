# Maintaining and releasing this Copier template

This guide is for maintainers of `eed_package_template`. The generated package
README is in `README.md.jinja`; this guide is template-maintainer documentation
and is excluded from generated repositories.

## CI workflow roles

- `template-ci.yml` runs in this repository. It renders a sample project and
  validates the generated project. It uses the released checkout and uv setup
  actions from `eed_composite_actions` and does not depend on
  `eed_reusable_workflows`.
- `ci.yml.jinja` renders as `.github/workflows/ci.yml` in generated
  repositories. That workflow calls the reusable Ruff, pytest, and coverage
  workflows in
  [`eed_reusable_workflows`](https://github.com/EED-Solutions/eed_reusable_workflows).
- Those reusable workflows call composite actions maintained separately in
  [`eed_composite_actions`](https://github.com/EED-Solutions/eed_composite_actions).
  They pin action versions centrally. The package-local publisher also uses the
  released `install_uv` composite action directly.
- `publish.yml.jinja` renders as `.github/workflows/publish.yml` in generated
  repositories. It builds and validates release distributions, then publishes
  them directly from the package repository to TestPyPI or PyPI with the PyPA
  publishing action. PyPI Trusted Publishing does not support delegating this
  job to a reusable workflow.
- `README.md.jinja` renders as the starter package README. Copier skips an
  existing `README.md` during updates so each package can maintain its own
  documentation. `README_maintaining.md.jinja` renders the shared maintenance
  guide and remains template-managed.
- Generated CI workflows pin exact `eed_reusable_workflows` release tags. Never
  use `main` for generated repositories.
- The package-local publisher pins the exact `eed_composite_actions` release
  containing `install_uv`. Do not use `main`.
- The template supplies the initial `uv.lock`; Copier skips it on updates so
  each generated project owns its lockfile. Run `uv lock` and commit the
  refreshed file when changing project or dependency metadata.
- `use_basic_utils` is an optional Copier choice, disabled by default; template
  CI validates renders with the option both disabled and enabled.

## Publishing generated packages

PyPI is the distribution target for public packages. Package versions are
derived from Git tags with Hatch-VCS; they are not hard-coded in
`pyproject.toml`. A generated repository publishes when a GitHub Release is
published. Use stable tags such as `1.2.3` and prerelease tags such as
`1.2.3-rc.1`; the package-local workflow verifies that the built distribution
metadata matches the release tag. The release checkout must include Git tags.

Before the first release:

1. Configure a [pending Trusted Publisher](https://docs.pypi.org/trusted-publishers/creating-a-project-through-oidc/)
   for the package on TestPyPI if the project does not exist there yet, using
   the repository, workflow filename `publish.yml`, and GitHub environment
   `testpypi`.
2. Configure the matching pending publisher on PyPI, using the same repository
   and workflow filename with GitHub environment `pypi`. If the package
   already exists on either index, add a regular
   [Trusted Publisher](https://docs.pypi.org/trusted-publishers/adding-a-publisher/)
   instead.
3. Use the workflow filename `publish.yml` and the matching environment name
   (`pypi` or `testpypi`) in each Trusted Publisher configuration.

Publishing a GitHub prerelease sends its distributions to TestPyPI. Use that
to validate the publishing path in the canary repository. Publishing a stable
GitHub Release sends distributions to PyPI. The package-local publish job uses
GitHub OIDC; do not add a PyPI API token to repository secrets. Keep
`id-token: write` limited to that publish job.

## Releasing shared CI changes through the template

The action, reusable-workflow, and template releases are separate. Consumers
use reusable workflows as the supported interface; the workflow repository
pins its action dependencies.

### When composite actions change

1. Make the action change in `eed_composite_actions`. Its pull-request CI invokes
   actions from the current checkout and runs the pytest matrix, coverage,
   Ruff, and YAML checks.
2. Merge after CI passes and publish a new immutable action version. Action
   versions are independent of workflow versions.
3. Update the relevant action pins in `eed_reusable_workflows` and, when an
   action is used directly by the package publisher, in
   `publish.yml.jinja`. Do not point a released workflow or template at `main`.
4. Release that workflow change using the workflow candidate/canary process
   below. Generated packages receive publisher action-pin changes through
   Copier updates.

### When reusable workflows change

1. Make the change in `eed_reusable_workflows`. Its own pull-request CI runs Ruff
   directly and does not depend on a workflow release tag that may not exist.
2. Merge the change after CI passes. Create an immutable workflow prerelease
   tag on that commit (for example, `<next-workflow-version>-rc.1`) and mark it
   as a GitHub prerelease. Never move or reuse a published tag.
3. Create and push a feature branch in `eed_package_template`. Update the
   shared-workflow reference in `ci.yml.jinja` to the candidate tag. The
   package-local publisher in `publish.yml.jinja` does not use a reusable
   workflow. Keep the generated ruleset's required status-check names aligned
   with the generated CI jobs. Do not change `template-ci.yml`; it remains
   independent of `eed_reusable_workflows`.
4. Run the template's Copier-validation workflow on the PR. In the dedicated
   `eed_gha_workflow_testing` repository, update from the pushed template
   branch:

   ```bash
   copier update --trust --vcs-ref <template-branch>
   ```

   Open a PR in the canary repository. Verify that generated Ruff, the pytest
   matrix, and coverage jobs all resolve and pass.
5. After the candidate passes, create the stable workflow tag (for example,
   `<next-workflow-version>`) on the same commit as the successful candidate
   tag. Do not rename or move the prerelease tag. Update the template branch
   reference in `ci.yml.jinja` from the candidate tag to the stable tag, then
   repeat template and canary validation from that branch.
6. Once the stable workflow reference passes in the canary, merge the
   template PR and wait for Copier-validation CI to pass on `main`.
7. Create a template prerelease tag on the tested template `main` commit, such
   as `<next-template-version>-rc.1` (for example, `0.2.0-rc.1`). In the
   canary repository, update from that exact template tag:

   ```bash
   copier update --trust --vcs-ref <template-prerelease-tag>
   ```

   Verify all generated CI jobs pass, merge the canary PR, and wait for CI on
   its `main` branch.
8. If the canary passes and the template source has not changed, create the
   final template tag (for example, `0.2.0`) on the same commit as the
   prerelease. Do not rename or move the prerelease tag. Update the canary to
   the final tag and verify it before broad rollout.
9. Update the remaining Copier-generated repositories from the final template
   tag. Use a PR for each repository and wait for its CI before merging.

## Updating generated packages

For a repository that already has `.copier-answers.yml`, run
`uvx copier update --trust --vcs-ref <template-tag>` from that repository's
root. Use a candidate tag for a dry run and a stable tag for the final update.
Review and validate the changes in a feature branch before opening a PR.

Copier preserves each package's existing `README.md` and `uv.lock`. Review the
template-managed `README_maintaining.md` and workflow changes, preserve
package-specific code and tests, and run `uv lock` when project metadata or
dependencies change.

For a repository that is not yet Copier-managed, first bring in the template
configuration and `.copier-answers.yml` in a dedicated migration PR. Only
subsequent updates can use `copier update`.

If a canary check fails, fix the layer responsible and repeat the validation.
A fix to an action requires a new action version and an updated action pin in
`eed_reusable_workflows`. A workflow fix requires a new workflow candidate tag
(for example, `<next-workflow-version>-rc.2`) and an updated template
reference. A template fix requires another template prerelease (for example,
`<next-template-version>-rc.2`). Do not overwrite an existing release or
prerelease tag.

## Related documentation

The action release process is documented in the
[`eed_composite_actions` README](https://github.com/EED-Solutions/eed_composite_actions#readme).
Reusable workflow interfaces and releases are documented in the
[`eed_reusable_workflows` README](https://github.com/EED-Solutions/eed_reusable_workflows#readme).
