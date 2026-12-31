# homelab-k8s-mgmt-cluster
The Management Cluster

This repository is the source of truth for the management cluster, outside of the deployed application cluster. It contains the bootstrapping for ArgoCD and what it takes to update itself.

Purpose:

* Defines bootstrapping needs for ArgoCD.
* Defines Cert Manager configuration to support the https endpoint for ArgoCD.

## Overview

This repository is the GitOps control plane for the management cluster in the homelab cluster.

It contains
* Argo CD bootstrap files
* Cert Manager configuration specific to the ArgoCD web application

## Bootstrap Flow

1. Create the Argo CD cluster (https://github.com/discojohnson/homelab-k8s-omni-bootstrap/tree/main).

After bootstrap, Argo CD continuously reconciles platform resources from this repository.

The AppProject in base/projects includes all required source repositories so multi-source Applications can resolve successfully.

## Repository Layout

```text
.
├── _initial_setup
│   └── root-app.yaml
├── apps
│   ├── argocd-app.yaml
│   ├── cert-manager-app.yaml
│   └── cert-manager-config.yaml
└── values
    ├── argocd-values.yaml
    └── cert-manager-values.yaml
    └── cert-manager-config.yaml
```

## Change Guidelines

- Directly modify as needed.
