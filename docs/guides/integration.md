# Integration Guide

Step-by-step guide for integrating Classifications into your applications.

## Table of Contents

- [Web Frameworks](#web-frameworks)
- [Mobile Apps](#mobile-apps)
- [CI/CD Integration](#cicd-integration)
- [Cloud Platforms](#cloud-platforms)
- [Monitoring Integration](#monitoring-integration)

---

## Web Frameworks

### Flask (Python)

```python
from flask import Flask, request, jsonify
from classifications import classify, validate_input
import logging

app = Flask(__name__)
logging.basicConfig(level=logging.INFO)

@app.route('/api/classify', methods=['POST'])
def classify_endpoint():
    """Classification endpoint"""
    try:
        data = request.get_json()
        text = data.get('text', '')
        
        # Validate
        is_valid, error = validate_input(text)
        if not is_valid:
            return jsonify({'error': error}), 400
        
        # Classify
        result = classify(text, model=data.get('model', 'default'))
        
        return jsonify({
            'success': True,
            'result': result.result,
            'confidence': result.confidence
        })
    except Exception as e:
        app.logger.error(f"Error: {e}")
        return jsonify({'error': str(e)}), 500

if __name__ == '__main__':
    app.run(debug=False, host='0.0.0.0', port=5000)
```

### FastAPI (Python)

```python
from fastapi import FastAPI, HTTPException, BackgroundTasks
from pydantic import BaseModel
from classifications import classify, batch_classify
from typing import List, Optional

app = FastAPI(title="Classifications API")

class ClassifyRequest(BaseModel):
    text: str
    model: Optional[str] = "default"

class BatchClassifyRequest(BaseModel):
    texts: List[str]
    model: Optional[str] = "default"

@app.post("/classify")
async def classify_text(request: ClassifyRequest):
    """Classify single text"""
    try:
        result = classify(request.text, model=request.model)
        return {
            "success": True,
            "result": result.result,
            "confidence": result.confidence
        }
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/classify/batch")
async def classify_batch(request: BatchClassifyRequest):
    """Classify multiple texts"""
    results = batch_classify(request.texts, model=request.model)
    return {
        "success": True,
        "count": len(results),
        "results": [
            {"result": r.result, "confidence": r.confidence}
            for r in results
        ]
    }

@app.get("/health")
async def health_check():
    return {"status": "healthy"}
```

### Express.js (Node.js)

```javascript
const express = require('express');
const { classify, batchClassify } = require('classifications-sdk');

const app = express();
app.use(express.json());

// Single classification
app.post('/api/classify', async (req, res) => {
  try {
    const { text, model = 'default' } = req.body;
    
    if (!text) {
      return res.status(400).json({ error: 'Text is required' });
    }
    
    const result = await classify({
      inputData: text,
      model: model
    });
    
    res.json({
      success: true,
      result: result.result,
      confidence: result.confidence
    });
  } catch (error) {
    console.error('Classification error:', error);
    res.status(500).json({ error: error.message });
  }
});

// Batch classification
app.post('/api/classify/batch', async (req, res) => {
  try {
    const { texts, model = 'default' } = req.body;
    
    const results = await batchClassify({
      inputs: texts,
      model: model
    });
    
    res.json({
      success: true,
      count: results.length,
      results: results.map(r => ({
        result: r.result,
        confidence: r.confidence
      }))
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### Django (Python)

```python
# views.py
from django.http import JsonResponse
from django.views.decorators.csrf import csrf_exempt
from django.views.decorators.http import require_http_methods
from classifications import classify
import json
import logging

logger = logging.getLogger(__name__)

@csrf_exempt
@require_http_methods(["POST"])
def classify_view(request):
    try:
        data = json.loads(request.body)
        text = data.get('text')
        model = data.get('model', 'default')
        
        if not text:
            return JsonResponse({
                'error': 'Text field is required'
            }, status=400)
        
        result = classify(text, model=model)
        
        return JsonResponse({
            'success': True,
            'result': result.result,
            'confidence': result.confidence
        })
    except Exception as e:
        logger.error(f"Classification error: {e}")
        return JsonResponse({
            'error': str(e)
        }, status=500)

# urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('api/classify/', views.classify_view, name='classify'),
]
```

---

## Mobile Apps

### iOS (Swift)

```swift
import Foundation

struct ClassificationRequest: Codable {
    let text: String
    let model: String
}

struct ClassificationResult: Codable {
    let success: Bool
    let result: String
    let confidence: Double
}

class ClassificationService {
    private let apiKey: String
    private let baseURL = "https://api.classifications.example/v1"
    
    init(apiKey: String) {
        self.apiKey = apiKey
    }
    
    func classify(text: String, model: String = "default", 
                  completion: @escaping (Result<ClassificationResult, Error>) -> Void) {
        
        guard let url = URL(string: "\(baseURL)/classifications") else {
            completion(.failure(NSError(domain: "Invalid URL", code: -1)))
            return
        }
        
        var request = URLRequest(url: url)
        request.httpMethod = "POST"
        request.setValue("Bearer \(apiKey)", forHTTPHeaderField: "Authorization")
        request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        
        let requestBody = ClassificationRequest(text: text, model: model)
        request.httpBody = try? JSONEncoder().encode(requestBody)
        
        URLSession.shared.dataTask(with: request) { data, response, error in
            if let error = error {
                completion(.failure(error))
                return
            }
            
            guard let data = data else {
                completion(.failure(NSError(domain: "No data", code: -1)))
                return
            }
            
            do {
                let result = try JSONDecoder().decode(ClassificationResult.self, from: data)
                completion(.success(result))
            } catch {
                completion(.failure(error))
            }
        }.resume()
    }
}

// Usage
let service = ClassificationService(apiKey: "your_api_key")
service.classify(text: "Sample text") { result in
    switch result {
    case .success(let classification):
        print("Result: \(classification.result)")
        print("Confidence: \(classification.confidence)")
    case .failure(let error):
        print("Error: \(error)")
    }
}
```

### Android (Kotlin)

```kotlin
import retrofit2.Retrofit
import retrofit2.converter.gson.GsonConverterFactory
import retrofit2.http.*

data class ClassificationRequest(
    val text: String,
    val model: String = "default"
)

data class ClassificationResult(
    val success: Boolean,
    val result: String,
    val confidence: Double
)

interface ClassificationAPI {
    @POST("classifications")
    suspend fun classify(
        @Header("Authorization") auth: String,
        @Body request: ClassificationRequest
    ): ClassificationResult
}

class ClassificationService(private val apiKey: String) {
    private val api: ClassificationAPI
    
    init {
        val retrofit = Retrofit.Builder()
            .baseUrl("https://api.classifications.example/v1/")
            .addConverterFactory(GsonConverterFactory.create())
            .build()
        
        api = retrofit.create(ClassificationAPI::class.java)
    }
    
    suspend fun classify(text: String, model: String = "default"): ClassificationResult {
        return api.classify(
            auth = "Bearer $apiKey",
            request = ClassificationRequest(text, model)
        )
    }
}

// Usage
val service = ClassificationService("your_api_key")

lifecycleScope.launch {
    try {
        val result = service.classify("Sample text")
        println("Result: ${result.result}")
        println("Confidence: ${result.confidence}")
    } catch (e: Exception) {
        println("Error: ${e.message}")
    }
}
```

---

## CI/CD Integration

### GitHub Actions

```yaml
# .github/workflows/classify.yml
name: Content Classification

on:
  pull_request:
    types: [opened, edited]
  issues:
    types: [opened, edited]

jobs:
  classify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2
      
      - name: Setup Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.9'
      
      - name: Install dependencies
        run: pip install classifications-sdk
      
      - name: Classify content
        env:
          CLASSIFICATIONS_API_KEY: ${{ secrets.CLASSIFICATIONS_API_KEY }}
        run: |
          python - <<EOF
          from classifications import classify
          import os
          
          # Get issue/PR body
          content = "${{ github.event.issue.body || github.event.pull_request.body }}"
          
          result = classify(content)
          
          print(f"Category: {result.result}")
          print(f"Confidence: {result.confidence}")
          
          # Add label based on classification
          if result.confidence > 0.8:
              print(f"::set-output name=label::{result.result}")
          EOF
      
      - name: Add label
        uses: actions/github-script@v5
        with:
          script: |
            github.rest.issues.addLabels({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              labels: ['${{ steps.classify.outputs.label }}']
            })
```

### GitLab CI

```yaml
# .gitlab-ci.yml
classify:
  stage: test
  image: python:3.9
  script:
    - pip install classifications-sdk
    - python classify_commits.py
  only:
    - merge_requests

# classify_commits.py
from classifications import classify
import os
import gitlab

gl = gitlab.Gitlab(os.environ['CI_SERVER_URL'], private_token=os.environ['GITLAB_TOKEN'])
project = gl.projects.get(os.environ['CI_PROJECT_ID'])
mr = project.mergerequests.get(os.environ['CI_MERGE_REQUEST_IID'])

# Classify MR description
result = classify(mr.description)

# Add label
mr.labels.append(result.result)
mr.save()

print(f"Classified as: {result.result} ({result.confidence:.2%})")
```

---

## Cloud Platforms

### AWS Lambda

```python
import json
from classifications import classify

def lambda_handler(event, context):
    """AWS Lambda function for classification"""
    try:
        # Parse input
        body = json.loads(event['body'])
        text = body.get('text', '')
        model = body.get('model', 'default')
        
        # Classify
        result = classify(text, model=model)
        
        return {
            'statusCode': 200,
            'headers': {
                'Content-Type': 'application/json',
                'Access-Control-Allow-Origin': '*'
            },
            'body': json.dumps({
                'success': True,
                'result': result.result,
                'confidence': result.confidence
            })
        }
    except Exception as e:
        return {
            'statusCode': 500,
            'body': json.dumps({'error': str(e)})
        }
```

### Google Cloud Functions

```python
from classifications import classify
import functions_framework

@functions_framework.http
def classify_text(request):
    """Google Cloud Function for classification"""
    request_json = request.get_json()
    
    if not request_json or 'text' not in request_json:
        return {'error': 'Missing text field'}, 400
    
    try:
        result = classify(
            request_json['text'],
            model=request_json.get('model', 'default')
        )
        
        return {
            'success': True,
            'result': result.result,
            'confidence': result.confidence
        }
    except Exception as e:
        return {'error': str(e)}, 500
```

### Azure Functions

```python
import azure.functions as func
from classifications import classify
import json

def main(req: func.HttpRequest) -> func.HttpResponse:
    """Azure Function for classification"""
    try:
        req_body = req.get_json()
        text = req_body.get('text')
        model = req_body.get('model', 'default')
        
        if not text:
            return func.HttpResponse(
                json.dumps({'error': 'Missing text field'}),
                status_code=400
            )
        
        result = classify(text, model=model)
        
        return func.HttpResponse(
            json.dumps({
                'success': True,
                'result': result.result,
                'confidence': result.confidence
            }),
            mimetype='application/json'
        )
    except Exception as e:
        return func.HttpResponse(
            json.dumps({'error': str(e)}),
            status_code=500
        )
```

---

## Monitoring Integration

### Datadog

```python
from datadog import initialize, statsd
from classifications import classify
import time

# Initialize Datadog
initialize(
    api_key=os.environ.get('DATADOG_API_KEY'),
    app_key=os.environ.get('DATADOG_APP_KEY')
)

def classify_with_metrics(text, model='default'):
    """Classify with Datadog monitoring"""
    start_time = time.time()
    
    try:
        result = classify(text, model=model)
        
        # Record metrics
        latency = time.time() - start_time
        statsd.histogram('classification.latency', latency)
        statsd.increment('classification.success')
        statsd.histogram('classification.confidence', result.confidence)
        
        # Tag by category
        statsd.increment(f'classification.category.{result.result}')
        
        return result
    except Exception as e:
        statsd.increment('classification.error')
        raise
```

### Prometheus

```python
from prometheus_client import Counter, Histogram, start_http_server
from classifications import classify
import time

# Define metrics
classification_requests = Counter(
    'classification_requests_total',
    'Total classification requests',
    ['model', 'status']
)

classification_latency = Histogram(
    'classification_latency_seconds',
    'Classification latency'
)

classification_confidence = Histogram(
    'classification_confidence',
    'Classification confidence scores'
)

def classify_with_metrics(text, model='default'):
    """Classify with Prometheus monitoring"""
    with classification_latency.time():
        try:
            result = classify(text, model=model)
            
            classification_requests.labels(
                model=model,
                status='success'
            ).inc()
            
            classification_confidence.observe(result.confidence)
            
            return result
        except Exception as e:
            classification_requests.labels(
                model=model,
                status='error'
            ).inc()
            raise

# Start metrics server
start_http_server(8000)
```

---

## Additional Resources

- [API Reference](../api/README.md)
- [Examples](../examples/README.md)
- [Best Practices](./best-practices.md)

---

*Last Updated: 2025-11-19*
