# 🎯 Grafana Setup Guide for Flink Event Analytics

## 🚀 Quick Start

### Step 1: Access Grafana
1. Open your browser and go to: **http://localhost:3000**
2. Login with:
   - **Username**: `admin`
   - **Password**: `admin`
3. You'll be prompted to change the password (you can skip this for demo)

### Step 2: Add Prometheus Data Source
1. Click on **"Configuration"** (gear icon) → **"Data Sources"**
2. Click **"Add data source"**
3. Select **"Prometheus"**
4. Configure:
   - **Name**: `Prometheus`
   - **URL**: `http://prometheus:9090` (or `http://localhost:9090` if the first doesn't work)
   - **Access**: `Server (default)`
5. Click **"Save & Test"** - you should see "Data source is working"

### Step 3: Import the Dashboard

#### Option A: Manual Import (Recommended)
1. Click **"+"** → **"Import"**
2. Copy the JSON from `grafana-dashboard.json` file in your project
3. Paste it into the **"Import via panel json"** text area
4. Click **"Load"**
5. Select your Prometheus data source
6. Click **"Import"**

#### Option B: Create Dashboard Manually
1. Click **"+"** → **"Dashboard"**
2. Click **"Add new panel"**
3. Use the Prometheus queries listed below

## 📊 Key Metrics and Queries

### 1. **Total Events Counter**
```promql
flink_events_total
```

### 2. **Event Processing Rate**
```promql
rate(flink_events_total[1m])
```

### 3. **Events by Type**
```promql
flink_events_by_type_total
```

### 4. **Top Active Users**
```promql
topk(10, flink_events_by_user_total)
```

### 5. **Events Per Minute**
```promql
flink_events_per_minute
```

### 6. **Active Users**
```promql
flink_active_users
```

### 7. **Average Processing Time**
```promql
flink_avg_processing_time_ms
```

### 8. **Processing Time Distribution**
```promql
flink_event_processing_duration_seconds_mean
```

### 9. **Event Type Rate**
```promql
rate(flink_events_by_type_total[5m])
```

### 10. **User Activity Rate**
```promql
rate(flink_events_by_user_total[5m])
```

## 🎨 Dashboard Panel Types

### Stats Panels (Single Value)
- Total Events
- Events Per Minute
- Active Users
- Average Processing Time

### Time Series Graphs
- Event Processing Rate over time
- Events by Type trends
- Processing Time distribution
- System Performance metrics

### Pie Chart
- Event Type Distribution

### Bar Gauge
- Top Active Users

## 🎯 Visual Customization Tips

### Color Thresholds
- **Green**: Good performance (fast processing, high throughput)
- **Yellow**: Warning levels
- **Red**: Issues (slow processing, low throughput)

### Refresh Rates
- Set dashboard refresh to **5s** for real-time monitoring
- Use **"Last 30 minutes"** time range for live data

### Panel Titles
- Use descriptive titles like "Real-time Event Processing Rate"
- Include units in legends (events/sec, ms, users)

## 🔍 Advanced Queries for Analysis

### Performance Analysis
```promql
# Processing efficiency
flink_events_total / flink_event_processing_duration_seconds_sum

# Throughput trends
increase(flink_events_total[1h])

# User engagement patterns
avg_over_time(flink_active_users[1h])
```

### Event Pattern Analysis
```promql
# Event burst detection
increase(flink_events_total[1m]) > 2 * avg_over_time(increase(flink_events_total[1m])[10m:1m])

# Popular event types
topk(5, rate(flink_events_by_type_total[5m]))

# User behavior segmentation
flink_events_by_user_total > quantile(0.8, flink_events_by_user_total)
```

## 🚨 Alerting Setup

### Critical Alerts
1. **Low Throughput**: `flink_events_per_minute < 5`
2. **High Processing Time**: `flink_avg_processing_time_ms > 100`
3. **No Active Users**: `flink_active_users == 0`

### Steps to Create Alerts
1. Go to **"Alerting"** → **"Alert Rules"**
2. Click **"New Rule"**
3. Set up query and conditions
4. Configure notification channels

## 📈 Dashboard Optimization

### Performance Tips
- Use appropriate time ranges (don't query too much historical data)
- Set reasonable refresh intervals
- Use efficient Prometheus queries

### Layout Suggestions
- Place key metrics (total events, throughput) at the top
- Group related metrics together
- Use consistent color schemes

## 🎮 Live Demo Features

Your dashboard will show:
- **Real-time event processing** (updates every 5 seconds)
- **User activity patterns** across different event types
- **Performance metrics** including processing latencies
- **Interactive charts** you can zoom and explore

## 🔧 Troubleshooting

### Data Source Issues
- Verify Prometheus is accessible at `http://localhost:9090`
- Check that your app is exposing metrics at `http://localhost:8080/actuator/prometheus`

### No Data Showing
- Ensure time range includes recent data
- Verify metrics are being generated (check Prometheus targets)
- Check query syntax in panel settings

### Performance Issues
- Reduce query time ranges
- Increase refresh intervals
- Simplify complex queries

## 🎯 Next Steps

1. **Explore the data**: Click on different time ranges and metrics
2. **Create alerts**: Set up notifications for important thresholds
3. **Add more metrics**: Extend with business-specific KPIs
4. **Share dashboards**: Export and share with your team

Your Flink event analytics dashboard is now ready for real-time monitoring! 🚀
