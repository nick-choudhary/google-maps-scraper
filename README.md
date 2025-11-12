# Google Maps Scraper API

A FastAPI service for scraping Google Maps data based on search queries. Ideal for n8n users.

Very high performance, watch out for rate limiting!

Use variables to replace URL parameters

scrape-get?query=hotels%20in%2098392&max_places=100&lang=en&headless=true"

If using n8n or other automation, use the /scrape-get endpoint for it to return results

simple install, copy files and run docker compose up -d

Intened to be used with this n8n build: 
https://github.com/conor-is-my-name/n8n-autoscaling 

## API Endpoints

**Parameters:**
- `query` (required): Search query (e.g., "hotels in 98392")
- `max_places` (optional): Maximum number of results to return
- `lang` (optional, default "en"): Language code for results
- `headless` (optional, default true): Run browser in headless mode
- `proxy_server` (optional): Proxy server URL (e.g., "http://proxy.example.com:8080")
- `proxy_username` (optional): Proxy authentication username
- `proxy_password` (optional): Proxy authentication password

### GET `/scrape-get`
Alternative GET endpoint with same functionality

### GET `/`
Health check endpoint

## Example Requests

### GET Example
```bash
curl -X GET "http://localhost:8001/scrape" \
-H "Content-Type: application/json" \
-d '{
  "query": "hotels in 98392",
  "max_places": 10,
  "lang": "en",
  "headless": true
}'
```

### GET Example
```bash
curl "http://localhost:8001/scrape-get?query=hotels%20in%2098392&max_places=10&lang=en&headless=true"
```
or

```bash
curl "http://gmaps_scraper_api_service:8001/scrape-get?query=hotels%20in%2098392&max_places=10&lang=en&headless=true"
```

### Using with Proxy

**With Proxy (no authentication):**
```bash
curl "http://localhost:8001/scrape-get?query=hotels%20in%2098392&max_places=10&proxy_server=http://proxy.example.com:8080"
```

**With Proxy (authenticated):**
```bash
curl "http://localhost:8001/scrape-get?query=hotels%20in%2098392&max_places=10&proxy_server=http://proxy.example.com:8080&proxy_username=myuser&proxy_password=mypass"
```

**POST Request with Proxy:**
```bash
curl -X GET "http://localhost:8001/scrape" \
-H "Content-Type: application/json" \
-d '{
  "query": "hotels in 98392",
  "max_places": 10,
  "lang": "en",
  "headless": true,
  "proxy_server": "http://proxy.example.com:8080",
  "proxy_username": "myuser",
  "proxy_password": "mypass"
}'
```

**Supported Proxy Protocols:**
- HTTP: `http://proxy.example.com:8080`
- HTTPS: `https://proxy.example.com:8080`
- SOCKS5: `socks5://proxy.example.com:1080`

## Proxy Configuration

You can configure proxy settings in three ways (in order of precedence):

1. **Per-Request (API Parameters)** - Highest priority
   - Pass `proxy_server`, `proxy_username`, `proxy_password` with each API request
   - Useful for rotating proxies or different proxies for different queries

2. **Environment Variables (Docker/.env)** - Recommended for production
   - Set `PROXY_SERVER`, `PROXY_USERNAME`, `PROXY_PASSWORD` in `.env` file
   - Applies to all requests automatically
   - Can still be overridden per-request

3. **No Proxy (Default)** - Direct connection
   - If no proxy is configured, requests go directly to Google Maps

### Environment Variable Setup

```bash
# Create .env file from example
cp .env.example .env

# Edit with your proxy settings
nano .env
```

Example `.env`:
```bash
PROXY_SERVER=http://your-proxy.com:8080
PROXY_USERNAME=your_username
PROXY_PASSWORD=your_password
```

## Running the Service

### Docker (Recommended)

#### Basic Setup
```bash
# Create network (first time only)
docker network create shark

# Build and run
docker-compose up --build
```

#### With Proxy Configuration (via .env file)

For production deployments, it's easier to configure proxy settings via environment variables:

1. **Copy the example environment file:**
```bash
cp .env.example .env
```

2. **Edit `.env` and configure your proxy:**
```bash
# Example .env content
PROXY_SERVER=http://proxy.example.com:8080
PROXY_USERNAME=myusername
PROXY_PASSWORD=mypassword
```

3. **Start the service:**
```bash
docker-compose up -d
```

The proxy configuration will automatically apply to all scraping requests!

#### Alternative: Direct Environment Variables

You can also set environment variables directly in `docker-compose.yml`:

```yaml
environment:
  - PROXY_SERVER=http://proxy.example.com:8080
  - PROXY_USERNAME=myusername
  - PROXY_PASSWORD=mypassword
```

### Local Development
1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. (Optional) Configure proxy via environment variables:
```bash
export PROXY_SERVER=http://proxy.example.com:8080
export PROXY_USERNAME=myusername
export PROXY_PASSWORD=mypassword
```

3. Run the API:
```bash
uvicorn gmaps_scraper_server.main_api:app --reload
```


The API will be available at `http://localhost:8001`

or for docker:

`http://gmaps_scraper_api_service:8001`

## Notes
- For production use, consider adding authentication
- The scraping process may take several seconds to minutes depending on the number of results
- Results format depends on the underlying scraper implementation
- **Proxy Support**: Use proxies to avoid rate limiting, distribute requests across multiple IPs, and prevent blocking from Google. Proxy parameters are optional and won't affect scraping if not provided.
