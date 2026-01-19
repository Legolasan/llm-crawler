# Quick Start Guide

## Setup (One-time)

```bash
# Navigate to the crawler directory
cd /Users/arunsunderraj/Documents/crawler

# Activate virtual environment
source venv/bin/activate

# Already installed - but if you need to reinstall:
# pip install -e .
# playwright install chromium
```

## Basic Usage

### 1. Crawl a Single Page

```bash
# Activate venv first
source venv/bin/activate

# Crawl one page
crawler https://example.com --depth 0 --output single_page.json
```

### 2. Crawl with Depth

```bash
# Crawl a site with depth 2 (follows links 2 levels deep)
crawler https://docs.python.org/3/ \
    --depth 2 \
    --output python_docs.json \
    --verbose
```

### 3. Common Use Cases

#### Crawl Documentation
```bash
crawler https://docs.example.com \
    --depth 3 \
    --chunk-size 4000 \
    --rate-limit 1.5 \
    --output docs.json \
    --pretty
```

#### Crawl Blog Posts
```bash
crawler https://blog.example.com \
    --depth 2 \
    --max-pages 50 \
    --same-domain \
    --output blog.json
```

#### Quick Test
```bash
crawler https://example.com \
    --depth 0 \
    --output test.json \
    --pretty \
    --verbose
```

## Understanding the Output

The crawler creates a JSON file with:

1. **crawl_metadata**: Info about the crawl (start URL, duration, stats)
2. **chunks**: Array of text chunks ready for LLM embedding

Each chunk contains:
- `chunk_id`: Unique identifier
- `content`: Clean text content (~1000 tokens)
- `char_count` & `estimated_tokens`: Size information
- `position`: Chunk order in the document
- `heading_context`: Heading hierarchy for context
- `page_metadata`: URL, title, description, crawl time, etc.

## Next Steps with pgvector

```python
import json
from openai import OpenAI

# Load crawler output
with open('output.json') as f:
    data = json.load(f)

# Generate embeddings
client = OpenAI()
for chunk in data['chunks']:
    response = client.embeddings.create(
        model="text-embedding-3-small",
        input=chunk['content']
    )
    embedding = response.data[0].embedding

    # Insert into pgvector
    # ... your database insert code ...
```

## Tips

- Start with `--depth 0` or `--depth 1` to test
- Use `--verbose` to see what's happening
- Use `--pretty` for readable JSON during development
- Use `--rate-limit` to be polite to servers (default: 1s)
- Use `--max-pages` to limit large crawls

## Deactivating Virtual Environment

```bash
deactivate
```

## Troubleshooting

### Command not found: crawler
```bash
# Make sure you activated the virtual environment
source venv/bin/activate
```

### Playwright errors
```bash
# Reinstall Playwright browsers
playwright install chromium
```

### Too slow
```bash
# Reduce rate limit (but be careful not to overload servers)
crawler https://example.com --rate-limit 0.5
```

### Memory issues
```bash
# Limit the number of pages
crawler https://example.com --depth 5 --max-pages 100
```
