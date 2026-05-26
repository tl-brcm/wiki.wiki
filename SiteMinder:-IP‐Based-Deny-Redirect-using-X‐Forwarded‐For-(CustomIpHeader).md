# SiteMinder: IP-Based Deny Redirect using X-Forwarded-For (CustomIpHeader)

## Overview

This guide explains how to correctly configure CA SiteMinder to **deny access and redirect users based on client IP address**, where the IP is delivered via an `X-Forwarded-For` HTTP header — such as when traffic passes through a proxy or Zscaler.

---

## Architecture Context

```
User → Zscaler (or proxy) → SiteMinder Access Gateway → Protected Application
                ↓
   Adds X-Forwarded-For: <real client IP>
```

Zscaler (and most forward/reverse proxies) injects the originating client IP into the `X-Forwarded-For` header. By the time the request reaches SiteMinder, the TCP source IP is the proxy's IP — not the user's. SiteMinder must be told to read the user's real IP from the header.

**This does not add complexity** — as long as `X-Forwarded-For` arrives at the Access Gateway, SiteMinder handles it the same way regardless of whether the proxy is Zscaler, F5, nginx, or any other device.

---

## Step 1 — Enable CustomIpHeader in the ACO

In the **Agent Configuration Object (ACO)** on the Policy Server, set:

| Parameter | Value |
|---|---|
| `CustomIpHeader` | `x-forwarded-for` |

This tells the SiteMinder Web Agent to use the value of the `X-Forwarded-For` header as the client IP for **all policy evaluations**, session binding, and IP checks — instead of the TCP source IP.

**Verification:** After restarting the Access Gateway (SPS), check `/var/tmp/agent.log`. On the first request you should see:
```
customipheader=x-forwarded-for
```
in the configuration dump at startup.

---

## Step 2 — Policy Configuration

### The Common Mistake: Using `OnAccessReject` as the Rule Action

Many administrators configure the deny rule like this:

```
Rule:   deny_rule
        Resource:   *
        Allow/Deny: Deny Access  ✅
        Action:     Authorization events → [OnAccessReject]  ❌
```

**This does not work.** Here is why:

`OnAccessReject` is a **post-event trigger** — it fires *after* an access rejection has already been determined by another rule. It cannot *cause* a rejection by itself.

SiteMinder's authorization flow works like this:

```
1. Evaluate all applicable policies for the user
       ↓
2. Find an ALLOW rule?  → Yes → Access Granted → OnAccessAccept responses fire
                        → No  → Access Denied  → OnAccessReject responses fire
```

When a user also belongs to an **"all users"** allow policy, SiteMinder finds the allow first and grants access — the `OnAccessReject` event never fires, and the deny rule is never evaluated.

The Policy Server trace confirms this:
```
[SmAuthorization] Check the Policy → "all users policy" → Allow → IsOk? Yes ✅
[SmAuthorization] No applicable Policy found (for deny)  → IsOk? No  ❌
** Status: Authorized.
```

---

### The Correct Configuration: Web Agent Actions + Deny Access

```
Rule:   deny_rule
        Resource:   *
        Allow/Deny: Deny Access  ✅
        Action:     Web Agent actions → [Get]  ✅
```

With **Web Agent actions** as the rule type, SiteMinder evaluates the deny rule *as part of the primary authorization decision*. The evaluation order becomes:

```
1. Evaluate all applicable policies for the user
       ↓
2. Find a DENY rule that matches? → Yes → Access Denied (deny wins over allow)
                                         → OnAccessReject responses fire → Redirect
```

**Deny always takes precedence over Allow** in SiteMinder when using Web Agent action rules. The user does not need to be removed from the "all users" allow policy.

---

### Full Working Configuration

#### Rule
| Field | Value |
|---|---|
| Name | `deny_rule` |
| Realm | your protected realm |
| Resource | `*` |
| Allow/Deny | **Deny Access** |
| Action type | **Web Agent actions** |
| Actions | `Get` (or `*` for all HTTP methods) |

#### Response
| Field | Value |
|---|---|
| Name | `reject_redirect` |
| Agent Type | Web Agent |
| Attribute | `WebAgent-OnReject-Redirect` |
| Value | `http://<your-host>/your-error-page.html` |

#### Policy
| Field | Value |
|---|---|
| Name | `reject on ip` |
| Users | Add specific users or group |
| IP Restrictions | Add the IP(s) to block (e.g. `10.10.10.10`) |
| Rule | `deny_rule` |
| Response | `reject_redirect` |

> **Note on IP Restrictions:** The IP restriction on the *policy* (General tab) controls **when the policy is active** — it only applies to requests coming from those IPs. This is how the same deny rule targets specific IPs without needing an expression condition.

---

## Step 3 — Verify It Is Working

### Check 1 — Agent log confirms CustomIpHeader

```bash
grep "customipheader" /var/tmp/agent.log
# Expected:
# customipheader=x-forwarded-for
```

### Check 2 — Simulate with curl

```bash
# Step 1: Get login page
curl -s -o /dev/null -c /tmp/sm_cookies.txt \
  -H "X-Forwarded-For: 10.10.10.10" \
  http://<gateway-host>/your-app/

# Step 2: Authenticate
curl -s -o /dev/null -w "%{http_code} -> %{redirect_url}\n" \
  -c /tmp/sm_cookies.txt -b /tmp/sm_cookies.txt \
  -H "X-Forwarded-For: 10.10.10.10" \
  --data "USER=<username>&PASSWORD=<password>&TARGET=<encoded-target>" \
  "http://<gateway-host>/siteminderagent/forms/login.fcc?..."

# Step 3: Access protected resource — should redirect to error page
curl -v -c /tmp/sm_cookies.txt -b /tmp/sm_cookies.txt \
  -H "X-Forwarded-For: 10.10.10.10" \
  http://<gateway-host>/your-app/ 2>&1 | grep -E "HTTP|Location"
# Expected:
# < HTTP/1.1 302
# < Location: http://<gateway-host>/your-error-page.html
```

### Check 3 — Policy Server access log

```bash
tail -f /opt/CA/siteminder/log/smaccess.log
```

| Log Entry | Meaning |
|---|---|
| `AzAccept ... "10.10.10.10 uid=jdoe..."` | Policy NOT working — user still being allowed |
| `AzReject ... "10.10.10.10 uid=jdoe..."` | Policy working correctly ✅ |

### Check 4 — Policy Server trace log (if still not working)

Search for the authorization decision in `smtracedefault.log`:

```bash
grep -i "your-policy-name\|OnAccessReject\|No applicable Policy\|deny" \
  /opt/CA/siteminder/log/smtracedefault.log | tail -20
```

**If you see:**
```
No applicable Policy found.
```
→ The deny policy is not being matched. Check: (1) Users tab has the correct user/group, (2) Rule uses **Web Agent actions**, not Authorization events.

**If you see:**
```
Check the Policy → "reject on ip" → deny_rule → Deny Access
** Status: Unauthorized.
```
→ Working correctly. The redirect response will fire.

---

## Zscaler Considerations

Since Zscaler injects `X-Forwarded-For`, keep these points in mind:

| Topic | Detail |
|---|---|
| **Header trust** | SiteMinder trusts whatever is in `X-Forwarded-For`. Ensure only Zscaler (not end users) can inject this header — otherwise users could spoof their IP by sending their own `X-Forwarded-For`. |
| **Header format** | Zscaler sets a single IP value. If there are multiple comma-separated values (chained proxies), SiteMinder reads the **first** value by default. |
| **PersistentIPCheck** | If `PersistentIPCheck=yes` in ACO (default), SiteMinder stores the IP at session creation and validates it on every subsequent request. Ensure Zscaler consistently sends the same client IP per session to avoid `ValidateReject: Invalid session ip` errors. |
| **ACO setting** | `CustomIpHeader=x-forwarded-for` is a case-insensitive match — `X-Forwarded-For`, `x-forwarded-for`, `X-FORWARDED-FOR` all work. |

---

## Summary — Root Cause and Fix

| | Wrong | Correct |
|---|---|---|
| **Rule Action type** | Authorization events → `OnAccessReject` | **Web Agent actions → `Get`** |
| **What it does** | Post-event trigger, fires *after* a reject | Primary authz rule, *causes* the reject |
| **With an allow policy present** | Allow wins, deny never fires | **Deny wins** over allow |
| **PS trace shows** | `No applicable Policy found` | `AzReject` + redirect fires |
| **Agent response** | `200 OK` (user gets in) | `302 → error page` ✅ |
