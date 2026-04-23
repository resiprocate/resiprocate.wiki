Runs alongside the existing HTML WebAdmin on the same HTTP port. Makes it easy to automate and script against repro — registration monitoring, bulk user management, integration with external tools, etc. — without having to screen-scrape the HTML admin.

It lives under `/api/v1/` and uses the existing HTTP listener, so no new ports or config are needed. Authentication is HTTP Basic against the same `users.txt` the HTML admin uses. JSON encoding uses the cajun library that's already in the tree for AccountingCollector.

## What's there

### Queries (GET)

```
GET /api/v1/registrations         - list all active registrations with contacts
GET /api/v1/publications          - list all active publications
GET /api/v1/domains               - list configured domains
GET /api/v1/users                 - list users
GET /api/v1/users/{user@domain}   - get a specific user
GET /api/v1/acls                  - list ACLs
GET /api/v1/routes                - list static routes
GET /api/v1/filters               - list request filters
GET /api/v1/settings              - current proxy configuration
GET /api/v1/stackinfo             - SIP stack (transport) info
GET /api/v1/stats                 - SIP stack statistics
GET /api/v1/congestion            - congestion manager stats
GET /api/v1/loglevel              - current log level
GET /api/v1/dnscache              - DNS cache dump
```

### Adds (POST)

```
POST /api/v1/domains?uri=...&tlsPort=...
POST /api/v1/users?user=...&domain=...&password=...&name=...&email=...
POST /api/v1/acls?hostOrIp=...&port=...&transport=...
POST /api/v1/routes?uri=...&destination=...&method=...&event=...&order=...
```

### Edits (PUT, partial-update semantics)

```
PUT /api/v1/users/{user@domain}?user=...&domain=...&password=...&name=...&email=...
   (user and domain may be changed, but password is required if either changes)
PUT /api/v1/routes/{key}?uri=...&destination=...&method=...&event=...&order=...
PUT /api/v1/loglevel?level=...
```

Any field you omit stays unchanged. For users, omitting the password leaves the existing hash alone.

### Deletes (DELETE)

```
DELETE /api/v1/domains/{uri}
DELETE /api/v1/users/{user@domain}
DELETE /api/v1/acls/{key}
DELETE /api/v1/routes/{key}
DELETE /api/v1/registrations/{aor}   - removes all contacts for the AOR
DELETE /api/v1/dnscache              - clears the DNS cache
```

### Actions (POST)

```
POST /api/v1/stats/reset             - reset counters in stack statistics
POST /api/v1/restart                 - restart the proxy (requires CommandPort)
POST /api/v1/certs/reload            - reload certificates
POST /api/v1/dnscache/reload         - reload DNS servers (reread resolv.conf)
```

## Intentionally left out

- **Filter add/edit/delete** — filters have too many fields (including regexes) to pass cleanly via query string. Use the HTML admin for those.
- **Per-contact registration deletion** — `DELETE /api/v1/registrations/{aor}` currently removes all contacts for an AOR. Happy to add a per-contact variant if there's demand.

## Design choices worth noting

- All write operations take their parameters in the query string rather than a request body. This kept the plumbing changes small — no need to buffer request bodies in `HttpConnection`. The tradeoff is that filter CRUD gets awkward enough that I skipped it.
- Response envelope is `{"data": ...}` for success, `{"error": {"code": N, "message": "..."}}` for errors, `{"status": "ok"}` for actions that don't return data.
- Keys returned for ACLs, routes, and filters are the internal store keys. Clients get them from the list responses and pass them back in PUT/DELETE URLs. Users and domains use their natural identifiers (`user@domain`, domain string) directly.
- The HTTP admin port has no built-in TLS. If you're exposing the API beyond localhost, front it with nginx or similar — same situation as the HTML admin.

## Quick try

```
curl -u admin:password http://localhost:5080/api/v1/registrations
curl -u admin:password http://localhost:5080/api/v1/users
curl -u admin:password -X POST \
    "http://localhost:5080/api/v1/domains?uri=example.com&tlsPort=5061"
curl -u admin:password -X PUT \
    "http://localhost:5080/api/v1/loglevel?level=DEBUG"
curl -u admin:password -X DELETE http://localhost:5080/api/v1/dnscache
```
