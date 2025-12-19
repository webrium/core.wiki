# Url Class Documentation

The `Url` class provides comprehensive utilities for URL generation, parsing, manipulation, and request analysis in the Webrium framework.

## Table of Contents

- [Installation](#installation)
- [Basic Usage](#basic-usage)
- [URL Generation](#url-generation)
- [URL Information](#url-information)
- [Origin & Referer Detection](#origin--referer-detection)
- [Request Information](#request-information)
- [URL Manipulation](#url-manipulation)
- [Query Parameters](#query-parameters)
- [Security Features](#security-features)
- [API Reference](#api-reference)

## Installation

The `Url` class is included in the Webrium framework. No additional installation is required.

```php
use Webrium\Url;
```

## Basic Usage

```php
// Get current URL
$current = Url::current();

// Get base URL
$base = Url::base();

// Generate URL
$url = Url::to('api/users');

// Get domain
$domain = Url::domain();
```

## URL Generation

### Get Base URLs

```php
// Get home URL (scheme + domain)
$home = Url::home();
// Returns: https://example.com

// Get base URL (includes subdirectory)
$base = Url::base();
// Returns: https://example.com/myapp

// Generate URL from path
$url = Url::to('api/users');
// Returns: https://example.com/myapp/api/users
```

### Get Current URL

```php
// Get current URL without query string
$current = Url::current();
// Returns: https://example.com/myapp/users

// Get current URL with query string
$full = Url::current(true);
// or
$full = Url::full();
// Returns: https://example.com/myapp/users?page=1&sort=name
```

## URL Information

### Scheme and Security

```php
// Get scheme
$scheme = Url::scheme();
// Returns: 'https' or 'http'

// Get scheme with separator
$scheme = Url::scheme(true);
// Returns: 'https://' or 'http://'

// Check if secure
if (Url::isSecure()) {
    // HTTPS connection
}
```

### Domain Information

```php
// Get current domain
$domain = Url::domain();
// Returns: example.com

// Get document root
$root = Url::documentRoot();
// Returns: /var/www/html
```

### URI and Segments

```php
// Get URI path
$uri = Url::uri();
// Returns: /myapp/users

// Get URI with query string
$uri = Url::uri(true);
// Returns: /myapp/users?page=1

// Get path segments
$segments = Url::segments();
// Returns: ['myapp', 'users']

// Get specific segment
$segment = Url::segment(0);
// Returns: 'myapp'

$segment = Url::segment(1);
// Returns: 'users'

// With default value
$segment = Url::segment(5, 'default');
// Returns: 'default' if segment doesn't exist
```

## Origin & Referer Detection

### Origin Header (CORS)

```php
// Get origin header
$origin = Url::origin();
// Returns: 'https://app.example.com' or null

// Get origin domain
$domain = Url::originDomain();
// Returns: 'app.example.com' or null

// Check if origin matches domain
if (Url::isOriginFrom('app.example.com')) {
    // Origin is from app.example.com
}

// Check if same origin
if (Url::isSameOrigin()) {
    // Request is from same domain
}
```

### Referer Detection

```php
// Get referer URL
$referer = Url::referer();
// Returns: 'https://google.com' or null

// Get referer domain
$domain = Url::refererDomain();
// Returns: 'google.com' or null

// Check if referer is from specific domain
if (Url::isRefererFrom('example.com')) {
    // Referer is from example.com
}

// Check if internal referer
if (Url::isInternalReferer()) {
    // Referer is from same site
}

// Get previous URL (alias for referer)
$previous = Url::previous();
// or with default
$previous = Url::previous('/dashboard');
```

### Source Detection

```php
// Get source (tries origin first, then referer)
$source = Url::source();
$sourceDomain = Url::sourceDomain();

// Check if from allowed domains
$allowed = ['example.com', 'app.example.com'];
if (Url::isFromAllowedDomain($allowed)) {
    // Request is from allowed domain
}
```

## Request Information

### HTTP Method

```php
$method = Url::method();
// Returns: 'GET', 'POST', 'PUT', 'DELETE', etc.

// Check method
if (Url::method() === 'POST') {
    // Handle POST request
}
```

### IP Addresses

```php
// Get server IP
$serverIp = Url::serverIp();
// Returns: 192.168.1.1

// Get client IP (with proxy support)
$clientIp = Url::clientIp();
// Returns: 203.0.113.195
```

### Request Type Detection

```php
// Check if AJAX request
if (Url::isAjax()) {
    // Handle AJAX request
}

// Check if mobile device
if (Url::isMobile()) {
    // Mobile-specific logic
}
```

### User Agent

```php
$userAgent = Url::userAgent();
// Returns: Mozilla/5.0 (Windows NT 10.0; Win64; x64)...
```

### Query String

```php
$query = Url::queryString();
// Returns: page=1&sort=name
```

## URL Manipulation

### Parse URL

```php
$parts = Url::parse('https://example.com:8080/path?query=value#fragment');
// Returns:
// [
//     'scheme' => 'https',
//     'host' => 'example.com',
//     'port' => 8080,
//     'path' => '/path',
//     'query' => 'query=value',
//     'fragment' => 'fragment'
// ]

// Parse current URL
$parts = Url::parse();
```

### Build URL

```php
$url = Url::build([
    'scheme' => 'https',
    'host' => 'example.com',
    'path' => '/api/users',
    'query' => 'page=1'
]);
// Returns: https://example.com/api/users?page=1
```

### Trailing Slash Management

```php
// Remove trailing slash
$url = Url::removeTrailingSlash('/path/');
// Returns: '/path'

// Add trailing slash
$url = Url::addTrailingSlash('/path');
// Returns: '/path/'

// Check for trailing slash
if (Url::hasTrailingSlash('/path/')) {
    // Has trailing slash
}

// Redirect without trailing slash (SEO)
Url::redirectWithoutTrailingSlash();

// Enforce URL standards (called automatically)
Url::enforce();
```

## Query Parameters

### Add or Update Parameters

```php
// Add query parameters to current URL
$url = Url::withQuery(['page' => 2, 'sort' => 'date']);
// Returns: https://example.com/users?page=2&sort=date

// Add to specific URL
$url = Url::withQuery(['filter' => 'active'], 'https://example.com/users');
// Returns: https://example.com/users?filter=active
```

### Remove Parameters

```php
// Remove query parameters from current URL
$url = Url::withoutQuery(['page', 'sort']);

// Remove from specific URL
$url = Url::withoutQuery(['filter'], 'https://example.com/users?filter=active&page=1');
// Returns: https://example.com/users?page=1
```

## Security Features

### Origin Validation for CORS

```php
// In your API endpoint
if (!Url::isOriginFrom('trusted-app.com')) {
    http_response_code(403);
    die('Forbidden');
}
```

### Referer Validation

```php
// Check if request came from your site
if (!Url::isInternalReferer()) {
    // Possible CSRF attack
    http_response_code(403);
    die('Invalid referer');
}
```

### Allowed Domain Validation

```php
$allowedDomains = ['app.example.com', 'admin.example.com'];

if (!Url::isFromAllowedDomain($allowedDomains)) {
    http_response_code(403);
    die('Domain not allowed');
}
```

## URL Pattern Matching

```php
// Check if current URL matches pattern
if (Url::is('admin/*')) {
    // Current URL starts with /admin/
}

if (Url::is('users/edit')) {
    // Exact match
}

// Check multiple patterns
if (Url::isAny(['admin/*', 'dashboard/*'])) {
    // Matches any of the patterns
}
```

## Server Variables

```php
// Get all server variables
$server = Url::server();

// Get specific variable
$requestUri = Url::server('REQUEST_URI');

// With default value
$value = Url::server('CUSTOM_HEADER', 'default');
```

## Utility Methods

### Reset Cache

```php
// Reset cached values (useful for testing)
Url::reset();
```

## API Reference

### URL Generation Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `home()` | Get base URL with scheme and domain | string |
| `base()` | Get application base URL | string |
| `to($path)` | Generate full URL from path | string |
| `current($withQuery)` | Get current URL | string |
| `full()` | Get current URL with query string | string |

### URL Information Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `scheme($withSeparator)` | Get request scheme | string |
| `isSecure()` | Check if HTTPS | bool |
| `domain()` | Get current domain | string |
| `uri($withQuery)` | Get URI path | string |
| `segments()` | Get path segments | array |
| `segment($index, $default)` | Get specific segment | mixed |
| `queryString()` | Get query string | string |

### Origin & Referer Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `origin($default)` | Get Origin header | string\|null |
| `originDomain()` | Get origin domain | string\|null |
| `isOriginFrom($domain)` | Check origin match | bool |
| `isSameOrigin()` | Check same origin | bool |
| `referer($default)` | Get Referer header | string\|null |
| `refererDomain()` | Get referer domain | string\|null |
| `isRefererFrom($domain)` | Check referer match | bool |
| `isInternalReferer()` | Check internal referer | bool |
| `source()` | Get request source | string\|null |
| `sourceDomain()` | Get source domain | string\|null |
| `isFromAllowedDomain($domains)` | Validate against allowed domains | bool |

### Request Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `method()` | Get HTTP method | string |
| `clientIp()` | Get client IP | string |
| `serverIp()` | Get server IP | string |
| `isAjax()` | Check if AJAX | bool |
| `isMobile()` | Check if mobile | bool |
| `userAgent()` | Get user agent | string |

### URL Manipulation Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `parse($url)` | Parse URL components | array |
| `build($components)` | Build URL from components | string |
| `withQuery($params, $url)` | Add query parameters | string |
| `withoutQuery($keys, $url)` | Remove query parameters | string |

### Pattern Matching Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `is($pattern)` | Check URL pattern | bool |
| `isAny($patterns)` | Check multiple patterns | bool |

## Examples

### Example 1: API Endpoint with CORS Check

```php
use Webrium\Url;

// Check if request is from allowed origin
$allowedOrigins = ['https://app.example.com', 'https://admin.example.com'];

$originDomain = Url::originDomain();
if ($originDomain && !in_array(Url::origin(), $allowedOrigins)) {
    http_response_code(403);
    die(json_encode(['error' => 'Origin not allowed']));
}

// Process request
echo json_encode(['status' => 'success']);
```

### Example 2: Pagination with Query Parameters

```php
$currentPage = $_GET['page'] ?? 1;
$nextPage = $currentPage + 1;
$prevPage = $currentPage - 1;

// Generate pagination URLs
$nextUrl = Url::withQuery(['page' => $nextPage]);
$prevUrl = Url::withQuery(['page' => $prevPage]);

echo "<a href='{$prevUrl}'>Previous</a>";
echo "<a href='{$nextUrl}'>Next</a>";
```

### Example 3: Mobile Detection Redirect

```php
if (Url::isMobile() && !Url::is('mobile/*')) {
    header('Location: ' . Url::to('mobile/home'));
    exit;
}
```

### Example 4: Security - Internal Referer Check

```php
// Protect form submission
if (Url::method() === 'POST') {
    if (!Url::isInternalReferer()) {
        http_response_code(403);
        die('Invalid form submission');
    }
    
    // Process form
}
```

## Notes

- The `Url` class uses static methods for ease of use throughout your application
- URL parsing and generation is cached for performance
- The class automatically handles proxy headers for accurate IP detection
- Trailing slash enforcement is applied automatically via `Url::enforce()`
- All domain comparisons normalize by removing `www.` prefix

## Best Practices

1. **Use `Url::to()` for all internal links** to ensure consistency
2. **Validate origins** for API endpoints that accept cross-origin requests
3. **Check referer** for form submissions to prevent CSRF
4. **Use `clientIp()`** instead of `$_SERVER['REMOTE_ADDR']` for proxy support
5. **Leverage `isAjax()`** to return appropriate responses
6. **Use pattern matching** for route-specific logic without coupling to routing system
