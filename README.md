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

## Install Istio using the Solo Operator
This guide uses the operator, but you can also install it using istioctl or helm.

```
export GLOO_MESH_LICENSE_KEY=<license_key>

helm install gloo-operator oci://us-docker.pkg.dev/solo-public/gloo-operator-helm/gloo-operator \
--version 0.3.1 \
-n gloo-mesh \
--create-namespace \
--set manager.env.SOLO_ISTIO_LICENSE_KEY=${GLOO_MESH_LICENSE_KEY}
```


```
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

## Install kgateway
```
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

### Create namespace for the Egress Gateway
```
kubectl create ns common-infrastructure
kubectl label ns common-infrastructure istio.io/use-waypoint=egress-gateway
```

### Create the Egress Gateway with Dynamic Forward Proxy

Create the Gateway proxy in common-infrastructure ns
```bash
kubectl apply -f 1-kgateway-waypoint.yaml
```

Enable Access Logging

```bash
kubectl apply -f ./access-log.yaml
```

### ServiceEntry + BackendTLSPolicy for httpbin.org

```bash
kubectl apply -f 2-httpbin-se.yaml
```

Creates:
- A **ServiceEntry** for `httpbingo.org` (HTTP on 80, `targetPort: 443` so the proxy will connect over TLS).  
- A **BackendTLSPolicy** attached to that ServiceEntry that validates the **hostname** and uses **system CAs**.

###

Create sample application in ns1 namespace

```bash
kubectl create ns ns1
kubectl label ns ns1 istio.io/dataplane-mode=ambient
```

Deploy sleep app
```bash
kubectl apply -f https://raw.githubusercontent.com/istio/istio/refs/heads/master/samples/sleep/sleep.yaml -n ns1
```

Test sleep -> httpbingo.org:
```bash
kubectl exec deploy/sleep -n ns1 -- curl httpbingo.org/headers
```

Verify Access Logs in the kgateway Egress Gateway
```bash
kubectl logs deploy/egress-gateway -n common-infrastructure
```

Expected output:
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

Test sleep -> httpbingo.org:
```bash
kubectl exec deploy/sleep -n ns1 -- curl httpbingo.org/headers
```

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

Test sleep -> httpbingo.org:
```bash
kubectl exec deploy/sleep -n ns1 -- curl httpbingo.org/headers
```

You should now see an extra header:
```
    "X-Ext-Authz-Check-Result": [
      "allowed"
    ],
```
Check the Ext Auth Server Logs:

```bash
kubectl logs deploy/ext-authz -n common-infrastructure
```

Expected Output:
```
2025/09/22 14:55:15 [gRPCv3][allowed]: httpbingo.org/headers, attributes: source:{address:{socket_address:{address:"10.244.0.12"  port_value:58670}}}  destination:{address:{socket_address:{address:"240.240.0.5"  port_value:80}}}  request:{time:{seconds:1758552915  nanos:157740000}  http:{id:"1246255875673518933"  method:"GET"  headers:{key:":authority"  value:"httpbingo.org"}  headers:{key:":method"  value:"GET"}  headers:{key:":path"  value:"/headers"}  headers:{key:":scheme"  value:"http"}  headers:{key:"accept"  value:"*/*"}  headers:{key:"user-agent"  value:"curl/8.16.0"}  headers:{key:"x-envoy-external-address"  value:"10.244.0.12"}  headers:{key:"x-forwarded-for"  value:"10.244.0.12"}  headers:{key:"x-forwarded-proto"  value:"http"}  headers:{key:"x-request-id"  value:"4fa4a07d-1f5c-46be-bc81-2b7cc3012adf"}  path:"/headers"  host:"httpbingo.org"  scheme:"http"  protocol:"HTTP/1.1"}}  metadata_context:{}  route_metadata_context:{}
```


Happy egressing! 🚀
