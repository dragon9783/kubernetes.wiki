#Networking Features (under Development) #

P0 - Source IP Preservation - change GCE load-balancer strategy to health-checks.

Tracking Issues:
- [#28647](https://github.com/kubernetes/kubernetes/issues/28647)

P0 - DNS SPOF, Autoscaling and GKE concerns - SPOF and upgrade path without downtime.

Tracking Issues:
- [28648](https://github.com/kubernetes/kubernetes/issues/28648)

P0 - Resolve cbr0 hairpin packets issue - either a) push for kernel fix, b) tunnel laundry 

Tracking Issues:
- [28650](https://github.com/kubernetes/kubernetes/issues/28650)

P0 - Network Plugin + Container runtime interface. Node team is working on container runtime interface. Network plugin has to fit in. We must maintain the integrity of the plugin boundary.

P1 - IP Subnets for Nodes (Need Prashanth to help design "cloud provider" interface)

Tracking Issues:
- [28651](https://github.com/kubernetes/kubernetes/issues/28651)

P1 - Ingress+Letsencrypt addon

Tracking Issues:
- [19899](https://github.com/kubernetes/kubernetes/issues/19899)

P1 - CNI/Kubenet Continue to push as much functionality as possible to upstream.

P1/P2 - DNS Performance improvements

Tracking Issues:
- [28366](https://github.com/kubernetes/kubernetes/issues/28366)

P1.5 - DNS Stub Zones - Using Config Maps

Tracking Issues:
- [28652](https://github.com/kubernetes/kubernetes/issues/28652)

P1.5 - Integrating closely with flannel and/or Calico, via network plugins.

Tracking Issues:
- [28653](https://github.com/kubernetes/kubernetes/issues/28653)

P2 - Decouple bootstrapping for host network and pod network (cbr0) (Minhan)

- [28654](https://github.com/kubernetes/kubernetes/issues/28654)

P2 - Kube-proxy Monitoring (Need more background from Tim on this feature)

- [28664](https://github.com/kubernetes/kubernetes/issues/28664)

P3. DNS Domain Name format flip.

- [28665](https://github.com/kubernetes/kubernetes/issues/28665)

