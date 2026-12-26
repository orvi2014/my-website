---
title: "Third-Party API Moved to a New Base URL: Detect Redirects"
description: "Detect a third-party API base URL change by turning off auto-redirects, reading each 3xx Location header, and alerting early on any host change."
pubDate: 2026-12-20
category: "building"
author: "Orvi"
readingTime: 8
tags: ["third-party apis", "http redirects", "api monitoring", "base url", "credential leakage", "python requests", "api drift"]
featured: false
---

To detect that a third-party API's base URL changed, turn off automatic redirect following and read the `Location` header on every 3xx response. Compare its scheme, host and port with the base URL you configured, and stop before sending credentials if they differ. If you can't turn redirects off, compare the final response URL with the one you requested. That still detects the redirect, but only after the request has gone out.

## How do you detect a third-party API base URL change from a redirect?

Configure the client to return the 3xx response instead of following it, then compare each `Location` target against the origin you expect. A mismatch on a 301 or 308 is the vendor telling you the move is permanent. A mismatch on a 302, 303 or 307 is a temporary redirect, which can be routine, such as a file download handed off to a storage host. Either way, credentials should not follow automatically, but only the permanent codes are evidence that the base URL has changed.

The obvious first move is to search your outbound request logs for 301 and 308 responses. That often finds nothing. Most clients follow the redirect inside the library, so your logs hold the final 200 from the new host and nothing about the hop that got you there. The hop is usually still available on the response object, but nothing records it unless you ask.

## Why doesn't the redirect show up in my logs?

Because the client follows it for you, and it doesn't mention it to your code. A vendor's 301 is an ordinary HTTP event, and libraries treat it as plumbing. Your application sees a successful response from whichever host answered last.

Python requests keeps followed hops in `response.history` and the final address in `response.url`, and browser `fetch` exposes `response.redirected` and `response.url`. Logging a host mismatch from these fields is the smallest change for an existing integration, but it detects the move only after the request was sent. See the [requests redirection docs](https://requests.readthedocs.io/en/latest/user/quickstart/#redirection-and-history) and [MDN's Response.redirected page](https://developer.mozilla.org/en-US/docs/Web/API/Response/redirected).

The second wrong turn is to switch redirects off everywhere. That fixes the detection problem and creates two new ones. A same-host upgrade from HTTP to HTTPS now fails, and every legitimate vendor move breaks in a way that looks like a bug in your code. You've traded silent success for loud breakage. The version below also fails loudly, but only when the origin changes, and the error says why.

## What does the comfortable default actually cost?

The comfortable default is to let the library follow every redirect and never look at the result. That default has four costs, and each is easier to miss than the risk it seems to avoid.

The first is silent success. For about six weeks, four hardcoded target accounts that no longer existed absorbed 88% of the daily comment attempts made by the X (Twitter) growth agent I built. Every run logged success. Nothing raised an error, because the bot was doing exactly what it was told, just against targets that had stopped existing. That wasn't a redirect, but the failure has the same shape: a redirected API call can return 200 from a host you never chose, and your code records a success.

The second is credentials on the wrong host. Redirect rules have had to be patched to protect secrets. curl's advisory for CVE-2018-1000007 says affected versions 6.0 through 7.57.0 could send a custom Authorization header to a different host after a redirect. The fix shipped in 7.58.0 on 24 January 2018 ([curl advisory](https://curl.se/docs/CVE-2018-1000007.html)). Python requests had the same class of problem. Before 2.20.0, it removed the Authorization header only when the hostname changed, so an HTTPS-to-HTTP downgrade on the same host still leaked it ([Red Hat, CVE-2018-18074](https://access.redhat.com/security/cve/CVE-2018-18074)). So your safety depends on the client version. It also depends on the header: these rules protect Authorization, so don't assume a key sent in a custom header such as `X-API-Key` gets the same treatment.

The third is writes that quietly become reads. Under a 301, a client is allowed to change a POST into a GET on the redirected request, and many do ([MDN, 301 Moved Permanently](https://developer.mozilla.org/docs/Web/HTTP/Reference/Status/301)). When that happens the write never reaches the endpoint, and the response can still be a 200 from a GET to a listing page. The 308 status code, standardised in [RFC 7538](https://www.rfc-editor.org/rfc/rfc7538) (2015), is the permanent redirect that does not allow this change.

The fourth is latency you pay on every call. Assume a 120 ms round trip. That's arithmetic on an assumed number, not a measurement. One 301 hop adds 120 ms to every call. At one million calls a day, that's 120,000 seconds, about 33 hours of added waiting. A three-hop chain makes it 100 hours. Even a redirect loop has a cost. curl's `--max-redirs` default is 50 when `-L` is set ([curl manual](https://curl.se/docs/manpage.html)), so a loop burns 50 × 120 ms, about six seconds, before the call fails.

## What does a redirect-aware fetch look like?

Some clients follow redirects by default and others need a flag to turn following on. Their defaults differ enough to matter for your check.

| Client | Follows redirects by default | Hop cap | Authorization across hosts |
|---|---|---|---|
| curl | No (needs `-L`) | 50 with `-L` | Dropped on cross-host redirect since 7.58.0 |
| Python requests | Yes | 30 | Stripped on hostname, scheme or port change (2.20.0+), except a same-host HTTP-to-HTTPS upgrade on standard ports |

The sketch below turns off following, checks each hop, and refuses to send credentials to an unexpected redirect target. It's minimal, and I haven't run it against a live vendor.

```python
import logging
from urllib.parse import urljoin, urlsplit

import requests

log = logging.getLogger("vendor-api")
EXPECTED = ("https", "api.vendor.example", 443)  # scheme, host, port you configured
REDIRECTS = {301, 302, 303, 307, 308}


def get_guarded(url: str, headers: dict, max_hops: int = 3) -> requests.Response:
    hop = url
    for _ in range(max_hops + 1):
        r = requests.get(hop, headers=headers, allow_redirects=False, timeout=10)
        if r.status_code not in REDIRECTS:
            return r
        location = r.headers.get("Location")
        if not location:
            raise RuntimeError("redirect without a Location header")
        target = urljoin(hop, location)
        parts = urlsplit(target)
        port = parts.port or (443 if parts.scheme == "https" else 80)
        if (parts.scheme, parts.hostname, port) != EXPECTED:
            kind = "base URL moved" if r.status_code in (301, 308) else "temporary cross-origin redirect"
            log.error("%s: %s -> %s (%s)", kind, hop, target, r.status_code)
            raise RuntimeError("redirect to unexpected origin; credentials not sent")
        log.warning("same-origin redirect: %s -> %s", hop, target)
        hop = target
    raise RuntimeError("redirect chain longer than max_hops")
```

This sketch covers GET only; for writes, stop on any redirect rather than replaying the request.

The check runs before the next request leaves, so the headers never reach the new host. The raise matters as much as the comparison. In my bot, the lockout check returned True, but the caller skipped the action and the loop kept running for 3.5 more days. An alert the caller can ignore doesn't guard anything, so this version fails the call instead of logging and carrying on.

## Isn't alerting on every redirect just noise?

The counterargument is strong. Redirects are ordinary HTTP, a 301 is the vendor doing its job, and a team that gets paged for every hop will soon mute the channel. I take that seriously, which is why the check fires only on a scheme, host or port change. Same-origin moves get logged at warning level and nothing more. If an endpoint uses temporary cross-origin redirects by design, such as signed download links, handle it separately: allow that specific host and fetch the target without your API credentials.

I still think a host change deserves an alert. The sketch fails every call until someone updates `EXPECTED`, so send one notification per new host rather than one per failed request. That is a real outage cost, and I'd accept it for any call that carries credentials. For a public, read-only endpoint, logging the mismatch and carrying on may be the better trade.

[APIDiffGuard](https://apidiffguard.com), which I built, monitors API responses and detects schema drift. Its outbound fetches also re-validate redirects, but the docs list that as a security measure alongside blocking private hosts, not as a way to report that a vendor has moved. The distinction matters because a schema diff compares what comes back. If a new host serves a body with the same structure, there is no schema drift to find. The [schema-diffing approach to drift](https://www.robatdasorvi.com/chapters/building/api-snapshot-testing-vs-schema-diffing-for-drift) and the [way a renamed field gets detected](https://www.robatdasorvi.com/chapters/building/detect-a-renamed-api-field-instead-of-remove-plus-add) both look at the response body, so neither would flag a move that leaves the body unchanged.

## What is still unresolved?

The check catches scheme, host and port changes that arrive as a redirect. It misses a vendor that shuts down the old host without redirecting, which shows up as DNS, connection or 4xx/5xx errors instead. It also logs and allows a same-host path change such as `/v1` to `/v2`, which can change behaviour without changing the origin. If that matters to you, compare the path prefix too.

The harder problem is the allowlist. Every approved migration means someone updates `EXPECTED`. A stale allowlist turns the guard into an outage that someone has to clear by hand. Nothing in the redirect itself proves the vendor intended the move, so a person still has to confirm it against the vendor's documentation or changelog before updating the list. The same approval problem comes up when you [accept an intended API schema change](https://www.robatdasorvi.com/chapters/building/accept-an-intended-api-change-without-losing-drift-history).