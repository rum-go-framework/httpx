# httpx

`httpx` provides standard-library-only JSON helpers and HTTP middleware for Go 1.25 or later. Use it with `net/http` or a compatible router such as chi for JSON endpoints, health probes, per-process throttling, access logs, and security headers. Use a router to register application routes and a shared rate limiter when replicas need a single quota.

## Install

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
		slog.ErrorContext(r.Context(), "decode quote request", "error", err)
		httpx.JSONResponse(w, "internal server error", nil, http.StatusInternalServerError)
		return
	}
	if input.Quantity < 1 || input.Quantity > 100 {
		httpx.JSONResponse(w, "quantity must be between 1 and 100", nil, http.StatusBadRequest)
		return
	}

	httpx.JSONResponse(w, "quote calculated", map[string]int{
		"total_cents": input.Quantity * 250,
	})
}
```

## JSON

- `DecodeJSONBody(w http.ResponseWriter, r *http.Request, dst any) error` uses `DefaultMaxBodyBytes` (1 MiB). Use `DecodeJSONBodyLimit(w http.ResponseWriter, r *http.Request, dst any, maxBytes int64) error` to set the cap in bytes. Pass a non-nil pointer as the destination.
- The decoders accept one JSON value with optional trailing whitespace. They reject unknown struct fields and trailing content. They allow a missing `Content-Type` or one that parses cleanly with media type `application/json`, including values such as `application/json; charset=utf-8`. A malformed header (for example `application/json; charset`) is a `415`. Validate required fields and business rules after decoding.
- Use `errors.As` to extract a `*httpx.MalformedRequest` and respond with its `Status` and `Msg`. The client statuses are `400` for invalid input, `413` for exceeding the cap, and `415` for an unsupported media type. Log other errors, including body read failures such as a dropped connection, and return a generic `500`. The decoders return errors for the caller to handle.
- `JSONResponse(w http.ResponseWriter, message string, data any, statusCodes ...int)` writes the `Response` envelope as `application/json`. The first optional code sets the HTTP status and the JSON `code` (default `200`). The second sets `response_code`. The envelope always includes `status` (true for 2xx) and `code` and omits empty `message`, nil `data`, and zero `response_code`. If marshaling fails, the helper writes a plain-text `500`. It returns no error.

## Middleware

Each middleware has the shape `func(http.Handler) http.Handler`. Wrap the handler or router at setup time. The package starts no background goroutines and requires no `Close` call.

- `Health(probes ...Probe)` answers `GET` and `HEAD` on explicitly configured paths. Use `LivenessPath` (`/livez`), `ReadinessPath` (`/healthz`), or `StartupPath` (`/startupz`) as a `Probe.Path`. Matching ignores case and strips one trailing slash from the request path. Other requests pass through. A nil `Probe.Check` is always healthy. A `Check` has the signature `func(context.Context) error` and runs synchronously with the request context, so respect cancellation and make shared checks safe for concurrent calls. Healthy probes return `200` and failed checks return `503`, both with an empty body and `Cache-Control: no-store`. Log failure details in the check if needed. Put `Health` outside logging or authentication if probes should bypass them.
- `RequestLogger(logger *slog.Logger)` takes a non-nil logger and emits an info-level `request` record after the handler returns. Fields are `method`, `path`, `status`, `bytes`, `duration`, `remote_ip` (the host from `RemoteAddr` when it can be split), and `user_agent`. Informational `1xx` status codes (except `101`) are not recorded as the final `status`. Wrap recovery middleware with the logger so recovered panics produce a log entry.
- `SecurityHeaders(cfg SecurityHeadersConfig)` sets headers before calling the next handler. The zero config sets `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: origin-when-cross-origin`, and `X-XSS-Protection: 0`. Set `FrameOptions` or `ReferrerPolicy` to override those defaults, `ContentSecurityPolicy` to add CSP, or a positive `HSTSMaxAge` to add HSTS with `max-age` in whole seconds. `HSTSIncludeSubdomains` adds `includeSubDomains` when HSTS is enabled. Enable HSTS for hosts intended to be HTTPS-only.

## Rate limiting

- `NewRateLimiter(limit int, window time.Duration, opts ...RateLimiterOption) *RateLimiter` allows `limit` requests per key in a fixed window that starts with the first request for that key. It panics if `limit` or `window` is not positive, so misconfiguration fails at startup. Each instance has its own counters and is safe to share across requests.
- `WithMaxKeys(n int) RateLimiterOption` sets the number of tracked keys (default 10,000). Non-positive values leave the cap unchanged. Expired entries are removed during requests. If all slots are occupied by active keys, new keys are denied until a slot expires. Existing keys keep their counters.
- `Allow(key string) (ok bool, retryAfter time.Duration)` consumes one request on success and returns a zero retry delay. On denial it returns the time until the key resets, or a full window if a new key was denied at capacity.
- `(*RateLimiter).Middleware(key func(*http.Request) string)` responds with plain-text `429` on denial and sets `Retry-After` in seconds, rounded up with a minimum of one. Pass nil to use `ClientIP(r *http.Request) string`. It derives a key from `RemoteAddr`, using one key per IPv4 address (including IPv4-mapped IPv6) or IPv6 `/64`. If the address cannot be parsed, it uses the host string it extracted, or the original `RemoteAddr` if splitting failed. Custom key functions may run concurrently.

## Anti-patterns

| Avoid | Use |
| --- | --- |
| Creating a rate limiter inside a request handler, which resets the counters on every request. | Construct one limiter at setup and reuse it for requests that share a quota. |
| Keying directly on `X-Forwarded-For` or using chi's `RealIP` to supply the limiter's address behind a proxy. Clients can supply forwarding values. | Use `ClientIP` for direct connections. Behind a proxy, derive the address from forwarding data verified against your trusted proxy chain, then pass a custom key function or rewrite `RemoteAddr` before limiting. |
| Attaching a database check to liveness, which can trigger restarts during a database outage. | Use a nil check for liveness and put dependency checks on readiness. |
