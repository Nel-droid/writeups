# [CVE-XXXX-XXXXX] — <product>: <one-line title>

> **CVSS 3.1:** `<vector>` — **<score> (<severity>)**
> **CWE:** `<CWE-###>` — <name>
> **Affected:** <product> <version-range>
> **Patched in:** <version> · <date>
> **Disclosure:** VulnCheck / Turan Security · [CVE record](https://www.cve.org/CVERecord?id=CVE-XXXX-XXXXX)

## TL;DR

One paragraph. What's broken, who's impacted, what an attacker gets.

## Background

What is this product. What does the endpoint / subsystem do in normal operation.
Just enough context for a reader who hasn't worked with it.

## The bug

What's wrong, in the actual code or protocol. Point at a file and function.
Quote the offending lines. Explain *why* it's broken.

```<lang>
// snippet
```

## Exploitation

Step by step. Minimal preconditions. Request bodies. Expected server response.
Screenshot or terminal dump if it helps.

```http
POST /… HTTP/1.1
```

## Impact

Beyond the obvious. Lateral consequences. Why the CVSS vector is what it is.

## Timeline

| Date | Event |
|---|---|
| YYYY-MM-DD | First reproduced locally. |
| YYYY-MM-DD | Reported to vendor through VulnCheck/TuranSec. |
| YYYY-MM-DD | Vendor acknowledged. |
| YYYY-MM-DD | Patched release shipped. |
| YYYY-MM-DD | CVE assigned. |
| YYYY-MM-DD | Public disclosure / this writeup published. |

## Fix

What the patched code does. Why that's sufficient.

```<lang>
// patched snippet
```

## Credit

Reported by **[Eldor Nabijonov](https://nel-droid.github.io/Resume/)**.
