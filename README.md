# browser-refs

Python Playwright numbered accessibility snapshot refs.

A small method for driving a page from its accessibility tree instead of
fragile CSS selectors or raw coordinates: take a snapshot, number every
interactive element, act only through those numbers, and stop when a
number no longer identifies exactly one element.

## How it works

1. **Snapshot.** Capture the accessibility tree of the current page
   (roles, accessible names, and state such as `disabled` or `checked`).
2. **Number.** Assign each actionable node a short ref in document
   order — `e1`, `e2`, `e3`, … — and keep a table mapping each ref to
   its role, accessible name, and occurrence index among nodes with the
   same role and name.
3. **Act by ref.** Resolve a ref back to a Playwright locator with
   `page.get_by_role(role, name=name)` (plus `nth` when the snapshot
   recorded duplicates), then click, fill, or read through that locator.
4. **Re-snapshot.** After any navigation or DOM change that matters,
   take a fresh snapshot. Refs belong to one snapshot generation only.

Example snapshot lines:

```text
- heading "Checkout" [level=1]
- textbox "Email" [ref=e4]
- textbox "Password" [ref=e5] [value redacted]
- button "Pay now" [ref=e6]
- link "Cancel" [ref=e7]
```

## Safety rules

- **Stale refs stop.** If a ref comes from an older snapshot generation,
  or resolves to zero elements, do not guess a replacement. Stop,
  re-snapshot, and pick a ref from the new snapshot.
- **Ambiguous refs stop.** If a ref resolves to more than one element,
  do not silently take `.first`. Stop and disambiguate from a fresh
  snapshot (for example with a recorded occurrence index or a narrower
  scope).
- **Secrets are redacted.** Never put the value of a password field — or
  tokens, one-time codes, payment details, or secret query parameters —
  into a snapshot, log, or evidence file. Record `[value redacted]`
  instead, and redact before anything is printed or saved.
- **Private networks are blocked.** Before navigating, and again on
  every redirect, check the destination host. Refuse loopback, private,
  link-local, and cloud-metadata addresses unless a local target was
  explicitly allowlisted for development. Intercept requests with
  Playwright routing and abort any that resolve to a blocked range, so
  a public page cannot bounce the browser onto an internal service.

## JSON evidence

Each run writes a machine-readable evidence file so a session can be
replayed, diffed, or audited without re-running it. It contains the
snapshot and one record per action — never secret values:

```json
{
  "snapshot_id": "2026-12-18T19:44:00Z-1",
  "url": "https://example.com/checkout",
  "refs": [
    {"ref": "e4", "role": "textbox", "name": "Email", "nth": 0},
    {"ref": "e6", "role": "button", "name": "Pay now", "nth": 0}
  ],
  "actions": [
    {"ref": "e4", "action": "fill", "value": "[redacted]", "result": "ok"},
    {"ref": "e6", "action": "click", "result": "ok"}
  ]
}
```

## Python sketch

```python
from dataclasses import dataclass, field
import ipaddress, json, socket
from urllib.parse import urlparse

class StaleRef(Exception): pass
class AmbiguousRef(Exception): pass

@dataclass
class Ref:
    ref: str
    role: str
    name: str
    nth: int = 0

@dataclass
class Snapshot:
    generation: int
    url: str
    refs: dict[str, Ref] = field(default_factory=dict)

def number(nodes, generation, url):
    """Walk accessibility nodes in document order, numbering actionable ones."""
    snap, seen = Snapshot(generation, url), {}
    for node in nodes:
        role, name = node.get("role"), node.get("name", "")
        if role not in {"button", "link", "textbox", "checkbox", "combobox"}:
            continue
        nth = seen.get((role, name), 0)
        seen[(role, name)] = nth + 1
        ref = f"e{len(snap.refs) + 1}"
        snap.refs[ref] = Ref(ref, role, name, nth)
    return snap

def resolve(page, snap, generation, ref):
    if generation != snap.generation:
        raise StaleRef(f"{ref} is from snapshot {generation}, re-snapshot first")
    target = snap.refs.get(ref)
    if target is None:
        raise StaleRef(f"unknown ref {ref}")
    locator = page.get_by_role(target.role, name=target.name)
    count = locator.count()
    if count == 0:
        raise StaleRef(f"{ref} ({target.role} {target.name!r}) no longer exists")
    if count <= target.nth:
        raise AmbiguousRef(f"{ref} now matches {count} elements, stopping")
    return locator.nth(target.nth)

def assert_public_url(url, allow_private=False):
    host = urlparse(url).hostname or ""
    for info in socket.getaddrinfo(host, None):
        ip = ipaddress.ip_address(info[4][0])
        if not ip.is_global and not allow_private:
            raise ValueError(f"blocked non-public address for {host}: {ip}")

def save_evidence(path, snap, actions):
    evidence = {
        "url": snap.url,
        "refs": [vars(r) for r in snap.refs.values()],
        "actions": actions,  # values already redacted by the caller
    }
    with open(path, "w", encoding="utf-8") as f:
        json.dump(evidence, f, indent=2)
```

Redact secret field values before they reach a snapshot line, an action
record, or `save_evidence` — for example, treat any
`input[type="password"]`, payment field, or token-like value as
`[value redacted]` at capture time, not as a cleanup step afterwards.
