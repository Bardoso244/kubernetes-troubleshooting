# Service reachability
* Symptom:  Service HAS ready endpoints, calls from a pod still fail. The error shows the layer: "connection refused" = port, "timed out" = NetworkPolicy, "bad address / can't * resolve" = DNS
* Meaning:  Fault is after pod selection: port, policy or name lookup
* Checks: * 1. Endpoints exist (see no-endpoints card)
          * 2. Port (see Wrong targetPort card)
          * 3. Policy: k get networkpolicy, then k describe networkpolicy <name> (which pods it selects, who it allows in)
          * 4. Name: k run tmp --rm -it --image=busybox -- nslookup <svc> (should return the Service ClusterIP)
          * 5. CoreDNS: k get pods -n kube-system -l k8s-app=kube-dns (-n = the namespace CoreDNS lives in)
* Causes:   wrong targetPort; NetworkPolicy (the firewall ACL for pods) blocking the caller; wrong Service name or namespace; CoreDNS pods down
* Fix:      port: k edit svc <svc>
          policy: k edit networkpolicy <name> to allow the caller's labels (k get pods --show-labels)
          name: <svc> in the same namespace, <svc>.<namespace> across namespaces
          CoreDNS: k rollout restart deployment coredns -n kube-system (replaces the CoreDNS pods; confirm the name with k get deploy -n kube-system)kl
