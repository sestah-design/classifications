# Frequently Asked Questions (FAQ)

Common questions and answers about the Classifications project.

## General Questions

### What is Classifications?

Classifications is a powerful text classification system that uses machine learning to automatically categorize text into predefined categories with confidence scores.

### What can I classify?

You can classify:
- Text documents
- Social media posts
- Customer feedback
- Email content
- Product descriptions
- News articles
- And much more!

### What languages are supported?

Currently supported languages:
- English (primary)
- Spanish
- French
- German
- Additional languages available with specific models

## Getting Started

### How do I get an API key?

1. Sign up at https://classifications.example
2. Verify your email
3. Navigate to Settings → API Keys
4. Click "Generate New Key"

### Is there a free tier?

Yes! The free tier includes:
- 1,000 classifications per day
- Access to default models
- Basic support
- 60 requests per minute

### How do I upgrade my plan?

Visit your account dashboard and select a plan that fits your needs. Upgrades are instant.

## Technical Questions

### What is a confidence score?

A confidence score (0.0 to 1.0) indicates how certain the model is about its classification:
- **0.9 - 1.0**: Very confident
- **0.7 - 0.9**: Confident
- **0.5 - 0.7**: Moderately confident
- **0.0 - 0.5**: Low confidence

### How do I choose the right model?

- **default**: General-purpose, fast, good for most use cases
- **advanced**: Higher accuracy, slightly slower, better for complex texts
- **specialized**: Domain-specific models (contact sales)

### What's the maximum input size?

- Default limit: 10,000 characters per request
- Can be increased for enterprise plans

### How do I handle low confidence results?

```python
result = classify(text)
if result.confidence < 0.7:
    # Options:
    # 1. Try a different model
    # 2. Flag for human review
    # 3. Request more context
    pass
```

### Can I use this offline?

Currently, Classifications requires an internet connection. Contact us for on-premise deployment options.

## API Questions

### What's the rate limit?

Rate limits by plan:
- Free: 60 requests/minute, 1,000/day
- Basic: 300 requests/minute, 10,000/day
- Pro: 1,000 requests/minute, 100,000/day
- Enterprise: Custom limits

### How do I handle rate limits?

Implement exponential backoff:
```python
import time

def classify_with_retry(text, max_retries=3):
    for attempt in range(max_retries):
        try:
            return classify(text)
        except RateLimitError:
            if attempt < max_retries - 1:
                time.sleep(2 ** attempt)
            else:
                raise
```

### Is batch processing more efficient?

Yes! Batch processing is significantly faster:
```python
# ✅ Efficient
results = batch_classify(texts)  # ~10x faster

# ❌ Inefficient
results = [classify(t) for t in texts]
```

### How do I track my usage?

Check your dashboard at https://classifications.example/dashboard for real-time usage statistics.

## Model Questions

### How often are models updated?

- Default models: Monthly
- Advanced models: Quarterly
- Custom models: On-demand

### Can I train a custom model?

Yes! Enterprise plans include custom model training. Contact sales@classifications.example

### How accurate are the models?

Typical accuracy metrics:
- Default model: ~85% accuracy
- Advanced model: ~92% accuracy
- Custom models: Varies by use case (typically 90%+)

### What if my category isn't supported?

Contact us to discuss:
1. Custom model training
2. Fine-tuning existing models
3. Adding new categories

## Troubleshooting

### I'm getting authentication errors

Common causes:
1. **Invalid API key**: Check that your key is correct
2. **Expired key**: Generate a new key in your dashboard
3. **Wrong environment**: Ensure you're using the right base URL

### Classifications are slow

Try these solutions:
1. Use batch processing for multiple items
2. Enable caching
3. Check your network connection
4. Verify you're not hitting rate limits

### Results seem inaccurate

Improve accuracy:
1. Preprocess text (remove noise)
2. Try the advanced model
3. Increase confidence threshold
4. Provide more context in input
5. Consider custom model training

### Getting timeout errors

Solutions:
1. Reduce input size
2. Decrease batch size
3. Increase timeout setting
4. Check service status page

## Billing Questions

### How does billing work?

You're billed based on:
- Monthly subscription fee (if applicable)
- Number of classifications per month
- Additional features (custom models, etc.)

### What payment methods do you accept?

We accept:
- Credit cards (Visa, Mastercard, Amex)
- Debit cards
- PayPal
- Bank transfer (Enterprise plans)

### Can I cancel anytime?

Yes! You can cancel your subscription anytime from your dashboard. You'll retain access until the end of your billing period.

### Is there a refund policy?

We offer a 14-day money-back guarantee for new subscriptions.

## Security & Privacy

### Is my data secure?

Yes! We implement:
- TLS encryption for all communications
- Encrypted data storage
- Regular security audits
- SOC 2 compliance

### Do you store my input data?

We temporarily store inputs for processing but delete them according to your data retention settings (default: 30 days). Enterprise plans can configure retention policies.

### Is this GDPR compliant?

Yes, Classifications is fully GDPR compliant. See our Privacy Policy for details.

### Can I get a BAA for HIPAA?

Business Associate Agreements are available for Enterprise plans. Contact compliance@classifications.example

## Integration Questions

### What SDKs are available?

Official SDKs:
- Python: `pip install classifications-sdk`
- JavaScript/Node.js: `npm install classifications-sdk`
- Ruby: `gem install classifications-sdk`
- Go: `go get github.com/classifications/go-sdk`

### Can I use this with [framework]?

Yes! We have integration examples for:
- Flask / FastAPI (Python)
- Express.js (Node.js)
- Ruby on Rails
- Django
- Spring Boot (Java)

See [Integration Guide](./guides/integration.md) for details.

### Do you have webhooks?

Yes! Set up webhooks to receive real-time notifications for:
- Classification completion
- Batch processing completion
- Model updates
- System alerts

## Support

### How do I get support?

- **Documentation**: Check our comprehensive docs
- **Email**: support@classifications.example
- **Community**: forum.classifications.example
- **Enterprise**: Dedicated support team

### What are the support hours?

- Community support: 24/7 (forum)
- Email support: Mon-Fri, 9am-5pm EST
- Enterprise support: 24/7 priority support

### Response time SLAs

- Free tier: Best effort
- Basic: 24 hours
- Pro: 4 hours
- Enterprise: 1 hour (critical issues: 15 minutes)

## Still Have Questions?

Can't find your answer? Contact us:
- Email: support@classifications.example
- Forum: forum.classifications.example
- Chat: Available in dashboard

---

*Last Updated: 2025-11-19*
