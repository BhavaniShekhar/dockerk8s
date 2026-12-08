# Install Istio on Kubernetes Clouster with istioctl

Step 1: Install Istioctl

```Shell
curl -sL https://istio.io/downloadIstioctl | sh -
export PATH=$HOME/.istioctl/bin:$PAT
```

Step 2: Install Istio Control Plane on Kubernetes Platform

Before installing check availble namespaces note that there is no existing istio-system namespace. After installation we will get it automatically.

```Shell
istioctl install
kubectl get pods -n istio-system
```

**Create and label with Istio injection enabled test-app namespace**


```Shell
kubectl create namespace test-istio
kubectl label namespace test-istio istio-injection=enabled
```

**To Deploy the sample web application apply my-webapp manifest to both namespaces - default and test-istio**

Istio injection will be at namespace level.

```Shell
kubectl apply -f my-webapp-deployment.yaml
kubectl apply -f my-webapp-deployment.yaml -n test-istio
```
