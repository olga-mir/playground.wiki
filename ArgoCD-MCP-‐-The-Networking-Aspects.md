# Introduction

The purpose of this demo is to explore MCP's underlying networking flows when end-user applications such as AI chat or agentic copilots interact with resources via configured MCP tools. It will explore `stdio` and hosted MCP variants.

# ArgoCD MCP Server

Akuity released an official ArgoCD MCP Server: https://github.com/akuity/argocd-mcp. 
The setup instructions are provided in the repo and are very standard once you've set up one or two MCP tools in the past. I'll copy the configuration here because we'll need a closer look to understand the flow.

```json
    "argocd-mcp": {
      "command": "npx",
      "args": [
        "argocd-mcp@latest",
        "stdio"
      ],
      "env": {
        "ARGOCD_BASE_URL": "$ARGOCD_SERVER",
        "ARGOCD_API_TOKEN": "<argocd_token>"
      }
    }
```

The token is obtained from the ArgoCD server:

```bash
$ curl $ARGOCD_SERVER/api/v1/session -d $'{"username":"<USER>","password":"<PASSWORD>"}'
```

## Example

<img width="500" alt="Screenshot 2025-06-15 at 6 53 34 pm" src="https://github.com/user-attachments/assets/bca5f89e-3e0e-4161-83dc-b92a04bd190a" />

This list continues, with a summary of Unhealthy and OutOfSync applications. Let's have a closer look at one of these:
<img width="500" alt="Screenshot 2025-06-14 at 2 33 27 pm" src="https://github.com/user-attachments/assets/434d8a87-148a-4b29-aead-be4975bab47d" />

## How it Works

Where is this https://github.com/akuity/argocd-mcp MCP code executed and what is it doing?

```
      "command": "npx",
      "args": [
        "argocd-mcp@latest",
        "stdio"
      ],
```

<img width="650" alt="stdio-mcp-tool" src="https://github.com/user-attachments/assets/adb21a79-21be-416a-9525-c1721564f94b" />

So behind the scenes, it's just plain boring HTTP requests from our point of view. ArgoCD isn't even aware of what higher-level flow the requests are coming from. These are just standard REST API endpoints.

<img width="800" alt="Screenshot 2025-06-15 at 4 53 22 pm" src="https://github.com/user-attachments/assets/7d853f51-292d-4cc7-ba9f-3e064c9b2598" />

This is an example of a stdio MCP server. Next, let's look at an MCP server hosted in the cluster.

# Security considerations

ArgoCD server is already exposed on an endpoint accessible from corporate network, and as we seen the requests are just HTTP requests and the access is governed with standard RBAC at the very least.

However the authentication in this basic setup is not suited for enterprises.

TODO

# SSE and HTTP Streamable

Note: SSE is being deprecated in favor of HTTP streaming.

