# 📊 Analytics API Documentation
## Admin User Guide

> **Version:** v1.0 | **Last Updated:** November 20, 2025 | **Role:** Admin User

---

## 📋 Table of Contents

1. [Overview](#-overview)
2. [Authentication](#-authentication)
3. [Quick Start](#-quick-start)
4. [Endpoints](#-endpoints)
   - [Health Check](#1--health-check)
   - [Dashboard Analytics](#2--dashboard-analytics)
   - [Point Analytics](#3--point-analytics)
   - [User Activity Analytics](#4--user-activity-analytics)
   - [User Engagement Metrics](#5--user-engagement-metrics)
   - [System Health Metrics](#6--system-health-metrics)
   - [Dashboard User Activity](#7--dashboard-user-activity)
5. [Common Use Cases](#-common-use-cases)
6. [Best Practices](#-best-practices)
7. [Error Handling](#-error-responses)
8. [Rate Limiting](#-rate-limiting)
9. [Support](#-support)

---

## 🎯 Overview

This documentation covers the **Analytics API** endpoints available to **Admin Users**. As an admin, you have access to:

| Feature | Description |
|---------|-------------|
| 👥 **User Analytics** | Monitor users you've created |
| 💰 **Point Distribution** | Track point allocation and usage |
| 📈 **Activity Trends** | View user engagement patterns |
| 🏥 **System Health** | Monitor API performance |
| 📊 **Dashboard Data** | Visualization-ready metrics |

**Scope:** Admin users can view analytics for all users they have created, but not system-wide data (Super User only).

---

## 🔐 Authentication

```http
Authorization: Bearer <your_jwt_token>
```

**Token Requirements:**

- Valid JWT token from login
- Admin or Super User role
- Token not expired or blacklisted

---

## 🚀 Quick Start

### Step 1: Get Your Dashboard Overview

```bash
curl -X GET "https://api.example.com/v1.0/analytics/dashboard" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Step 2: Check Point Distribution

```bash
curl -X GET "https://api.example.com/v1.0/analytics/user_points" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Step 3: Monitor User Activity

```bash
curl -X GET "https://api.example.com/v1.0/analytics/user_activity?start_date=2024-01-01&end_date=2024-01-31" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

## 📡 Endpoints

### 1. Health Check

**Endpoint:** `GET /test/health`

**Description:** Tests the analytics system and shows IP information for debugging.

**Who can use:** All authenticated users

**Request:**

```http
GET /v1.0/analytics/test/health
Authorization: Bearer <token>
```

**Response:**

```json
{
  "message": "Analytics router is working",
  "status": "ok",
  "ip_info": {
    "from_middleware": "192.168.1.100",
    "from_client": "127.0.0.1",
    "headers": {
      "X-Forwarded-For": "192.168.1.100",
      "X-Real-IP": null,
      "X-Client-IP": null,
      "CF-Connecting-IP": null
    }
  }
}
```

**Use Cases:**

- System health monitoring
- IP middleware testing
- Router connectivity check

---

### 2. Dashboard Analytics

**Endpoint:** `GET /dashboard`

**Description:** Get comprehensive dashboard analytics including user statistics, creation trends, and point distribution.

**Who can use:** Admin User (see analytics for their created users)

**Request:**

```http
GET /v1.0/analytics/dashboard
Authorization: Bearer <token>
```

**Response:**

```json
{
  "statistics": {
    "total_users": 150,
    "active_users": 95,
    "super_users": 0,
    "admin_users": 5,
    "general_users": 145
  },
  "user_creation_trend": [
    {
      "date": "2024-01-01",
      "count": 5
    },
    {
      "date": "2024-01-02",
      "count": 8
    }
  ],
  "point_distribution": [
    {
      "role": "GENERAL_USER",
      "total_points": 450000,
      "user_count": 145,
      "average_points": 3103.45
    },
    {
      "role": "ADMIN_USER",
      "total_points": 50000,
      "user_count": 5,
      "average_points": 10000.0
    }
  ],
  "activity_summary": {
    "active_users_last_7_days": 45,
    "total_transactions_last_30_days": 1250
  },
  "generated_at": "2024-01-15T10:30:00.000000"
}
```

**Use Cases:**

- Monitor user growth over time
- Track point allocation across user roles
- Identify active vs inactive users
- Dashboard overview display

---

### 3. Point Analytics

**Endpoint:** `GET /user_points`

**Description:** Get detailed point usage analytics including allocation statistics, top users by points, and usage trends.

**Who can use:** Admin User (see point analytics for their created users)

**Request:**

```http
GET /v1.0/analytics/user_points
Authorization: Bearer <token>
```

**Response:**

```json
{
  "allocation_statistics": [
    {
      "allocation_type": "allocation",
      "total_points": 50000,
      "transaction_count": 25,
      "average_per_transaction": 2000.0
    },
    {
      "allocation_type": "deduction",
      "total_points": 15000,
      "transaction_count": 150,
      "average_per_transaction": 100.0
    }
  ],
  "top_users": [
    {
      "username": "power_user",
      "email": "power@example.com",
      "current_points": 8500,
      "total_points": 12000
    },
    {
      "username": "active_user",
      "email": "active@example.com",
      "current_points": 7200,
      "total_points": 10000
    }
  ],
  "usage_trend": [
    {
      "date": "2024-01-01",
      "points_used": 450
    },
    {
      "date": "2024-01-02",
      "points_used": 520
    }
  ],
  "generated_at": "2024-01-15T10:30:00.000000"
}
```

**Use Cases:**

- Monitor point allocation patterns
- Identify top point consumers
- Track daily point usage trends
- Optimize point distribution strategy

---

### 4. User Activity Analytics

**Endpoint:** `GET /user_activity`

**Description:** Get detailed user activity analytics for a specific date range, including API usage, favorite endpoints, and activity patterns.

**Who can use:** Admin User (see activity for their created users)

**Parameters:**

- `start_date` (required) - Start date in YYYY-MM-DD format
- `end_date` (required) - End date in YYYY-MM-DD format
- `user_role` (optional) - Filter by role: GENERAL_USER, ADMIN_USER, SUPER_USER

**Request:**

```http
GET /v1.0/analytics/user_activity?start_date=2024-01-01&end_date=2024-01-31&user_role=GENERAL_USER
Authorization: Bearer <token>
```

**Response:**

```json
{
  "summary": {
    "total_active_users": 45,
    "new_users_this_period": 12,
    "total_api_requests": 1250,
    "average_requests_per_user": 27.78
  },
  "user_activity": [
    {
      "user_id": "user_abc123",
      "username": "john_doe",
      "email": "john@example.com",
      "role": "GENERAL_USER",
      "last_login": "2024-01-30T15:45:00.000000Z",
      "total_requests": 45,
      "points_used": 450,
      "active_days": 12,
      "favorite_endpoints": [
        "/v1.0/hotel/details",
        "/v1.0/content/get-all-basic-hotel-info"
      ]
    }
  ],
  "activity_trends": {
    "daily_active_users": [
      {
        "date": "2024-01-01",
        "count": 15
      },
      {
        "date": "2024-01-02",
        "count": 18
      }
    ],
    "peak_usage_hours": [
      {
        "hour": 9,
        "requests": 100
      },
      {
        "hour": 10,
        "requests": 150
      },
      {
        "hour": 14,
        "requests": 188
      }
    ]
  }
}
```

**Use Cases:**

- Analyze user behavior patterns
- Identify most popular API endpoints
- Track user engagement over time
- Optimize API performance based on usage patterns
- Generate activity reports for specific periods

---

### 5. User Engagement Metrics

**Endpoint:** `GET /user_engagement`

**Description:** Get user engagement metrics including DAU/WAU/MAU, feature adoption rates, and user segmentation.

**Who can use:** Admin User (see engagement metrics for their created users)

**Request:**

```http
GET /v1.0/analytics/user_engagement
Authorization: Bearer <token>
```

**Response:**

```json
{
  "engagement_metrics": {
    "daily_active_users": 25,
    "weekly_active_users": 85,
    "monthly_active_users": 120,
    "user_retention_rate": 67.5,
    "average_session_duration": "00:28:45"
  },
  "feature_adoption": [
    {
      "feature": "hotel_search",
      "usage_count": 850,
      "unique_users": 75,
      "adoption_rate": 62.5
    },
    {
      "feature": "booking_management",
      "usage_count": 485,
      "unique_users": 45,
      "adoption_rate": 37.5
    }
  ],
  "user_segments": [
    {
      "segment": "power_users",
      "count": 15,
      "avg_requests_per_day": 25,
      "points_consumption": "high"
    },
    {
      "segment": "casual_users",
      "count": 105,
      "avg_requests_per_day": 3,
      "points_consumption": "low"
    }
  ]
}
```

**Metrics Explained:**

- **DAU (Daily Active Users):** Users active in the last 24 hours
- **WAU (Weekly Active Users):** Users active in the last 7 days
- **MAU (Monthly Active Users):** Users active in the last 30 days
- **User Retention Rate:** Percentage of users active this month who were also active last month
- **Power Users:** Users with 15+ transactions per month
- **Casual Users:** Users with less than 15 transactions per month

**Use Cases:**

- Monitor user engagement trends
- Identify feature adoption rates
- Segment users for targeted campaigns
- Measure retention and churn
- Optimize feature development priorities

---

### 6. System Health Metrics

**Endpoint:** `GET /system_health`

**Description:** Get comprehensive system health and performance metrics including API endpoint statistics, database health, and resource usage.

**Who can use:** Admin User

**Request:**

```http
GET /v1.0/analytics/system_health
Authorization: Bearer <token>
```

**Response:**

```json
{
  "system_status": "healthy",
  "uptime": "99.97%",
  "last_updated": "2024-01-15T10:30:00.000000Z",
  "performance_metrics": {
    "avg_response_time": 245,
    "requests_per_second": 125,
    "error_rate": 0.02,
    "cpu_usage": 45.5,
    "memory_usage": 67.2,
    "disk_usage": 38.5
  },
  "api_endpoints": [
    {
      "endpoint": "/v1.0/hotels/search",
      "avg_response_time": 185,
      "success_rate": 99.8,
      "requests_count": 850,
      "error_count": 2
    },
    {
      "endpoint": "/v1.0/user/points/give",
      "avg_response_time": 95,
      "success_rate": 100.0,
      "requests_count": 125,
      "error_count": 0
    }
  ],
  "database_metrics": {
    "connection_pool_usage": 75,
    "query_avg_time": 45,
    "slow_queries_count": 12,
    "active_connections": 150
  }
}
```

**System Status Values:**

- **healthy:** Recent activity, all systems working normally
- **degraded:** Limited activity or minor performance issues
- **critical:** System failures or severe problems

**Use Cases:**

- Monitor system performance in real-time
- Identify performance bottlenecks
- Track API endpoint health
- Monitor database performance
- Proactive issue detection

---

## Dashboard Endpoints

### 7. Dashboard User Activity

**Endpoint:** `GET /v1.0/dashboard/user_activity`

**Description:** Get user activity analytics optimized for dashboard display with daily trends and top users.

**Who can use:** Admin User (see activity for their created users)

**Parameters:**

- `days` (optional) - Number of days to analyze (1-365, default: 30)

**Request:**

```http
GET /v1.0/dashboard/user_activity?days=7
Authorization: Bearer <token>
```

**Response:**

```json
{
  "period_days": 7,
  "daily_activity": [
    {
      "date": "2024-01-08",
      "activity_count": 45,
      "unique_users": 12
    },
    {
      "date": "2024-01-09",
      "activity_count": 52,
      "unique_users": 15
    }
  ],
  "most_active_users": [
    {
      "id": "user_abc123",
      "username": "power_user",
      "email": "power@example.com",
      "role": "GENERAL_USER",
      "activity_count": 85
    },
    {
      "id": "user_def456",
      "username": "active_user",
      "email": "active@example.com",
      "role": "GENERAL_USER",
      "activity_count": 67
    }
  ],
  "activity_by_type": {
    "hotel_created": 25,
    "hotel_updated": 120,
    "hotel_deleted": 1,
    "user_login": 450
  }
}
```

**Activity Types:**

- **hotel_created:** Point deductions ≥ 10 points (hotel creation operations)
- **hotel_updated:** Point deductions < 10 points (hotel update operations)
- **hotel_deleted:** Estimated at ~5% of creations
- **user_login:** User authentication activities

**Use Cases:**

- Display activity trends in dashboard charts
- Show top performing users
- Monitor daily engagement patterns
- Track hotel operation statistics

---

## Error Responses

All endpoints may return the following error responses:

### 403 Forbidden

```json
{
  "detail": "Only super_user or admin_user can access point analytics"
}
```

### 400 Bad Request

```json
{
  "detail": "Invalid date format. Use YYYY-MM-DD format."
}
```

### 500 Internal Server Error

```json
{
  "detail": "An error occurred while fetching dashboard analytics: <error_message>"
}
```

---

## Best Practices

1. **Date Range Selection:** For user activity analytics, use reasonable date ranges (7-90 days) for optimal performance
2. **Caching:** Dashboard data is suitable for caching (5-15 minutes) to reduce server load
3. **Pagination:** User activity endpoint limits results to 50 users for performance
4. **Monitoring:** Use system health endpoint regularly to detect issues early
5. **Trend Analysis:** Compare weekly/monthly metrics to identify growth patterns

---

## Rate Limiting

Analytics endpoints may be rate-limited to prevent abuse. Recommended polling intervals:

- Dashboard: Every 5-10 minutes
- System Health: Every 2-5 minutes
- User Activity: On-demand only
- Point Analytics: Every 10-15 minutes

---

## Support

For questions or issues with the Analytics API, contact your system administrator or refer to the main API documentation.

---

**Last Updated:** November 20, 2025
**API Version:** v1.0
