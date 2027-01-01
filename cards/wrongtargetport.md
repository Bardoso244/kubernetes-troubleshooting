# Wrong target port
* Symptom:  Service HAS ready endpoints, calls fail with "connection refused"
* Meaning:  Service forwards to a pod port where the app is not listening
* Check:    k describe svc <svc> (TargetPort; the Endpoints line shows the pod-IP:port it forwards to)
          k run tmp --rm -it --image=busybox -- wget -qO- <pod-ip>:<port> (call the pod directly; -q quiet, -O- print to screen; pod IPs from k get pods -o wide)
* Causes:   targetPort differs from the port the app listens on (typo, app changed port)
* Fix:      k edit svc <svc>, change targetPort, save; verify with a call through the Service
