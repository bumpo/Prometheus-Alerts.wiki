### Note:
The following guide is pre-configured to use an NFS Share. Adjust/omit as appropriate for your environment. 

### Resources

PromQL:
https://prometheus.io/docs/prometheus/latest/querying/basics/

AlertManager: 
https://prometheus.io/docs/alerting/alertmanager/

Prometheus:
https://prometheus.io/docs/

Grafana:
http://docs.grafana.org/

### Steps: 

1. Create monitoring namespace:

`kubectl create namespace monitoring`

2. Install Prometheus and Grafana via helm (This will automatically install Alertmanager):

`helm install --name prometheus stable/prometheus --namespace=monitoring`

`helm install --name grafana stable/grafana --namespace=monitoring`

3. Create a PersistentVolume for Prometheus and Grafana: 

```yaml
kind: PersistentVolume
apiVersion: v1
metadata:
  name: prometheus-grafana
  labels:
    type: local
spec:
  capacity:
    storage: 15Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/var/NFSsharePath/promgraf/"
```
4. Create a PersistentVolume for Alertmanager: 

```yaml
kind: PersistentVolume
apiVersion: v1
metadata:
  name: prometheus-alertmanager
  labels:
    type: local
spec:
  capacity:
    storage: 15Gi
  claimRef:
    apiVersion: v1
    kind: PersistentVolumeClaim
    name: prometheus-alertmanager
    namespace: monitoring
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/var/NFSsharePath/promalert/"
```

5. Prometheus, Grafana and AlertManager will need services configured so they can be reached externally. Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    component: alertmanager
    release: prometheus
  name: alertmanager-service
  namespace: monitoring
spec:
  ports:
  - name: http
    nodePort: 30002
    port: 80
    protocol: TCP
    targetPort: 9093
  selector:
    app: prometheus
    component: alertmanager
    release: prometheus
  sessionAffinity: None
  type: NodePort
```
### Note: 
Helm will create a default service file for each application. They will just need to be modified slightly; namely to add nodePort and type: NodePort

6. Edit Grafana configmap to enable alerts if you wish to be able to use Grafana for alerts as well. This is not the primary source of alerting for this configuration but it's an option that is useful to have available:

`kubectl edit configmap grafana -n monitoring`

Add the following to the config: 

```    
    [alerting]
    enabled = true
    execute_alerts = true
    nodata_or_nullvalues = no_data
    concurrent_render_limit = 5
```

### Note:
It is extremely important you ensure that no trailing white spaces are saved into any config maps. This will break formatting and make the file very difficult to work with.

7. Edit AlertManager configmap to enable slack notifications:

`kubectl edit configmap prometheus-alertmanager -n monitoring`

```yaml
apiVersion: v1
data:
  alertmanager.yml: |
    global: {}
    receivers:
    - name: slack
      slack_configs:
      - api_url: https://SlACK-API-URL-HERE
        send_resolved: true
        title: "{{ range .Alerts }}{{ .Annotations.summary }}\n{{ end }}"
        text: "{{ range .Alerts }}{{ .Annotations.description }}\n{{ end }}"
    route:
      group_interval: 5m
      group_wait: 10s
      receiver: slack
      repeat_interval: 3h
kind: ConfigMap
metadata:
  creationTimestamp: 2019-03-25T17:47:01Z
  labels:
    app: prometheus
    chart: prometheus-8.4.1
    component: alertmanager
    heritage: Tiller
    release: prometheus
```

8. Edit Prometheus configmap to add alerts:

`kubectl edit configmap prometheus-server`

Add the alerts to the configmap under the alerts section:

```
apiVersion: v1
data:
  alerts: |
```

### Note:
Be sure to leave '|' as this indicates to YAML that any indented text that follows should be interpreted as a multi-line scalar value

Here is a base set of alerts to be used as a starting point and example to future alert creation:

```yaml
      - alert: high_cpu_load
        expr: node_load1 > 1.5
        for: 30s
        labels:
          severity: warning
        annotations:
          summary: "Server under high load"
          description: "Node is under high load, the avg load at 1m is {{ $value }}. Reported by instance {{ $labels.instance }} of job {{ $labels.job }}."
      - alert: high_memory_load
        expr: (sum(node_memory_MemTotal_bytes) - sum(node_memory_MemFree_bytes + node_memory_Buffers_bytes + node_memory_Cached_bytes) ) / sum(node_memory_MemTotal_bytes) * 100 > 85
        for: 30s
        labels:
          severity: warning
        annotations:
          summary: "Server memory is almost full"
          description: "Docker host memory usage is {{ humanize $value}}%. Reported by instance {{ $labels.instance }} of job {{ $labels.job }}."
      - alert: high_storage_load
        expr: (node_filesystem_size_bytes{fstype="aufs"} - node_filesystem_free_bytes{fstype="aufs"}) / node_filesystem_size_bytes{fstype="aufs"}  * 100 > 85
        for: 30s
        labels:
          severity: warning
        annotations:
          summary: "Server storage is almost full"
          description: "host storage usage is {{ humanize $value}}%. Reported by instance {{ $labels.instance }} of job {{ $labels.job }}."
```

Here is an example of how these should fit within the configmap: 

```yaml
apiVersion: v1
data:
  alerts: |
    groups:
    - name: host
      rules:
      - alert: high_cpu_load
        expr: node_load1 > 1.5
        for: 30s
        labels:
          severity: warning
        annotations:
          summary: "Server under high load"
          description: "Node is under high load, the avg load at 1m is {{ $value }}. Reported by instance {{ $labels.instance }} of job {{ $labels.job }}."
      - alert: high_memory_load
        expr: (sum(node_memory_MemTotal_bytes) - sum(node_memory_MemFree_bytes + node_memory_Buffers_bytes + node_memory_Cached_bytes) ) / sum(node_memory_MemTotal_bytes) * 100 > 85
        for: 30s
        labels:
          severity: warning
        annotations:
          summary: "Server memory is almost full"
          description: "Docker host memory usage is {{ humanize $value}}%. Reported by instance {{ $labels.instance }} of job {{ $labels.job }}."
      - alert: high_storage_load
        expr: (node_filesystem_size_bytes{fstype="aufs"} - node_filesystem_free_bytes{fstype="aufs"}) / node_filesystem_size_bytes{fstype="aufs"}  * 100 > 85
        for: 30s
        labels:
          severity: warning
        annotations:
          summary: "Server storage is almost full"
          description: "host storage usage is {{ humanize $value}}%. Reported by instance {{ $labels.instance }} of job {{ $labels.job }}."
  prometheus.yml: |
```