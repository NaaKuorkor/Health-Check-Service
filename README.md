# Health Check Service

This monitors 3 services and exposes health metrics at `/health`.

The service currently monitors:
- Google
- Yahoo
- A simulated failing endpoint for testing error handling

Each health check returns:
- service status
- HTTP status code
- response time
- timestamp
- displays error and logs error messages when a service fails

# Sample Response

```json
{
  "overall_status": "degraded",
  "services": [
    {
      "service": "Google",
      "status": "up",
      "http_status": 200,
      "response_time": 1315.01,
      "checked_at": "2026-12-24T12:44:24.150699Z",
    },
    {
      "service": "Fake",
      "status": "down",
      "http_status": "null"
      "response_time": "null"
      "error": "cURL error 6: Could not resolve host: fakeurl.12345 (see https://curl.haxx.se/libcurl/c/libcurl-errors.html) for https://fakeurl.12345"
      "checked_at": "2026-12-24T12:44:24.217158Z"
    }
  ]
}
```

The application uses Laravel's HTTP client to send requests to configured endpoints.

A service is considered:
- UP when it responds successfully
- DOWN when the request fails, times out, or throws an exception

The overall system health is determined based on the combined status of all monitored services:
- healthy -> all services are available
- degraded -> one or more services are unavailable
- down -> all services are unavailable

A service is marked down if it returns an unsuccessful response, doesn’t respond within 5 seconds or can’t be reached. The other services are still checked but the overall status becomes ‘degraded’ or 'down' if all services fail.

To detect failures in production, an uptime monitor should call the /health endpoint every  30 to 60 seconds. Set an alert for consecutive failures of the same service within a specific period of time for investigations to be launched into the root issue. 
