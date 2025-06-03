# kagent

Kagent is an open-source programming framework that brings the power of agentic AI to cloud-native environments. Kagent enables AI agents to run directly in Kubernetes clusters (adapted from https://kagent.dev/docs/introduction/what-is-kagent)

# Installation

This project's experiments are fully automated with GitOps, powered by ArgoCD, described here[TODO].

Helm ApplicationSet config for kagent-crds and kagent: https://github.com/olga-mir/playground/blob/main/platform/config/helm-applications/kagent-crds.yaml (kagent itself if deployed as a rendered manifests due to helm charts bug that was not released yet).

The kagent resources deployed as ApplicationSet from `ai` folder at the root of the repo

# Exploring

## Basic use

Example using kagent agent `kgateway-agent`, which comes pre-configured with default installation.

<img width="1829" alt="demo-kagent-img1" src="https://github.com/user-attachments/assets/edc97b4c-0ab6-41aa-bb02-caa26b36d20e" />

## Adding an MCP tool

todo

## Deploying AI Gateway between agent and LLM

todo