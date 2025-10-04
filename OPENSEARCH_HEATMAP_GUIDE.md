# OpenSearch Heat Map Configuration Guide

## 🔥 Heat Map Series Limit Error

**Error**: "There are too many series defined (59). The configured maximum is 50."

This happens when your Y-axis aggregation (like `user_id.keyword`) has more than 50 unique values.

## 🛠️ Solutions

### **Solution 1: Limit the Number of Series**

#### **In OpenSearch Dashboards:**
1. Edit your heat map visualization
2. In the **Y-Axis** configuration:
   - Set **Size** to `20` or `30` (instead of default 10)
   - Add **Order By**: `_count` (descending) to show most active users first
   - This will show only top 20-30 users instead of all 59+

#### **Configuration Example:**
```
Y-Axis Buckets:
- Aggregation: Terms
- Field: user_id.keyword
- Size: 25 (instead of default 10)
- Order By: _count
- Order: Descending
```

### **Solution 2: Use Time-based Grouping**

Instead of individual users, group by time ranges:

#### **Better Heat Map Configuration:**
```
X-Axis: Date Histogram
- Field: timestamp
- Interval: 1 hour (or 30 minutes)

Y-Axis: Terms
- Field: event_type.keyword
- Size: 10

Values: Count
```

### **Solution 3: Create User Activity Ranges**

Group users by activity level instead of individual users:

#### **Using Scripted Fields (Advanced):**
1. Go to **Stack Management** → **Index Patterns**
2. Select your `flink-events-*` pattern
3. Click **Scripted Fields** → **Add Scripted Field**
4. Create a field that categorizes users:

```javascript
// Script to categorize users by activity level
def userId = doc['user_id.keyword'].value;
def userNum = Integer.parseInt(userId.substring(5)); // Extract number from "user_XX"

if (userNum <= 20) {
    return "High Activity Users (1-20)";
} else if (userNum <= 50) {
    return "Medium Activity Users (21-50)";
} else {
    return "Low Activity Users (51+)";
}
```

### **Solution 4: Increase the Series Limit**

#### **Temporary Fix (Not Recommended):**
You can increase the limit in OpenSearch Dashboards advanced settings:

1. Go to **Stack Management** → **Advanced Settings**
2. Search for `visualization:maxBuckets`
3. Increase from `50` to `100` (or desired limit)

**Warning**: This can impact performance with large datasets.

## 📊 Recommended Heat Map Configurations

### **1. Event Types vs Time (Most Common)**
```
X-Axis: Date Histogram
- Field: timestamp
- Interval: 15 minutes

Y-Axis: Terms
- Field: event_type.keyword
- Size: 6 (all event types)

Values: Count
```

### **2. Processing Performance Heat Map**
```
X-Axis: Date Histogram
- Field: timestamp
- Interval: 1 hour

Y-Axis: Terms
- Field: event_type.keyword
- Size: 6

Values: Average of processing_time_ms
```

### **3. Top Users Activity (Limited)**
```
X-Axis: Date Histogram
- Field: timestamp
- Interval: 30 minutes

Y-Axis: Terms
- Field: user_id.keyword
- Size: 15 (top 15 users only)
- Order By: _count
- Order: Descending

Values: Count
```

## 🎯 API Endpoints for Custom Heat Map Data

I've created API endpoints that pre-aggregate data to avoid the series limit:

### **New Endpoints Available:**

1. **`/api/visualization/heatmap-data`**
   - Pre-aggregated data with configurable series limit
   - Parameters: `timeInterval` (default: 15m), `maxSeries` (default: 15)
   - Example: `/api/visualization/heatmap-data?timeInterval=30m&maxSeries=20`

2. **`/api/visualization/user-activity-tiers`**
   - Groups users by activity levels to reduce series count
   - Returns user activity distribution for creating tiers

## 🔧 Quick Fix for Your Current Heat Map

### **Option A: Reduce Series Count (Recommended)**

1. **Edit your heat map visualization**
2. **In Y-Axis configuration:**
   ```
   Aggregation: Terms
   Field: user_id.keyword
   Size: 20 (instead of default/auto)
   Order By: _count
   Order: Descending
   ```

### **Option B: Change Heat Map Structure**

Instead of `Time vs Users`, use `Time vs Event Types`:

```
X-Axis: Date Histogram
- Field: timestamp
- Interval: 15 minutes

Y-Axis: Terms
- Field: event_type.keyword
- Size: 6 (you have 6 event types)

Values: Count
```

### **Option C: Use Event Types vs Processing Performance**

```
X-Axis: Terms
- Field: event_type.keyword
- Size: 6

Y-Axis: Histogram
- Field: processing_time_ms
- Interval: 10

Values: Count
```

## 📊 Working Heat Map Examples

### **1. Activity Pattern Heat Map**
```bash
# Test the API endpoint
curl "http://localhost:8080/api/visualization/heatmap-data?timeInterval=15m&maxSeries=15"
```

### **2. Event Distribution Heat Map**
```
X-Axis: Date Histogram (timestamp, 30m intervals)
Y-Axis: Terms (event_type.keyword, size: 6)
Values: Count
```

### **3. Performance Heat Map**
```
X-Axis: Terms (event_type.keyword)
Y-Axis: Range (processing_time_ms, ranges: 0-20, 20-40, 40-60, 60+)
Values: Count
```

## 🎯 Best Practices

1. **Keep Y-axis series under 25** for good performance
2. **Use `Order By: _count` and `Order: Descending`** to show most relevant data
3. **Consider time-based grouping** instead of individual entities
4. **Test with API endpoints first** before creating visualizations
5. **Use filters** to focus on specific time ranges or user segments

## 🚀 Start Your Application and Test

```bash
# Start the Spring Boot app
JAVA_HOME=/Users/ashu17188/Library/Java/JavaVirtualMachines/corretto-21.0.5/Contents/Home ./gradlew bootRun --no-daemon

# Test the new heat map endpoint
curl "http://localhost:8080/api/visualization/heatmap-data"

# Access your custom dashboard
open http://localhost:8080/dashboard.html
```
