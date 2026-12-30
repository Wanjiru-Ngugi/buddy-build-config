# buddy-build-config

GitOps config repo for [buddy-build](https://github.com/Wanjiru-Ngugi/buddy-build).

- `k8s/`: Kubernetes manifests for results-service. Argo CD syncs this folder to the cluster.
- `argocd/`: Argo CD Application definitions.

This repo uses SHA-1 git hashes because Argo CD can't read SHA-256 repos yet
([argo-cd #19462](https://github.com/argoproj/argo-cd/issues/19462)).
