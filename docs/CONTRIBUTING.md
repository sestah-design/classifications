# Contributing Guidelines

Thank you for your interest in contributing to the Classifications project! This document provides guidelines and instructions for contributing.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Making Changes](#making-changes)
- [Testing](#testing)
- [Documentation](#documentation)
- [Submitting Changes](#submitting-changes)
- [Code Review Process](#code-review-process)

## Code of Conduct

### Our Pledge

We are committed to providing a welcoming and inclusive experience for everyone. We expect all contributors to:

- Be respectful and considerate
- Accept constructive criticism gracefully
- Focus on what's best for the community
- Show empathy toward others

### Unacceptable Behavior

- Harassment, trolling, or discriminatory comments
- Publishing others' private information
- Spam or excessive self-promotion
- Other conduct deemed inappropriate

## Getting Started

### Prerequisites

- Python 3.8 or higher (for Python SDK)
- Node.js 14 or higher (for JS SDK)
- Git
- A Classifications API key for testing

### Find Something to Work On

1. **Browse Issues**: Check the [issue tracker](https://github.com/classifications/issues)
2. **Look for Labels**:
   - `good first issue`: Great for newcomers
   - `help wanted`: We need assistance
   - `bug`: Something isn't working
   - `enhancement`: New feature or improvement
3. **Ask Questions**: Comment on issues if you need clarification

## Development Setup

### Clone the Repository

```bash
git clone https://github.com/classifications/classifications.git
cd classifications
```

### Python SDK Setup

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements-dev.txt

# Install in development mode
pip install -e .
```

### JavaScript SDK Setup

```bash
# Install dependencies
npm install

# Run in development mode
npm run dev
```

### Run Tests

```bash
# Python
pytest

# JavaScript
npm test
```

## Making Changes

### Create a Branch

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-bug-fix
```

Branch naming conventions:
- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation updates
- `refactor/` - Code refactoring
- `test/` - Test additions or updates

### Code Style

#### Python

Follow PEP 8 guidelines:

```python
# Good
def classify_text(input_text: str, model: str = "default") -> ClassificationResult:
    """
    Classify input text using specified model.
    
    Args:
        input_text: Text to classify
        model: Model identifier
        
    Returns:
        Classification result with category and confidence
    """
    # Implementation
    pass

# Use type hints
# Maximum line length: 88 characters (Black formatter)
# Use docstrings for all public functions
```

Format code with Black:
```bash
black .
```

Lint with flake8:
```bash
flake8 .
```

#### JavaScript

Follow Airbnb style guide:

```javascript
// Good
/**
 * Classify input text
 * @param {string} inputText - Text to classify
 * @param {string} model - Model identifier
 * @returns {Promise<ClassificationResult>}
 */
async function classifyText(inputText, model = 'default') {
  // Implementation
}

// Use async/await
// Semicolons required
// 2-space indentation
```

Format with Prettier:
```bash
npm run format
```

Lint with ESLint:
```bash
npm run lint
```

### Commit Messages

Write clear, descriptive commit messages:

```
<type>(<scope>): <subject>

<body>

<footer>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting changes
- `refactor`: Code restructuring
- `test`: Test updates
- `chore`: Maintenance tasks

Examples:
```bash
feat(api): add batch classification endpoint

Adds new /api/batch endpoint for processing multiple
items in a single request. Includes rate limiting and
proper error handling.

Closes #123

---

fix(validation): handle empty string input

Previously crashed on empty strings. Now returns
proper validation error.

Fixes #456
```

## Testing

### Write Tests

All new features and bug fixes must include tests.

#### Python Tests

```python
# tests/test_classification.py
import pytest
from classifications import classify, ValidationError

def test_basic_classification():
    """Test basic text classification"""
    result = classify("Sample text")
    assert result is not None
    assert isinstance(result.result, str)
    assert 0.0 <= result.confidence <= 1.0

def test_empty_input_raises_error():
    """Test that empty input raises ValidationError"""
    with pytest.raises(ValidationError):
        classify("")

def test_confidence_threshold():
    """Test confidence threshold parameter"""
    result = classify("Sample text", confidence_threshold=0.8)
    assert result.confidence >= 0.8
```

Run tests:
```bash
# All tests
pytest

# Specific test file
pytest tests/test_classification.py

# With coverage
pytest --cov=classifications --cov-report=html
```

#### JavaScript Tests

```javascript
// tests/classification.test.js
const { classify } = require('../src');

describe('Classification', () => {
  test('should classify basic text', async () => {
    const result = await classify({ inputData: 'Sample text' });
    
    expect(result).toBeDefined();
    expect(typeof result.result).toBe('string');
    expect(result.confidence).toBeGreaterThanOrEqual(0);
    expect(result.confidence).toBeLessThanOrEqual(1);
  });

  test('should handle empty input', async () => {
    await expect(
      classify({ inputData: '' })
    ).rejects.toThrow('Validation error');
  });
});
```

Run tests:
```bash
# All tests
npm test

# With coverage
npm run test:coverage

# Watch mode
npm run test:watch
```

### Test Coverage

Maintain test coverage above 80%:

```bash
# Python
pytest --cov=classifications --cov-report=term-missing

# JavaScript
npm run test:coverage
```

## Documentation

### Update Documentation

When adding or changing features:

1. **Update API docs** in `docs/api/README.md`
2. **Add examples** in `docs/examples/README.md`
3. **Update function docs** in `docs/functions/README.md`
4. **Add docstrings** to all new functions
5. **Update CHANGELOG** in `docs/CHANGELOG.md`

### Documentation Style

#### Python Docstrings

Use Google-style docstrings:

```python
def classify(
    input_data: str,
    model: str = "default",
    confidence_threshold: float = 0.5
) -> ClassificationResult:
    """
    Classify input text using specified model.
    
    This function performs text classification and returns
    a result with the predicted category and confidence score.
    
    Args:
        input_data: The text to classify. Must be non-empty.
        model: Model identifier. Defaults to "default".
        confidence_threshold: Minimum confidence (0.0-1.0). Defaults to 0.5.
        
    Returns:
        ClassificationResult containing:
            - result: The predicted category
            - confidence: Confidence score (0.0-1.0)
            - metadata: Additional information
            
    Raises:
        ValidationError: If input_data is empty or invalid.
        ModelNotFoundError: If specified model doesn't exist.
        ClassificationError: If classification fails.
        
    Example:
        >>> result = classify("Sample text about technology")
        >>> print(result.result)
        'Technology'
        >>> print(f"{result.confidence:.2%}")
        '94.50%'
    """
    pass
```

#### JSDoc Comments

```javascript
/**
 * Classify input text using specified model.
 * 
 * @param {Object} options - Classification options
 * @param {string} options.inputData - Text to classify
 * @param {string} [options.model='default'] - Model identifier
 * @param {number} [options.confidenceThreshold=0.5] - Minimum confidence
 * @returns {Promise<ClassificationResult>} Classification result
 * @throws {ValidationError} If input is invalid
 * @throws {ClassificationError} If classification fails
 * 
 * @example
 * const result = await classify({
 *   inputData: 'Sample text',
 *   model: 'advanced'
 * });
 * console.log(result.result); // 'Technology'
 */
async function classify(options) {
  // Implementation
}
```

## Submitting Changes

### Before Submitting

Checklist:
- [ ] All tests pass
- [ ] Code follows style guidelines
- [ ] Documentation is updated
- [ ] Commit messages are clear
- [ ] Branch is up to date with main

### Create a Pull Request

1. **Push your branch**:
   ```bash
   git push origin feature/your-feature-name
   ```

2. **Open a Pull Request** on GitHub

3. **Fill out the PR template**:
   ```markdown
   ## Description
   Brief description of changes
   
   ## Type of Change
   - [ ] Bug fix
   - [ ] New feature
   - [ ] Documentation update
   - [ ] Refactoring
   
   ## Testing
   Describe testing performed
   
   ## Checklist
   - [ ] Tests pass
   - [ ] Documentation updated
   - [ ] Follows code style
   - [ ] No breaking changes (or documented)
   
   ## Related Issues
   Closes #123
   ```

## Code Review Process

### What to Expect

1. **Initial Review**: A maintainer will review within 2-3 business days
2. **Feedback**: You may receive change requests
3. **Iterations**: Make requested changes and push updates
4. **Approval**: Once approved, a maintainer will merge

### Review Criteria

We look for:
- **Correctness**: Does it work as intended?
- **Testing**: Are there adequate tests?
- **Documentation**: Is it well documented?
- **Style**: Does it follow our guidelines?
- **Performance**: Is it efficient?
- **Security**: Are there any security concerns?

### Addressing Feedback

```bash
# Make requested changes
git add .
git commit -m "address review comments"
git push origin feature/your-feature-name
```

The PR will automatically update.

## Getting Help

### Resources

- **Documentation**: https://docs.classifications.example
- **Forum**: https://forum.classifications.example
- **Chat**: Join our Slack channel

### Contact

- **General questions**: forum.classifications.example
- **Security issues**: security@classifications.example
- **Other**: contributors@classifications.example

## Recognition

Contributors are recognized in:
- CONTRIBUTORS.md file
- Release notes
- Project README
- Annual contributor highlights

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (MIT License).

---

Thank you for contributing to Classifications! 🎉

---

*Last Updated: 2025-11-19*
