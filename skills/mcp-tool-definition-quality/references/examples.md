# Before-and-after examples

These examples are original to this skill, not taken from the TDQS spec. The scores are rough estimates, there to show which dimension moved.

## 1. Tautology to specific purpose

Before (est. ~1.5–2, tier D or C: Purpose ~2, Usage 2, Behavior 2, Parameters low):

The deterministic tautology gate checks for an exact match after lowercasing and trimming, so `"Search orders"` against `search_orders` doesn't trigger it because the underscore differs. The LLM still judges it a restated name, so expect Purpose around 2 either way.

```json
{
  "name": "search_orders",
  "description": "Search orders",
  "inputSchema": { "type": "object", "properties": { "q": { "type": "string" } } }
}
```

After (est. ~4, tier A):

```json
{
  "name": "search_orders",
  "description": "Full-text search over a customer's orders by product name, SKU, or note text. Returns up to 50 matches, newest first. To look up one order by ID, use get_order instead.",
  "inputSchema": {
    "type": "object",
    "required": ["customer_id", "q"],
    "properties": {
      "customer_id": { "type": "string", "description": "Customer ID, e.g. cus_123." },
      "q": { "type": "string", "description": "Search text. Matched against product name, SKU, and order notes." }
    }
  },
  "annotations": { "readOnlyHint": true, "openWorldHint": false }
}
```

What changed: verb, resource, and scope (Purpose); a named alternative (Usage); a read-only annotation plus a result limit (Behavior); full parameter coverage (Parameters).

## 2. A mutating tool with undisclosed side effects

Before (Behavior ~2, Usage ~2):

```json
{
  "name": "archive_project",
  "description": "Archives a project."
}
```

After:

```json
{
  "name": "archive_project",
  "description": "Archives a project: hides it from lists and makes it read-only for all members. Open tasks are closed and members are notified by email. Reversible with restore_project within 30 days, after which the project is deleted permanently. Requires the project admin role.",
  "annotations": { "readOnlyHint": false, "destructiveHint": true, "idempotentHint": true }
}
```

What changed: the description now covers what annotations can't (notifications, the 30-day deletion, the role needed), and names the undo tool.

## 3. Contradicting the annotations

```json
{
  "name": "sync_contacts",
  "description": "Pulls contacts from the CRM and writes them to the address book.",
  "annotations": { "readOnlyHint": true }
}
```

The description says it writes, but the annotation says read-only. This scores Behavioral Transparency 1 and raises the Annotation Contradiction flag. Fix whichever one is wrong, almost always the annotation.

## 4. A shadowed pair

Before: `list_events()`, which takes no arguments (cost 0), and `query_events(filter)`, where `filter` is a required nested object with required fields (a cost well above 4). The pair passes the prefilter. Both answer "what events are there?", so agents call `list_events` and filter the results themselves.

After, option A (separate the purposes and say so):
- `list_events`: "Lists only today's events for the current user. For any other date range, status, or attendee, use query_events."
- `query_events`: "Finds events by date range, status, or attendee. For just today's events, list_events is simpler."

After, option B (merge): drop `list_events`, make every argument of `query_events` optional, and default to today's events for the current user.

## 5. Concise is not the same as under-specified

A long description can be fine if every sentence adds something the schema doesn't say. A short one like "Gets data" fails Purpose, Usage, and Conciseness all at once. Cut repetition of the schema, not information.
