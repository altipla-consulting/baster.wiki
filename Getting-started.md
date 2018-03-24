### Docker image

We have an official and tagged Docker Hub image at: https://hub.docker.com/r/altipla/baster/

In production use always a fixed tag to avoid unexpected updates. We use [SemVer](https://semver.org/) to version releases. **Replace the word `VERSION_NUMBER` all over this document with the latest release on Docker Hub** (e.g. `v2.0.2`)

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

After changing the IP apply the file with `kubectl apply -f [file].yml` to create the service.

### Step 2: Create the service account configmap.

### Step 3: Configure baster.

### Step 4: Create baster.

Download and apply the following file. It is optimized for production, but you can change anything you may need in it.

```yaml

apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: baster
spec:
  replicas: 1
  revisionHistoryLimit: 10
  strategy:
    rollingUpdate:
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: baster
    spec:
      containers:
      - name: baster
        image: altipla/baster:VERSION_NUMBER
        volumeMounts:
        - name: service-account
          mountPath: /etc/service-account
        - name: settings
          mountPath: /etc/baster
        ports:
        - containerPort: 80
          name: http
        - containerPort: 443
          name: https
        env:
        - name: VERSION
          value: VERSION_NUMBER
        - name: GOOGLE_APPLICATION_CREDENTIALS
          value: /etc/service-account/service-account.json
        resources:
          requests:
            cpu: 10m
            memory: 50Mi
          limits:
            memory: 50Mi
        livenessProbe:
          httpGet:
            path: /health
            port: 80
          timeoutSeconds: 5
        readinessProbe:
          httpGet:
            path: /health
            port: 80
          timeoutSeconds: 5
      volumes:
      - name: service-account
        configMap:
          name: baster-service-account
      - name: settings
        configMap:
          name: baster-settings
```