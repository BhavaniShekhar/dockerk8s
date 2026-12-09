# Sidecar injection, sample app and ingress

Goal: deploy Bookinfo inside the mesh and reach it through the ingress gateway.

Prerequisite: If you don't have samples in your installation, To download the Samples from istio

```Shell
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.32.1 TARGET_ARCH=x86_64 sh -
```


To deploy the Bookinfo application inside the test-inject namespace and expose it through the Istio ingress gateway, follow these steps:

1. Create and Label the Namespace
   Create the test-inject namespace and enable automatic Envoy sidecar injection so istiod injects the istio-proxy container into every pod created inside it.



```Shell
kubectl label namespace test-inject istio-injection=enabled
```

Verification: Run `kubectl get namespace test-inject --show-labels` and confirm `istio-injection=enabled` appears in the LABELS column.

2. Deploy the Bookinfo Sample Application
   Navigate to your Istio directory (e.g., ~/istio-1.20.3 or ~/istio-1.32.1) and deploy the Bookinfo manifests into test-inject:

Bash

```Shell
cd ~/istio-*
kubectl apply -n test-inject -f samples/bookinfo/platform/kube/bookinfo.yaml
```

Verification: Wait until all pods reach Running with 2/2 containers ready (1 app container + 1 Envoy sidecar):


```Shell
kubectl get pods -n test-inject
```

3. Verify Internal Mesh Connectivity
   Before exposing the app externally, confirm the services are responding inside the cluster:


```Shell
kubectl exec -n test-inject "$(kubectl get pod -n test-inject -l app=ratings -o jsonpath='{.items[0].metadata.name}')" -c ratings -- curl -sS productpage:9080/productpage | grep -o ""
```

Verification: The command outputs .

4. Configure the Ingress Gateway
   Apply the Bookinfo Gateway and VirtualService resources into test-inject so the Istio ingress gateway routes external HTTP traffic to productpage:

```Shell
kubectl apply -n test-inject -f samples/bookinfo/networking/bookinfo-gateway.yaml
```

Verification: Run `istioctl analyze -n test-inject` and confirm it reports No validation issues found when analyzing namespace: test-inject.

Observe the output 

✔ No validation issues found when analyzing namespace: test-inject.

5. Determine the Ingress IP and Port
   Because Killercoda runs a single-node Kubernetes cluster without an external cloud load balancer, the istio-ingressgateway service typically exposes a NodePort (or has an EXTERNAL-IP if MetalLB/hostPort is configured). Export the gateway address:

```Shell
export INGRESS_HOST=$(kubectl get po -l istio=ingressgateway -n istio-system -o jsonpath='{.items[0].status.hostIP}')
export INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="http2")].nodePort}')
export GATEWAY_URL=$INGRESS_HOST:$INGRESS_PORT
echo "http://$GATEWAY_URL/productpage"
```

Verification: Confirm `echo $GATEWAY_URL` prints a valid <IP></ip>:<NodePort></nodeport> pair (for example, 172.30.1.2:31380).

6. Test External Access Through the Ingress Gateway
   Send an HTTP request to the /productpage endpoint via the gateway URL:

```Shell
curl -s -o /dev/null -w "%{http_code}\n" "http://$GATEWAY_URL/productpage"
```

Verification: The command returns `200`, confirming traffic is reaching productpage through the Istio ingress gateway.

Check yourself: the page title appears. Explain in your own words what the Gateway and the VirtualService each do.

Also practise: disable injection for one namespace, and inject a single pod with the sidecar.istio.io/inject annotation.
