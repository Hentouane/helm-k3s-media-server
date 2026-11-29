# k3s-media-station
A simple helm chart to deploy jellyfin and *arr services to a k3s cluster with local storage.

Heavily based on https://greg.jeanmart.me/2020/04/13/self-host-your-media-center-on-kubernetes-wi

## Prerequisites
### VPN Secret
Create a secret containing your VPN connection:
```
kubectl create secret generic openvpn \
    --from-literal='username=<VPN_USERNAME>' \
    --from-literal='password=<VPN_PASSWORD>' \
    --namespace media
```

### Ingress
Expects an ingress traefik service to manage ingress.

## Installation
```
helm -n media install media . --create-namespace
```

## Upgrade
```
helm upgrade -n media media .
```

## Homelab deployment (ArgoCD)
On the homelab cluster this chart is deployed by ArgoCD from
[hentouane-k3s-homelab-gitops](https://github.com/Hentouane/hentouane-k3s-homelab-gitops) (`apps/media.yaml`, `values/media.yaml`).
Don't `helm upgrade`/`helm uninstall` it there; change the gitops repo instead.
The media PV/PVC carry `helm.sh/resource-policy: keep` and ArgoCD `Prune=false,Delete=false`, so they survive uninstall/prune.
Images are pinned; bump them deliberately in `values.yaml`.
