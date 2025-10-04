# OpenSearch Data Visualization Guide

## 🎯 Access OpenSearch Dashboards

**URL**: http://localhost:5601

## 📋 Step-by-Step Visualization Setup

### Step 1: Create Index Pattern
1. Open **OpenSearch Dashboards** in your browser
2. Go to **Stack Management** → **Index Patterns**
3. Click **Create Index Pattern**
4. Enter pattern: `flink-events-*` (to match all your daily indices)
5. Select **timestamp** as the time field
6. Click **Create Index Pattern**

### Step 2: Explore Your Data
1. Go to **Discover** tab
2. Select your `flink-events-*` index pattern
3. You'll see all your Flink events with fields:
   - `event_id`
   - `timestamp`
   - `event_type`
   - `user_id`
   - `event_data`
   - `processing_time_ms`
   - `processed_at`
   - `flink_job_id`
   - `source`

### Step 3: Create Visualizations

#### 📈 **A. Event Types Distribution (Pie Chart)**
1. Go to **Visualize** → **Create Visualization**
2. Select **Pie Chart**
3. Choose your index pattern
4. **Buckets Configuration**:
   - **Split Slices**: Aggregation = Terms, Field = `event_type.keyword`
5. Click **Update** and **Save**

#### 📊 **B. Events Over Time (Line Chart)**
1. **Visualize** → **Line Chart**
2. **X-Axis**: Aggregation = Date Histogram, Field = `timestamp`
3. **Y-Axis**: Aggregation = Count
4. **Split Series**: Field = `event_type.keyword` (optional)

#### ⚡ **C. Processing Time Analysis (Bar Chart)**
1. **Visualize** → **Vertical Bar Chart**
2. **X-Axis**: Field = `event_type.keyword`
3. **Y-Axis**: Aggregation = Average, Field = `processing_time_ms`

#### 👥 **D. User Activity Heatmap**
1. **Visualize** → **Heat Map**
2. **X-Axis**: Date Histogram on `timestamp`
3. **Y-Axis**: Terms on `user_id.keyword`
4. **Values**: Count of events

#### 📋 **E. Data Table**
1. **Visualize** → **Data Table**
2. **Split Rows**: Terms on `event_type.keyword`
3. **Metrics**: Count, Average of `processing_time_ms`

### Step 4: Create Dashboard
1. Go to **Dashboard** → **Create Dashboard**
2. Click **Add** and select your visualizations
3. Arrange and resize as needed
4. **Save Dashboard** with a name like "Flink Events Analytics"

## 🎛️ Advanced Visualization Features

### Time-based Filters
- Use the **time picker** (top-right) to filter events by time range
- Options: Last 15 minutes, 1 hour, 24 hours, 7 days, etc.

### Dynamic Filtering
- Click on any chart element to filter other visualizations
- Add **filter bars** for specific conditions

### Custom Queries
Use **Lucene query syntax** in the search bar:
```
event_type:purchase AND processing_time_ms:>100
user_id:user_* AND timestamp:[now-1h TO now]
flink_job_id:"flink-job-1758874138320"
```

## 📊 Sample Visualizations You Can Create

1. **Real-time Event Monitor**: Line chart showing events per minute
2. **Performance Dashboard**: Processing time trends and averages
3. **User Behavior Analysis**: Top active users and their activity patterns
4. **Event Type Breakdown**: Distribution of different event types
5. **Processing Efficiency**: Correlation between event types and processing time
6. **System Health**: Monitor Flink job performance over time

## 🔧 Pro Tips

### For Better Performance:
- Use **time-based indices** (already implemented: `flink-events-YYYY.MM.DD`)
- Set appropriate **refresh intervals** for real-time dashboards
- Use **date math** in queries: `now-1h`, `now-1d/d`

### For Better Analysis:
- Create **saved searches** for common queries
- Use **field formatters** to display processing times in human-readable format
- Set up **alerts** for anomalies (high processing times, errors)

### Example Queries:
```bash
# Events in last hour with high processing time
timestamp:[now-1h TO now] AND processing_time_ms:>50

# All purchase events
event_type:purchase

# Events from specific user
user_id:user_42

# Events processed slowly
processing_time_ms:[50 TO *]
```

## 🚀 Next Steps

1. **Set up automated dashboards** that refresh every 30 seconds
2. **Create alerts** for processing time anomalies
3. **Export visualizations** for reporting
4. **Share dashboards** with your team
5. **Create custom plugins** for specific business metrics

This gives you powerful real-time analytics for your Flink streaming data!
