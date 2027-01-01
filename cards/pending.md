# Pending
* Symptom:  STATUS Pending, no logs (container never started)
* Meaning:  scheduler can't place the pod on any node
* Check:    k describe pod -> Events -> FailedScheduling (Insufficient cpu/memory)
* Causes:   requests too big, node selector with no match, taints, unbound PVC
* Fix:      lower requests and set limits, k set resources deployment <name> --requests=cpu=50m,memory=64Mi --limits=cpu=200m,memory=128Mi(50m = 0.05 CPU, 64Mi = 64 mebibytes), 
		  verify rollout, k rollout status deployment/<name>
