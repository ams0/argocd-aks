# Monitoring ArgoCD

Setup the integration between AKS and Azure Monitor for Prometheus, and add a Grafana instance; this will provision the CRDs (including the `azmonitoring.coreos.com/v1`) and all the Grafana dashboards for AKS.

Apply the `azservicemonitor.yaml` manifest to monitor the ArgoCD instance, then in Grafana add the dashboard with ID `14584` and `19993`

![alt text](image.png)