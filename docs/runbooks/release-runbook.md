# Helm Release Runbook

## Pre-release checklist

1. Confirm CI passes.
2. Bump `charts/plextrac/Chart.yaml` `version` using SemVer.
3. For a new PlexTrac release, move the image tags in `charts/plextrac/values.yaml` (`images`) to that release's versions and set `appVersion` in `Chart.yaml` to the backend version. Use release tags, not `stable` or `latest`, wherever the image publishes them (the exceptions are commented in `values.yaml`), and check that each tag exists in the registry customers pull from. Then refresh the image list in step 1.5 of `docs/PlexTrac_K3s_AirGapped_Installation_Guide.md`.
4. Verify GA render output with `helm lint` and `helm template -f charts/plextrac/examples/values-ga.yaml`.

## Release flow

1. Merge to `main`.
2. `chart-release.yml` validates SemVer, packages the GA chart, and publishes to GHCR + GitHub Pages.

## Rollback

Use `helm rollback` for deployment rollback and publish a new chart patch version for release rollback.
