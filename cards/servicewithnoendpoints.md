### Service with no endpoints (selector mismatch)

- **Symptom:**
  - Pods are `Running` and READY `1/1`
  - The Service exists and has a ClusterIP
  - Requests fail with `No route to host`
  - EndpointSlice shows ENDPOINTS `<unset>`
- **Meaning:** the Service selector matches no Pod labels, so the Service has no backends. Pods and Service are both healthy, but the link between them is broken. Different from Pods that are not Ready, where READY shows `0/1`.
- **Check:**
  - Compare `SELECTOR` in `k get svc <svc_name> -o wide` with `LABELS` in `k get pods --show-labels`
  - Look for Pod IPs: `k get endpointslices -l kubernetes.io/service-name=<svc_name>`
  - Test from inside the cluster:

    ```bash
    k run tmp --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- -T 3 <svc_name>
    ```

- **Causes:**
  - Typo in the selector
  - Selector set to the Service's own label value instead of the Pods' label
  - Stray key left behind after a patch (patching merges keys)
  - Pods labelled differently from what the Service expects
- **Fix:**
  - Correct the selector: `k set selector svc <svc_name> app=<pod_label_value>`
  - Check the EndpointSlice now lists the Pod IPs
  - Repeat the test request

**Real output**

Created deployment `web` (nginx, 2 replicas) and exposed it. Broke it with `k set selector svc web app=apii`. The Pods stayed `1/1 Running`, but `wget` from a temporary busybox Pod failed:

```text
wget: can't connect to remote host (10.107.0.28): No route to host
```

Fixed with `k set selector svc web app=web`, and `wget` returned the nginx welcome page.
