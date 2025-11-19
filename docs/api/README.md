# API Reference

Complete reference documentation for all public APIs in the Classifications project.

## Table of Contents

- [Overview](#overview)
- [Authentication](#authentication)
- [Base URL](#base-url)
- [Common Headers](#common-headers)
- [Response Format](#response-format)
- [Error Handling](#error-handling)
- [API Endpoints](#api-endpoints)
- [Rate Limiting](#rate-limiting)

## Overview

The Classifications API provides programmatic access to classification functionality. All API access is over HTTPS, and all data is sent and received as JSON.

## Authentication

All API requests require authentication using an API key.

### API Key Authentication

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
     https://api.classifications.example/v1/endpoint
```

### Example with Python

```python
import requests

headers = {
    'Authorization': 'Bearer YOUR_API_KEY',
    'Content-Type': 'application/json'
}

response = requests.get(
    'https://api.classifications.example/v1/endpoint',
    headers=headers
)
```

### Example with JavaScript

```javascript
const headers = {
  'Authorization': 'Bearer YOUR_API_KEY',
  'Content-Type': 'application/json'
};

fetch('https://api.classifications.example/v1/endpoint', {
  headers: headers
})
  .then(response => response.json())
  .then(data => console.log(data));
```

## Base URL

```
Production: https://api.classifications.example/v1
Staging: https://staging-api.classifications.example/v1
```

## Common Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | Yes | Bearer token for authentication |
| `Content-Type` | Yes | Must be `application/json` |
| `Accept` | No | Response format, defaults to `application/json` |
| `X-Request-ID` | No | Unique identifier for request tracking |

## Response Format

### Success Response

All successful responses follow this structure:

```json
{
  "status": "success",
  "data": {
    // Response data
  },
  "metadata": {
    "timestamp": "2025-11-19T12:00:00Z",
    "request_id": "req_123abc"
  }
}
```

### Error Response

Error responses follow this structure:

```json
{
  "status": "error",
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {
      // Additional error details
    }
  },
  "metadata": {
    "timestamp": "2025-11-19T12:00:00Z",
    "request_id": "req_123abc"
  }
}
```

## Error Handling

### HTTP Status Codes

| Code | Description |
|------|-------------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request - Invalid parameters |
| 401 | Unauthorized - Invalid or missing API key |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource doesn't exist |
| 429 | Too Many Requests - Rate limit exceeded |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

### Common Error Codes

```python
# Example error handling
try:
    response = api_client.classify(data)
except AuthenticationError as e:
    print(f"Authentication failed: {e}")
except RateLimitError as e:
    print(f"Rate limit exceeded: {e}")
    # Wait and retry
except APIError as e:
    print(f"API error: {e}")
```

## API Endpoints

### Classifications

#### Create Classification

**Endpoint**: `POST /v1/classifications`

**Description**: Create a new classification for the provided input data.

**Request Body**:
```json
{
  "input": "Text or data to classify",
  "model": "default",
  "options": {
    "confidence_threshold": 0.8,
    "return_probabilities": true
  }
}
```

**Parameters**:
- `input` (string, required): The data to classify
- `model` (string, optional): Model to use, defaults to "default"
- `options` (object, optional): Additional classification options
  - `confidence_threshold` (float): Minimum confidence score (0.0-1.0)
  - `return_probabilities` (boolean): Include probability scores

**Response**:
```json
{
  "status": "success",
  "data": {
    "classification_id": "cls_123abc",
    "result": "Category A",
    "confidence": 0.95,
    "probabilities": {
      "Category A": 0.95,
      "Category B": 0.03,
      "Category C": 0.02
    },
    "created_at": "2025-11-19T12:00:00Z"
  }
}
```

**Example**:

```python
import requests

url = "https://api.classifications.example/v1/classifications"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}
data = {
    "input": "Sample text to classify",
    "model": "default",
    "options": {
        "confidence_threshold": 0.8,
        "return_probabilities": True
    }
}

response = requests.post(url, headers=headers, json=data)
result = response.json()

print(f"Classification: {result['data']['result']}")
print(f"Confidence: {result['data']['confidence']}")
```

**cURL Example**:
```bash
curl -X POST https://api.classifications.example/v1/classifications \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "input": "Sample text to classify",
    "model": "default",
    "options": {
      "confidence_threshold": 0.8,
      "return_probabilities": true
    }
  }'
```

#### Get Classification

**Endpoint**: `GET /v1/classifications/{classification_id}`

**Description**: Retrieve a previously created classification by ID.

**Path Parameters**:
- `classification_id` (string, required): The classification ID

**Response**:
```json
{
  "status": "success",
  "data": {
    "classification_id": "cls_123abc",
    "result": "Category A",
    "confidence": 0.95,
    "input": "Sample text to classify",
    "created_at": "2025-11-19T12:00:00Z"
  }
}
```

**Example**:

```python
classification_id = "cls_123abc"
response = requests.get(
    f"https://api.classifications.example/v1/classifications/{classification_id}",
    headers=headers
)
print(response.json())
```

#### List Classifications

**Endpoint**: `GET /v1/classifications`

**Description**: List all classifications with pagination.

**Query Parameters**:
- `limit` (integer, optional): Number of results per page (1-100, default: 20)
- `offset` (integer, optional): Pagination offset (default: 0)
- `model` (string, optional): Filter by model
- `created_after` (string, optional): ISO 8601 timestamp

**Response**:
```json
{
  "status": "success",
  "data": {
    "items": [
      {
        "classification_id": "cls_123abc",
        "result": "Category A",
        "confidence": 0.95,
        "created_at": "2025-11-19T12:00:00Z"
      }
    ],
    "pagination": {
      "limit": 20,
      "offset": 0,
      "total": 100,
      "has_more": true
    }
  }
}
```

**Example**:

```python
# List with pagination
params = {
    'limit': 50,
    'offset': 0,
    'model': 'default'
}

response = requests.get(
    "https://api.classifications.example/v1/classifications",
    headers=headers,
    params=params
)

classifications = response.json()['data']['items']
for classification in classifications:
    print(f"{classification['classification_id']}: {classification['result']}")
```

#### Delete Classification

**Endpoint**: `DELETE /v1/classifications/{classification_id}`

**Description**: Delete a classification by ID.

**Path Parameters**:
- `classification_id` (string, required): The classification ID

**Response**:
```json
{
  "status": "success",
  "data": {
    "deleted": true,
    "classification_id": "cls_123abc"
  }
}
```

**Example**:

```python
classification_id = "cls_123abc"
response = requests.delete(
    f"https://api.classifications.example/v1/classifications/{classification_id}",
    headers=headers
)
```

### Batch Operations

#### Batch Classify

**Endpoint**: `POST /v1/classifications/batch`

**Description**: Classify multiple items in a single request.

**Request Body**:
```json
{
  "inputs": [
    "First item to classify",
    "Second item to classify",
    "Third item to classify"
  ],
  "model": "default",
  "options": {
    "confidence_threshold": 0.8
  }
}
```

**Response**:
```json
{
  "status": "success",
  "data": {
    "batch_id": "batch_123abc",
    "results": [
      {
        "index": 0,
        "classification_id": "cls_001",
        "result": "Category A",
        "confidence": 0.95
      },
      {
        "index": 1,
        "classification_id": "cls_002",
        "result": "Category B",
        "confidence": 0.88
      }
    ],
    "summary": {
      "total": 3,
      "successful": 3,
      "failed": 0
    }
  }
}
```

**Example**:

```python
# Batch classification
inputs = [
    "Sample text 1",
    "Sample text 2",
    "Sample text 3"
]

response = requests.post(
    "https://api.classifications.example/v1/classifications/batch",
    headers=headers,
    json={
        "inputs": inputs,
        "model": "default"
    }
)

batch_results = response.json()['data']['results']
for result in batch_results:
    print(f"Item {result['index']}: {result['result']} ({result['confidence']})")
```

## Rate Limiting

API requests are rate limited to prevent abuse.

### Rate Limit Headers

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1637337600
```

### Rate Limits by Plan

| Plan | Requests per minute | Requests per day |
|------|---------------------|------------------|
| Free | 60 | 1,000 |
| Basic | 300 | 10,000 |
| Pro | 1,000 | 100,000 |
| Enterprise | Custom | Custom |

### Handling Rate Limits

```python
import time
import requests

def make_request_with_retry(url, headers, max_retries=3):
    for attempt in range(max_retries):
        response = requests.get(url, headers=headers)
        
        if response.status_code == 429:
            # Rate limited
            retry_after = int(response.headers.get('Retry-After', 60))
            print(f"Rate limited. Waiting {retry_after} seconds...")
            time.sleep(retry_after)
            continue
            
        return response
    
    raise Exception("Max retries exceeded")
```

## Pagination

All list endpoints support pagination using `limit` and `offset` parameters.

```python
def get_all_classifications(headers):
    all_items = []
    offset = 0
    limit = 100
    
    while True:
        response = requests.get(
            "https://api.classifications.example/v1/classifications",
            headers=headers,
            params={'limit': limit, 'offset': offset}
        )
        
        data = response.json()['data']
        all_items.extend(data['items'])
        
        if not data['pagination']['has_more']:
            break
            
        offset += limit
    
    return all_items
```

## Webhooks

Subscribe to events for real-time updates.

### Webhook Events

- `classification.created` - New classification created
- `classification.updated` - Classification updated
- `classification.deleted` - Classification deleted
- `batch.completed` - Batch operation completed

### Webhook Payload

```json
{
  "event": "classification.created",
  "data": {
    "classification_id": "cls_123abc",
    "result": "Category A",
    "confidence": 0.95
  },
  "timestamp": "2025-11-19T12:00:00Z",
  "signature": "sha256=..."
}
```

### Verifying Webhook Signatures

```python
import hmac
import hashlib

def verify_webhook_signature(payload, signature, secret):
    expected_signature = hmac.new(
        secret.encode(),
        payload.encode(),
        hashlib.sha256
    ).hexdigest()
    
    return hmac.compare_digest(
        f"sha256={expected_signature}",
        signature
    )
```

---

## SDK Support

Official SDKs are available for:
- Python: `pip install classifications-sdk`
- JavaScript/Node.js: `npm install classifications-sdk`
- Ruby: `gem install classifications-sdk`
- Go: `go get github.com/classifications/go-sdk`

## Additional Resources

- [Quick Start Guide](../guides/quick-start.md)
- [Code Examples](../examples/README.md)
- [Best Practices](../guides/best-practices.md)

---

*For questions or support, please contact [support@classifications.example](mailto:support@classifications.example)*
