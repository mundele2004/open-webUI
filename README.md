# Open WebUI → agentgateway POC

## Purpose
Demonstrates routing Open WebUI requests through agentgateway to an LLM backend using provider-agnostic Gateway API configuration.

## Prerequisites
- Docker
- kind
- kubectl
- helm

## Steps
1. Create kind cluster
2. Install kgateway
3. Deploy mock LLM backend
4. Apply Gateway and HTTPRoute
5. Run Open WebUI
6. Verify request flow

## Validation
curl http://localhost:8080/test
