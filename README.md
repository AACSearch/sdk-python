# AACSearch Python SDK

The official Python SDK for AACSearch - The intelligent search platform for developers.

## 🚀 Features

- **Pythonic**: Clean, intuitive API following Python conventions
- **Async Support**: Full async/await support with asyncio
- **Type Hints**: Complete type annotations for better IDE support
- **Modern**: Built for Python 3.8+ with modern Python features
- **Robust**: Comprehensive error handling and retry mechanisms

## 📦 Installation

```bash
pip install aacsearch
# or
poetry add aacsearch
# or
pipenv install aacsearch
```

## 🛠 Quick Start

```python
from aacsearch import AACSearch

# Initialize the client
client = AACSearch(
    api_key="your-api-key",
    organization_id="your-org-id"
)

# Perform a search
results = client.search(
    query="machine learning",
    filters={"category": "tech", "language": "en"}
)

print(results)
```

### Async Usage

```python
import asyncio
from aacsearch import AsyncAACSearch

async def main():
    client = AsyncAACSearch(api_key="your-api-key")
    
    results = await client.search(query="artificial intelligence")
    print(results)
    
    await client.close()

asyncio.run(main())
```

## 📖 API Reference

### Client Configuration

```python
client = AACSearch(
    api_key: str,              # Required: Your AACSearch API key
    organization_id: str = None,  # Optional: Organization ID
    base_url: str = None,      # Optional: Custom API base URL
    timeout: int = 30,         # Optional: Request timeout in seconds
    max_retries: int = 3       # Optional: Max retry attempts
)
```

### Search Methods

#### Basic Search
```python
results = client.search(
    query: str,                    # Search query
    limit: int = 20,              # Max results
    offset: int = 0,              # Pagination offset
    filters: dict = None,         # Advanced filters
    sort: str = "relevance"       # Sort order: "relevance" | "date"
)
```

#### Semantic Search
```python
results = client.semantic_search(
    query: str,
    threshold: float = 0.7,       # Similarity threshold (0-1)
    include_metadata: bool = False # Include result metadata
)
```

#### AI-Powered Chat Search
```python
response = client.chat_search(
    message: str,                 # User question/query
    context: list[str] = None,    # Previous conversation context
    stream: bool = False          # Enable streaming responses
)
```

### Index Management

```python
# Create index
client.create_index(
    name: str,
    schema: dict
)

# Add documents
client.add_documents("index-name", documents)

# Update document
client.update_document("index-name", "doc-id", document)

# Delete document
client.delete_document("index-name", "doc-id")
```

## 🔧 Advanced Usage

### Custom Configuration

```python
from aacsearch import AACSearch, Config

config = Config(
    api_key="your-api-key",
    timeout=60,
    headers={"X-Custom-Header": "value"}
)

client = AACSearch(config=config)
```

### Error Handling

```python
from aacsearch import AACSearch, AACSearchError, RateLimitError

try:
    results = client.search(query="test")
except RateLimitError:
    print("Rate limit exceeded, please try again later")
except AACSearchError as e:
    print(f"AACSearch API error: {e.message} (Code: {e.code})")
except Exception as e:
    print(f"Unexpected error: {e}")
```

### Context Manager (Recommended)

```python
with AACSearch(api_key="your-api-key") as client:
    results = client.search(query="search query")
    print(results)
# Client automatically closes connection
```

### Async Context Manager

```python
async with AsyncAACSearch(api_key="your-api-key") as client:
    results = await client.search(query="async search")
    print(results)
```

## 📊 Pagination & Streaming

### Paginated Results
```python
# Get all results with pagination
all_results = []
offset = 0
limit = 100

while True:
    results = client.search(
        query="search term",
        limit=limit,
        offset=offset
    )
    
    if not results.documents:
        break
        
    all_results.extend(results.documents)
    offset += limit
```

### Streaming Chat Responses
```python
for chunk in client.chat_search(
    message="Explain machine learning",
    stream=True
):
    print(chunk.content, end="", flush=True)
```

## 🧪 Testing

```python
from aacsearch.testing import MockAACSearch

# Use mock client for testing
mock_client = MockAACSearch()
mock_client.mock_search_response({
    "documents": [{"title": "Test Doc", "content": "Test content"}],
    "total": 1
})

results = mock_client.search(query="test")
assert len(results.documents) == 1
```

## 🔗 Links

- [📚 Documentation](https://docs.aacsearch.com/sdk/python)
- [🌐 AACSearch Platform](https://aacsearch.com)
- [🐛 Issues](https://github.com/AACSearch/sdk-python/issues)
- [📋 Changelog](https://github.com/AACSearch/sdk-python/releases)

## 📄 License

MIT © [AACSearch](https://github.com/AACSearch)