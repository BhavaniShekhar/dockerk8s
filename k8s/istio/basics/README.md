# Install Istio on Kubernetes Clouster with istioctl

Step 1: Install Istioctl

```Shell
curl -sL https://istio.io/downloadIstioctl | sh -
export PATH=$HOME/.istioctl/bin:$PATH
```

Step 2: Install Istio Control Plane on Kubernetes Platform

Before installing check availble namespaces note that there is no existing istio-system namespace. After installation we will get it automatically.

```Shell
kubectl get ns
istioctl install -h #  command options
istioctl install  --set profile=demo -y 
# oruse the help option
istioctl install --set profile=demo --skip-confirmation
kubectl get ns
kubectl get pods -n istio-system
```

**There are three Installation profile options available from Istio.**

### Installation Profiles

Istio offers several built-in [installation profiles](https://istio.io/latest/docs/setup/additional-setup/config-profiles/) that install different sets of components:

| Profile     | Components                                             | Typical use          |
| ----------- | ------------------------------------------------------ | -------------------- |
| `default` | Istiod, ingress gateway                                | Production           |
| `demo`    | Istiod, ingress gateway, egress gateway, extra logging | Learning and demos   |
| `minimal` | Istiod only                                            | Custom setups        |
| `preview` | New features of Istio experimental                     | Security setups      |
| `empty`   | No components                                          | base Custom setups   |
| `ambient` | Istiod, CNI, Ztunnel                                   | Node level setups    |
| `remote`  | Part of multi-cluster mesh                             | Remote cluster setup |

**Create and label with Istio injection enabled test-app namespace**

```Shell
kubectl create namespace test-istio
kubectl label namespace test-istio istio-injection=enabled
kubectl get ns --show-labels=true
```

**To Deploy the sample web application apply my-webapp manifest to both namespaces - default and test-istio**

After running every deployment check all in that namespace first with 'default', next with 'test-istio' namespace.

Istio injection will be at namespace level.

```Shell
kubectl apply -f my-webapp.yaml
kubectl get all # default namespace
kubectl apply -f my-webapp.yaml -n test-istio
kubectl get all -n test-istio
```

**Observe** that for the pods in test-istio namespace the Ready column shows `2/2` . This indicates there are two containers in the my-webapp-deployment Pod where Istio injected container thru the 'istio-init' container starts then 'istio-proxy' will be created and started for more clarity you can run describe the pod  command as following:

```Shell
kubectl -n test-istio describe pod my-webapp-deployment-5db76c8fb-nt2zx
```
**How it works:** The Istio control plane (`istiod`) runs a Kubernetes mutating admission webhook. When a pod is created in a labelled namespace, Kubernetes calls the webhook and `istiod`automatically injects the `istio-proxy`sidecar container into the pod spec before scheduling.
