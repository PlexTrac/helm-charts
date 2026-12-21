# PlexTrac on Kubernetes

`charts/plextrac` · chart 2.28.0

What the Helm chart runs, how traffic reaches it, and every container registry a cluster needs to pull from. Built from `helm template` output with all optional components turned on, so the optional pieces show up too.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/plextrac-topology-dark.png">
  <img alt="PlexTrac Helm topology. Browser traffic enters the ingress-nginx controller, which routes by path to plextracnginx, plextracapi, ckeditor-backend and mcp, and by host to keycloak. Application pods and background workers reach Couchbase, Postgres, Redis and the object store through in-cluster Services." src="images/plextrac-topology-light.png">
</picture>

**Key:** solid teal line = ingress route (path or host) · solid box = always deployed · dashed amber box = optional, off by default (flag shown in the box)

**Gateway API (chart 2.30.0 and later):** new installs replace the ingress-nginx box with Istio. The chart renders a `Gateway` named `plextrac` (its proxy runs as `plextrac-istio` in the plextrac namespace) and one `HTTPRoute` per path in the diagram. Paths, hosts and backends are unchanged; ingress-nginx remains for installs that have not [migrated](runbooks/ingress-nginx_to_gateway-api.md).

Everything outside the ingress path is internal. The browser only ever talks to ingress-nginx, which sends `/` to the web UI, `/api/` and `/graphql` straight to plextracapi, `/ws-v2` to CKEditor, and `/cloud/uploads/` to the object store. The API, CKEditor and the workers reach the data stores by Service name (`plextracdb`, `postgres`, `redis`, and `minio` for the object store). Replica counts are chart defaults.

## Registries the cluster pulls from

Split into what the PlexTrac chart itself needs and what the cluster prerequisites need. Setting `global.image.registry` re-homes every chart image to a mirror except CKEditor, which sets its own registry and has to be overridden separately.

### PlexTrac chart images

| Registry | Images | When | Pull credentials |
|---|---|---|---|
| `docker.io` | `plextrac/plextracapi` (API, workers, jobs)<br>`plextrac/plextracnginx`<br>`plextrac/plextracdb`<br>`plextrac/plextracpostgres`<br>`plextrac/plextrac-objectstore` | required | **PlexTrac-issued Docker Hub login**<br>`internal-registry-creds` |
| `docker.io` | `redis:8.4.0-alpine` (official image) | required | Public |
| `docker.cke-cs.com` | `cs` (CKEditor collaboration server) | required | **CKEditor login**<br>`ckeditor-registry-creds` |
| `docker.io` | `plextrac/plextrac-keycloak` | `keycloak.enabled` | Same Docker Hub login |
| `docker.io` | `plextrac/mcp` | `mcp.enabled` | Same Docker Hub login |
| `docker.io` | `plextrac/plextrac-synqly-embedded` | `synqly.enabled` | Same Docker Hub login |
| `docker.io` | `oliver006/redis_exporter:latest` | `redis.metrics.enabled` | Public |

### Cluster prerequisites

| Registry | Images | When | Pull credentials |
|---|---|---|---|
| `docker.io` | `istio/pilot`, `istio/proxyv2` (tagged with the Istio version) | Gateway API routing | Public |
| `registry.k8s.io` | `ingress-nginx/controller`, `ingress-nginx/kube-webhook-certgen` | ingress-nginx routing (not migrated) | Public |
| `docker.io` | `rancher/*`: klipper-lb, local-path-provisioner, mirrored-coredns-coredns, mirrored-metrics-server, mirrored-pause, klipper-helm, mirrored-library-busybox | K3s installs | Public |
| `quay.io` | `jetstack/cert-manager-controller`, `-webhook`, `-cainjector`, `-startupapicheck` | cert-manager TLS | Public |
| `ghcr.io` | `external-secrets/external-secrets` | `secrets.mode: externalSecrets` | Public |
| `registry.k8s.io` | `csi-secrets-store/driver`, `driver-crds`, `sig-storage/csi-node-driver-registrar`, `sig-storage/livenessprobe`, plus your cloud provider's plugin | `secrets.mode: csi` | Public |

### Firewall allowlist for Docker Hub

Pulling from docker.io actually hits `registry-1.docker.io`, `auth.docker.io` and `production.cloudflare.docker.com`. quay.io, ghcr.io and registry.k8s.io also redirect layer downloads to CDN hosts, so allowlisting just the registry name isn't enough.

### Non-image downloads during install

`get.k3s.io` and `github.com` (K3s binary, Gateway API CRDs), `blob.istio.io` (Istio charts), `charts.jetstack.io` (cert-manager chart), the PlexTrac helm-charts repo on GitHub, and `kubernetes.github.io` (ingress-nginx chart) on installs that still use it.

### Versions

Prerequisite image lists come from the latest upstream charts and the latest K3s release (v1.37.0+k3s1) as of 23 Sep 2026. Pinned chart versions can pull different tags, but the registries stay the same.
