# Components Reference

Complete documentation for all UI and architectural components in the Classifications project.

## Table of Contents

- [UI Components](#ui-components)
- [Data Components](#data-components)
- [Service Components](#service-components)
- [Integration Components](#integration-components)
- [Component Patterns](#component-patterns)

---

## UI Components

### ClassificationWidget

A user-friendly widget for performing classifications with real-time feedback.

**Props/Parameters**:

```typescript
interface ClassificationWidgetProps {
  model?: string;                    // Model to use (default: "default")
  theme?: "light" | "dark";          // UI theme
  showProbabilities?: boolean;       // Show probability scores
  confidenceThreshold?: number;      // Minimum confidence (0-1)
  onResult?: (result: ClassificationResult) => void;  // Callback
  placeholder?: string;              // Input placeholder text
  maxLength?: number;               // Maximum input length
}
```

**Usage Example (React)**:

```tsx
import { ClassificationWidget } from 'classifications-ui';

function App() {
  const handleResult = (result) => {
    console.log('Classification:', result);
    // Handle result
  };

  return (
    <ClassificationWidget
      model="advanced"
      theme="dark"
      showProbabilities={true}
      confidenceThreshold={0.7}
      onResult={handleResult}
      placeholder="Enter text to classify..."
      maxLength={5000}
    />
  );
}

export default App;
```

**Styling**:

```css
/* Custom styling */
.classification-widget {
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.classification-widget__input {
  font-size: 16px;
  padding: 12px;
}

.classification-widget__result {
  margin-top: 16px;
  padding: 16px;
  background: #f5f5f5;
}
```

**Features**:
- ✅ Real-time classification as you type
- ✅ Loading states and error handling
- ✅ Customizable themes
- ✅ Accessible (WCAG 2.1 AA compliant)
- ✅ Responsive design

---

### ResultDisplay

Component for displaying classification results with visualizations.

**Props/Parameters**:

```typescript
interface ResultDisplayProps {
  result: ClassificationResult;
  showChart?: boolean;              // Show probability chart
  chartType?: "bar" | "pie";        // Chart visualization type
  highlightThreshold?: number;      // Highlight high-confidence results
  compact?: boolean;                // Compact display mode
}
```

**Usage Example (React)**:

```tsx
import { ResultDisplay } from 'classifications-ui';

function ResultsPage({ classificationResult }) {
  return (
    <div>
      <h2>Classification Results</h2>
      <ResultDisplay
        result={classificationResult}
        showChart={true}
        chartType="bar"
        highlightThreshold={0.8}
        compact={false}
      />
    </div>
  );
}
```

**Usage Example (Vue)**:

```vue
<template>
  <div>
    <h2>Classification Results</h2>
    <ResultDisplay
      :result="classificationResult"
      :show-chart="true"
      chart-type="bar"
      :highlight-threshold="0.8"
    />
  </div>
</template>

<script>
import { ResultDisplay } from 'classifications-ui';

export default {
  components: { ResultDisplay },
  data() {
    return {
      classificationResult: null
    };
  }
};
</script>
```

---

### ModelSelector

Dropdown component for selecting classification models.

**Props/Parameters**:

```typescript
interface ModelSelectorProps {
  models?: ModelInfo[];             // Available models (auto-fetched if not provided)
  defaultModel?: string;            // Default selected model
  onChange?: (model: string) => void;  // Selection callback
  showDescription?: boolean;        // Show model descriptions
  groupByCategory?: boolean;        // Group models by category
}
```

**Usage Example**:

```tsx
import { ModelSelector } from 'classifications-ui';

function Settings() {
  const [selectedModel, setSelectedModel] = useState('default');

  return (
    <div>
      <label>Choose Classification Model:</label>
      <ModelSelector
        defaultModel={selectedModel}
        onChange={setSelectedModel}
        showDescription={true}
        groupByCategory={true}
      />
      <p>Selected: {selectedModel}</p>
    </div>
  );
}
```

---

### BatchUploader

Component for uploading and classifying multiple items at once.

**Props/Parameters**:

```typescript
interface BatchUploaderProps {
  model?: string;                   // Model to use
  maxFiles?: number;                // Maximum number of files
  acceptedFormats?: string[];       // Accepted file formats
  onComplete?: (results: ClassificationResult[]) => void;
  onProgress?: (progress: number) => void;  // Progress callback (0-100)
  parallel?: boolean;               // Process files in parallel
}
```

**Usage Example**:

```tsx
import { BatchUploader } from 'classifications-ui';

function BatchClassify() {
  const handleComplete = (results) => {
    console.log(`Classified ${results.length} items`);
    // Process results
  };

  const handleProgress = (progress) => {
    console.log(`Progress: ${progress}%`);
  };

  return (
    <div>
      <h2>Batch Classification</h2>
      <BatchUploader
        model="advanced"
        maxFiles={100}
        acceptedFormats={['.txt', '.csv', '.json']}
        onComplete={handleComplete}
        onProgress={handleProgress}
        parallel={true}
      />
    </div>
  );
}
```

---

## Data Components

### ClassificationCache

Component for caching classification results to improve performance.

**API**:

```python
class ClassificationCache:
    def __init__(
        self,
        max_size: int = 1000,
        ttl: int = 3600,  # seconds
        storage: str = "memory"  # "memory" or "redis"
    ):
        pass
    
    def get(self, key: str) -> ClassificationResult | None:
        """Retrieve cached result"""
        pass
    
    def set(self, key: str, result: ClassificationResult) -> None:
        """Store result in cache"""
        pass
    
    def clear(self) -> None:
        """Clear all cached results"""
        pass
    
    def stats(self) -> dict:
        """Get cache statistics"""
        pass
```

**Usage Example**:

```python
from classifications import classify, ClassificationCache

# Initialize cache
cache = ClassificationCache(
    max_size=5000,
    ttl=3600,  # 1 hour
    storage="memory"
)

def cached_classify(text: str, model: str = "default") -> ClassificationResult:
    """Classify with caching"""
    cache_key = f"{model}:{hash(text)}"
    
    # Check cache
    cached_result = cache.get(cache_key)
    if cached_result:
        print("Cache hit!")
        return cached_result
    
    # Perform classification
    result = classify(text, model=model)
    
    # Store in cache
    cache.set(cache_key, result)
    
    return result

# Usage
result = cached_classify("Sample text")  # Performs classification
result = cached_classify("Sample text")  # Uses cache

# Get statistics
stats = cache.stats()
print(f"Hit rate: {stats['hit_rate']:.2%}")
```

---

### DataLoader

Component for loading and preprocessing data from various sources.

**API**:

```python
class DataLoader:
    def __init__(
        self,
        batch_size: int = 32,
        preprocess: bool = True,
        shuffle: bool = False
    ):
        pass
    
    def load_from_file(self, filepath: str) -> Iterator[Any]:
        """Load data from file"""
        pass
    
    def load_from_database(self, query: str, **kwargs) -> Iterator[Any]:
        """Load data from database"""
        pass
    
    def load_from_api(self, url: str, **kwargs) -> Iterator[Any]:
        """Load data from API"""
        pass
```

**Usage Example**:

```python
from classifications import DataLoader, batch_classify

# Initialize loader
loader = DataLoader(
    batch_size=50,
    preprocess=True,
    shuffle=False
)

# Load from CSV file
data = loader.load_from_file("data/inputs.csv")

# Process in batches
all_results = []
for batch in data:
    results = batch_classify(batch)
    all_results.extend(results)

print(f"Classified {len(all_results)} items")
```

---

### ResultsAggregator

Component for aggregating and analyzing classification results.

**API**:

```python
class ResultsAggregator:
    def __init__(self):
        self.results: list[ClassificationResult] = []
    
    def add(self, result: ClassificationResult) -> None:
        """Add a result to the aggregator"""
        pass
    
    def add_batch(self, results: list[ClassificationResult]) -> None:
        """Add multiple results"""
        pass
    
    def get_statistics(self) -> dict:
        """Get statistical summary"""
        pass
    
    def get_distribution(self) -> dict[str, int]:
        """Get category distribution"""
        pass
    
    def filter_by_confidence(self, min_confidence: float) -> list[ClassificationResult]:
        """Filter results by confidence threshold"""
        pass
    
    def export_to_csv(self, filepath: str) -> None:
        """Export results to CSV"""
        pass
```

**Usage Example**:

```python
from classifications import batch_classify, ResultsAggregator

# Classify multiple items
texts = ["text1", "text2", "text3", ...]
results = batch_classify(texts)

# Aggregate results
aggregator = ResultsAggregator()
aggregator.add_batch(results)

# Get statistics
stats = aggregator.get_statistics()
print(f"Total: {stats['total']}")
print(f"Average confidence: {stats['avg_confidence']:.2f}")

# Get distribution
distribution = aggregator.get_distribution()
for category, count in distribution.items():
    print(f"{category}: {count}")

# Filter high-confidence results
high_conf = aggregator.filter_by_confidence(0.8)
print(f"High confidence: {len(high_conf)}")

# Export results
aggregator.export_to_csv("results/classifications.csv")
```

---

## Service Components

### ClassificationService

Main service component for managing classification operations.

**API**:

```python
class ClassificationService:
    def __init__(
        self,
        api_key: str = None,
        base_url: str = None,
        timeout: int = 30,
        retry_config: dict = None
    ):
        pass
    
    def classify(
        self,
        input_data: str | dict,
        model: str = "default",
        **options
    ) -> ClassificationResult:
        """Perform classification"""
        pass
    
    def batch_classify(
        self,
        inputs: list,
        model: str = "default",
        **options
    ) -> list[ClassificationResult]:
        """Batch classification"""
        pass
    
    def get_models(self) -> list[ModelInfo]:
        """Get available models"""
        pass
    
    def health_check(self) -> dict:
        """Check service health"""
        pass
```

**Usage Example**:

```python
from classifications import ClassificationService

# Initialize service
service = ClassificationService(
    api_key="your_api_key",
    timeout=30,
    retry_config={
        'max_retries': 3,
        'backoff_factor': 2
    }
)

# Check health
health = service.health_check()
if health['status'] == 'healthy':
    # Perform classification
    result = service.classify(
        input_data="Sample text",
        model="advanced"
    )
    print(f"Result: {result.result}")

# Batch operation
results = service.batch_classify(
    inputs=["text1", "text2", "text3"],
    model="default"
)

# Get available models
models = service.get_models()
for model in models:
    print(f"Model: {model.name} (v{model.version})")
```

---

### ModelManager

Component for managing classification models (loading, updating, versioning).

**API**:

```python
class ModelManager:
    def __init__(self, models_directory: str = "./models"):
        pass
    
    def load_model(self, model_name: str) -> Model:
        """Load a model"""
        pass
    
    def unload_model(self, model_name: str) -> None:
        """Unload a model from memory"""
        pass
    
    def update_model(self, model_name: str, source: str) -> None:
        """Update model to latest version"""
        pass
    
    def list_loaded_models(self) -> list[str]:
        """List currently loaded models"""
        pass
    
    def get_model_info(self, model_name: str) -> ModelInfo:
        """Get model information"""
        pass
```

**Usage Example**:

```python
from classifications import ModelManager, classify

# Initialize manager
manager = ModelManager(models_directory="./models")

# Load models
manager.load_model("default")
manager.load_model("advanced")

# List loaded models
loaded = manager.list_loaded_models()
print(f"Loaded models: {', '.join(loaded)}")

# Get model info
info = manager.get_model_info("advanced")
print(f"Model: {info.name}")
print(f"Version: {info.version}")
print(f"Accuracy: {info.performance['accuracy']}")

# Update model
manager.update_model("advanced", source="https://models.example.com/advanced_v2")

# Unload when done
manager.unload_model("default")
```

---

## Integration Components

### WebhookHandler

Component for handling webhook events from the Classifications API.

**API**:

```python
class WebhookHandler:
    def __init__(self, secret_key: str):
        self.secret_key = secret_key
    
    def verify_signature(self, payload: str, signature: str) -> bool:
        """Verify webhook signature"""
        pass
    
    def handle_event(self, event_type: str, data: dict) -> None:
        """Handle webhook event"""
        pass
    
    def register_handler(
        self,
        event_type: str,
        callback: Callable[[dict], None]
    ) -> None:
        """Register event handler"""
        pass
```

**Usage Example (Flask)**:

```python
from flask import Flask, request
from classifications import WebhookHandler

app = Flask(__name__)
webhook_handler = WebhookHandler(secret_key="your_webhook_secret")

# Register event handlers
@webhook_handler.register_handler("classification.created")
def on_classification_created(data):
    print(f"New classification: {data['classification_id']}")
    # Process event

@webhook_handler.register_handler("batch.completed")
def on_batch_completed(data):
    print(f"Batch {data['batch_id']} completed")
    # Process event

@app.route('/webhook', methods=['POST'])
def webhook():
    payload = request.get_data(as_text=True)
    signature = request.headers.get('X-Webhook-Signature')
    
    # Verify signature
    if not webhook_handler.verify_signature(payload, signature):
        return 'Invalid signature', 401
    
    # Handle event
    event = request.json
    webhook_handler.handle_event(event['event'], event['data'])
    
    return 'OK', 200

if __name__ == '__main__':
    app.run()
```

---

### StreamProcessor

Component for processing classification streams in real-time.

**API**:

```python
class StreamProcessor:
    def __init__(
        self,
        model: str = "default",
        buffer_size: int = 10,
        flush_interval: float = 1.0
    ):
        pass
    
    def process_stream(
        self,
        stream: Iterator[str],
        callback: Callable[[ClassificationResult], None]
    ) -> None:
        """Process stream of inputs"""
        pass
    
    def start(self) -> None:
        """Start stream processing"""
        pass
    
    def stop(self) -> None:
        """Stop stream processing"""
        pass
```

**Usage Example**:

```python
from classifications import StreamProcessor
import time

def handle_result(result):
    """Callback for each result"""
    print(f"Classified: {result.result} (confidence: {result.confidence})")
    # Store or process result

# Initialize processor
processor = StreamProcessor(
    model="default",
    buffer_size=20,
    flush_interval=0.5
)

# Simulate data stream
def data_stream():
    """Generator that yields data"""
    while True:
        # Fetch data from source (API, queue, file, etc.)
        data = fetch_next_item()
        if data:
            yield data
        else:
            time.sleep(0.1)

# Process stream
processor.process_stream(
    stream=data_stream(),
    callback=handle_result
)
```

---

## Component Patterns

### Provider Pattern (React)

```tsx
import { ClassificationProvider, useClassification } from 'classifications-ui';

// App level
function App() {
  return (
    <ClassificationProvider
      apiKey="your_api_key"
      defaultModel="default"
    >
      <Dashboard />
    </ClassificationProvider>
  );
}

// Component level
function Dashboard() {
  const { classify, loading, error, result } = useClassification();

  const handleSubmit = async (text) => {
    await classify(text, { model: 'advanced' });
  };

  return (
    <div>
      {loading && <Spinner />}
      {error && <ErrorMessage error={error} />}
      {result && <ResultDisplay result={result} />}
      <InputForm onSubmit={handleSubmit} />
    </div>
  );
}
```

### Builder Pattern (Python)

```python
from classifications import ClassificationBuilder

# Build complex classification pipelines
result = (
    ClassificationBuilder()
    .with_input("Sample text to classify")
    .with_model("advanced")
    .with_preprocessing(
        lowercase=True,
        remove_stopwords=True
    )
    .with_confidence_threshold(0.8)
    .with_cache(ttl=3600)
    .with_retry(max_attempts=3)
    .execute()
)

print(f"Result: {result.result}")
```

### Observer Pattern

```python
from classifications import ClassificationObserver

class ResultLogger(ClassificationObserver):
    def on_classification_start(self, input_data):
        print(f"Starting classification: {input_data[:50]}...")
    
    def on_classification_complete(self, result):
        print(f"Completed: {result.result} ({result.confidence})")
    
    def on_classification_error(self, error):
        print(f"Error: {error}")

# Register observer
logger = ResultLogger()
classifier = ClassificationService()
classifier.register_observer(logger)

# Classifications will trigger observer methods
result = classifier.classify("Sample text")
```

---

## Testing Components

All components include comprehensive test utilities:

```python
from classifications.testing import (
    MockClassificationService,
    create_mock_result,
    ClassificationTestCase
)

# Mock service for testing
class TestMyApp(ClassificationTestCase):
    def setUp(self):
        self.service = MockClassificationService()
        self.service.set_mock_result(
            create_mock_result(
                result="Technology",
                confidence=0.95
            )
        )
    
    def test_classification(self):
        result = self.service.classify("test input")
        self.assertEqual(result.result, "Technology")
        self.assertEqual(result.confidence, 0.95)
```

---

## Accessibility

All UI components follow WCAG 2.1 Level AA standards:

- ✅ Keyboard navigation support
- ✅ Screen reader compatible
- ✅ Proper ARIA labels
- ✅ High contrast mode support
- ✅ Focus indicators
- ✅ Skip links for navigation

---

## Browser Support

| Browser | Version |
|---------|---------|
| Chrome | Last 2 versions |
| Firefox | Last 2 versions |
| Safari | Last 2 versions |
| Edge | Last 2 versions |

---

For more examples and integration guides, see:
- [Examples](../examples/README.md)
- [Integration Guide](../guides/integration.md)
- [API Reference](../api/README.md)

---

*Last Updated: 2025-11-19*
