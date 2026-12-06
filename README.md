# httpx

`httpx` provides standard-library-only JSON helpers and HTTP middleware for
Go 1.25 or later. Use it with `net/http` or a compatible router such as chi for
JSON endpoints, health probes, per-process throttling, access logs, and
security headers.

Use a router to register application routes and a shared rate limiter when
replicas need a single quota.

## Install

Add `httpx` to your Go module.

```sh
go get github.com/rum-go-framework/httpx
```

## Example

This server exposes `GET /livez` and accepts a JSON request such as `{"quantity":3}` at `POST /quote` on port 8080.

```go
package main

import (
	"errors"
	"log"
	"log/slog"
	"net/http"
	"time"

	"github.com/rum-go-framework/httpx"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("POST /quote", quote)

	handler := httpx.RequestLogger(slog.Default())(mux)
	handler = httpx.Health(httpx.Probe{Path: httpx.LivenessPath})(handler)
	server := &http.Server{
		Addr:              "127.0.0.1:8080",
		Handler:           handler,
		ReadHeaderTimeout: 5 * time.Second,
	}
	log.Fatal(server.ListenAndServe())
}

func quote(w http.ResponseWriter, r *http.Request) {
	var input struct {
		Quantity int `json:"quantity"`
	}
	if err := httpx.DecodeJSONBody(w, r, &input); err != nil {
		var bad *httpx.MalformedRequest
		if errors.As(err, &bad) {
			httpx.JSONResponse(w, bad.Msg, nil, bad.Status)
			return
		}
		slog.ErrorContext(
			r.Context(), "decode quote request", "error", err,
		)
		httpx.JSONResponse(
			w, "internal server error",
			nil, http.StatusInternalServerError,
		)
		return
	}
	if input.Quantity < 1 || input.Quantity > 100 {
		httpx.JSONResponse(
			w, "quantity must be between 1 and 100",
			nil, http.StatusBadRequest,
		)
		return
	}

	httpx.JSONResponse(w, "quote calculated", map[string]int{
		"total_cents": input.Quantity * 250,
	})
}
```

## JSON

### DecodeJSONBody

`DecodeJSONBody` uses `DefaultMaxBodyBytes` (1 MiB).

```go
func DecodeJSONBody(w http.ResponseWriter, r *http.Request, dst any) error
```

### DecodeJSONBodyLimit

Use `DecodeJSONBodyLimit` to set the cap in bytes.

```go
func DecodeJSONBodyLimit(
	w http.ResponseWriter, r *http.Request, dst any, maxBytes int64,
) error
```

### Decoder behavior

Pass a non-nil pointer as the destination. Both decoders accept one JSON value
with optional trailing whitespace and reject unknown struct fields and
trailing content.

The decoders allow a missing `Content-Type` or a valid header with media type
`application/json`, such as `application/json; charset=utf-8`. Validate required
fields and business rules after decoding.

### JSONResponse

`JSONResponse` writes the `Response` envelope as `application/json`.

```go
func JSONResponse(
	w http.ResponseWriter, message string, data any, statusCodes ...int,
)
```

The first optional code sets the HTTP status and the JSON `code` (default
`200`). The second sets `response_code`.

The envelope always includes `status` (true for 2xx) and `code`. It omits
empty `message`, nil `data`, and zero `response_code`.

If marshaling fails, the helper writes a plain-text `500`. It returns no error.

## Middleware

Each middleware takes and returns an `http.Handler`. Wrap the handler or router
at setup time. The package starts no background goroutines and requires no
`Close` call.

### Health

`Health` answers `GET` and `HEAD` on explicitly configured paths.

```go
func Health(probes ...Probe) func(http.Handler) http.Handler
```

Use one of these constants as a `Probe.Path`.

- `LivenessPath` (`/livez`)
- `ReadinessPath` (`/healthz`)
- `StartupPath` (`/startupz`)

Matching ignores case and strips one trailing slash from the request path.
Other requests pass through.

A nil `Probe.Check` is always healthy. A check takes a `context.Context`,
returns an `error`, and runs synchronously with the request context. Respect
cancellation and make shared checks safe for concurrent calls.

Healthy probes return `200` and failed checks return `503`, both with an empty
body and `Cache-Control: no-store`. Log failure details in the check if needed.

Put `Health` outside logging or authentication if probes should bypass them.

### RequestLogger

`RequestLogger` takes a non-nil logger and emits an info-level `request` record
after the handler returns.

```go
func RequestLogger(logger *slog.Logger) func(http.Handler) http.Handler
```

The record includes these fields.

- `method` and `path`
- `status`, `bytes`, and `duration`
- `remote_ip` (the host from `RemoteAddr` when it can be split)
- `user_agent`

Informational `1xx` status codes (except `101`) are skipped when recording the
final `status`. Wrap recovery middleware with the logger so recovered panics
produce a log entry.

### SecurityHeaders

`SecurityHeaders` sets headers before calling the next handler.

```go
func SecurityHeaders(cfg SecurityHeadersConfig) func(http.Handler) http.Handler
```

The zero config sets these headers.

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Referrer-Policy: origin-when-cross-origin`
- `X-XSS-Protection: 0`

Set `FrameOptions` or `ReferrerPolicy` to override those defaults. Set
`ContentSecurityPolicy` to add CSP.

Enable HSTS for hosts intended to be HTTPS-only. A positive `HSTSMaxAge` adds
HSTS with `max-age` in whole seconds. `HSTSIncludeSubdomains` adds
`includeSubDomains` when HSTS is enabled.

## Rate limiting

### NewRateLimiter

`NewRateLimiter` allows `limit` requests per key in a fixed window that starts
with the first request for that key.

```go
func NewRateLimiter(
	limit int, window time.Duration, opts ...RateLimiterOption,
) *RateLimiter
```

A non-positive `limit` or `window` causes a panic so misconfiguration fails at
startup. Each instance has its own counters and is safe to share across requests.

### WithMaxKeys

`WithMaxKeys` sets the number of tracked keys (default 10,000). Non-positive
values leave the cap unchanged.

```go
func WithMaxKeys(n int) RateLimiterOption
```

The limiter removes expired entries during requests. If active keys occupy all
slots, the limiter denies new keys until a slot expires. Existing keys keep
their counters.

### Allow

On success, `Allow` consumes one request and returns a zero retry delay.

```go
func (rl *RateLimiter) Allow(key string) (ok bool, retryAfter time.Duration)
```

On denial, it returns the time until the key resets, or a full window if the
limiter denied a new key at capacity.

### RateLimiter.Middleware

On denial, the middleware responds with plain-text `429` and sets `Retry-After`
in seconds, rounded up with a minimum of one.

```go
func (rl *RateLimiter) Middleware(
	key func(*http.Request) string,
) func(http.Handler) http.Handler
```

Pass nil to use `ClientIP`. Custom key functions may run concurrently.

### ClientIP

`ClientIP` derives a key from `RemoteAddr`.

```go
func ClientIP(r *http.Request) string
```

It uses one key per IPv4 address (including IPv4-mapped IPv6) or IPv6 `/64`.
If it cannot parse the address, it uses the host string it extracted, or the
original `RemoteAddr` if splitting failed.

## Errors

The decoders return errors for the caller to handle. Use `errors.As` to extract
a `*httpx.MalformedRequest` and respond with its `Status` and `Msg`.

- `400` for invalid input.
- `413` for exceeding the body size cap.
- `415` for an unsupported media type or a malformed `Content-Type`, such as
  `application/json; charset`.

Log other errors, including body read failures such as a dropped connection,
and return a generic `500`.

## Anti-patterns

### Creating the limiter per request

Creating a limiter inside a request handler resets the counters on every
request. Construct one limiter at setup and reuse it for requests that share
a quota.

### Trusting client-supplied forwarding data

Clients can supply forwarding values, so avoid keying directly on
`X-Forwarded-For` or using chi's `RealIP` to supply the limiter's address
behind a proxy.

Use `ClientIP` for direct connections. Behind a proxy, derive the address from
forwarding data verified against your trusted proxy chain, then pass a custom
key function or rewrite `RemoteAddr` before limiting.

### Attaching a database check to liveness

A database check on liveness can trigger restarts during a database outage.
Use a nil check for liveness and put dependency checks on readiness.
