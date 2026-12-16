
Setting up **Istio Ambient Mode** on a Kubernetes cluster (including the Cilium CNI compatibility fix for environments like Killercoda) and validating traffic capture in a `testistio` namespace follows the workflow below.

*(Note: Because CLI commands are required for every step, standard Markdown numbered steps are used below so you can copy and run the commands cleanly.)*

---

### Phase 1: Prepare CNI & Install Istio Ambient Mode

1. **Allow CNI chaining (Required if using Cilium):**
   If your cluster runs Cilium, disable exclusive mode so `istio-cni` can register alongside it:

```bash
kubectl patch configmap cilium-config -n kube-system --type merge -p '{"data":{"cni-exclusive":"false"}}' && \
kubectl rollout restart daemonset/cilium -n kube-system && \
kubectl rollout status daemonset/cilium -n kube-system

```

*Verification:* The output reports `daemon set "cilium" successfully rolled out`.
2. **Install Istio using the `ambient` profile:**
This deploys `istiod`, the `istio-cni-node` DaemonSet, and the `ztunnel` L4 node proxy DaemonSet:

```bash
istioctl install --set profile=ambient --skip-confirmation

```

*Verification:* All four components (`Istio core`, `Istiod`, `CNI`, and `Ztunnel`) complete with a green checkmark (`✔`).
3. **Confirm all control plane and data plane pods are running:**

```bash
kubectl get pods -n istio-system

```

*Verification:* Every pod (`istiod`, `istio-cni-node-*`, and `ztunnel-*`) displays `1/1` in the `READY` column and `Running` status.

---

### Phase 2: Deploy a Test Workload in `testistio`

4. **Create the `testistio` namespace:**

```bash
kubectl create namespace testistio

```

*Verification:* Terminal prints `namespace/testistio created`.
5. **Deploy a sample web server (`httpbin`) and a client (`curl`) into `testistio`:**

```bash
kubectl apply -n testistio -f https://raw.githubusercontent.com/istio/istio/release-1.24/samples/httpbin/httpbin.yaml
kubectl apply -n testistio -f https://raw.githubusercontent.com/istio/istio/release-1.24/samples/curl/curl.yaml
kubectl wait --for=condition=Ready pods --all -n testistio --timeout=120s

```

*Verification:* Both `httpbin` and `curl` pods reach `1/1` `Running` without any sidecar containers injected (`1/1`, not `2/2`).

---

### Phase 3: Enroll `testistio` into Ambient Mesh & Verify

6. **Enable Ambient Mode on the `testistio` namespace:**

```bash
kubectl label namespace testistio istio.io/dataplane-mode=ambient

```

*Verification:* Terminal prints `namespace/testistio labeled`.
7. **Verify `ztunnel` has captured the workloads:**

```bash
istioctl ztunnel-config workloads -n testistio

```

*Verification:* Both the `curl` and `httpbin` pods appear in the output table with `HBONE` listed under the `PROTOCOL` column (instead of `TCP`).
8. **Run an end-to-end encrypted traffic test (L4 mTLS via ztunnel):**

```bash
kubectl exec -n testistio deploy/curl -- curl -s -o /dev/null -w "%{http_code}\n" http://httpbin:8000/headers

```

*Verification:* The command returns `200`, confirming traffic is routed seamlessly through `ztunnel` over mTLS/HBONE without pod restarts or sidecars.
9. **(Optional) Test L7 features with a Waypoint Proxy:**
If you want to apply L7 authorization policies or `HTTPRoute` traffic shifting in `testistio`, deploy a waypoint proxy:

```bash
istioctl waypoint apply -n testistio --enroll-namespace
kubectl get gateway -n testistio

```

*Verification:* A `waypoint` Gateway resource appears in `testistio` with `PROGRAMMED` set to `True`.

---
