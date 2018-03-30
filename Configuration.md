Baster uses [HCL](https://github.com/hashicorp/hcl) to configure the application. The file is provided (in the default setup) through a Kubernetes ConfigMap that you can update using normal methods (`kubectl apply ...`).

Remember to remove the baster pod to restart it after changing the configurations to apply them. You can use the following command replacing the correct pod name:

```bash
kubectl delete pod baster-XXX-YYY
```

### Topics

* [LetsEncrypt](LetsEncrypt)
* [Redirects](Redirects)
* [CORS](CORS)
* [BigQuery Monitoring](BigQuery-Monitoring)
* [InfluxDB Monitoring](InfluxDB-Monitoring)