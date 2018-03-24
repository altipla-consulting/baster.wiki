### Docker image

We have an official and tagged Docker Hub image at: https://hub.docker.com/r/altipla/baster/

In production use always a fixed tag to avoid unexpected updates. We use [SemVer](https://semver.org/) to version releases.

### Step 1: Configure service

Copy the following file and edit the load balancer IP (`1.2.3.4`) to point to a static IP you have previously registered on [Google Cloud Console](https://console.cloud.google.com/networking/addresses/list).

```yaml

apiVersion: v1
kind: Service
metadata:
  name: baster
spec:
  selector:
    app: baster
  ports:
  - port: 80
    targetPort: 80
    name: http
  - port: 443
    targetPort: 443
    name: https
  type: LoadBalancer
  loadBalancerIP: 1.2.3.4
```

After changing the IP apply the file with `kubectl apply -f [file].yml`.