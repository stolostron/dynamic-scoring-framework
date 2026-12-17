# Dynamic Scoring Framework on ACM / OpenShift

Enable the Dynamic Scoring Framework (DSF) on an existing ACM hub through the ACM installer, the MultiClusterHub
(MCH) operator. The installer manages the framework resources, so you don't need a separate Helm install or manual
DSF manifests. To see scores flow end to end, also enable the bundled
[sample scoring API](https://github.com/stolostron/dynamic-scoring-sample-scorer), a reference implementation that
reports CPU idle percentage.

## Prerequisites

- An ACM hub with an MCH version that includes `dynamic-scoring-framework-preview` and
  `dynamic-scoring-sample-scorer-preview`.
- The `oc` CLI with access to the hub and managed clusters.
- To try the sample scorer, at least one imported OpenShift managed cluster other than the hub, with built-in
  monitoring (`openshift-monitoring`) enabled.

## What the installer deploys

- **Framework on the hub:** MCH creates the `open-cluster-management-dsf` namespace and deploys
  `dynamic-scoring-framework-controller` and `dynamic-scoring-addon-controller` there. It also installs the DSF CRDs.
- **Agent on managed clusters:** The `dynamic-scoring-framework` add-on uses `dynamic-scoring-placement` to deploy
  the `dynamic-scoring-agent` into the `dynamic-scoring` namespace on selected managed clusters in the `global`
  cluster set.
- **Optional sample scorer:** MCH creates the `dynamic-scoring-sample-scorer` Deployment, Service, and Route
  directly on the hub in `open-cluster-management-dsf`. It also creates two `DynamicScorer` resources:
  `dynamic-scoring-sample-scorer` for average CPU idle and `dynamic-scoring-sample-scorer-minimum` for minimum CPU
  idle. Both scorers use `placementRef` to target the `dynamic-scoring-sample-scorer-spokes` Placement, and the
  `sample-scorer-prometheus-access` Policy targets it through a PlacementBinding. This Placement selects managed
  clusters in the `global` cluster set with `vendor=OpenShift` and
  `feature.open-cluster-management.io/addon-dynamic-scoring-framework: available`. It excludes the hub by skipping
  clusters with the `local-cluster` label. The framework distributes scorer configuration automatically, so no
  `DynamicScoringConfig` resource is needed.
- **Prometheus access for the sample:** The `sample-scorer-prometheus-access` Policy provisions the Prometheus
  reader ServiceAccount, ClusterRoleBinding, and token Secret on spokes selected by
  `dynamic-scoring-sample-scorer-spokes`.

## Enable DSF and the optional sample scorer

Both components are disabled by default. On the hub, edit the existing MultiClusterHub:

```bash
oc edit multiclusterhub multiclusterhub -n open-cluster-management
```

Add or update the entries under `spec.overrides.components` as shown below, keeping any other component entries. If
your MultiClusterHub has a different name or namespace, adjust the command and example to match.

```yaml
apiVersion: operator.open-cluster-management.io/v1
kind: MultiClusterHub
metadata:
  name: multiclusterhub
  namespace: open-cluster-management
spec:
  overrides:
    components:
    - name: dynamic-scoring-framework-preview
      enabled: true
    - name: dynamic-scoring-sample-scorer-preview
      enabled: true   # optional — the sample scoring API for reference
```

The framework works on its own; leave the sample component disabled if you only want DSF. The MCH webhook rejects
enabling the sample scorer without the framework.

## Verify the rollout

From the hub context, check for the two controller pods and a `dynamic-scoring-framework` add-on in each selected
managed cluster's namespace. If you enabled the sample scorer, look for a `dynamic-scoring-sample-scorer-*` pod
as well.

```bash
oc get pods -n open-cluster-management-dsf
oc get managedclusteraddons -A | grep dynamic-scoring-framework
```

Check that the agent is running on a selected managed cluster. Replace `<managed-cluster-context>` with its
kubeconfig context name.

```bash
oc get pods -n dynamic-scoring --context '<managed-cluster-context>'
```

If you enabled the sample scorer, check for both `DynamicScorer` resources and the scores on the hub:

```bash
oc get dynamicscorers -n open-cluster-management-dsf
oc get addonplacementscores -A
```

The agent writes `AddOnPlacementScore` resources to the managed cluster's namespace on the hub. Each resource name
comes from the configured score name, sanitized for Kubernetes.

## Try the sample scoring API

`GET /average/config` and `GET /minimum/config` return the Prometheus query, range (3600 seconds), step (60 seconds),
and each example's scoring path, score name, and interval (30 seconds). The fixed query
`avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100` returns one cluster-wide CPU idle series.
`POST /average/scoring` averages the samples; `POST /minimum/scoring` takes the lowest sample in the range. The score
names `sample_cpu_idle_average` and `sample_cpu_idle_minimum` appear in `AddOnPlacementScore` resources. Both scores
measure CPU idle percentage; a lower minimum means the cluster was busier at some point in the range.

Both sample `DynamicScorer` resources use `configSyncMode: Full`. The hub controller fetches each scorer's config
endpoint (`/average/config` or `/minimum/config`) from the Route and distributes the configuration to agents on
selected spokes. Each agent uses its token to query the spoke's Prometheus and posts the results to the Route on
the configured interval.

Use the hub Route to check liveness (`GET /healthz`) and inspect the average config:

```bash
ROUTE_URL=$(oc get route dynamic-scoring-sample-scorer -n open-cluster-management-dsf \
  -o jsonpath='http://{.spec.host}')
curl -sS "$ROUTE_URL/healthz"
curl -sS "$ROUTE_URL/average/config" | jq
```

Post a sample Prometheus matrix to try scoring without waiting for the next interval:

```bash
curl -sS -X POST "$ROUTE_URL/average/scoring" \
  -H 'Content-Type: application/json' \
  --data-binary @- <<'EOF'
{
  "data": [
    {
      "metric": {"node": "worker-1"},
      "values": [[1718600000, "5"], [1718600060, "10"], [1718600120, "15"]]
    }
  ]
}
EOF
```

The average of `5`, `10`, and `15` is `10`:

```json
{"results": [{"metric": {"node": "worker-1"}, "score": 10}]}
```

Post the same payload to `/minimum/scoring` to get the lowest sample (`"score": 5`).

## Troubleshooting

- **Hub pods are missing:** Confirm `spec.overrides.components` has the intended entries enabled and check the
  MultiClusterHub's `status.components` and the MCH operator logs for rollout errors.
- **Agent is missing on a spoke:** On the hub, run
  `oc get placement dynamic-scoring-placement -n open-cluster-management-dsf`
  and check the selected cluster count. If the agent is running but the sample scorer skips the spoke, check
  `dynamic-scoring-sample-scorer-spokes` and confirm the spoke matches the sample Placement's labels.
- **Prometheus returns 401 or 403 in the agent logs:** On the hub, run
  `oc get policy sample-scorer-prometheus-access -n open-cluster-management-dsf -o yaml`
  and check compliance for the affected spoke in the policy status. Check that the `dynamic-scoring-agent-token`
  Secret exists in the spoke's `dynamic-scoring` namespace.

## Next steps

Use the sample scorer as a starting point for your own scoring API. See [Scoring API Samples](./scoring-api-samples.md)
for other implementations, or try the [DSF MCP server](../samples/dynamic-scoring-framework-mcp/) for an example
placement optimizer that uses scores to choose where to run workloads.
