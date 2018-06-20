* Generates the HTTPS certificate on the fly when a request touches the server for the first time.
* Stores certificates in Google Cloud Datastore to avoid the need of any disk.
* It renews the certificates when needed without downtime.
* Different URL prefixes can be configured pointing to different internal or external services.
* Load the configuration from a Kubernetes ConfigMap.
* It supports HTTP/2 *out of the box*.
* Health checks to allow Kubernetes to restart the container if it has problems.
* Redirect every request using an external service with our hook.
* Measure latencies and monitor the uptime and requests using Stackdriver.
* Log every request to stdout to have a copy of the latests ones in Stackdriver Logging.
* Export the log of every request to BigQuery.