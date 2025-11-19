# Best Practices Guide

Recommended patterns, coding standards, and best practices for using the Classifications project.

## Table of Contents

- [General Best Practices](#general-best-practices)
- [API Usage](#api-usage)
- [Error Handling](#error-handling)
- [Performance Optimization](#performance-optimization)
- [Security](#security)
- [Testing](#testing)
- [Code Organization](#code-organization)
- [Monitoring and Logging](#monitoring-and-logging)

---

## General Best Practices

### 1. Always Validate Input

**Why**: Prevents errors and improves reliability.

```python
# ✅ GOOD
from classifications import validate_input, classify

is_valid, error = validate_input(user_input, min_length=10)
if is_valid:
    result = classify(user_input)
else:
    print(f"Invalid input: {error}")

# ❌ BAD
result = classify(user_input)  # No validation
```

### 2. Use Appropriate Confidence Thresholds

**Why**: Balances accuracy vs. coverage based on your use case.

```python
# ✅ GOOD - Set threshold based on requirements
# High-stakes decisions (e.g., content moderation)
result = classify(text, confidence_threshold=0.9)

# General categorization
result = classify(text, confidence_threshold=0.7)

# ❌ BAD - Using default without consideration
result = classify(text)  # May not meet your needs
```

### 3. Preprocess Text Consistently

**Why**: Improves classification accuracy and consistency.

```python
# ✅ GOOD
from classifications import preprocess_text, classify

def classify_text(text):
    cleaned = preprocess_text(
        text,
        lowercase=True,
        remove_stopwords=True
    )
    return classify(cleaned)

# ❌ BAD - Inconsistent preprocessing
result1 = classify(text.lower())
result2 = classify(text)  # Different preprocessing
```

### 4. Handle Errors Gracefully

**Why**: Ensures robust, production-ready code.

```python
# ✅ GOOD
try:
    result = classify(text)
    if result.confidence < 0.7:
        # Fallback for low confidence
        result = classify(text, model="advanced")
except ClassificationError as e:
    logger.error(f"Classification failed: {e}")
    # Implement fallback logic
    result = default_classification()

# ❌ BAD
result = classify(text)  # No error handling
```

### 5. Use Batch Processing for Multiple Items

**Why**: Significantly improves performance.

```python
# ✅ GOOD - Batch processing
from classifications import batch_classify

results = batch_classify(many_texts, parallel=True)

# ❌ BAD - Sequential processing
results = [classify(text) for text in many_texts]  # Much slower
```

---

## API Usage

### Authentication

**Store API keys securely**:

```python
# ✅ GOOD - Use environment variables
import os
from classifications import ClassificationService

api_key = os.environ.get('CLASSIFICATIONS_API_KEY')
service = ClassificationService(api_key=api_key)

# ❌ BAD - Hardcoded credentials
service = ClassificationService(api_key='sk-1234567890')  # Never do this!
```

### Rate Limiting

**Implement retry logic with exponential backoff**:

```python
# ✅ GOOD
import time
from classifications import classify, RateLimitError

def classify_with_retry(text, max_retries=3):
    for attempt in range(max_retries):
        try:
            return classify(text)
        except RateLimitError:
            if attempt < max_retries - 1:
                wait_time = 2 ** attempt
                time.sleep(wait_time)
            else:
                raise

# ❌ BAD - No retry logic
result = classify(text)  # Fails immediately on rate limit
```

### Request Optimization

**Batch similar requests**:

```python
# ✅ GOOD - Single batch request
results = batch_classify(texts, model="default")

# ❌ BAD - Multiple individual requests
results = []
for text in texts:
    result = classify(text, model="default")
    results.append(result)
```

### Response Handling

**Check confidence scores**:

```python
# ✅ GOOD
result = classify(text)

if result.confidence > 0.85:
    # High confidence - use result
    process_result(result)
elif result.confidence > 0.6:
    # Medium confidence - flag for review
    flag_for_review(result)
else:
    # Low confidence - use fallback
    use_fallback(result)

# ❌ BAD - Blindly trusting all results
result = classify(text)
process_result(result)  # May be unreliable
```

---

## Error Handling

### 1. Use Specific Exception Types

```python
# ✅ GOOD - Specific error handling
from classifications import (
    classify,
    ValidationError,
    ModelNotFoundError,
    ClassificationError
)

try:
    result = classify(text, model="custom")
except ValidationError as e:
    # Handle invalid input
    print(f"Invalid input: {e}")
except ModelNotFoundError as e:
    # Try fallback model
    result = classify(text, model="default")
except ClassificationError as e:
    # Log and use fallback
    logger.error(f"Classification failed: {e}")
    result = None

# ❌ BAD - Catch-all exception handling
try:
    result = classify(text, model="custom")
except Exception as e:
    # Can't distinguish between error types
    print(f"Error: {e}")
```

### 2. Implement Fallback Strategies

```python
# ✅ GOOD - Multiple fallback levels
def robust_classify(text):
    # Try advanced model
    try:
        return classify(text, model="advanced", confidence_threshold=0.8)
    except Exception:
        pass
    
    # Fall back to default model
    try:
        return classify(text, model="default", confidence_threshold=0.7)
    except Exception:
        pass
    
    # Final fallback
    return ClassificationResult(
        result="Unknown",
        confidence=0.0,
        metadata={"fallback": True}
    )

# ❌ BAD - Single point of failure
result = classify(text, model="advanced")
```

### 3. Log Errors Appropriately

```python
# ✅ GOOD - Structured logging
import logging

logger = logging.getLogger(__name__)

try:
    result = classify(text)
except ClassificationError as e:
    logger.error(
        "Classification failed",
        extra={
            "error_type": type(e).__name__,
            "text_length": len(text),
            "model": "default"
        },
        exc_info=True
    )

# ❌ BAD - Poor logging
try:
    result = classify(text)
except Exception as e:
    print(f"Error: {e}")  # Not helpful for debugging
```

---

## Performance Optimization

### 1. Use Caching

```python
# ✅ GOOD - Cache results
from classifications import ClassificationCache, classify

cache = ClassificationCache(max_size=5000, ttl=3600)

def cached_classify(text):
    cache_key = f"default:{hash(text)}"
    
    cached = cache.get(cache_key)
    if cached:
        return cached
    
    result = classify(text)
    cache.set(cache_key, result)
    return result

# ❌ BAD - No caching
def classify_text(text):
    return classify(text)  # Re-classifies same text
```

### 2. Optimize Batch Sizes

```python
# ✅ GOOD - Optimal batch size
def process_large_dataset(texts):
    batch_size = 100  # Balanced size
    results = []
    
    for i in range(0, len(texts), batch_size):
        batch = texts[i:i + batch_size]
        batch_results = batch_classify(batch, parallel=True)
        results.extend(batch_results)
    
    return results

# ❌ BAD - Inefficient batch sizes
results = batch_classify(texts[:10])  # Too small, many requests
results = batch_classify(texts)  # Too large, timeout risk
```

### 3. Use Parallel Processing

```python
# ✅ GOOD - Parallel processing
from concurrent.futures import ThreadPoolExecutor

def process_parallel(text_batches):
    with ThreadPoolExecutor(max_workers=4) as executor:
        futures = [
            executor.submit(batch_classify, batch)
            for batch in text_batches
        ]
        results = [f.result() for f in futures]
    return results

# ❌ BAD - Sequential processing
results = []
for batch in text_batches:
    results.extend(batch_classify(batch))
```

### 4. Load Models Once

```python
# ✅ GOOD - Load model once
from classifications import ModelManager

manager = ModelManager()
model = manager.load_model("custom")  # Load once

# Use multiple times
for text in texts:
    result = classify(text, model=model)

# ❌ BAD - Loading model repeatedly
for text in texts:
    model = load_model("custom")  # Slow!
    result = classify(text, model=model)
```

### 5. Monitor Performance

```python
# ✅ GOOD - Track performance metrics
import time
from collections import defaultdict

class PerformanceMonitor:
    def __init__(self):
        self.metrics = defaultdict(list)
    
    def time_operation(self, operation_name):
        def decorator(func):
            def wrapper(*args, **kwargs):
                start = time.time()
                result = func(*args, **kwargs)
                elapsed = time.time() - start
                
                self.metrics[operation_name].append(elapsed)
                return result
            return wrapper
        return decorator
    
    def report(self):
        for operation, times in self.metrics.items():
            avg_time = sum(times) / len(times)
            print(f"{operation}: avg {avg_time:.3f}s ({len(times)} calls)")

monitor = PerformanceMonitor()

@monitor.time_operation("classification")
def classify_text(text):
    return classify(text)
```

---

## Security

### 1. Sanitize User Input

```python
# ✅ GOOD - Sanitize input
import re

def sanitize_input(text):
    # Remove potentially harmful content
    text = re.sub(r'<[^>]+>', '', text)  # Remove HTML
    text = text[:10000]  # Limit length
    return text.strip()

user_input = sanitize_input(request.data['text'])
result = classify(user_input)

# ❌ BAD - No sanitization
result = classify(request.data['text'])
```

### 2. Validate API Keys

```python
# ✅ GOOD - Validate API key format
import re

def validate_api_key(api_key):
    if not api_key:
        raise ValueError("API key is required")
    
    if not re.match(r'^sk-[a-zA-Z0-9]{32,}$', api_key):
        raise ValueError("Invalid API key format")
    
    return True

api_key = os.environ.get('CLASSIFICATIONS_API_KEY')
validate_api_key(api_key)
service = ClassificationService(api_key=api_key)

# ❌ BAD - No validation
service = ClassificationService(api_key=user_provided_key)
```

### 3. Implement Rate Limiting

```python
# ✅ GOOD - Rate limiting
from time import time
from collections import deque

class RateLimiter:
    def __init__(self, max_requests, time_window):
        self.max_requests = max_requests
        self.time_window = time_window
        self.requests = deque()
    
    def allow_request(self):
        now = time()
        
        # Remove old requests
        while self.requests and self.requests[0] < now - self.time_window:
            self.requests.popleft()
        
        if len(self.requests) < self.max_requests:
            self.requests.append(now)
            return True
        
        return False

limiter = RateLimiter(max_requests=100, time_window=60)

def safe_classify(text):
    if limiter.allow_request():
        return classify(text)
    else:
        raise Exception("Rate limit exceeded")
```

### 4. Protect Sensitive Data

```python
# ✅ GOOD - Redact sensitive information
import re

def redact_sensitive_data(text):
    # Redact email addresses
    text = re.sub(r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b', '[EMAIL]', text)
    
    # Redact phone numbers
    text = re.sub(r'\b\d{3}[-.]?\d{3}[-.]?\d{4}\b', '[PHONE]', text)
    
    # Redact credit card numbers
    text = re.sub(r'\b\d{4}[-\s]?\d{4}[-\s]?\d{4}[-\s]?\d{4}\b', '[CARD]', text)
    
    return text

safe_text = redact_sensitive_data(user_input)
result = classify(safe_text)

# ❌ BAD - Classifying raw user input with sensitive data
result = classify(user_input)
```

---

## Testing

### 1. Write Unit Tests

```python
# ✅ GOOD - Comprehensive unit tests
import unittest
from classifications import classify

class TestClassification(unittest.TestCase):
    def test_basic_classification(self):
        result = classify("Sample technology text")
        self.assertIsNotNone(result)
        self.assertIsInstance(result.result, str)
        self.assertGreaterEqual(result.confidence, 0.0)
        self.assertLessEqual(result.confidence, 1.0)
    
    def test_empty_input(self):
        with self.assertRaises(ValidationError):
            classify("")
    
    def test_long_input(self):
        long_text = "word " * 10000
        result = classify(long_text)
        self.assertIsNotNone(result)
    
    def test_different_models(self):
        text = "Sample text"
        result1 = classify(text, model="default")
        result2 = classify(text, model="advanced")
        
        self.assertIsNotNone(result1)
        self.assertIsNotNone(result2)
```

### 2. Use Mock Objects for Testing

```python
# ✅ GOOD - Mock external dependencies
from unittest.mock import Mock, patch
from classifications import classify

class TestWithMocks(unittest.TestCase):
    @patch('classifications.classify')
    def test_classification_with_mock(self, mock_classify):
        # Setup mock
        mock_result = Mock()
        mock_result.result = "Technology"
        mock_result.confidence = 0.95
        mock_classify.return_value = mock_result
        
        # Test
        result = classify("test")
        self.assertEqual(result.result, "Technology")
        self.assertEqual(result.confidence, 0.95)
```

### 3. Test Error Scenarios

```python
# ✅ GOOD - Test error handling
class TestErrorHandling(unittest.TestCase):
    def test_invalid_model(self):
        with self.assertRaises(ModelNotFoundError):
            classify("text", model="nonexistent")
    
    def test_malformed_input(self):
        with self.assertRaises(ValidationError):
            classify(None)
    
    def test_network_error_handling(self):
        # Test retry logic
        pass
```

### 4. Integration Tests

```python
# ✅ GOOD - Integration tests
class TestIntegration(unittest.TestCase):
    def setUp(self):
        self.service = ClassificationService(
            api_key=os.environ.get('TEST_API_KEY')
        )
    
    def test_end_to_end_classification(self):
        # Test complete workflow
        text = "Sample text for testing"
        
        # Preprocess
        clean_text = preprocess_text(text)
        
        # Validate
        is_valid, _ = validate_input(clean_text)
        self.assertTrue(is_valid)
        
        # Classify
        result = self.service.classify(clean_text)
        self.assertIsNotNone(result)
        
        # Verify
        self.assertGreater(result.confidence, 0.0)
```

---

## Code Organization

### 1. Use Clear Function Names

```python
# ✅ GOOD - Descriptive names
def classify_user_generated_content(content):
    return classify(content, model="content_moderation")

def get_high_confidence_classifications(results, threshold=0.8):
    return [r for r in results if r.confidence >= threshold]

# ❌ BAD - Unclear names
def classify2(c):
    return classify(c, model="content_moderation")

def filter(r, t=0.8):
    return [x for x in r if x.confidence >= t]
```

### 2. Keep Functions Small and Focused

```python
# ✅ GOOD - Single responsibility
def validate_text(text):
    """Validate input text"""
    if not text or not text.strip():
        raise ValueError("Text cannot be empty")
    if len(text) > 10000:
        raise ValueError("Text too long")
    return True

def preprocess_for_classification(text):
    """Preprocess text for classification"""
    return preprocess_text(text, lowercase=True, remove_stopwords=True)

def classify_with_validation(text):
    """Classify text with validation and preprocessing"""
    validate_text(text)
    processed = preprocess_for_classification(text)
    return classify(processed)

# ❌ BAD - Doing too much
def do_everything(text):
    if not text or not text.strip():
        raise ValueError("Text cannot be empty")
    if len(text) > 10000:
        raise ValueError("Text too long")
    processed = preprocess_text(text, lowercase=True, remove_stopwords=True)
    result = classify(processed)
    if result.confidence < 0.7:
        result = classify(processed, model="advanced")
    return result
```

### 3. Use Type Hints

```python
# ✅ GOOD - Type hints
from typing import List, Dict, Optional
from classifications import ClassificationResult

def classify_batch(
    texts: List[str],
    model: str = "default",
    threshold: float = 0.5
) -> List[ClassificationResult]:
    """Classify multiple texts"""
    return batch_classify(texts, model=model, confidence_threshold=threshold)

def format_results(
    results: List[ClassificationResult]
) -> Dict[str, List[str]]:
    """Group results by category"""
    grouped: Dict[str, List[str]] = {}
    for result in results:
        if result.result not in grouped:
            grouped[result.result] = []
        grouped[result.result].append(result.metadata.get('input', ''))
    return grouped

# ❌ BAD - No type hints
def classify_batch(texts, model="default", threshold=0.5):
    return batch_classify(texts, model=model, confidence_threshold=threshold)
```

### 4. Document Your Code

```python
# ✅ GOOD - Well documented
def classify_with_fallback(
    text: str,
    primary_model: str = "advanced",
    fallback_model: str = "default",
    min_confidence: float = 0.7
) -> ClassificationResult:
    """
    Classify text with automatic fallback to secondary model.
    
    Args:
        text: Input text to classify
        primary_model: First model to try
        fallback_model: Fallback model if primary fails or low confidence
        min_confidence: Minimum confidence threshold
    
    Returns:
        ClassificationResult with result and confidence score
    
    Raises:
        ValidationError: If input text is invalid
        ClassificationError: If both models fail
    
    Example:
        >>> result = classify_with_fallback("Sample text")
        >>> print(result.result)
        'Technology'
    """
    try:
        result = classify(text, model=primary_model)
        if result.confidence >= min_confidence:
            return result
    except ClassificationError:
        pass
    
    return classify(text, model=fallback_model)

# ❌ BAD - No documentation
def classify_with_fallback(text, primary_model="advanced", 
                          fallback_model="default", min_confidence=0.7):
    try:
        result = classify(text, model=primary_model)
        if result.confidence >= min_confidence:
            return result
    except ClassificationError:
        pass
    return classify(text, model=fallback_model)
```

---

## Monitoring and Logging

### 1. Implement Structured Logging

```python
# ✅ GOOD - Structured logging
import logging
import json

logger = logging.getLogger(__name__)

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            'timestamp': self.formatTime(record),
            'level': record.levelname,
            'message': record.getMessage(),
            'module': record.module,
            'function': record.funcName,
        }
        
        if hasattr(record, 'extra_data'):
            log_data.update(record.extra_data)
        
        return json.dumps(log_data)

def classify_with_logging(text: str) -> ClassificationResult:
    logger.info(
        "Starting classification",
        extra={'extra_data': {
            'text_length': len(text),
            'model': 'default'
        }}
    )
    
    try:
        result = classify(text)
        
        logger.info(
            "Classification successful",
            extra={'extra_data': {
                'result': result.result,
                'confidence': result.confidence
            }}
        )
        
        return result
    except Exception as e:
        logger.error(
            "Classification failed",
            extra={'extra_data': {
                'error_type': type(e).__name__,
                'error_message': str(e)
            }},
            exc_info=True
        )
        raise
```

### 2. Track Metrics

```python
# ✅ GOOD - Track important metrics
from collections import defaultdict
from datetime import datetime

class MetricsCollector:
    def __init__(self):
        self.metrics = defaultdict(int)
        self.latencies = []
    
    def record_classification(self, result: ClassificationResult, latency: float):
        self.metrics['total_classifications'] += 1
        self.metrics[f'category_{result.result}'] += 1
        self.latencies.append(latency)
        
        if result.confidence >= 0.9:
            self.metrics['high_confidence'] += 1
        elif result.confidence >= 0.7:
            self.metrics['medium_confidence'] += 1
        else:
            self.metrics['low_confidence'] += 1
    
    def get_summary(self):
        return {
            'total': self.metrics['total_classifications'],
            'avg_latency': sum(self.latencies) / len(self.latencies) if self.latencies else 0,
            'p95_latency': sorted(self.latencies)[int(len(self.latencies) * 0.95)] if self.latencies else 0,
            'high_confidence_rate': self.metrics['high_confidence'] / self.metrics['total_classifications'] if self.metrics['total_classifications'] > 0 else 0
        }

metrics = MetricsCollector()

# Use with classification
import time
start = time.time()
result = classify(text)
latency = time.time() - start

metrics.record_classification(result, latency)
```

### 3. Health Checks

```python
# ✅ GOOD - Implement health checks
def health_check() -> Dict[str, str]:
    """Check system health"""
    checks = {}
    
    # Check API connectivity
    try:
        service = ClassificationService()
        service.health_check()
        checks['api'] = 'healthy'
    except Exception as e:
        checks['api'] = f'unhealthy: {e}'
    
    # Check model availability
    try:
        models = get_available_models()
        checks['models'] = f'healthy ({len(models)} available)'
    except Exception as e:
        checks['models'] = f'unhealthy: {e}'
    
    # Check cache
    try:
        cache = ClassificationCache()
        stats = cache.stats()
        checks['cache'] = f"healthy (hit rate: {stats.get('hit_rate', 0):.2%})"
    except Exception as e:
        checks['cache'] = f'unhealthy: {e}'
    
    return checks
```

---

## Configuration Management

### Use Environment-Specific Config

```python
# ✅ GOOD - Environment-based configuration
import os
from dataclasses import dataclass

@dataclass
class Config:
    api_key: str
    base_url: str
    timeout: int
    cache_enabled: bool
    log_level: str

def load_config() -> Config:
    env = os.environ.get('ENV', 'development')
    
    configs = {
        'development': Config(
            api_key=os.environ.get('DEV_API_KEY'),
            base_url='https://staging-api.classifications.example',
            timeout=30,
            cache_enabled=True,
            log_level='DEBUG'
        ),
        'production': Config(
            api_key=os.environ.get('PROD_API_KEY'),
            base_url='https://api.classifications.example',
            timeout=10,
            cache_enabled=True,
            log_level='INFO'
        )
    }
    
    return configs.get(env, configs['development'])

config = load_config()
service = ClassificationService(
    api_key=config.api_key,
    base_url=config.base_url,
    timeout=config.timeout
)
```

---

## Summary Checklist

### Before Deploying to Production

- [ ] All user input is validated
- [ ] Error handling is comprehensive
- [ ] API keys are stored securely (environment variables)
- [ ] Rate limiting is implemented
- [ ] Caching is enabled where appropriate
- [ ] Logging is structured and informative
- [ ] Metrics are being collected
- [ ] Health checks are implemented
- [ ] Tests cover critical paths
- [ ] Code is documented
- [ ] Performance has been optimized
- [ ] Security best practices followed

---

## Additional Resources

- [API Reference](../api/README.md)
- [Functions Reference](../functions/README.md)
- [Examples](../examples/README.md)
- [Architecture Guide](../architecture.md)

---

*Last Updated: 2025-11-19*
