# Overlay to Values Mapping Guide

## Release-stage scope

Current scope is GA-only. Use the baseline `values.yaml` or `charts/plextrac/examples/values-ga.yaml`.

## Image tags

The chart's `values.yaml` pins every component image to a release tag. Promote a release by moving those pins (and `appVersion` in `Chart.yaml`) in a new chart version. `examples/values-ga.yaml` sets no tags, so it renders the pinned versions.

## Secrets provider switching

- `secrets.mode=externalSecrets`: External Secrets Operator
- `secrets.mode=csi`: Secrets Store CSI Driver
- `secrets.mode=manual`: pre-created Kubernetes Secrets or chart-managed auto-generated Kubernetes Secrets via `secrets.manual.createKubernetesSecrets=true`
