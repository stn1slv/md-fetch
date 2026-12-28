<p align="center">
  <img src="https://raw.githubusercontent.com/stn1slv/md-fetch/main/assets/banner.png" alt="md-fetch: web articles as clean Markdown" width="800">
</p>

A Python library that extracts article content from web platforms and returns it as clean Markdown.

## Install

### pip

```bash
pip install mdfetch
```

### Homebrew (macOS / Linux)

```bash
brew install stn1slv/tap/md-fetch
```

No Python environment setup required.

## CLI Usage

You can use the built-in `md-fetch` command directly from your terminal:

```bash
# Fetch and print Markdown to standard output
md-fetch https://medium.com/example/article

# Fetch and save Markdown to a file
md-fetch https://dev.to/example/article --output article.md

# Fallback to Tavily API if the primary extractor fails (requires TAVILY_API_KEY)
export TAVILY_API_KEY="tvly-..."
md-fetch https://example.com/unsupported-blog --tavily-fallback

# List all supported platforms (no URL or network needed)
md-fetch --list-platforms
```

## Python Usage

```python
from mdfetch import extract

# Works with any supported platform — just pass the URL
markdown = extract("https://medium.com/some-publication/article-slug-abc123")
markdown = extract("https://dev.to/username/article-slug")
markdown = extract("https://example.substack.com/p/article-slug")
markdown = extract("https://thenewstack.io/article-slug")
markdown = extract("https://dzone.com/articles/article-slug")
markdown = extract("https://boomi.com/blog/article-slug")
markdown = extract("https://konghq.com/blog/category/article-slug")

# Fallback to Tavily API if the primary extractor fails (requires TAVILY_API_KEY env var).
# This also covers sites that block md-fetch with bot protection (AccessBlockedError).
markdown = extract("https://example.com/unsupported-blog", tavily_fallback=True)
print(markdown)
```

## Error handling

```python
from mdfetch import (
    extract,
    InvalidURLError,
    UnsupportedPlatformError,
    UnsupportedContentTypeError,
    FetchError,
    HTTPStatusError,
    AccessBlockedError,
    EmptyContentError,
    MissingAPIKeyError,
)

url = "https://medium.com/some-publication/article-slug-abc123"

try:
    markdown = extract(url)
except InvalidURLError as e:
    print(f"Bad URL: {e.message}")
except UnsupportedPlatformError as e:
    print(f"Platform not supported: {e.message}")
except UnsupportedContentTypeError as e:
    print(f"Not an article page: {e.message}")
except AccessBlockedError as e:  # subclass of HTTPStatusError, so catch it first
    print(f"Blocked by bot protection: {e.message}")
except HTTPStatusError as e:
    print(f"HTTP {e.status_code}: {e.message}")
except FetchError as e:
    print(f"Network error: {e.message}")
except EmptyContentError as e:
    print(f"No content: {e.message}")
except MissingAPIKeyError as e:
    print(f"Missing API Key: {e.message}")
```

## Supported platforms

| Platform | Domains |
|----------|---------|
| Medium   | `medium.com`, `*.medium.com` |
| dev.to   | `dev.to` |
| Substack | `substack.com`, `*.substack.com` |
| The New Stack | `thenewstack.io` (may be blocked by Cloudflare bot protection; raises `AccessBlockedError`) |
| DZone | `dzone.com` |
| Boomi | `boomi.com` |
| Kong | `konghq.com` |

## Development

Requires [uv](https://docs.astral.sh/uv/).

```bash
make setup        # install dependencies
make test         # run unit tests
make integration  # run integration tests (requires network access)
make lint         # ruff check
make format       # ruff format
make build        # build wheel + sdist
make upgrade-deps # upgrade all dependencies
make clean        # remove build artifacts
```

## Requirements

- Python 3.12+
