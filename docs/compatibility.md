# Compatibility CI contract

This document explains how component developers publish compatibility evidence and how component users should interpret it. The catalogue records declared support, but the component repositories own the tests and the Groundworkers repository owns the reverse-install checks.

## What users should look for

The `compatibility` section in a catalogue record is a declaration of intended support: the Groundworkers/Python ranges a component targets, and — when set — `workflow` and `workflow_file`, which point at the component's own `compatibility.yml`. A component is ready for normal use when its stated release is available and its required matrix has passed.

Use `compatibility.tested` in the generated index to see which Groundworkers
and Python versions were checked and how they fared. The public index contains
public components. The private index includes both public and private components.
Follow the README badge to see the latest GitHub Actions run on the default
branch and the result for each Groundworkers and Python combination.

## Component workflow

Every released runtime plugin and prompt-pack distribution should expose a workflow named `compatibility.yml`. It must accept a `repository_dispatch` event with type `groundworkers-compatibility`.

The catalogue sends a payload like this:

```json
{
  "groundworkers_version": "0.7.1",
  "python_versions": ["3.12", "3.13"],
  "catalogue_id": "comparator-recommender",
  "test_profile": "runtime-discovery",
  "requested_by": "groundworkers-plugin-catalogue"
}
```

The Comparator Recommender, OMOP Concept Grounding, and OHDSI Prompt Registry
workflows build and install a wheel from the checked-out revision. For each
configured Python version, they test the minimum supported Groundworkers
release and resolve the newest stable release in the supported range from PyPI.
They skip yanked releases. You can also request an additional supported version
when running the workflow manually.

A component's tests should cover installation, entry-point discovery,
configuration, and a representative operation through its public interface
where applicable.

Prompt-pack workflows should additionally install the relevant registry version, discover the declared pack, validate its manifest and schemas, and exercise the published prompt or resource surface. Filesystem-pack workflows should check out the pack source and validate that it loads through the installed prompt registry.

The workflow should publish a result containing the component version, Groundworkers version, Python version, tested commit SHA, overall status, and workflow URL. A result should be considered a pass only when the complete required matrix passes.

## Matrix policy

The component repository owns its detailed matrix. The catalogue owns the list of curated components and dispatches reverse compatibility requests when Groundworkers releases.

| Event | Matrix | Release impact |
| --- | --- | --- |
| Component pull request | Minimum supported Groundworkers, latest stable, and Groundworkers main. | Required for first-party components. |
| Component release | Every supported Groundworkers and Python combination. | Must pass before publication. |
| Groundworkers release | Reverse-install every released curated component. | Required for first-party components. |
| Nightly | Groundworkers main and upcoming Python versions. | Report failures; normally do not block a released package. |

Do not run the full Cartesian matrix on every pull request unless the component is small enough to make that practical. A minimum/latest/main smoke matrix on pull requests and the complete matrix on release candidates gives fast feedback without weakening the release gate.

The default catalogue dispatch selects the newest stable, non-yanked PyPI
release within each component's declared range. On a release event or a manual
run with a version, it sends that version to components that support it. The
endpoint workflows test the minimum and latest on every run.

The catalogue currently dispatches Python `3.12` and `3.13`. Set `matrix_enabled: true` for a record when its repository has a `compatibility.yml` that accepts dispatch events. A released component qualifies automatically; a `planned` one qualifies only if it declares a `workflow_file`. Without that workflow, a dispatch is accepted by GitHub but runs nothing.

## Reverse validation

Groundworkers release CI should install each released catalogue component into a clean environment and verify that the host can discover and register it. Runtime-plugin checks should cover the `groundworkers.plugins` entry point, configuration entry points when present, plugin build behavior, and MCP tool registration. Prompt-pack checks should cover the registry entry point, pack discovery, manifest loading, and schema/resource publication.

Private components may use an internal token and private package source for reverse validation. They should remain visible in the internal catalogue and should be advisory for a public Groundworkers release unless the release explicitly depends on them.

## README and generated views

The catalogue README contains a generated table between the `BEGIN GENERATED PLUGIN STATUS` and `END GENERATED PLUGIN STATUS` markers. The refresh workflow rewrites that table and the generated indexes whenever the canonical catalogue changes.

For a component with `compatibility.workflow_file`, the table includes a live badge at `https://github.com/{repository}/actions/workflows/{workflow_file}/badge.svg?branch=main`. The standard workflow filename is `compatibility.yml`. Components without a reachable workflow show no badge (`—`) in the CI status column instead.

To refresh the main-branch badges after updating the component workflows, run
**Dispatch Groundworkers compatibility checks** on the catalogue's default
branch. Leave the Groundworkers version blank to use the newest supported
release. You can also run **Compatibility** on each component's default branch
directly.

## Recording results

The catalogue dispatch starts component checks. Maintainers read the individual
job results in GitHub Actions and update `compatibility.tested` in
`catalogue/plugins.yaml`. Record the exact Groundworkers version, the Python
versions, and the outcome. List Python versions separately when their results
differ. Use the usual catalogue generator to update the indexes.

The current entries reflect wheel tests on macOS with Python 3.12 and 3.13.
The OHDSI Prompt Registry checks cover its listed release. Checks for planned
components use wheels built from their development branches.

## Release checklist

Before marking a component `released`:

1. Publish the package or make the private Git revision available.
2. Confirm that the package depends on a released Groundworkers version rather than a development branch.
3. Run the complete component compatibility matrix.
4. Run the reverse-install check from Groundworkers CI.
5. Set `compatibility.workflow` and `compatibility.workflow_file` so the README badge picks up the component's own `compatibility.yml`.
6. Set `status: released`, enable the matrix, regenerate `dist/`, and refresh the README.

