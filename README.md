# kgateway as an Istio Ambient Egress Gateway (with Dynamic Forward Proxy)

![alt text](overview.png)

This repo shows an example of running **kgateway** as an **egress gateway** for Istio traffic, using **Dynamic Forward Proxy (DFP)**, TLS origination to an external host, per-namespace authorization, external auth, and JSON access log with source identity.

## What you’ll deploy

1. **Egress Gateway + DFP backend** (kgateway) that accepts HTTP proxy traffic and can egress to arbitrary domains with TLS.  
2. **ServiceEntry** for `httpbin.org` with a **BackendTLSPolicy** that validates the upstream certificate against a known CA and hostname.  
3. **AuthorizationPolicy** that only allows a specific **ns1** identity to reach `httpbin.org`.  
4. **External Auth** server and policy wired into the egress Gateway via a kgateway **GatewayExtension** and **TrafficPolicy**.  
5. **HTTP access logs** in JSON (to stdout) including key request/response fields and the **Istio source principal**.  

---

## Prerequisites

- A running Kubernetes cluster with Istio ambient/mesh installed.
- kgateway CRDs/controllers installed.
- `kubectl` access.
- A namespace (e.g., `common-infrastructure`) for the egress components.

> Tip: Label your egress namespace so that ServiceEntries created in there automatically attach to the egress gateway.
>
> ```bash
> kubectl label ns common-infrastructure istio.io/use-waypoint=egress-gateway
> ```

---

## Deploy the components (in order)

> All manifests are namespaced to `common-infrastructure` unless noted.

### 1) Create the Egress Gateway with Dynamic Forward Proxy

```bash
kubectl apply -f 1-kgateway-waypoint.yaml
```

Creates:
- A **Gateway** named `egress-gateway` using `kgateway-waypoint` class, with a listener on **port 15088** (`istio.io/PROXY`).
- A **Backend** of type **DynamicForwardProxy** with `enableTls: true`.

---

### 2) ServiceEntry + BackendTLSPolicy for httpbin.org

```bash
kubectl apply -f 2-httpbin-se.yaml
```

Creates:
- A **ServiceEntry** for `httpbin.org` (HTTP on 80, `targetPort: 443` so the proxy will connect over TLS).  
- A **BackendTLSPolicy** attached to that ServiceEntry that validates the **hostname** and uses **system CAs**.

---

### 3) Authorization: allow only from ns1

```bash
kubectl apply -f 3-auth_policy.yaml
```

Creates:
- An **AuthorizationPolicy** in `common-infrastructure` that **allows only** the `sleep` ServiceAccount in **ns1** to reach the `httpbin-org` ServiceEntry.

---

### 4) External Auth Server

```bash
kubectl apply -f 4-ext-auth-server.yml
```

Creates:
- A **GatewayExtension** (`ExtAuth`) and a **TrafficPolicy** that attaches external auth to the `egress-gateway`.
- A simple **ext-authz** server Deployment/Service on port 9000 (h2c).

---

### 5) Access Logging (JSON)

```bash
kubectl apply -f access-log.yaml
```

Creates:
- An **HTTPListenerPolicy** that configures the egress Gateway to emit JSON access logs to **/dev/stdout**, including request/response, routing, and the **Istio source principal** (from filter state).

---

## Testing

Assuming you have a pod in **ns1** (e.g., `sleep`) and want to reach `httpbin.org`:

```bash
kubectl -n ns1 exec -it deploy/sleep -- sh -lc '
  curl -sS http://httpbin.org/headers
'
```

### Expected behavior
- If your identity matches the **allowed principal** from the policy, the request succeeds (proxied via the egress Gateway/DFP with TLS to `httpbin.org`).  
- If you try from a different namespace/identity, the request is **denied** by AuthorizationPolicy.  
- Access logs on the egress Gateway show JSON entries with upstream/cluster and the source principal.  


Happy egressing! 🚀
