# kgateway as an Istio Ambient Egress Gateway (with Dynamic Forward Proxy)

![Overview](overview.png)

This repository demonstrates how to run **kgateway** as an **egress gateway** for Istio traffic, featuring **Dynamic Forward Proxy (DFP)**, TLS origination to external hosts, per-namespace authorization, external authentication, and JSON access logs with source identity.

---

## What You’ll Deploy

1. **Egress Gateway + DFP backend** (kgateway) that accepts HTTP proxy traffic and can egress to arbitrary domains with TLS.
2. **ServiceEntry** for `httpbin.org` with a **BackendTLSPolicy** that validates the upstream certificate against a known CA and hostname.
3. **AuthorizationPolicy** that only allows a specific **ns1** identity to reach `httpbin.org`.
4. **External Auth** server and policy integrated into the egress gateway via a kgateway **GatewayExtension** and **TrafficPolicy**.
5. **HTTP access logs** in JSON (to stdout), including key request/response fields and the **Istio source principal**.

---

## Install Istio Using the Solo Operator

You can use the operator, `istioctl`, or Helm to install Istio. This guide uses the operator.

```bash
export GLOO_MESH_LICENSE_KEY=<license_key>

helm install gloo-operator oci://us-docker.pkg.dev/solo-public/gloo-operator-helm/gloo-operator \
  --version 0.3.1 \
  -n gloo-mesh \
  --create-namespace \
  --set manager.env.SOLO_ISTIO_LICENSE_KEY=${GLOO_MESH_LICENSE_KEY}
```

```bash
kubectl apply -n gloo-mesh -f -<<EOF
apiVersion: operator.gloo.solo.io/v1
kind: ServiceMeshController
metadata:
  name: managed-istio
  labels:
    app.kubernetes.io/name: managed-istio
spec:
  dataplaneMode: Ambient
  installNamespace: istio-system
  version: 1.27.1
EOF
```

---

## Install kgateway

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.3.0/experimental-install.yaml

helm upgrade -i --create-namespace --namespace kgateway-system --version v2.1.0-main \
  kgateway-crds oci://cr.kgateway.dev/kgateway-dev/charts/kgateway-crds \
  --set controller.image.pullPolicy=Always

helm upgrade -i --namespace kgateway-system --version v2.1.0-main \
  kgateway oci://cr.kgateway.dev/kgateway-dev/charts/kgateway \
  --set controller.image.pullPolicy=Always
```

---

## kGateway Egress Gateway

### Create Namespace for the Egress Gateway

```bash
kubectl create ns common-infrastructure
kubectl label ns common-infrastructure istio.io/use-waypoint=egress-gateway
```

### Deploy the Egress Gateway with Dynamic Forward Proxy

```bash
kubectl apply -f 1-kgateway-waypoint.yaml
```

Enable access logging:

```bash
kubectl apply -f ./access-log.yaml
```

---

## ServiceEntry + BackendTLSPolicy for httpbin.org

```bash
kubectl apply -f 2-httpbin-se.yaml
```

This creates:

- A **ServiceEntry** for `httpbingo.org` (HTTP on port 80, `targetPort: 443` so the proxy connects over TLS).
- A **BackendTLSPolicy** attached to the ServiceEntry that validates the **hostname** and uses **system CAs**.

---

## Deploy Sample Application in ns1 Namespace

```bash
kubectl create ns ns1
kubectl label ns ns1 istio.io/dataplane-mode=ambient
```

Deploy the sleep app:

```bash
kubectl apply -f https://raw.githubusercontent.com/istio/istio/refs/heads/master/samples/sleep/sleep.yaml -n ns1
```

Test connectivity:

```bash
kubectl exec deploy/sleep -n ns1 -- curl httpbingo.org/headers
```

Check access logs in the kgateway Egress Gateway:

```bash
kubectl logs deploy/egress-gateway -n common-infrastructure
```

Example log output:

```json
{
  "authority": "httpbingo.org",
  "backendCluster": "istio-se_common-infrastructure_httpbingo-org_httpbingo.org_80",
  "backendHost": "66.241.125.232:443",
  "bytes_received": 0,
  "bytes_sent": 671,
  "method": "GET",
  "path": "/headers",
  "protocol": "HTTP/1.1",
  "req_x_forwarded_for": "10.244.0.12",
  "request_id": "b058626c-06f5-4670-9fb7-919304b30646",
  "resp_backend_service_time": "95",
  "response_code": 200,
  "response_flags": "-",
  "source_principal": "spiffe://cluster.local/ns/ns1/sa/sleep",
  "start_time": "2025-09-22T14:46:51.894Z",
  "total_duration": 97,
  "user_agent": "curl/8.16.0"
}
```

---

## Authorization: Allow Only from ns1

```bash
kubectl apply -f 3-auth_policy.yaml
```

This creates an **AuthorizationPolicy** in `common-infrastructure` that **allows only** the `sleep` ServiceAccount in **ns1** to reach the `httpbin-org` ServiceEntry.

---

## External Auth Server

```bash
kubectl apply -f 4-ext-auth-server.yml
```

Test connectivity:

```bash
kubectl exec deploy/sleep -n ns1 -- curl httpbingo.org/headers
```

You should see an extra header:

```
"X-Ext-Authz-Check-Result": [
  "allowed"
],
```

Check the Ext Auth Server logs:

```bash
kubectl logs deploy/ext-authz -n common-infrastructure
```

Example output:

```
2025/09/22 14:55:15 [gRPCv3][allowed]: httpbingo.org/headers, attributes: source:{address:{socket_address:{address:"10.244.0.12"  port_value:58670}}}  destination:{address:{socket_address:{address:"240.240.0.5"  port_value:80}}}  request:{time:{seconds:1758552915  nanos:157740000}  http:{id:"1246255875673518933"  method:"GET"  headers:{key:":authority"  value:"httpbingo.org"} ...}
```

---

Happy egressing! 🚀