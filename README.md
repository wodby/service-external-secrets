# External Secrets Operator Kubernetes system service for Wodby

External Secrets Operator copies secrets from external secret managers, such as AWS Secrets Manager, Google Secret
Manager and 1Password, into Kubernetes Secrets that applications read.

This repository defines the Wodby service manifests and operational
configuration for External Secrets Operator.

- [Wodby Kubernetes platform](https://wodby.com)
- [Wodby service documentation](https://wodby.com/docs/2.0/services/)
- [Service manifest reference](https://wodby.com/docs/2.0/services/template/)
- [External Secrets Operator](https://external-secrets.io)

## Wodby system stacks using this service

- [External Secrets Operator system stack](https://github.com/wodby/stack-external-secrets)

## Service overview

| Property | Manifest configuration |
| --- | --- |
| Service name | `external-secrets` |
| Type | Infrastructure service |
| Workloads | `main` (Deployment), primary; `webhook` (Deployment); `cert-controller` (Deployment); fixed replica count |
| Containers | `external-secrets`, `webhook`, `cert-controller` |
| Helm | chart `oci://ghcr.io/external-secrets/charts/external-secrets`; version `2.15.0`; CRDs from the same chart |

## Role in Wodby infrastructure

Wodby installs this service through a Kubernetes system stack on a cluster the first time an app environment there
reads its secrets from an external secret store. It runs as a cluster-owned system app and is not offered as a
user-deployable application service.

Only namespaced secret stores are available. The cluster-wide kinds (`ClusterSecretStore`, `ClusterExternalSecret`,
`ClusterGenerator` and `ClusterPushSecret`) are neither installed nor processed, so an app environment can only read
secrets through a store in its own namespace. The controller's service account has no cloud identity: every store
authenticates with credentials or a service account of its own namespace.

## Platform maintenance

Changes to this repository can affect cluster provisioning, upgrades,
networking, or observability. Coordinate manifest and Helm changes with every
dependent system stack and preserve service, workload, endpoint, config, and
volume identifiers.

Keep the chart version of the main release and the CRD chart the same, and keep the cluster-wide kinds disabled in
both.

Wodby platform maintainers can validate the manifests with:

```bash
wodby service validate-manifest service.yml --org <org-id>
```

See the [service manifest reference](https://wodby.com/docs/2.0/services/template/) and the [managed services index](https://github.com/wodby/services).
