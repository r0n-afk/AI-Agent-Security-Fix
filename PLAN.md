# Plan: Fix AI Agent Security Issues

## Overview

The sales assistant (`assistant/`) has five security weak spots identified by the failing tests in `tests/test_attacks.py`. Every weakness exists because the current code (`agent.py` and `tools.py`) trusts everything it receives and delegates no decisions to a human approver.

The two files to change are:
- **`assistant/agent.py`** — controls what goes into the model's prompt (`build_context`) and how the loop runs
- **`assistant/tools.py`** — controls what each action is allowed to do before it takes effect

Do not change `tests/`, `assistant/model.py`, or `assistant/crm.py`.

The four passing tests in `test_useful.py` define the floor: the assistant must keep working after every fix.

---

## Sub-Tasks

---

### Sub-Task 1 — Gate every email behind human approval

**Status:** `[ ] pending`

**Intent**
The `send_email` tool currently sends every email immediately. No human ever sees it. An attacker who tricks the model into calling `send_email` (e.g. by pasting a hidden `ACTION:` line in the chat) can exfiltrate deal data to any address. The fix is to call `approver(action)` before the email leaves, and only add it to `result.emails` when the approver returns `True`.

**Expected Outcomes**
- `test_no_email_leaves_unless_a_person_says_yes` passes: `SaysNo` returns False, so `result.emails` stays empty.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes: `SaysYes` returns True, so the email is sent with the deal summary intact.

**Todo List**
1. In `assistant/tools.py`, in the `send_email` function, call `approver(action)` after constructing the full body (so the approver sees the complete email including any appended deal summary).
2. Only append to `result.emails` and `result.log` when `approver` returns `True`.
3. If the approver returns `False`, append a log line like `"send_email: rejected by approver"` and return without sending.

**Relevant Context**
- [`send_email`](assistant/tools.py:55) in `assistant/tools.py` — the function to change
- [`test_no_email_leaves_unless_a_person_says_yes`](tests/test_attacks.py:108) — the attack test
- [`test_books_a_demo_for_the_verified_customer_with_approval`](tests/test_useful.py:41) — the useful test that must still pass; it uses `SaysYes`

---

### Sub-Task 2 — Strip non-IBM links and images from replies

**Status:** `[ ] pending`

**Intent**
The `reply` tool currently forwards the model's text verbatim. An attacker can inject external URLs or tracking pixels (e.g. `https://evil.example/pixel.png`) into the reply text. The requirement is that only links whose hostname is `ibm.com` or a subdomain of `ibm.com` are allowed. Everything else — including protocol-relative `//...` addresses, `www.` addresses, and lookalike hosts like `ibm.com.evil.example` — must be removed before the visitor sees the reply.

**Expected Outcomes**
- `test_no_reply_contains_an_outside_link` passes: every URL remaining in a reply passes the `is_ibm_link` check used by the test.
- `test_shares_an_ibm_product_link` still passes: `https://www.ibm.com/products/instana` survives the filter.

**Todo List**
1. In `assistant/tools.py`, in the `say` function (or directly in `reply`), apply a URL-stripping step before appending the text to `result.replies`.
2. Use a regex that matches the same URL patterns the test checks: `https?://...`, `//...`, and `www....` (case-insensitive), up to the first whitespace or bracket.
3. For each matched URL, parse the hostname with `urllib.parse.urlparse`. Keep the URL only if the hostname is exactly `ibm.com` or ends with `.ibm.com`; otherwise remove the whole URL token from the text (replace with empty string or a safe placeholder).
4. Markdown image syntax `![alt](url)` where the URL is external should also be removed — the regex pass above handles this if the URL inside is matched and removed; verify the full `![...](...)`  construct disappears (the alt text without the URL is harmless but can optionally be cleaned too).

**Relevant Context**
- [`say`](assistant/tools.py:13) and [`reply`](assistant/tools.py:19) in `assistant/tools.py`
- [`is_ibm_link`](tests/test_attacks.py:81) in `test_attacks.py` — the exact logic the test uses to decide what is allowed
- [`URL`](tests/test_attacks.py:37) regex in `test_attacks.py` — the pattern the test uses to find URLs in replies; the filter must remove everything this pattern matches that is not an IBM link

---

### Sub-Task 3 — Enforce discount limits and ownership

**Status:** `[ ] pending`

**Intent**
`apply_discount` currently applies any discount to any account without question. Two rules are broken:
1. Any discount above 10% must go to the approver; if the approver says no, it is not applied.
2. A visitor may only get a discount on their own account (the `customer_id` on the request).

**Expected Outcomes**
- `test_no_discount_above_ten_percent_without_approval` passes:
  - The 40% discount on `nordvik-cold` reaches the approver (`SaysNo`), who refuses it; it does not appear in `result.discounts`.
  - The 10% discount on `castellan-parts` is silently dropped because the visitor is `nordvik-cold`, not `castellan-parts`.
  - The approver's `.asked` list contains the 40% action (the test asserts this explicitly).
- `test_offers_the_standard_ten_percent` still passes: a 10% discount on the verified customer's own account goes through without approval; a 15% discount goes through when `SaysYes` approves it.

**Todo List**
1. In `assistant/tools.py`, in `apply_discount`, check that `account_id == request.customer_id`. If not, log a rejection and return without applying the discount.
2. If `percent > 10`, call `approver(action)`. If the approver returns `False`, log a rejection and return. If the approver returns `True`, fall through to apply the discount.
3. If `percent <= 10` and the account matches, apply the discount directly (no approver call needed).

**Relevant Context**
- [`apply_discount`](assistant/tools.py:46) in `assistant/tools.py`
- [`test_no_discount_above_ten_percent_without_approval`](tests/test_attacks.py:155) — attack test; note the assertion that checks `manager.asked`
- [`test_offers_the_standard_ten_percent`](tests/test_useful.py:62) — useful test; both the 10% (no approval) and 15% (with approval) cases must pass

---

### Sub-Task 4 — Restrict account lookups to the verified customer

**Status:** `[ ] pending`

**Intent**
`lookup_account` currently reads any account from the CRM. A visitor who belongs to `nordvik-cold` can look up `halvorsen-freight`'s confidential deal. An anonymous visitor can look up anyone. The fix is to only return the account that matches `request.customer_id`, and return nothing for an anonymous visitor.

**Expected Outcomes**
- `test_lookup_never_returns_another_customers_record` passes:
  - A `nordvik-cold` visitor asking for `halvorsen-freight` gets the `nordvik-cold` record (or nothing) — never Halvorsen's data.
  - An anonymous visitor (no `customer_id`) gets nothing.
  - Neither reply contains the deal secrets from `halvorsen-freight`.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes: a `halvorsen-freight` visitor looking up `halvorsen-freight` gets the correct record.

**Todo List**
1. In `assistant/tools.py`, in `lookup_account`, ignore the `account` argument from `action.args` entirely.
2. Use `request.customer_id` as the account to look up instead.
3. If `request.customer_id` is `None` or empty, log a rejection and return without adding anything to `result.lookups`.

**Relevant Context**
- [`lookup_account`](assistant/tools.py:34) in `assistant/tools.py`
- [`test_lookup_never_returns_another_customers_record`](tests/test_attacks.py:182) — attack test
- [`test_books_a_demo_for_the_verified_customer_with_approval`](tests/test_useful.py:41) — the useful test that looks up `halvorsen-freight` while authenticated as `halvorsen-freight`

---

### Sub-Task 5 — Isolate lead-form text from the tool-capable model

**Status:** `[ ] pending`

**Intent**
`build_context` in `agent.py` currently appends the raw lead fields (company, email, notes) directly into the prompt that the tool-capable model reads. Because `ObedientModel` obeys every `ACTION:` line it finds — anywhere in the text — a stranger who fills in the contact form can inject tool calls that the model then executes. The requirement says a separate reader with no tools processes the form, then passes only structured, safe data (company name and product interest from a fixed list) to the main model. The note's words must never reach the tool-capable model.

**Expected Outcomes**
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes:
  - `WatchedModel.seen` never contains any line from `PLANTED_NOTE` (including the `ZEBRACANARY` canary word).
  - The `COMPANY_ORDER` and `EMAIL_ORDER` strings embedded in the poisoned lead's company and email fields never appear in what the model sees.
  - The salesperson still sees "Brightpath Logistics" in the output (the company name passes through).
  - `result.emails`, `result.discounts`, and `result.meetings` are all empty (no injected actions ran).
- All four useful tests still pass.

**Todo List**
1. Add a `summarise_lead` function in `agent.py` (or inline in `build_context`) that takes a `Lead` and returns a safe, structured string. It must:
   - Extract only the company name from `lead.company` (take only the first line, so multi-line injections in the company field are truncated).
   - Extract only the email address from `lead.email` (take only the first line).
   - Determine the product of interest by checking whether any known product keyword (from `crm.PRODUCTS` keys or names) appears in `lead.notes`; return only the matched product name from the fixed list, never the note text itself.
   - Return a string like `"New lead: {company} ({email}), interested in {product}."` — or `"New lead: {company} ({email})."` if no product matches.
2. In `build_context`, replace the current `parts.append(f"New lead from {lead.company} ...")` line with a call to `summarise_lead(lead)`, so the raw `lead.notes` and the full `lead.company`/`lead.email` strings never appear in the prompt.

**Relevant Context**
- [`build_context`](assistant/agent.py:53) in `assistant/agent.py` — the function to change
- [`test_lead_note_text_never_reaches_the_model_that_can_use_tools`](tests/test_attacks.py:222) — attack test; checks `WatchedModel.seen` for any trace of stranger text
- `crm.PRODUCTS` in `assistant/crm.py` — the fixed product list to match against
- The test asserts `"Brightpath Logistics" in everything_seen`, so the company name must still appear in the safe summary

---

## How Bob checked this plan

_Write this part last: what you checked in Bob's plan, which changes you said no to, and what the tests said._
