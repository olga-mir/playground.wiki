# Purpose and Audience

This article is aimed to Platform Engineers who have no prior Crossplane experience, but have good understanding of Kubernetes, GitOps and cloud in general. 

The goal is to walk through Crossplane concepts step by step, explaining concepts, building blocks and demonstrating how to combine them to a minimal platform solution that solves end-user workflows. The focus here is to show a more real-life solution and demonstrate how different pieces come together, which is typically missing from the documentation alone.

This project focuses solely on Crossplane `v2.0-preview` which is in preview and is expected to be GA in Aug 2025.

# Crossplane

- security least priv
- DeploymentRuntimeConfig -> compliance, integration with other systems (e.g. secret provider, internal operators and tooling)
- functions

# Environment Configs

- multi layered approach to merge inputs, controls, settings - https://github.com/crossplane-contrib/function-environment-configs/blob/main/diagram.png
- 

# Personas and Tenancy

- core
- platform SME in a domain - tenants of core Crossplane engine installation
- end-users - application teams - tenants of the above

# Compositions

- SME platform POV
- end-user POV

# Templating languages

