# Kvrocks Helm Charts

Helm charts for running [Apache Kvrocks](https://kvrocks.apache.org) on Kubernetes.

| Chart | Description |
|-------|-------------|
| [kvrocks](charts/kvrocks) | Kvrocks as a StatefulSet, with optional read replicas, password auth and a metrics exporter. |

## Usage

Charts are published as OCI artifacts to GHCR and need Helm 3.8+:

```shell
helm install my-kvrocks oci://ghcr.io/rockslabs/charts/kvrocks
```

See the [chart README](charts/kvrocks/README.md) for the available options.

## Development

Pull requests are linted and installed on a [kind](https://kind.sigs.k8s.io) cluster with
[chart-testing](https://github.com/helm/chart-testing), which also runs `helm test` and uses the
`charts/<chart>/ci/*-values.yaml` files as test cases. Run the same checks locally with:

```shell
ct lint --config ct.yaml
ct install --config ct.yaml
```

Bump the chart `version` in `Chart.yaml` with every change to a chart. A new version is published to GHCR when the
change is merged into `unstable`.
