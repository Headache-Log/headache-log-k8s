# Headache Log — Kubernetes Manifests

Kubernetes configuration for deploying the Headache Log services
in a self-hosted environment (HomeLab).

## Overview

This repository contains Kubernetes manifests required to run:

- Headache Log API
- Headache Log Telegram Bot
- PostgreSQL database
- Supporting infrastructure (Ingress, Secrets, ConfigMaps)

The setup is optimized for:

- single-node clusters;
- ARM64 hardware;
- Raspberry Pi HomeLab environments.

## Target environment

- Kubernetes (k3s / MicroK8s)
- Ubuntu Server
- ARM64 (Raspberry Pi 4+)
- Public or private cluster (self-hosted)

## Components

```text
  headache-log/
  ├── api/
  │   ├── deployment.yaml
  │   ├── service.yaml
  │   └── configmap.yaml
  ├── bot/
  │   ├── deployment.yaml
  │   └── secret.yaml
  ├── postgres/
  │   ├── statefulset.yaml
  │   ├── service.yaml
  │   └── pvc.yaml
  ├── ingress/
  │   └── ingress.yaml
  └── namespace.yaml
```

## Design principles

- 📦 One service — one deployment
- 🔒 Secrets are never stored in plain text
- ♻️ Reproducible setup
- 🧱 Minimal external exposure (only required ports)
- 🏠 HomeLab-first, cloud-agnostic

## Secrets management

Secrets are expected to be provided via:

- Kubernetes Secrets
- or encrypted secrets (SOPS / Sealed Secrets)

This repository may contain templates only, never real values.

## Networking

- Ingress controller (Nginx or Traefik)
- TLS via cert-manager (Let's Encrypt)
- Internal service-to-service communication

## Storage

- PostgreSQL uses PersistentVolumeClaims
- Storage class depends on the cluster implementation

## Usage

This repository is intended to be used as:

- a GitOps source (Argo CD / Flux),
- or a manually applied manifest collection

Example:

```bash
kubectl apply -f namespace.yaml
kubectl apply -f postgres/
kubectl apply -f api/
kubectl apply -f bot/
kubectl apply -f ingress/
```

## Status

🚧 Early development (HomeLab project)

## Disclaimer

This setup is provided as-is for educational and personal use.
Security hardening is the responsibility of the operator.
