Build a Microsoft Copilot Studio agent package. Everything is Copilot Studio +
Power Automate configuration — do NOT write a hosted service, SDK project, or any
application code. The REST API already exists and is not mine to change.

Entra ID app registration, scopes, and tenant-wide consent are ALREADY DONE.
Do not generate PowerShell, consent scripts, or app-registration instructions.
Assume the connection authenticates successfully for every user.

## Goal

A user asks the agent a question in Microsoft Teams. The agent calls an existing
Entra ID-protected REST API AS THAT USER (their identity in the token, not mine),
and renders the returned markdown verbatim.

## Environment

- Microsoft 365 tenant, ~40 users
- Power Platform DLP permits exactly one connector:
  `HTTP with Microsoft Entra ID (preauthorized)`
- The connection already exists, using auth type `Log in with Microsoft Entra ID`,
  configured with the Application ID URI and Base Resource URL
- Agent authored in Copilot Studio; the API call runs in a Power Automate agent flow
- Tool credentials: End-user credentials (per-user identity)
- Target channels: Microsoft Teams and M365 Copilot

## API contract (fixed — do not redesign)

````
POST  <<< https://your-api.example.com >>>/cio/chat/streaming
Authorization: Bearer <the signed-in user's delegated token>
Content-Type: application/json

{
  "message":      "what is the view on tesla",
  "chat_history": "[]",
  "uid":          "<dynamic guid>"
}

200 OK
{
  "result": "markdown string"
}
````

- `message` is the user's own words, passed through verbatim
- `chat_history` is a JSON array serialised to a STRING, defaulting to "[]"
- `result` is markdown and must reach the user UNMODIFIED

## Deliverables

README.md                        Order of work: flow -> topic -> publish
TROUBLESHOOTING.md               Flow, topic and rendering failures only
topics/cio-chat.mcs.yaml         Pasteable into the Copilot Studio code editor
flow/FLOW-SETUP.md               The flow actions, step by step
flow/build-body-expression.txt   The Compose expression, with the escaping rationale
flow/parse-json-schema.json      Schema for the Parse JSON action

## Non-negotiable constraints

These are learned failure modes. Encode each one; do not simplify them away.

### Flow body construction

- Build the JSON body with nested setProperty(json('{}'), ...), never a string
  template. A hand-typed { "message": "@{...}" } breaks the moment a user types
  an apostrophe or a quote — `what's Tesla's view?` must work.
- Warn that the trigger names inputs text, text_1, text_2 by the ORDER THEY WERE
  ADDED, not by their display names.
- `uid` uses guid() per call. Document the per-conversation variant using
  System.Conversation.Id passed in as an extra input.
- The HTTP action's Body field is @{string(outputs('BuildBody'))}
- The Url is relative (/cio/chat/streaming); the Base Resource URL lives on the
  connection.

### Topic

- Capture the user's question with System.Activity.Text — do NOT add a Question
  node asking them to repeat themselves.
- The Message node must contain ONLY the result variable. Any surrounding text
  breaks markdown rendering in Teams. Say so in a comment.
- State clearly that the flow-invocation node cannot be hand-written in YAML: it
  references an environment-specific internal flow id that only exists after the
  flow is published in that tenant. Mark the exact insertion point, show the
  approximate shape as a comment, and give the GUI steps to add it once.
- Include a commented-out Condition node for the blank/failed result case.

### Platform limits to document

- The connector base64-encodes the request body; binary payloads are unsupported
  by design. Advise testing with a single-word message before building on top.
  If the body arrives mangled at the API, this connector is the wrong tool and a
  custom connector is required — say so plainly rather than suggesting workarounds.
- The endpoint is named /streaming but returns a single JSON object. This
  connector has no streaming action and `Respond to the agent` is a single
  synchronous return, so the flow reads the body in one shot. Note that if the
  service ever genuinely streams, this design cannot consume it.
- Agent flows have a hard 100-second synchronous ceiling (FlowActionTimedOut).
  An LLM-backed endpoint can exceed it. Advise timing a realistic question before
  publishing.
- 100 API calls per connection per 60 seconds.
- For a flow to appear in the tool picker it needs ALL of: the
  `When an agent calls the flow` trigger, a `Respond to the agent` action,
  Asynchronous response Off, membership of a solution, the Copilot Studio plan,
  and publication. Give this as a checklist.
- If `Credentials to use` is missing from the tool page, it is an environment or
  environment-group policy in the Power Platform admin center under
  Settings > Product > Features > Copilot Studio agents. Give the path.

### One design point to state in the README

End-user credentials mean each user sees a one-time `Connect to continue` card
before their first call. That is expected behaviour, not a defect — a connection
is a stored token bound to one account, so per-user identity necessarily implies
a per-user connection. Do not present it as something to eliminate.

## Style

- Comments in the YAML explain WHY, not WHAT
- Tables for lookups; no filler prose
- No emoji
- Every placeholder a human must replace is obvious at a glance
- No Entra ID setup content anywhere

## Done when

- Every file above exists and parse-json-schema.json is valid JSON
- cio-chat.mcs.yaml parses as YAML and contains no tabs
- The Compose expression handles apostrophes and double quotes in user input
- No resource URI, base URL or tenant id is hardcoded outside a clearly marked
  placeholder
- README is followable start to finish by someone who has not seen this thread
````
````

Worth running afterwards, since the topic schema moves faster than training data:

````
Check topics/cio-chat.mcs.yaml against the current Microsoft Learn docs for the
Copilot Studio topic code editor — verify every `kind:` value exists.
````
