# Functions Reference

Comprehensive documentation for all public functions in the Classifications project.

## Table of Contents

- [Core Functions](#core-functions)
- [Utility Functions](#utility-functions)
- [Helper Functions](#helper-functions)
- [Data Processing Functions](#data-processing-functions)
- [Validation Functions](#validation-functions)

---

## Core Functions

### classify()

Classify input data using the specified model and options.

**Signature**:
```python
def classify(
    input_data: str | dict,
    model: str = "default",
    confidence_threshold: float = 0.5,
    return_probabilities: bool = False,
    **kwargs
) -> ClassificationResult
```

**Parameters**:
- `input_data` (str | dict): The data to classify. Can be a string or structured data.
- `model` (str, optional): Model identifier to use for classification. Defaults to "default".
- `confidence_threshold` (float, optional): Minimum confidence score (0.0-1.0). Defaults to 0.5.
- `return_probabilities` (bool, optional): Whether to return probability scores for all categories. Defaults to False.
- `**kwargs`: Additional model-specific parameters.

**Returns**:
- `ClassificationResult`: Object containing classification results
  - `result` (str): The predicted category
  - `confidence` (float): Confidence score
  - `probabilities` (dict): Probability scores for all categories (if requested)
  - `metadata` (dict): Additional classification metadata

**Raises**:
- `ValueError`: If input_data is empty or invalid
- `ModelNotFoundError`: If specified model doesn't exist
- `ClassificationError`: If classification fails

**Example**:

```python
from classifications import classify

# Basic usage
result = classify("This is a sample text")
print(f"Category: {result.result}")
print(f"Confidence: {result.confidence}")

# With options
result = classify(
    input_data="Another sample text",
    model="advanced",
    confidence_threshold=0.8,
    return_probabilities=True
)

print(f"Category: {result.result}")
print(f"Confidence: {result.confidence}")
print(f"All probabilities: {result.probabilities}")

# Output:
# Category: Technology
# Confidence: 0.95
# All probabilities: {'Technology': 0.95, 'Science': 0.03, 'Business': 0.02}
```

**Advanced Usage**:

```python
# Batch processing with error handling
texts = [
    "First text to classify",
    "Second text to classify",
    "Third text to classify"
]

results = []
for text in texts:
    try:
        result = classify(
            input_data=text,
            model="advanced",
            confidence_threshold=0.7
        )
        results.append(result)
    except ClassificationError as e:
        print(f"Error classifying '{text}': {e}")
        continue

# Filter high-confidence results
high_confidence = [r for r in results if r.confidence > 0.9]
print(f"Found {len(high_confidence)} high-confidence classifications")
```

---

### batch_classify()

Classify multiple inputs in a single operation for improved performance.

**Signature**:
```python
def batch_classify(
    inputs: list[str | dict],
    model: str = "default",
    confidence_threshold: float = 0.5,
    parallel: bool = True,
    max_workers: int = 4
) -> list[ClassificationResult]
```

**Parameters**:
- `inputs` (list): List of input data to classify
- `model` (str, optional): Model to use for all classifications
- `confidence_threshold` (float, optional): Minimum confidence score
- `parallel` (bool, optional): Whether to process in parallel. Defaults to True.
- `max_workers` (int, optional): Maximum parallel workers. Defaults to 4.

**Returns**:
- `list[ClassificationResult]`: List of classification results in the same order as inputs

**Example**:

```python
from classifications import batch_classify

inputs = [
    "Text about artificial intelligence",
    "Article about stock markets",
    "Post about medical research"
]

results = batch_classify(
    inputs=inputs,
    model="default",
    confidence_threshold=0.7,
    parallel=True
)

for i, result in enumerate(results):
    print(f"Input {i}: {result.result} (confidence: {result.confidence})")

# Output:
# Input 0: Technology (confidence: 0.92)
# Input 1: Business (confidence: 0.88)
# Input 2: Science (confidence: 0.94)
```

---

## Utility Functions

### load_model()

Load a classification model from file or remote source.

**Signature**:
```python
def load_model(
    model_path: str,
    cache: bool = True,
    device: str = "auto"
) -> Model
```

**Parameters**:
- `model_path` (str): Path to model file or model identifier
- `cache` (bool, optional): Whether to cache the loaded model. Defaults to True.
- `device` (str, optional): Device to load model on ('cpu', 'gpu', 'auto'). Defaults to 'auto'.

**Returns**:
- `Model`: Loaded model instance

**Raises**:
- `FileNotFoundError`: If model file doesn't exist
- `InvalidModelError`: If model file is corrupted or invalid

**Example**:

```python
from classifications import load_model, classify

# Load custom model
model = load_model("path/to/custom_model.pkl")

# Use loaded model
result = classify(
    input_data="Sample text",
    model=model
)
```

---

### get_available_models()

Get list of all available classification models.

**Signature**:
```python
def get_available_models() -> list[ModelInfo]
```

**Returns**:
- `list[ModelInfo]`: List of available models with metadata
  - `name` (str): Model identifier
  - `description` (str): Model description
  - `version` (str): Model version
  - `categories` (list): Supported categories
  - `performance` (dict): Performance metrics

**Example**:

```python
from classifications import get_available_models

models = get_available_models()

for model in models:
    print(f"Model: {model.name}")
    print(f"Description: {model.description}")
    print(f"Version: {model.version}")
    print(f"Categories: {', '.join(model.categories)}")
    print(f"Accuracy: {model.performance.get('accuracy', 'N/A')}")
    print("---")
```

---

## Helper Functions

### preprocess_text()

Preprocess text data for classification.

**Signature**:
```python
def preprocess_text(
    text: str,
    lowercase: bool = True,
    remove_punctuation: bool = False,
    remove_stopwords: bool = False,
    lemmatize: bool = False
) -> str
```

**Parameters**:
- `text` (str): Input text to preprocess
- `lowercase` (bool, optional): Convert to lowercase. Defaults to True.
- `remove_punctuation` (bool, optional): Remove punctuation marks. Defaults to False.
- `remove_stopwords` (bool, optional): Remove common stopwords. Defaults to False.
- `lemmatize` (bool, optional): Apply lemmatization. Defaults to False.

**Returns**:
- `str`: Preprocessed text

**Example**:

```python
from classifications import preprocess_text, classify

raw_text = "This is a SAMPLE Text with Punctuation!!!"

# Basic preprocessing
processed = preprocess_text(raw_text)
print(processed)  # "this is a sample text with punctuation!!!"

# Advanced preprocessing
processed = preprocess_text(
    text=raw_text,
    lowercase=True,
    remove_punctuation=True,
    remove_stopwords=True,
    lemmatize=True
)
print(processed)  # "sample text punctuation"

# Use with classification
result = classify(processed)
```

---

### validate_input()

Validate input data before classification.

**Signature**:
```python
def validate_input(
    input_data: Any,
    min_length: int = 1,
    max_length: int = 10000,
    allowed_types: list[type] = None
) -> tuple[bool, str]
```

**Parameters**:
- `input_data` (Any): Data to validate
- `min_length` (int, optional): Minimum length requirement. Defaults to 1.
- `max_length` (int, optional): Maximum length requirement. Defaults to 10000.
- `allowed_types` (list[type], optional): List of allowed types. Defaults to [str, dict].

**Returns**:
- `tuple[bool, str]`: (is_valid, error_message)
  - `is_valid` (bool): Whether input is valid
  - `error_message` (str): Error description if invalid, empty string otherwise

**Example**:

```python
from classifications import validate_input, classify

user_input = "Some text to classify"

is_valid, error = validate_input(
    input_data=user_input,
    min_length=5,
    max_length=1000
)

if is_valid:
    result = classify(user_input)
    print(f"Classification: {result.result}")
else:
    print(f"Invalid input: {error}")
```

---

## Data Processing Functions

### extract_features()

Extract features from raw input data for classification.

**Signature**:
```python
def extract_features(
    input_data: str | dict,
    feature_set: str = "default",
    normalize: bool = True
) -> np.ndarray
```

**Parameters**:
- `input_data` (str | dict): Raw input data
- `feature_set` (str, optional): Feature extraction method. Defaults to "default".
- `normalize` (bool, optional): Whether to normalize features. Defaults to True.

**Returns**:
- `np.ndarray`: Extracted feature vector

**Example**:

```python
from classifications import extract_features, load_model

text = "Sample text for feature extraction"

# Extract default features
features = extract_features(text)
print(f"Feature vector shape: {features.shape}")

# Extract with custom feature set
features = extract_features(
    input_data=text,
    feature_set="advanced",
    normalize=True
)

# Use features directly with model
model = load_model("custom_model.pkl")
prediction = model.predict(features)
```

---

### transform_data()

Transform data into the required format for classification.

**Signature**:
```python
def transform_data(
    data: Any,
    target_format: str = "tensor",
    dtype: str = "float32"
) -> Any
```

**Parameters**:
- `data` (Any): Input data to transform
- `target_format` (str, optional): Target format ('tensor', 'array', 'dict'). Defaults to "tensor".
- `dtype` (str, optional): Data type for numeric conversions. Defaults to "float32".

**Returns**:
- `Any`: Transformed data in target format

**Example**:

```python
from classifications import transform_data

# Transform to tensor
data = ["text1", "text2", "text3"]
tensor_data = transform_data(data, target_format="tensor")

# Transform to numpy array
array_data = transform_data(data, target_format="array")
```

---

## Validation Functions

### check_model_compatibility()

Check if input data is compatible with specified model.

**Signature**:
```python
def check_model_compatibility(
    input_data: Any,
    model: str | Model
) -> tuple[bool, list[str]]
```

**Parameters**:
- `input_data` (Any): Input data to check
- `model` (str | Model): Model name or instance

**Returns**:
- `tuple[bool, list[str]]`: (is_compatible, warnings)
  - `is_compatible` (bool): Whether data is compatible
  - `warnings` (list[str]): List of compatibility warnings

**Example**:

```python
from classifications import check_model_compatibility, classify

input_text = "Sample text"
model_name = "advanced"

is_compatible, warnings = check_model_compatibility(input_text, model_name)

if is_compatible:
    if warnings:
        print("Warnings:", warnings)
    result = classify(input_text, model=model_name)
else:
    print("Input not compatible with model")
```

---

### verify_confidence()

Verify that confidence scores are within acceptable ranges.

**Signature**:
```python
def verify_confidence(
    result: ClassificationResult,
    min_confidence: float = 0.5,
    warn_threshold: float = 0.7
) -> dict
```

**Parameters**:
- `result` (ClassificationResult): Classification result to verify
- `min_confidence` (float, optional): Minimum acceptable confidence. Defaults to 0.5.
- `warn_threshold` (float, optional): Threshold for warnings. Defaults to 0.7.

**Returns**:
- `dict`: Verification results
  - `is_acceptable` (bool): Whether confidence is acceptable
  - `should_warn` (bool): Whether to warn user
  - `message` (str): Verification message

**Example**:

```python
from classifications import classify, verify_confidence

result = classify("Sample text")

verification = verify_confidence(
    result=result,
    min_confidence=0.6,
    warn_threshold=0.8
)

if verification['is_acceptable']:
    if verification['should_warn']:
        print(f"Warning: {verification['message']}")
    print(f"Classification: {result.result}")
else:
    print(f"Low confidence: {verification['message']}")
    # Request human review or try different model
```

---

## Type Definitions

### ClassificationResult

Result object returned by classification functions.

**Attributes**:
```python
@dataclass
class ClassificationResult:
    result: str              # Predicted category
    confidence: float        # Confidence score (0.0-1.0)
    probabilities: dict      # Probability scores for all categories
    metadata: dict           # Additional metadata
    model: str              # Model used for classification
    timestamp: datetime     # Classification timestamp
```

### ModelInfo

Information about available models.

**Attributes**:
```python
@dataclass
class ModelInfo:
    name: str               # Model identifier
    description: str        # Model description
    version: str           # Model version
    categories: list[str]  # Supported categories
    performance: dict      # Performance metrics
    size: int             # Model size in bytes
    last_updated: datetime # Last update timestamp
```

---

## Function Chaining Example

Combine multiple functions for complex workflows:

```python
from classifications import (
    preprocess_text,
    validate_input,
    classify,
    verify_confidence
)

def safe_classify(text: str, model: str = "default") -> dict:
    """
    Safely classify text with preprocessing and validation.
    
    Returns:
        dict with classification result and status
    """
    # Validate input
    is_valid, error = validate_input(text, min_length=10)
    if not is_valid:
        return {"error": error, "success": False}
    
    # Preprocess
    processed = preprocess_text(
        text,
        lowercase=True,
        remove_stopwords=True
    )
    
    # Classify
    try:
        result = classify(processed, model=model, return_probabilities=True)
    except Exception as e:
        return {"error": str(e), "success": False}
    
    # Verify confidence
    verification = verify_confidence(result, min_confidence=0.6)
    
    return {
        "success": True,
        "result": result.result,
        "confidence": result.confidence,
        "probabilities": result.probabilities,
        "verification": verification
    }

# Usage
output = safe_classify("This is my input text to classify safely")
if output["success"]:
    print(f"Category: {output['result']}")
    print(f"Confidence: {output['confidence']}")
else:
    print(f"Error: {output['error']}")
```

---

## Best Practices

### 1. Always Validate Input

```python
# Good
is_valid, error = validate_input(user_input)
if is_valid:
    result = classify(user_input)

# Bad
result = classify(user_input)  # No validation
```

### 2. Use Batch Processing for Multiple Items

```python
# Good - Efficient
results = batch_classify(many_texts)

# Bad - Inefficient
results = [classify(text) for text in many_texts]
```

### 3. Handle Errors Gracefully

```python
# Good
try:
    result = classify(text)
except ClassificationError as e:
    logger.error(f"Classification failed: {e}")
    # Fallback logic
except ModelNotFoundError as e:
    logger.error(f"Model not found: {e}")
    # Use default model
```

### 4. Check Confidence Scores

```python
# Good
result = classify(text)
if result.confidence < 0.7:
    # Request human review or use fallback
    logger.warning(f"Low confidence: {result.confidence}")
```

---

## Performance Tips

1. **Use batch processing** for multiple items
2. **Cache loaded models** to avoid repeated loading
3. **Preprocess data** before classification when possible
4. **Use appropriate confidence thresholds** to balance accuracy and coverage
5. **Monitor performance metrics** and adjust models accordingly

---

For more information, see:
- [API Reference](../api/README.md)
- [Examples](../examples/README.md)
- [Best Practices Guide](../guides/best-practices.md)

---

*Last Updated: 2025-11-19*
