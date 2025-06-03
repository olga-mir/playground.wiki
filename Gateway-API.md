# Gateway API

GKE Implements Gateway API out of the box: https://cloud.google.com/kubernetes-engine/docs/concepts/gateway-api

GatewayClasses in the cluster:

```
NAME                                       CONTROLLER                                   ACCEPTED   AGE
gke-l7-global-external-managed             networking.gke.io/gateway                    True       41m
gke-l7-gxlb                                networking.gke.io/gateway                    True       41m
gke-l7-regional-external-managed           networking.gke.io/gateway                    True       41m
gke-l7-rilb                                networking.gke.io/gateway                    True       41m
gke-passthrough-lb-external-managed        networking.gke.io/persistent-ip-controller   True       44m
gke-passthrough-lb-internal-managed        networking.gke.io/persistent-ip-controller   True       44m
gke-persistent-regional-external-managed   networking.gke.io/persistent-ip-controller   True       44m
gke-persistent-regional-internal-managed   networking.gke.io/persistent-ip-controller   True       44m
```