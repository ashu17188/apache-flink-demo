# Analyzing Generated Events in Prometheus

This guide shows how to analyze real-time Flink events using Prometheus and Grafana.

## 🚀 Quick Start

### 1. Start All Services
```bash
# Start OpenSearch, Prometheus, and Grafana
docker-compose up -d

# Start the Flink application
JAVA_HOME=/path/to/java21 ./gradlew bootRun
```

### 2. Access Points
- **Flink Application**: http://localhost:8080
- **Prometheus**: http://localhost:9090
- **Grafana**: http://localhost:3000 (admin/admin)
- **OpenSearch Dashboards**: http://localhost:5601

## 📊 Prometheus Metrics Available

### Event Processing Metrics

#### **1. Total Events Processed**
```promql
# Total events across all types
flink_events_total

# Rate of events per second
rate(flink_events_total[1m])

# Events in the last 5 minutes
increase(flink_events_total[5m])
```

#### **2. Events by Type**
```promql
# Events by event type
flink_events_by_type_total

# Top event types
topk(5, flink_events_by_type_total)

# Event type distribution (percentage)
(flink_events_by_type_total / ignoring(event_type) group_left sum(flink_events_by_type_total)) * 100
```

#### **3. Events by User**
```promql
# Events by user
flink_events_by_user_total

# Most active users
topk(10, flink_events_by_user_total)

# User activity rate
rate(flink_events_by_user_total[5m])
```

### Performance Metrics

#### **4. Processing Times**
```promql
# Average processing time
flink_event_processing_duration_seconds_mean

# 95th percentile processing time
flink_event_processing_duration_seconds{quantile="0.95"}

# Processing time histogram
histogram_quantile(0.99, rate(flink_event_processing_duration_seconds_bucket[5m]))
```

#### **5. Window Processing**
```promql
# Window processing duration
flink_window_processing_duration_seconds_mean

# Window efficiency (ms per event)
flink_window_efficiency_ms_per_event
```

### Real-time Analytics

#### **6. Active Users**
```promql
# Current active users (last 5 minutes)
flink_active_users

# Active users trend
flink_active_users[30m:1m]
```

#### **7. Throughput**
```promql
# Events per minute
flink_events_per_minute

# Throughput trend
flink_events_per_minute[1h:5m]
```

#### **8. Error Rates**
```promql
# Processing errors by type
flink_processing_errors_total

# Error rate percentage
(rate(flink_processing_errors_total[5m]) / rate(flink_events_total[5m])) * 100
```

## 📈 Useful Prometheus Queries

### Event Analysis Queries

```promql
# 1. Event velocity - events per second by type
sum(rate(flink_events_by_type_total[1m])) by (event_type)

# 2. User engagement - events per user in last hour
topk(20, increase(flink_events_by_user_total[1h]))

# 3. Peak processing times
max_over_time(flink_event_processing_duration_seconds_mean[1h])

# 4. Event type trends over time
rate(flink_events_by_type_total[5m])

# 5. Processing efficiency
sum(rate(flink_events_total[1m])) / sum(rate(flink_event_processing_duration_seconds_sum[1m]))

# 6. System load correlation
flink_events_per_minute and process_cpu_usage

# 7. Error spike detection
increase(flink_processing_errors_total[1m]) > 0

# 8. User activity patterns
sum(rate(flink_events_by_user_total[5m])) by (user_id)

# 9. Processing latency percentiles
histogram_quantile(0.50, rate(flink_event_processing_duration_seconds_bucket[5m]))
histogram_quantile(0.90, rate(flink_event_processing_duration_seconds_bucket[5m]))
histogram_quantile(0.99, rate(flink_event_processing_duration_seconds_bucket[5m]))

# 10. Throughput vs. latency correlation
flink_events_per_minute and flink_avg_processing_time_ms
```

## 🎯 Key Performance Indicators (KPIs)

### 1. **Event Processing Rate**
- **Metric**: `rate(flink_events_total[1m])`
- **Target**: > 10 events/second
- **Alert**: < 5 events/second

### 2. **Processing Latency**
- **Metric**: `flink_event_processing_duration_seconds{quantile="0.95"}`
- **Target**: < 100ms
- **Alert**: > 500ms

### 3. **Error Rate**
- **Metric**: `rate(flink_processing_errors_total[5m]) / rate(flink_events_total[5m])`
- **Target**: < 1%
- **Alert**: > 5%

### 4. **Active Users**
- **Metric**: `flink_active_users`
- **Target**: > 50 users
- **Alert**: < 10 users

## 🔍 Real-time Monitoring Dashboards

### Grafana Dashboard Panels

1. **Events Overview**
   - Total events counter
   - Events per minute gauge
   - Event types pie chart

2. **Performance Metrics**
   - Processing time histogram
   - Latency percentiles graph
   - Throughput vs. latency scatter plot

3. **User Analytics**
   - Active users gauge
   - Top users table
   - User activity heatmap

4. **Error Monitoring**
   - Error rate percentage
   - Error types breakdown
   - Error trends over time

## 🚨 Alerting Rules

### Critical Alerts
```yaml
groups:
  - name: flink_events
    rules:
      - alert: HighErrorRate
        expr: rate(flink_processing_errors_total[5m]) / rate(flink_events_total[5m]) > 0.05
        for: 2m

      - alert: HighProcessingLatency
        expr: flink_event_processing_duration_seconds{quantile="0.95"} > 0.5
        for: 1m

      - alert: LowThroughput
        expr: rate(flink_events_total[1m]) < 5
        for: 3m

      - alert: NoActiveUsers
        expr: flink_active_users == 0
        for: 5m
```

## 🔧 Custom Metrics Endpoints

### Application Endpoints
- **Metrics Summary**: `GET /api/flink/event-metrics`
- **Job Status**: `GET /api/flink/status`
- **Health Check**: `GET /api/flink/health`
- **Prometheus Metrics**: `GET /actuator/prometheus`

### Example API Response
```json
{
  "metrics_summary": "EventMetrics[total=1247, activeUsers=23, eventsPerMin=87, avgProcessingMs=42]",
  "prometheus_endpoint": "/actuator/prometheus",
  "timestamp": "2025-09-26T10:30:45.123Z"
}
```

## 📊 Advanced Analysis Techniques

### 1. **Event Pattern Analysis**
```promql
# Detect event bursts
increase(flink_events_total[1m]) > 2 * avg_over_time(increase(flink_events_total[1m])[10m:1m])
```

### 2. **User Behavior Segmentation**
```promql
# High-activity users
flink_events_by_user_total > quantile(0.8, flink_events_by_user_total)
```

### 3. **Performance Regression Detection**
```promql
# Processing time degradation
flink_event_processing_duration_seconds_mean > 1.2 * avg_over_time(flink_event_processing_duration_seconds_mean[1h])
```

### 4. **Capacity Planning**
```promql
# Predict resource needs
predict_linear(flink_events_per_minute[1h], 3600)
```

## 🎮 Getting Started with Analysis

1. **Start the services**: `docker-compose up -d`
2. **Run the application**: `./gradlew bootRun`
3. **Open Prometheus**: http://localhost:9090
4. **Try the sample queries** listed above
5. **Create Grafana dashboards**: http://localhost:3000
6. **Monitor real-time metrics** and set up alerts

The system will start generating synthetic events immediately, providing rich data for analysis!
