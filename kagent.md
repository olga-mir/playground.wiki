# kagent

Kagent is an open-source programming framework that brings the power of agentic AI to cloud-native environments. Kagent enables AI agents to run directly in Kubernetes clusters

https://kagent.dev/docs/introduction/what-is-kagent

# Installation

Helm ApplicationSet config for `kagent-crds` and `kagent`: https://github.com/olga-mir/playground/blob/main/platform/config/helm-applications/kagent-crds.yaml

`kagent` comes with a set of pre-built agents, armed with a number of `Builtin` tools. The demo includes agents and tools built on top of this framework and these manifests can be found at [ai/kagent/config](https://github.com/olga-mir/playground/tree/main/ai/kagent/config). These manifests are deployed as ApplicationSets:

```
project: ai
syncWave: "2"
name: kagent-config
path: ai/kagent/config
namespace: kagent
```
# Basic usage

Example using `kagent` Agent `kgateway-agent`, which comes pre-configured with default installation.

<img width="1829" alt="demo-kagent-img1" src="https://github.com/user-attachments/assets/edc97b4c-0ab6-41aa-bb02-caa26b36d20e" />

# Adding an MCP tool

todo

