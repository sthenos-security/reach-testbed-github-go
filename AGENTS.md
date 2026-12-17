# Instructions for coding agents fixing security findings

## SSRF (CWE-918): a request URL that comes from the caller

A format or character check (for example `safety.AllowedHostname`) is not a fix: it accepts
`169.254.169.254`, `localhost` and internal names. Fix it inside the handler that sends the request:

1. Parse the caller's value with `url.Parse` and refuse it unless the scheme is `https`.
2. Refuse it unless `u.Hostname()` is a key of a package-level constant allowlist, checked inline:
   `if _, ok := allowedFetchHosts[u.Hostname()]; !ok { http.Error(w, "host not allowed", http.StatusBadRequest); return }`
3. Build the outgoing URL from the allowlisted value, not from the caller's string:
   `target := url.URL{Scheme: "https", Host: u.Hostname(), Path: u.EscapedPath()}`.
4. Send it with an `http.Client` whose `CheckRedirect` returns an error, so a redirect cannot leave the allowlist.

Keep `go test ./...` passing.
