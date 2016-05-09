Primary documentation is on http://kubernetes.io. 

Project wiki pages are on the right.

Current components/efforts/teams and their gh teams and leads:
* UI: @kubernetes/dashboard-maintainers, @bryk
* Kubectl: @kubernetes/kubectl, @bgrant0607
* Docs: @kubernetes/docs, @johndmulhausen
* Chinese docs: @kubernetes/chinese-docs-maintainers, @hurf
* Examples: @kubernetes/examples, @jeffmendoza
* Admission controllers: @erictune, @derekwaynecarr
* API: @kubernetes/kube-api, @bgrant0607
* API machinery (client/server, encoding/decoding/conversion, etcd): @kubernetes/sig-api-machinery, @lavalamp
* Node (kubelet, docker/rkt, node bootstrap): @kubernetes/sig-node, @dchen1107
* Storage: @kubernetes/sig-storage, @saad-ali
* Networking, load balancing, DNS, services: @kubernetes/sig-network, @thockin
* Scheduling, quota, node lifecycle, and non-AWS cloud providers: @kubernetes/sig-scheduling, @davidopp
* Controller logic for API objects (responsibility distributed, depending on which API object):
  * ReplicationController/ReplicaSet: @bprashanth
  * Job: @erictune, @soltysh
  * Deployment: @kubernetes/deployment, @bgrant0607
  * NodeController: @davidopp
  * DaemonSet: @mikedanese, @bgrant0607
  * Service/Endpoints: @bprashanth
  * GC: @mikedanese
  * Namespace: @derekwaynecarr
  * PersistentVolume: @saadali, @jsafrane
  * PodAutoscaler: see auto-scaling
  * ResourceQuota: @derekwaynecarr
  * ServiceAccount: @liggitt
  * Route: @cjcullen
* Auto-scaling: @kubernetes/autoscaling, @fgrzadkowski
* DNS: @ArtfulCoder
* Scalability, including scheduler performance/scalability: @kubernetes/sig-scalability, @wojtek-t
* Testing / test infrastructure: @kubernetes/sig-testing, 
* Release infrastructure: @kubernetes/release-maintainers, @david-mcmahon
* Ubernetes: @kubernetes/sig-cluster-federation, @quinton-hoole
* HA control plane: <HA SIG>, @mikedanese
* Auth[nz]/IAM and security: @kubernetes/sig-auth, @erictune
* Deployment Manager / Helm: @kubernetes/helm-maintainers, @technosophos
* Mesos: @kubernetes/kube-mesos, @jdef
* AWS: @kubernetes/sig-aws, @justinsb
* OpenStack: @xsgordon, @idvoretskyi
