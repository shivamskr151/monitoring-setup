# MediaMTX Monitoring Setup

This setup provides comprehensive monitoring for MediaMTX streaming server using Prometheus and Grafana.

## Services Included

- **MediaMTX**: RTSP/RTMP/HLS/WebRTC streaming server
- **Prometheus**: Metrics collection and storage
- **Grafana**: Metrics visualization and dashboards
- **Node Exporter**: System metrics collection
- **cAdvisor**: Container metrics collection

## Quick Start

1. **Start all services:**
   ```bash
   cd monitoring-setup
   docker-compose up -d
   ```

2. **Access the services:**
   - Grafana: http://localhost:3000 (admin/admin)
   - Prometheus: http://localhost:9090
   - MediaMTX API: http://localhost:8888
   - MediaMTX Metrics: http://localhost:9998/metrics
   - cAdvisor: http://localhost:8080

## Grafana Dashboard Setup

### 1. Add Prometheus Data Source

1. Open Grafana at http://localhost:3000
2. Login with admin/admin
3. Go to Configuration → Data Sources
4. Click "Add data source"
5. Select "Prometheus"
6. Set URL to: `http://prometheus:9090`
7. Click "Save & Test"

### 2. Import MediaMTX Dashboard

1. Go to Dashboards → Import
2. Click "Upload JSON file"
3. Select the `grafana-dashboard.json` file
4. Click "Load"
5. Select Prometheus as data source
6. Click "Import"

## Dashboard Features

The MediaMTX dashboard includes:

- **Active MediaMTX Paths**: Shows all configured streaming paths
- **Connection Count by Protocol**: RTSP, RTMP, HLS, WebRTC connections
- **Bandwidth Usage**: Bytes received/sent per second
- **Protocol-specific Details**: Individual panels for each protocol
- **Real-time Monitoring**: 5-second refresh for MediaMTX metrics

## MediaMTX Configuration

The MediaMTX server is configured to:

- Stream from your IP camera: `rtsp://admin:Tatva%40321@183.82.113.87:554/Streaming/Channels/301`
- Expose metrics on port 9998
- Support all protocols (RTSP, RTMP, HLS, WebRTC)
- Enable CORS for HLS streaming

## Monitoring Endpoints

- **MediaMTX Metrics**: http://localhost:9998/metrics
- **Prometheus Targets**: http://localhost:9090/targets
- **System Metrics**: Available through node-exporter
- **Container Metrics**: Available through cAdvisor

## Troubleshooting

### Check if services are running:
```bash
docker-compose ps
```

### View logs:
```bash
docker-compose logs mediamtx
docker-compose logs prometheus
docker-compose logs grafana
```

### Verify MediaMTX metrics:
```bash
curl http://localhost:9998/metrics
```

### Check Prometheus targets:
Visit http://localhost:9090/targets to ensure all targets are UP

## Customization

- Edit `mediamtx.yml` to modify MediaMTX configuration
- Edit `prometheus.yml` to adjust scrape intervals
- Modify `grafana-dashboard.json` to customize the dashboard
- Add more camera sources in the `paths` section of `mediamtx.yml`

## Ports Used

- 3000: Grafana
- 9090: Prometheus
- 8888: MediaMTX HLS/API
- 8889: MediaMTX WebRTC
- 8554: MediaMTX RTSP
- 1935: MediaMTX RTMP
- 9998: MediaMTX Metrics
- 9100: Node Exporter
- 8080: cAdvisor
