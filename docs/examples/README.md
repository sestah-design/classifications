# Examples and Usage Instructions

Real-world examples demonstrating how to use the Classifications API, functions, and components.

## Table of Contents

- [Quick Start Examples](#quick-start-examples)
- [Basic Usage](#basic-usage)
- [Advanced Examples](#advanced-examples)
- [Integration Examples](#integration-examples)
- [Production Use Cases](#production-use-cases)
- [Error Handling](#error-handling)
- [Performance Optimization](#performance-optimization)

---

## Quick Start Examples

### Example 1: Simple Text Classification

```python
from classifications import classify

# Classify a single text
text = "Apple announces new iPhone with advanced AI capabilities"
result = classify(text)

print(f"Category: {result.result}")
print(f"Confidence: {result.confidence:.2%}")

# Output:
# Category: Technology
# Confidence: 94.50%
```

### Example 2: Classification with Options

```python
from classifications import classify

text = "The stock market reached new highs today"

result = classify(
    input_data=text,
    model="advanced",
    confidence_threshold=0.8,
    return_probabilities=True
)

print(f"Category: {result.result}")
print(f"Confidence: {result.confidence:.2%}")
print("\nAll probabilities:")
for category, prob in result.probabilities.items():
    print(f"  {category}: {prob:.2%}")

# Output:
# Category: Business
# Confidence: 91.20%
# 
# All probabilities:
#   Business: 91.20%
#   Technology: 5.30%
#   Politics: 2.80%
#   Other: 0.70%
```

### Example 3: Batch Classification

```python
from classifications import batch_classify

texts = [
    "Breaking: Major earthquake hits coastal region",
    "New AI model achieves state-of-the-art results",
    "Federal Reserve announces interest rate decision",
    "Scientists discover potential cure for rare disease"
]

results = batch_classify(texts, model="default")

for i, result in enumerate(results):
    print(f"{i+1}. {result.result} ({result.confidence:.2%})")

# Output:
# 1. News (93.10%)
# 2. Technology (96.40%)
# 3. Business (89.70%)
# 4. Science (91.80%)
```

---

## Basic Usage

### Python Examples

#### Example 4: Using Preprocessing

```python
from classifications import preprocess_text, classify

raw_text = """
    This is Some MESSY text!!!
    With weird   spacing and CAPS.
"""

# Preprocess the text
clean_text = preprocess_text(
    text=raw_text,
    lowercase=True,
    remove_punctuation=True,
    remove_stopwords=True
)

print(f"Original: {raw_text}")
print(f"Cleaned: {clean_text}")

# Classify preprocessed text
result = classify(clean_text)
print(f"Result: {result.result}")

# Output:
# Original:     This is Some MESSY text!!!    With weird   spacing and CAPS.
# Cleaned: messy text weird spacing caps
# Result: General
```

#### Example 5: Input Validation

```python
from classifications import validate_input, classify

def safe_classify(user_input):
    """Safely classify user input with validation"""
    # Validate input
    is_valid, error_message = validate_input(
        input_data=user_input,
        min_length=10,
        max_length=5000
    )
    
    if not is_valid:
        return {"error": error_message, "success": False}
    
    # Classify
    try:
        result = classify(user_input)
        return {
            "success": True,
            "category": result.result,
            "confidence": result.confidence
        }
    except Exception as e:
        return {"error": str(e), "success": False}

# Test with valid input
response = safe_classify("This is a valid input with enough text")
print(response)
# Output: {'success': True, 'category': 'General', 'confidence': 0.85}

# Test with invalid input
response = safe_classify("Short")
print(response)
# Output: {'error': 'Input too short (minimum 10 characters)', 'success': False}
```

#### Example 6: Working with Models

```python
from classifications import get_available_models, classify

# Get all available models
models = get_available_models()

print("Available models:")
for model in models:
    print(f"\n{model.name} (v{model.version})")
    print(f"  Description: {model.description}")
    print(f"  Categories: {', '.join(model.categories)}")
    print(f"  Accuracy: {model.performance.get('accuracy', 'N/A')}")

# Use specific model
text = "Sample text for classification"
result = classify(text, model="advanced")
print(f"\nClassified with {result.model}: {result.result}")
```

### JavaScript/Node.js Examples

#### Example 7: Basic Classification (Node.js)

```javascript
const { classify } = require('classifications-sdk');

async function classifyText(text) {
  try {
    const result = await classify({
      inputData: text,
      model: 'default',
      returnProbabilities: true
    });

    console.log(`Category: ${result.result}`);
    console.log(`Confidence: ${(result.confidence * 100).toFixed(2)}%`);
    
    if (result.probabilities) {
      console.log('\nProbabilities:');
      Object.entries(result.probabilities).forEach(([cat, prob]) => {
        console.log(`  ${cat}: ${(prob * 100).toFixed(2)}%`);
      });
    }
  } catch (error) {
    console.error('Classification error:', error.message);
  }
}

classifyText('Artificial intelligence is transforming industries');
```

#### Example 8: Batch Processing (Node.js)

```javascript
const { batchClassify } = require('classifications-sdk');

async function processBatch(texts) {
  const results = await batchClassify({
    inputs: texts,
    model: 'default'
  });

  results.forEach((result, index) => {
    console.log(`${index + 1}. ${result.result} (${result.confidence.toFixed(2)})`);
  });
}

const texts = [
  'Stock markets rally on positive earnings',
  'New smartphone features cutting-edge technology',
  'Climate change summit reaches agreement'
];

processBatch(texts);
```

### React Examples

#### Example 9: Simple Classification Component

```tsx
import React, { useState } from 'react';
import { classify } from 'classifications-sdk';

function ClassificationApp() {
  const [text, setText] = useState('');
  const [result, setResult] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const handleClassify = async () => {
    if (!text.trim()) return;

    setLoading(true);
    setError(null);

    try {
      const classification = await classify({
        inputData: text,
        model: 'default',
        returnProbabilities: true
      });
      setResult(classification);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="app">
      <h1>Text Classification</h1>
      
      <textarea
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Enter text to classify..."
        rows={5}
        style={{ width: '100%', padding: '10px' }}
      />
      
      <button 
        onClick={handleClassify}
        disabled={loading || !text.trim()}
        style={{ marginTop: '10px', padding: '10px 20px' }}
      >
        {loading ? 'Classifying...' : 'Classify'}
      </button>

      {error && (
        <div style={{ color: 'red', marginTop: '10px' }}>
          Error: {error}
        </div>
      )}

      {result && (
        <div style={{ marginTop: '20px', padding: '15px', background: '#f5f5f5' }}>
          <h3>Result: {result.result}</h3>
          <p>Confidence: {(result.confidence * 100).toFixed(2)}%</p>
          
          {result.probabilities && (
            <div>
              <h4>All Probabilities:</h4>
              <ul>
                {Object.entries(result.probabilities).map(([cat, prob]) => (
                  <li key={cat}>
                    {cat}: {(prob * 100).toFixed(2)}%
                  </li>
                ))}
              </ul>
            </div>
          )}
        </div>
      )}
    </div>
  );
}

export default ClassificationApp;
```

---

## Advanced Examples

### Example 10: Custom Classification Pipeline

```python
from classifications import (
    preprocess_text,
    validate_input,
    classify,
    verify_confidence,
    ClassificationCache
)

class ClassificationPipeline:
    """Advanced classification pipeline with caching and validation"""
    
    def __init__(self, model="default", cache_enabled=True):
        self.model = model
        self.cache = ClassificationCache(max_size=1000, ttl=3600) if cache_enabled else None
    
    def process(self, text, min_confidence=0.7):
        """Process text through complete pipeline"""
        # Step 1: Validate
        is_valid, error = validate_input(text, min_length=10)
        if not is_valid:
            return {"error": error, "success": False}
        
        # Step 2: Check cache
        if self.cache:
            cache_key = f"{self.model}:{hash(text)}"
            cached = self.cache.get(cache_key)
            if cached:
                return {
                    "success": True,
                    "result": cached.result,
                    "confidence": cached.confidence,
                    "cached": True
                }
        
        # Step 3: Preprocess
        processed = preprocess_text(
            text,
            lowercase=True,
            remove_stopwords=True
        )
        
        # Step 4: Classify
        try:
            result = classify(
                input_data=processed,
                model=self.model,
                return_probabilities=True
            )
        except Exception as e:
            return {"error": str(e), "success": False}
        
        # Step 5: Verify confidence
        verification = verify_confidence(result, min_confidence=min_confidence)
        
        # Step 6: Cache result
        if self.cache and verification['is_acceptable']:
            self.cache.set(cache_key, result)
        
        return {
            "success": True,
            "result": result.result,
            "confidence": result.confidence,
            "probabilities": result.probabilities,
            "verification": verification,
            "cached": False
        }

# Usage
pipeline = ClassificationPipeline(model="advanced", cache_enabled=True)

texts = [
    "Artificial intelligence is revolutionizing healthcare",
    "Stock market hits all-time high",
    "New study reveals climate change impact"
]

for text in texts:
    response = pipeline.process(text, min_confidence=0.8)
    if response['success']:
        print(f"Text: {text[:50]}...")
        print(f"Category: {response['result']}")
        print(f"Confidence: {response['confidence']:.2%}")
        print(f"Cached: {response['cached']}")
        print("---")
```

### Example 11: Real-time Stream Processing

```python
from classifications import StreamProcessor
import queue
import threading

class RealTimeClassifier:
    """Process classification stream in real-time"""
    
    def __init__(self, model="default"):
        self.model = model
        self.results_queue = queue.Queue()
        self.processor = StreamProcessor(
            model=model,
            buffer_size=10,
            flush_interval=0.5
        )
    
    def process_callback(self, result):
        """Handle each classification result"""
        self.results_queue.put({
            "category": result.result,
            "confidence": result.confidence,
            "timestamp": result.timestamp
        })
    
    def start_processing(self, data_stream):
        """Start processing stream in background"""
        thread = threading.Thread(
            target=self.processor.process_stream,
            args=(data_stream, self.process_callback)
        )
        thread.daemon = True
        thread.start()
    
    def get_results(self, timeout=1):
        """Get results from queue"""
        results = []
        try:
            while True:
                result = self.results_queue.get(timeout=timeout)
                results.append(result)
        except queue.Empty:
            pass
        return results

# Example usage
def data_generator():
    """Simulate real-time data stream"""
    import time
    texts = [
        "Breaking news: Major development in AI research",
        "Market update: Tech stocks soar",
        "Health alert: New virus strain detected",
    ]
    for text in texts:
        yield text
        time.sleep(0.5)

classifier = RealTimeClassifier(model="default")
classifier.start_processing(data_generator())

# Process results
import time
time.sleep(2)  # Wait for processing
results = classifier.get_results()

for i, result in enumerate(results):
    print(f"{i+1}. {result['category']} ({result['confidence']:.2%})")
```

### Example 12: Async Processing (Python)

```python
import asyncio
from classifications import classify

async def classify_async(text, model="default"):
    """Async classification wrapper"""
    # Simulate async operation
    loop = asyncio.get_event_loop()
    result = await loop.run_in_executor(
        None,
        classify,
        text,
        model
    )
    return result

async def process_multiple_async(texts):
    """Process multiple texts concurrently"""
    tasks = [classify_async(text) for text in texts]
    results = await asyncio.gather(*tasks)
    return results

# Usage
async def main():
    texts = [
        "First text to classify",
        "Second text to classify",
        "Third text to classify",
        "Fourth text to classify",
        "Fifth text to classify"
    ]
    
    import time
    start = time.time()
    
    results = await process_multiple_async(texts)
    
    elapsed = time.time() - start
    
    print(f"Classified {len(results)} texts in {elapsed:.2f} seconds")
    for i, result in enumerate(results):
        print(f"{i+1}. {result.result} ({result.confidence:.2%})")

# Run
asyncio.run(main())
```

---

## Integration Examples

### Example 13: Flask API Integration

```python
from flask import Flask, request, jsonify
from classifications import classify, validate_input
import logging

app = Flask(__name__)
logging.basicConfig(level=logging.INFO)

@app.route('/classify', methods=['POST'])
def classify_endpoint():
    """Classify text via REST API"""
    try:
        data = request.get_json()
        
        if not data or 'text' not in data:
            return jsonify({
                'error': 'Missing required field: text'
            }), 400
        
        text = data['text']
        model = data.get('model', 'default')
        
        # Validate input
        is_valid, error = validate_input(text)
        if not is_valid:
            return jsonify({'error': error}), 400
        
        # Classify
        result = classify(
            input_data=text,
            model=model,
            return_probabilities=data.get('return_probabilities', False)
        )
        
        response = {
            'success': True,
            'result': result.result,
            'confidence': result.confidence,
            'model': result.model
        }
        
        if data.get('return_probabilities'):
            response['probabilities'] = result.probabilities
        
        return jsonify(response), 200
        
    except Exception as e:
        logging.error(f"Classification error: {e}")
        return jsonify({
            'success': False,
            'error': str(e)
        }), 500

@app.route('/health', methods=['GET'])
def health_check():
    """Health check endpoint"""
    return jsonify({'status': 'healthy'}), 200

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### Example 14: FastAPI Integration

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field
from classifications import classify, batch_classify
from typing import Optional, List

app = FastAPI(title="Classifications API")

class ClassificationRequest(BaseModel):
    text: str = Field(..., min_length=1, max_length=10000)
    model: Optional[str] = "default"
    return_probabilities: Optional[bool] = False

class BatchClassificationRequest(BaseModel):
    texts: List[str] = Field(..., min_items=1, max_items=100)
    model: Optional[str] = "default"

class ClassificationResponse(BaseModel):
    result: str
    confidence: float
    probabilities: Optional[dict] = None

@app.post("/classify", response_model=ClassificationResponse)
async def classify_text(request: ClassificationRequest):
    """Classify a single text"""
    try:
        result = classify(
            input_data=request.text,
            model=request.model,
            return_probabilities=request.return_probabilities
        )
        
        return ClassificationResponse(
            result=result.result,
            confidence=result.confidence,
            probabilities=result.probabilities if request.return_probabilities else None
        )
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/classify/batch")
async def classify_batch(request: BatchClassificationRequest):
    """Classify multiple texts"""
    try:
        results = batch_classify(
            inputs=request.texts,
            model=request.model
        )
        
        return {
            "success": True,
            "count": len(results),
            "results": [
                {
                    "result": r.result,
                    "confidence": r.confidence
                }
                for r in results
            ]
        }
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.get("/health")
async def health_check():
    """Health check endpoint"""
    return {"status": "healthy"}
```

### Example 15: Django Integration

```python
# views.py
from django.http import JsonResponse
from django.views.decorators.csrf import csrf_exempt
from django.views.decorators.http import require_http_methods
from classifications import classify
import json

@csrf_exempt
@require_http_methods(["POST"])
def classify_view(request):
    """Django view for classification"""
    try:
        data = json.loads(request.body)
        text = data.get('text')
        
        if not text:
            return JsonResponse({
                'error': 'Text field is required'
            }, status=400)
        
        result = classify(
            input_data=text,
            model=data.get('model', 'default')
        )
        
        return JsonResponse({
            'success': True,
            'result': result.result,
            'confidence': result.confidence
        })
        
    except Exception as e:
        return JsonResponse({
            'success': False,
            'error': str(e)
        }, status=500)

# urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('api/classify', views.classify_view, name='classify'),
]
```

---

## Production Use Cases

### Example 16: Content Moderation System

```python
from classifications import classify, batch_classify
import logging

class ContentModerator:
    """Moderate user-generated content"""
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
        self.model = "content_moderation"
    
    def moderate(self, content):
        """Check if content is appropriate"""
        try:
            result = classify(
                input_data=content,
                model=self.model,
                confidence_threshold=0.7
            )
            
            is_safe = result.result in ['Safe', 'Acceptable']
            
            return {
                'approved': is_safe,
                'category': result.result,
                'confidence': result.confidence,
                'requires_review': result.confidence < 0.85
            }
            
        except Exception as e:
            self.logger.error(f"Moderation error: {e}")
            # Fail safe - require review
            return {
                'approved': False,
                'category': 'Error',
                'confidence': 0.0,
                'requires_review': True
            }
    
    def moderate_batch(self, contents):
        """Moderate multiple content items"""
        results = batch_classify(contents, model=self.model)
        
        moderated = []
        for content, result in zip(contents, results):
            moderated.append({
                'content': content[:100] + '...',
                'approved': result.result in ['Safe', 'Acceptable'],
                'category': result.result,
                'confidence': result.confidence
            })
        
        return moderated

# Usage
moderator = ContentModerator()

# Single content
user_post = "This is a user-generated post"
moderation = moderator.moderate(user_post)

if moderation['approved']:
    print("Content approved!")
else:
    print(f"Content flagged: {moderation['category']}")
    if moderation['requires_review']:
        print("Manual review required")

# Batch moderation
posts = [
    "First user post",
    "Second user post",
    "Third user post"
]

results = moderator.moderate_batch(posts)
for i, result in enumerate(results):
    status = "✓" if result['approved'] else "✗"
    print(f"{status} Post {i+1}: {result['category']} ({result['confidence']:.2%})")
```

### Example 17: Email Routing System

```python
from classifications import classify
from typing import Dict, List

class EmailRouter:
    """Automatically route emails to appropriate departments"""
    
    def __init__(self):
        self.department_mapping = {
            'Technical Support': 'support@company.com',
            'Sales': 'sales@company.com',
            'Billing': 'billing@company.com',
            'General': 'info@company.com'
        }
        self.model = "email_classifier"
    
    def route_email(self, email_content: str) -> Dict:
        """Determine which department should handle the email"""
        result = classify(
            input_data=email_content,
            model=self.model,
            return_probabilities=True
        )
        
        department = result.result
        recipient = self.department_mapping.get(department, self.department_mapping['General'])
        
        return {
            'department': department,
            'recipient': recipient,
            'confidence': result.confidence,
            'probabilities': result.probabilities,
            'priority': 'high' if result.confidence > 0.9 else 'normal'
        }
    
    def batch_route(self, emails: List[str]) -> List[Dict]:
        """Route multiple emails"""
        from collections import Counter
        
        routes = [self.route_email(email) for email in emails]
        
        # Generate routing summary
        dept_counts = Counter(r['department'] for r in routes)
        
        print(f"\nRouted {len(emails)} emails:")
        for dept, count in dept_counts.items():
            print(f"  {dept}: {count}")
        
        return routes

# Usage
router = EmailRouter()

email_text = """
I'm having trouble accessing my account. I keep getting 
an error message when I try to log in. Can you help?
"""

routing = router.route_email(email_text)
print(f"Route to: {routing['department']}")
print(f"Email: {routing['recipient']}")
print(f"Confidence: {routing['confidence']:.2%}")
print(f"Priority: {routing['priority']}")
```

### Example 18: Document Classification System

```python
from classifications import batch_classify, ResultsAggregator
import os
import glob

class DocumentClassifier:
    """Classify and organize documents"""
    
    def __init__(self, input_dir, output_dir):
        self.input_dir = input_dir
        self.output_dir = output_dir
        self.aggregator = ResultsAggregator()
    
    def classify_documents(self):
        """Classify all documents in input directory"""
        # Read all text files
        files = glob.glob(os.path.join(self.input_dir, "*.txt"))
        
        if not files:
            print("No documents found")
            return
        
        print(f"Processing {len(files)} documents...")
        
        # Read content
        documents = []
        filenames = []
        for filepath in files:
            with open(filepath, 'r', encoding='utf-8') as f:
                content = f.read()
                documents.append(content)
                filenames.append(os.path.basename(filepath))
        
        # Classify batch
        results = batch_classify(documents, model="document_classifier")
        
        # Add to aggregator
        self.aggregator.add_batch(results)
        
        # Organize files
        for filename, result in zip(filenames, results):
            self._move_file(filename, result.result, result.confidence)
        
        # Print statistics
        self._print_statistics()
    
    def _move_file(self, filename, category, confidence):
        """Move file to category folder"""
        category_dir = os.path.join(self.output_dir, category)
        os.makedirs(category_dir, exist_ok=True)
        
        src = os.path.join(self.input_dir, filename)
        dst = os.path.join(category_dir, filename)
        
        # Copy file (or move if preferred)
        import shutil
        shutil.copy2(src, dst)
        
        print(f"  {filename} → {category} ({confidence:.2%})")
    
    def _print_statistics(self):
        """Print classification statistics"""
        stats = self.aggregator.get_statistics()
        distribution = self.aggregator.get_distribution()
        
        print(f"\n=== Classification Statistics ===")
        print(f"Total documents: {stats['total']}")
        print(f"Average confidence: {stats['avg_confidence']:.2%}")
        print(f"\nCategory distribution:")
        for category, count in distribution.items():
            percentage = (count / stats['total']) * 100
            print(f"  {category}: {count} ({percentage:.1f}%)")

# Usage
classifier = DocumentClassifier(
    input_dir="./documents",
    output_dir="./classified_documents"
)

classifier.classify_documents()
```

---

## Error Handling

### Example 19: Comprehensive Error Handling

```python
from classifications import (
    classify,
    ClassificationError,
    ModelNotFoundError,
    ValidationError,
    RateLimitError
)
import time

def robust_classify(text, model="default", max_retries=3):
    """Classify with comprehensive error handling"""
    
    for attempt in range(max_retries):
        try:
            result = classify(
                input_data=text,
                model=model,
                confidence_threshold=0.5
            )
            return {
                'success': True,
                'result': result.result,
                'confidence': result.confidence
            }
            
        except ValidationError as e:
            # Input validation failed - don't retry
            return {
                'success': False,
                'error': 'validation_error',
                'message': str(e)
            }
            
        except ModelNotFoundError as e:
            # Model doesn't exist - try default model
            if model != "default":
                print(f"Model '{model}' not found, using default")
                model = "default"
                continue
            else:
                return {
                    'success': False,
                    'error': 'model_not_found',
                    'message': str(e)
                }
        
        except RateLimitError as e:
            # Rate limited - wait and retry
            wait_time = 2 ** attempt  # Exponential backoff
            print(f"Rate limited. Waiting {wait_time}s before retry...")
            time.sleep(wait_time)
            continue
            
        except ClassificationError as e:
            # General classification error - retry
            if attempt < max_retries - 1:
                print(f"Error (attempt {attempt + 1}/{max_retries}): {e}")
                time.sleep(1)
                continue
            else:
                return {
                    'success': False,
                    'error': 'classification_error',
                    'message': str(e)
                }
        
        except Exception as e:
            # Unexpected error
            return {
                'success': False,
                'error': 'unexpected_error',
                'message': str(e)
            }
    
    return {
        'success': False,
        'error': 'max_retries_exceeded',
        'message': f'Failed after {max_retries} attempts'
    }

# Usage
response = robust_classify("Sample text", model="advanced")

if response['success']:
    print(f"Result: {response['result']} ({response['confidence']:.2%})")
else:
    print(f"Error: {response['error']} - {response['message']}")
```

---

## Performance Optimization

### Example 20: Optimized Batch Processing

```python
from classifications import batch_classify
from concurrent.futures import ThreadPoolExecutor, as_completed
import time

def process_large_dataset(texts, batch_size=100):
    """Process large dataset efficiently"""
    
    def process_batch(batch):
        """Process a single batch"""
        return batch_classify(batch, model="default", parallel=True)
    
    # Split into batches
    batches = [
        texts[i:i + batch_size]
        for i in range(0, len(texts), batch_size)
    ]
    
    print(f"Processing {len(texts)} texts in {len(batches)} batches...")
    
    all_results = []
    start_time = time.time()
    
    # Process batches in parallel
    with ThreadPoolExecutor(max_workers=4) as executor:
        future_to_batch = {
            executor.submit(process_batch, batch): i
            for i, batch in enumerate(batches)
        }
        
        for future in as_completed(future_to_batch):
            batch_num = future_to_batch[future]
            try:
                results = future.result()
                all_results.extend(results)
                print(f"  Completed batch {batch_num + 1}/{len(batches)}")
            except Exception as e:
                print(f"  Error in batch {batch_num + 1}: {e}")
    
    elapsed = time.time() - start_time
    rate = len(all_results) / elapsed
    
    print(f"\nCompleted:")
    print(f"  Total: {len(all_results)} classifications")
    print(f"  Time: {elapsed:.2f} seconds")
    print(f"  Rate: {rate:.1f} classifications/second")
    
    return all_results

# Usage
import random

# Generate sample texts
texts = [f"Sample text number {i}" for i in range(1000)]

results = process_large_dataset(texts, batch_size=100)

# Analyze results
from collections import Counter
categories = Counter(r.result for r in results)
print("\nCategory distribution:")
for category, count in categories.most_common():
    print(f"  {category}: {count}")
```

---

## Additional Resources

- [API Reference](../api/README.md) - Complete API documentation
- [Functions Reference](../functions/README.md) - All available functions
- [Components Reference](../components/README.md) - UI and system components
- [Best Practices Guide](../guides/best-practices.md) - Recommended patterns
- [Integration Guide](../guides/integration.md) - Integration tutorials

---

*Need help? Check the [FAQ](../FAQ.md) or contact support.*

*Last Updated: 2025-11-19*
