k8s-deploy
==========

Kubernetes manifests for the polaris services.
Deployed with `kubectl apply -f .` from CI.

Files
-----
    deploy.yaml        Deployment (polaris image)
    service.yaml       ClusterIP service
    ingress.yaml       nginx ingress, TLS via cert-manager
    configmap.yaml     service config
    hpa.yaml           2-10 replicas, CPU 70%

Conventions
-----------
* all resources in namespace `prod`
* image tag = git sha, set by CI
* no hardcoded node selectors; taints handled by the
  platform team
