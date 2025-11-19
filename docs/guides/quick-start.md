# Quick Start Guide

Get up and running with the Classifications project in minutes.

## Installation

### Python

```bash
pip install classifications-sdk
```

### JavaScript/Node.js

```bash
npm install classifications-sdk
```

### Ruby

```bash
gem install classifications-sdk
```

## Basic Setup

### Python

```python
from classifications import classify

# Simple classification
result = classify("Your text here")
print(f"Category: {result.result}")
print(f"Confidence: {result.confidence}")
```

### JavaScript

```javascript
const { classify } = require('classifications-sdk');

async function main() {
  const result = await classify({
    inputData: "Your text here"
  });
  
  console.log(`Category: ${result.result}`);
  console.log(`Confidence: ${result.confidence}`);
}

main();
```

## API Authentication

### Get an API Key

1. Sign up at https://classifications.example
2. Navigate to Settings → API Keys
3. Generate a new API key

### Configure Authentication

```bash
# Set environment variable
export CLASSIFICATIONS_API_KEY="your_api_key_here"
```

```python
# Python
import os
from classifications import ClassificationService

api_key = os.environ.get('CLASSIFICATIONS_API_KEY')
service = ClassificationService(api_key=api_key)
```

## Common Use Cases

### 1. Text Classification

```python
from classifications import classify

text = "Apple announces new iPhone with AI features"
result = classify(text)

print(f"Category: {result.result}")  # Technology
print(f"Confidence: {result.confidence:.2%}")  # 94.50%
```

### 2. Batch Processing

```python
from classifications import batch_classify

texts = [
    "Breaking news story",
    "Tech product announcement",
    "Business earnings report"
]

results = batch_classify(texts)

for text, result in zip(texts, results):
    print(f"{text[:30]}... → {result.result}")
```

### 3. Custom Models

```python
from classifications import classify

result = classify(
    input_data="Your text",
    model="advanced",  # Use custom model
    confidence_threshold=0.8
)
```

## Next Steps

- Read the [API Reference](../api/README.md) for complete documentation
- Check out [Examples](../examples/README.md) for more use cases
- Review [Best Practices](./best-practices.md) for production deployment

## Support

Need help? Contact support@classifications.example

---

*Last Updated: 2025-11-19*
