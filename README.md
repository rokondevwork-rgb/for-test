# Analytics API Documentation - Demo User

## Overview

This document provides documentation for the Analytics API endpoints available to **Demo Users**. Demo users have limited, read-only access to analytics endpoints for evaluation and testing purposes.

---

## What is a Demo User?

A Demo User is a special account type designed for:

- **Product Evaluation:** Testing the platform before committing
- **Training:** Learning how to use the API
- **Demonstrations:** Showing the platform to stakeholders
- **Limited Access:** Exploring features without full permissions

---

## Authentication

Demo users authenticate using JWT tokens like regular users:

```
Authorization: Bearer <your_demo_token>
```

**Note:** Demo tokens may have shorter expiration times (typically 24-48 hours) compared to regular user tokens.

---

## Base URL

```
/v1.0/analytics
```

---

## Available Endpoints

### 1. Health Check ✅

**Endpoint:** `GET /test/health`

**Description:** Tests the analytics system and shows IP information.

**Access Level:** Available to Demo Users

**Request:**

```http
GET /v1.0/analytics/test/health
Authorization: Bearer <demo_token>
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

- Verify the analytics service is running
- Test your demo account connectivity
- Check IP configuration

---

### 2. Dashboard Analytics (Read-Only) ✅

**Endpoint:** `GET /dashboard`

**Description:** View demo dashboard with sample analytics data.

**Access Level:** Available to Demo Users (read-only, sample data)

**Request:**

```http
GET /v1.0/analytics/dashboard
Authorization: Bearer <demo_token>
```

**Response:**

```json
{
  "statistics": {
    "total_users": 1,
    "active_users": 1,
    "super_users": 0,
    "admin_users": 0,
    "general_users": 1
  },
  "user_creation_trend": [
    {
      "date": "2024-01-15",
      "count": 1
    }
  ],
  "point_distribution": [
    {
      "role": "GENERAL_USER",
      "total_points": 1000,
      "user_count": 1,
      "average_points": 1000.0
    }
  ],
  "activity_summary": {
    "active_users_last_7_days": 1,
    "total_transactions_last_30_days": 5
  },
  "generated_at": "2024-01-15T10:30:00.000000"
}
```

**What You Can See:**

- Your demo account statistics
- Sample point allocation (typically 1000 demo points)
- Limited transaction history
- Basic activity summary

**Limitations:**

- Data is limited to your demo account only
- Point balance is restricted (usually 1000 points)
- Transaction history is limited
- No access to historical trends beyond 7 days

---

## Restricted Endpoints ❌

The following endpoints are **NOT available** to Demo Users:

### ❌ Point Analytics

**Endpoint:** `GET /user_points`
**Reason:** Requires Admin or Super User permissions

### ❌ User Activity Analytics

**Endpoint:** `GET /user_activity`
**Reason:** Requires Admin or Super User permissions

### ❌ User Engagement Metrics

**Endpoint:** `GET /user_engagement`
**Reason:** Requires Admin or Super User permissions

### ❌ System Health Metrics

**Endpoint:** `GET /system_health`
**Reason:** Requires Admin or Super User permissions

### ❌ Dashboard User Activity

**Endpoint:** `GET /v1.0/dashboard/user_activity`
**Reason:** Requires Admin or Super User permissions

---

## Demo Account Limitations

### Point Allocation

- **Demo Points:** 1000 points (non-renewable)
- **Usage:** Limited to testing and evaluation
- **Expiration:** Points expire with demo account
- **No Refills:** Demo accounts cannot receive additional points

### API Rate Limits

- **Requests per Hour:** 50 requests
- **Requests per Day:** 200 requests
- **Concurrent Requests:** 2 maximum

### Data Access

- **Own Data Only:** Can only view your demo account data
- **No Historical Data:** Limited to last 7 days
- **Sample Data:** Some responses may include sample/mock data
- **No Exports:** Cannot export analytics data

### Time Restrictions

- **Account Duration:** 7-30 days (varies by demo type)
- **Token Expiration:** 24-48 hours
- **Auto-Cleanup:** Demo data is automatically deleted after expiration

---

## Error Responses

### 403 Forbidden

When trying to access restricted endpoints:

```json
{
  "detail": "Only super_user or admin_user can access point analytics"
}
```

### 429 Too Many Requests

When exceeding rate limits:

```json
{
  "detail": "Rate limit exceeded. Please try again later."
}
```

### 401 Unauthorized

When demo token expires:

```json
{
  "detail": "Demo token has expired. Please contact sales for a new demo account."
}
```

---

## What Can Demo Users Do?

### ✅ Allowed Actions

- View your demo dashboard
- Check system health status
- Test API connectivity
- Explore basic analytics features
- Make limited API calls (within point budget)

### ❌ Not Allowed

- Access advanced analytics
- View other users' data
- Create or modify users
- Allocate points
- Export data
- Access system-wide metrics
- Perform bulk operations

---

## Demo Use Cases

### 1. Test the Dashboard

```http
GET /v1.0/analytics/dashboard
Authorization: Bearer <demo_token>
```

**Purpose:** See how the analytics dashboard works and what metrics are available.

### 2. Verify API Connection

```http
GET /v1.0/analytics/test/health
Authorization: Bearer <demo_token>
```

**Purpose:** Confirm your demo account can connect to the API successfully.

### 3. Check Your Demo Points

```http
GET /v1.0/analytics/dashboard
Authorization: Bearer <demo_token>
```

Look at the `point_distribution` section to see your remaining demo points:

```json
{
  "point_distribution": [
    {
      "role": "GENERAL_USER",
      "total_points": 1000,
      "user_count": 1,
      "average_points": 1000.0
    }
  ]
}
```

**Remaining Points:** 1000 (or less if you've used some)

---

## Tips for Demo Users

### 1. Plan Your Testing

With limited points and requests, plan what you want to test:

- Prioritize key features you need to evaluate
- Document your findings as you go
- Focus on use cases relevant to your needs

### 2. Monitor Your Usage

Keep track of:

- Remaining demo points
- API calls made
- Time left on demo account

### 3. Ask Questions Early

If you encounter limitations or need clarification:

- Contact the sales team
- Request a demo extension if needed
- Ask about upgrade options

### 4. Explore Documentation

Make the most of your demo by:

- Reading all available documentation
- Understanding the full feature set
- Identifying which features you'll need

### 5. Prepare for Upgrade

Before your demo expires:

- Document your requirements
- List features you need
- Prepare questions for the sales team
- Plan your implementation strategy

---

## Upgrading from Demo

### Why Upgrade?

**Full Access:**

- Unlimited API calls (based on your plan)
- Access to all analytics endpoints
- Historical data and trends
- Advanced reporting features

**More Points:**

- Renewable point allocations
- Custom point packages
- No daily/hourly limits

**Better Support:**

- Priority support
- Dedicated account manager
- Custom integrations
- SLA guarantees

### How to Upgrade

1. **Contact Sales:**

   - Email: sales@example.com
   - Phone: +1-XXX-XXX-XXXX
   - Website: www.example.com/contact

2. **Choose Your Plan:**

   - General User: Standard API access
   - Admin User: Team management + analytics
   - Enterprise: Custom solutions

3. **Migration:**
   - Your demo data can be migrated (if requested)
   - Seamless transition to production
   - Training and onboarding included

---

## Demo Account Best Practices

### DO:

✅ Test core features thoroughly
✅ Document your findings
✅ Ask questions when unclear
✅ Provide feedback on the demo experience
✅ Plan your upgrade path

### DON'T:

❌ Use demo for production workloads
❌ Share demo credentials
❌ Expect demo data to persist
❌ Rely on demo for critical operations
❌ Exceed rate limits repeatedly

---

## Frequently Asked Questions

### Q: How long does my demo account last?

**A:** Demo accounts typically last 7-30 days depending on your demo type. Check with your sales representative for specific details.

### Q: Can I get more demo points?

**A:** Demo points are fixed at 1000 and cannot be refilled. To get more points, you'll need to upgrade to a paid account.

### Q: What happens to my data after the demo expires?

**A:** Demo data is automatically deleted after account expiration. If you want to preserve your data, upgrade before expiration.

### Q: Can I extend my demo?

**A:** Demo extensions may be available. Contact your sales representative to discuss options.

### Q: How do I upgrade to a full account?

**A:** Contact the sales team via email or phone. They'll guide you through the upgrade process.

### Q: Can I test the Admin features?

**A:** Demo accounts have General User permissions only. To test Admin features, request an Admin demo from sales.

---

## Support

### For Demo-Related Questions:

- **Sales Team:** sales@example.com
- **Demo Support:** demo-support@example.com
- **Documentation:** docs.example.com

### For Technical Issues:

- Check the health endpoint first
- Review error messages carefully
- Contact demo support with specific error details

---

## Next Steps

1. **Explore the API:** Use your demo points to test key features
2. **Read Documentation:** Understand the full platform capabilities
3. **Identify Needs:** Determine which features are essential for you
4. **Contact Sales:** Discuss upgrade options and pricing
5. **Plan Migration:** Prepare for transition to production

---

**Last Updated:** November 20, 2025
**API Version:** v1.0
**User Role:** Demo User
**Demo Duration:** 7-30 days
**Demo Points:** 1000 (non-renewable)

---

## Ready to Upgrade?

Contact our sales team to unlock the full power of the Analytics API:

- **Email:** sales@example.com
- **Phone:** +1-XXX-XXX-XXXX
- **Website:** www.example.com/pricing

Thank you for trying our platform! 🚀
