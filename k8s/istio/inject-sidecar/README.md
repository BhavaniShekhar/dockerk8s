# Sidecar injection, sample app and ingress

Goal: deploy Bookinfo inside the mesh and reach it through the ingress gateway.

Prerequisite: If you don't have samples in your installation, To download the Samples from istio
* You should be running this lab on Killercoda

```Shell
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.32.1 TARGET_ARCH=x86_64 sh -
```


To deploy the Bookinfo application inside the test-inject namespace and expose it through the Istio ingress gateway, follow these steps:

### 1. Create and Label the Namespace
   Create the test-inject namespace and enable automatic Envoy sidecar injection so istiod injects the istio-proxy container into every pod created inside it.

```Shell
kubectl label namespace test-inject istio-injection=enabled
```

Verification: Run `kubectl get namespace test-inject --show-labels` and confirm `istio-injection=enabled` appears in the LABELS column.

---

### 2. Deploy the Bookinfo Sample Application
   Navigate to your Istio directory (e.g., ~/istio-1.20.3 or ~/istio-1.32.1) and deploy the Bookinfo manifests into test-inject:

```bash
cd ~/istio-*
kubectl apply -n test-inject -f samples/bookinfo/platform/kube/bookinfo.yaml
```

Verification: Wait until all pods reach Running with 2/2 containers ready (1 app container + 1 Envoy sidecar):

---

```Shell
kubectl get pods -n test-inject
```

### 3. Verify Internal Mesh Connectivity
   Before exposing the app externally, confirm the services are responding inside the cluster:


```Shell
kubectl exec -n test-inject "$(kubectl get pod -n test-inject -l app=ratings -o jsonpath='{.items[0].metadata.name}')" -c ratings -- curl -sS productpage:9080/productpage | grep -o ""
```

Verification: The command outputs .

---

### 4. Configure the Ingress Gateway
   Apply the Bookinfo Gateway and VirtualService resources into test-inject so the Istio ingress gateway routes external HTTP traffic to productpage:

```Shell
kubectl apply -n test-inject -f samples/bookinfo/networking/bookinfo-gateway.yaml
```

Verification: Run `istioctl analyze -n test-inject` and confirm it reports No validation issues found when analyzing namespace: test-inject.

Observe the output 

✔ No validation issues found when analyzing namespace: test-inject.

---

### 5. Determine the Ingress IP and Port
   Because Killercoda runs a single-node Kubernetes cluster without an external cloud load balancer, the istio-ingressgateway service typically exposes a NodePort (or has an EXTERNAL-IP if MetalLB/hostPort is configured). Export the gateway address:

```Shell
export INGRESS_HOST=$(kubectl get po -l istio=ingressgateway -n istio-system -o jsonpath='{.items[0].status.hostIP}')
export INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="http2")].nodePort}')
export GATEWAY_URL=$INGRESS_HOST:$INGRESS_PORT
echo "http://$GATEWAY_URL/productpage"
```

Verification: Confirm `echo $GATEWAY_URL` prints a valid <IP></ip>:<NodePort></nodeport> pair (for example, 172.30.1.2:31380).

### 6. Test External Access Through the Ingress Gateway
   Send an HTTP request to the /productpage endpoint via the gateway URL:

```Shell
curl -s -o /dev/null -w "%{http_code}\n" "http://$GATEWAY_URL/productpage"
```

Verification: The command returns `200`, confirming traffic is reaching productpage through the Istio ingress gateway.

---

## Destination rules and VirtualService

To control which versions of the Bookinfo microservices (`reviews` v1, v2, or v3) receive traffic inside your `test-inject` namespace, you first define service subsets using a `DestinationRule`, then direct traffic to those subsets using a `VirtualService`.

By default, Kubernetes round-robins requests across all three versions of the `reviews` service (`v1`: no stars, `v2`: black stars, `v3`: red stars).

### 1. Create Destination Rules (Define Subsets)

Navigate to your Istio directory and apply the sample `DestinationRule` into the `test-inject` namespace. This registers `v1`, `v2`, and `v3` subsets based on pod version labels.

```bash
cd ~/istio-1.32.1
kubectl apply -n test-inject -f samples/bookinfo/networking/destination-rule-all.yaml

```

*Verification:* Confirm the destination rules exist in your namespace:

```bash
kubectl get destinationrules -n test-inject

```

---

### 2. Route 100% of Traffic to `v1`

Apply the `virtual-service-all-v1.yaml` manifest to force all microservices (`productpage`, `reviews`, `ratings`, `details`) to route exclusively to their `v1` subset:

```bash
kubectl apply -n test-inject -f samples/bookinfo/networking/virtual-service-all-v1.yaml

```

*Verification:* Send multiple requests through your `$GATEWAY_URL` and check for star icons—`reviews-v1` never calls the ratings service, so no star ratings should appear:

```bash
for i in {1..5}; do curl -s "http://$GATEWAY_URL/productpage" | grep -c "glyphicon-star"; done

```

*(Each iteration should return `0`.)*

---

### 3. Test User-Based Routing (`v2` for user `jason`)

Apply `virtual-service-reviews-test-v2.yaml` to route traffic to `reviews:v2` (black stars) **only** when the HTTP header `end-user: jason` is present, while keeping all other users on `v1`:

```bash
kubectl apply -n test-inject -f samples/bookinfo/networking/virtual-service-reviews-test-v2.yaml

```

*Verification:* Test with and without the `end-user: jason` header:

```bash
# Default user -> hits v1 (returns 0 stars)
curl -s "http://$GATEWAY_URL/productpage" | grep -c "glyphicon-star"

# User 'jason' -> hits v2 (returns >0 stars)
curl -s -H "end-user: jason" "http://$GATEWAY_URL/productpage" | grep -c "glyphicon-star"

```

---

### 4. Test Canary Traffic Splitting (50% `v1` / 50% `v3`)

Apply `virtual-service-reviews-50-v3.yaml` to split traffic evenly between `v1` (no stars) and `v3` (red stars):

```bash
kubectl apply -n test-inject -f samples/bookinfo/networking/virtual-service-reviews-50-v3.yaml

```

*Verification:* Run a 10-request loop—roughly half of the responses will contain `color="red"` (from `v3`) and half will return `0` (from `v1`):

```bash
for i in {1..10}; do curl -s "http://$GATEWAY_URL/productpage" | grep -c 'color="red"'; done

```

---

# Verify istio proxy-configuration

To inspect the Envoy routing table inside the `productpage` sidecar in your `test-inject` namespace, use `istioctl proxy-config routes` (or its shorthand `istioctl pc routes`). Because `productpage` acts as the client calling `reviews`, `details`, and `ratings`, its Envoy proxy holds the outbound route configuration for those services.

### 1. Find the `productpage` Pod Name

Retrieve the exact pod name so you can target its Envoy proxy directly:

```bash
export PRODUCTPAGE_POD=$(kubectl get pod -n test-inject -l app=productpage -o jsonpath='{.items[0].metadata.name}')
echo $PRODUCTPAGE_POD

```

*Verification:* Confirm this prints a pod name like `productpage-v1-6b746f74dc-xxxxx`.

---

### 2. List All Route Configurations on `productpage`

Run `istioctl proxy-config routes` to see all HTTP route tables loaded into the `productpage` Envoy proxy:

```bash
istioctl proxy-config routes $PRODUCTPAGE_POD -n test-inject

```

*Verification:* You should see a table listing route names such as `9080` (the port used by Bookinfo services), `15010`, and `15021`, along with their corresponding virtual hosts.

---

### 3. Inspect the Detailed JSON Route Rules for `reviews`

Filter by port `9080` and output in JSON format to see the exact `VirtualService` rules (such as header matching or weighted traffic splits) translated into Envoy configuration:

```bash
istioctl proxy-config routes $PRODUCTPAGE_POD -n test-inject --name 9080 -o json

```

*Verification:* Look inside the `"virtualHosts"` array for `"name": "reviews.test-inject.svc.cluster.local:9080"`. Depending on which `VirtualService` you currently have applied, you will see:

* **User-based routing (`test-v2`):** A `"match"` block checking `"headers"` for `"name": "end-user"` and `"exactMatch": "jason"` pointing to `outbound|9080|v2|reviews.test-inject.svc.cluster.local`.
* **50/50 Canary split (`50-v3`):** A `"weightedClusters"` block splitting `weight: 50` to `v1` and `weight: 50` to `v3`.

---

### 4. Quick Filter with `jq` or `grep` (Optional)

If the full JSON output is too long to read in the terminal, filter specifically for the `reviews` cluster assignments:

```bash
istioctl proxy-config routes $PRODUCTPAGE_POD -n test-inject --name 9080 -o json | grep -E "reviews\.test-inject|end-user|weight"

```

*Verification:* This prints only the `reviews` virtual host lines, header match rules, and cluster weights.

---

# Reset and Cleanup

To reset Bookinfo's traffic management rules back to default Kubernetes round-robin load balancing while keeping the app and ingress gateway running, delete the `DestinationRule` and routing `VirtualService` resources in your `test-inject` namespace.

### 1. Delete the Routing Rules (Keep the Ingress Gateway Active)

If you want to keep accessing `http://$GATEWAY_URL/productpage` externally, delete only the version-routing `VirtualService` and `DestinationRule` manifests—**do not** delete `bookinfo-gateway.yaml`:

```bash
cd ~/istio-1.32.1
kubectl delete -n test-inject -f samples/bookinfo/networking/destination-rule-all.yaml
kubectl delete -n test-inject -f samples/bookinfo/networking/virtual-service-all-v1.yaml --ignore-not-found
kubectl delete -n test-inject -f samples/bookinfo/networking/virtual-service-reviews-test-v2.yaml --ignore-not-found
kubectl delete -n test-inject -f samples/bookinfo/networking/virtual-service-reviews-50-v3.yaml --ignore-not-found

```

*Verification:* Run `kubectl get virtualservices,destinationrules -n test-inject`. You should see **no** `DestinationRule` resources left, and only the `bookinfo` `VirtualService` (created by `bookinfo-gateway.yaml`) remaining.

---

### 2. Confirm Default Round-Robin Behavior

Refresh or curl your product page multiple times to verify that traffic is once again cycling across all three `reviews` versions (`v1` no stars, `v2` black stars, and `v3` red stars):

```bash
for i in {1..6}; do curl -s "http://$GATEWAY_URL/productpage" | grep -c "glyphicon-star"; done

```

*Verification:* The output will alternate between `0` (v1) and `10` (v2/v3) across requests.

---

### 3. Optional: Full Cleanup of Bookinfo & Namespace

If you are completely finished testing and want to tear down the entire Bookinfo deployment, gateway, and `test-inject` namespace:

```bash
kubectl delete -n test-inject -f samples/bookinfo/networking/bookinfo-gateway.yaml --ignore-not-found
kubectl delete -n test-inject -f samples/bookinfo/platform/kube/bookinfo.yaml --ignore-not-found
kubectl delete namespace test-inject

```

*Verification:* Run `kubectl get ns test-inject` and confirm it returns `Error from server (NotFound): namespaces "test-inject" not found`.

---