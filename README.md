# AppsFlyer to Segment Event Forwarder

AWS Lambda function that receives AppsFlyer webhook events and forwards them to Segment with proper transformation and mapping.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [API Gateway Setup](#APIGatewaySetup)
- [Testing](#testing)
- [Monitoring & Debugging](#monitoring--debugging)
- [Data Mapping](#data-mapping)
- [Troubleshooting](#troubleshooting)

## Overview

This Lambda function acts as a bridge between AppsFlyer and Segment, transforming AppsFlyer webhook payloads into Segment-compatible events. It handles:

- Event tracking (track calls)
- User identification (identify calls)
- Custom data flattening and mapping
- Context enrichment (device, campaign, location, etc.)

## Features

- ✅ Automatic flattening of nested AppsFlyer event data
- ✅ Smart user identification (userId from user_id or email)
- ✅ Anonymous ID handling with fallback generation
- ✅ Comprehensive context building (device, campaign, OS, location)
- ✅ Trait and property separation based on Segment best practices
- ✅ Address field normalization
- ✅ Parallel Segment API calls for better performance
- ✅ Error handling and retry logic
- ✅ Input validation and sanitization

## Prerequisites

Before you begin, ensure you have:

- **Node.js** (v18.x or higher)
- **npm** or **yarn**
- **AWS Account** with appropriate permissions
- **AWS CLI** configured (`aws configure`)
- **Segment Write Key** (from your Segment source)
- **AppsFlyer Account** with webhook access

## Project Structure

```
appsflyer-segment-lambda/
├── src/
│   └── index.mjs              # Main Lambda handler
├── tests/
│   ├── unit/
│   │   └── handler.test.mjs   # Unit tests
│   └── fixtures/
│       └── sample-events.json # Sample AppsFlyer events
├── .env.example               # Environment variables template
├── .gitignore                 # Git ignore file
├── package.json               # Node.js dependencies
├── README.md                  # This file
└── deploy.sh                  # Deployment script (optional)
```

## Installation

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd appsflyer-segment-lambda
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Create Environment File

```bash
cp .env.example .env
```

Edit `.env` and add your Segment Write Key:

```env
SEGMENT_WRITE_KEY=your_segment_write_key_here
```

## Configuration

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `SEGMENT_WRITE_KEY` | Your Segment source write key | Yes |

### Segment Client Configuration

The function initializes Segment with optimized settings:

```javascript
{
  writeKey: process.env.SEGMENT_WRITE_KEY,
  maxRetries: 1,
  retryDelayOptions: {
    base: 100,
    multiplier: 1.5,
    max: 1000
  },
  flushAt: 1,
  flushInterval: 100,
  httpTimeout: 5000
}
```

### Testing with cURL

```bash
curl -X POST http://localhost:3000/webhook \
  -H "Content-Type: application/json" \
  -d '{
    "event_name": "af_purchase",
    "appsflyer_id": "1234567890",
    "user_id": "user123",
    "event_time": "2025-10-07 10:30:00.123",
    "email": "user@example.com",
    "event_value": {
      "af_revenue": "99.99",
      "af_currency": "USD"
    }
  }'
```

## APIGatewaySetup
To connect AppsFlyer → Lambda:

Go to API Gateway → Create API → HTTP API

Add POST route /event

Integrate with your Lambda function

Copy the invoke URL and paste into AppsFlyer as webhook endpoint

Example endpoint:

https://<api-id>.execute-api.ap-south-1.amazonaws.com/event

## Testing

### Unit Tests

Create test file `tests/unit/handler.test.mjs`:

```bash
npm test
```

### Integration Tests

Test with real AppsFlyer webhook data:

```bash
node tests/integration/test-webhook.mjs
```

## Deployment

### Method 1: AWS Console

1. **Create Lambda Function**
   - Go to AWS Lambda Console
   - Click "Create function"
   - Choose "Author from scratch"
   - Function name: `appsflyer-segment-forwarder`
   - Runtime: Node.js 18.x
   - Architecture: x86_64

2. **Upload Code**
   ```bash
   # Package the code
   npm install --production
   zip -r function.zip . -x "*.git*" "tests/*" ".env"
   ```
   - Upload `function.zip` via Console

3. **Configure Environment Variables**
   - Add `SEGMENT_WRITE_KEY` in Configuration → Environment variables

4. **Set Handler**
   - Handler: `src/index.handler`

5. **Configure Timeout & Memory**
   - Timeout: 30 seconds
   - Memory: 512 MB

6. **Create Function URL** (for webhook)
   - Configuration → Function URL → Create function URL
   - Auth type: NONE (AppsFlyer will use this)

### Method 2: AWS CLI

```bash
# Create deployment package
npm install --production
zip -r function.zip . -x "*.git*" "tests/*" ".env"

# Create IAM role (if not exists)
aws iam create-role \
  --role-name lambda-appsflyer-segment-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "lambda.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Attach basic execution policy
aws iam attach-role-policy \
  --role-name lambda-appsflyer-segment-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

# Create Lambda function
aws lambda create-function \
  --function-name appsflyer-segment-forwarder \
  --runtime nodejs18.x \
  --role arn:aws:iam::YOUR_ACCOUNT_ID:role/lambda-appsflyer-segment-role \
  --handler src/index.handler \
  --zip-file fileb://function.zip \
  --timeout 30 \
  --memory-size 512 \
  --environment Variables={SEGMENT_WRITE_KEY=your_write_key_here}

# Create Function URL
aws lambda create-function-url-config \
  --function-name appsflyer-segment-forwarder \
  --auth-type NONE

# Add permission for public invocation
aws lambda add-permission \
  --function-name appsflyer-segment-forwarder \
  --statement-id FunctionURLAllowPublicAccess \
  --action lambda:InvokeFunctionUrl \
  --principal "*" \
  --function-url-auth-type NONE
```


## Monitoring & Debugging

### CloudWatch Logs

View logs:

```bash
aws logs tail /aws/lambda/appsflyer-segment-forwarder --follow
```

### Key Metrics to Monitor

1. **Invocation Count** - Total webhook calls received
2. **Error Rate** - Failed invocations
3. **Duration** - Processing time (should be < 5s)
4. **Throttles** - Concurrent execution limits hit

### Common Log Messages

- `Segment Identify sent for: user123` - Identify call succeeded
- `Segment Track sent` - Track call succeeded
- `Segment client not initialized` - Missing SEGMENT_WRITE_KEY
- `Handler error:` - Function error (check error details)

## Data Mapping

### AppsFlyer → Segment Mapping

#### User Identification
- `user_id` → `userId`
- `email` (fallback if apps_flyer_id exists) → `userId`
- `appsflyer_id` → `anonymousId`

#### Traits (Identify)
- Personal: `email`, `name`, `first_name`, `last_name`, `phone`, `dob`, `gender`
- Location: `city`, `state`, `country_code`, `postal_code`
- Attribution: `af_ad`, `af_adset`, `af_channel`, `campaign`
- Device: `idfa`, `advertising_id`, `install_time`

#### Properties (Track)
- All non-reserved fields from AppsFlyer event
- Custom data fields (flattened)
- Event-specific properties (e.g., `af_revenue`, `af_currency`)

#### Context
- `app`: app_id, app_name, app_version, bundle_id
- `device`: advertising_id, platform, device_model
- `os`: platform, os_version
- `campaign`: media_source, campaign, af_channel
- `location`: country_code, city, region, latitude, longitude
- `network`: carrier, wifi status
- `screen`: width, height, density

## Troubleshooting

### Issue: "Segment client not initialized"

**Cause**: Missing or invalid `SEGMENT_WRITE_KEY`

**Solution**: 
```bash
# Verify environment variable
aws lambda get-function-configuration \
  --function-name appsflyer-segment-forwarder \
  --query 'Environment.Variables.SEGMENT_WRITE_KEY'

# Update if missing
aws lambda update-function-configuration \
  --function-name appsflyer-segment-forwarder \
  --environment Variables={SEGMENT_WRITE_KEY=your_key_here}
```

### Issue: "Segment Track/Identify error"

**Cause**: Network timeout or invalid payload

**Solution**: Check CloudWatch logs for specific error. Common fixes:
- Increase Lambda timeout (current: 30s)
- Verify Segment Write Key is valid
- Check payload structure in logs

### Issue: Missing userId in Segment

**Cause**: No `user_id` field in AppsFlyer event

**Solution**: Events will use `anonymousId` only. Verify AppsFlyer is sending `user_id` or `custom_data.email`

### Issue: Lambda timeout

**Cause**: Segment API slow response or network issues

**Solution**:
- Increase timeout: Configuration → General → Timeout → 60 seconds
- Check Segment API status
- Review retry configuration

### Issue: Duplicate events in Segment

**Cause**: AppsFlyer webhook retries

**Solution**: Enable idempotency using `messageId` (already implemented via timestamp + anonymousId combination)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License © 2025- OPTIBLACK

## Changelog

### v1.0.0 (2025-10-07)
- Initial release
- AppsFlyer webhook integration
- Segment identify and track calls
- Comprehensive data mapping
- Context enrichment
- Error handling and retries