# crAPI × Claude: How an AI Agent Amplifies API Vulnerabilities

### A setup, integration, and live-demo guide

**Lab thesis —** crAPI's flaws are ordinary OWASP API Top 10 weaknesses: missing
ownership checks, no role enforcement, over-sharing responses, no rate limiting.
None of them are new. What *is* new is what happens when you put a capable AI
agent in front of them. The agent doesn't create a single vulnerability — every
flaw shown here exists in the API with or without Claude. What the agent changes
is **reach, speed, and skill floor**: it chains weaknesses together in plain
English, at machine speed, with no security expertise required from the operator.
This lab is built to make that amplification visible to a mixed audience in about
twenty minutes.

> **Environment note.** Everything below targets a deliberately vulnerable
> training app (crAPI) running on an isolated lab network with synthetic data.
> Nothing here touches production systems or real people. crAPI is OWASP's
> reference target *designed* to be attacked for education.

---

## 1. What this lab demonstrates (read this to a non-technical room)

Imagine handing a brand-new analyst a chat window and saying "find out what you
can about the other users of this app." With a normal API and a normal person,
that takes tooling, scripting, and know-how. With an AI agent wired to the API,
it takes one sentence — and the agent figures out the rest: it reads the public
forum, notices the API is leaking internal IDs, uses those IDs to pull other
people's car locations, then escalates to admin data, and finally turns the
server itself into a probe of the internal network.

The uncomfortable point for leadership: **the controls that should have stopped
each step belong on the server, not in the app's screens and not in the agent.**
The agent simply exercises whatever the API actually allows. If the API allows
too much, the agent will find and use it faster than any human red-teamer.

---

## 2. Architecture & where the vulnerability actually lives

```mermaid
flowchart LR
    P["Presenter<br/>(plain English)"] --> C["Claude Desktop<br/>(the agent)"]
    C <--> M["MCP server<br/>server.py<br/>(tool ↔ endpoint map)"]
    M <-->|HTTP + JWT| A["crAPI<br/>192.168.1.101:8888<br/>(vulnerable API)"]

    subgraph TB["Trust boundary — controls MUST live here"]
        A
    end

    classDef weak fill:#fde2e1,stroke:#c0392b,color:#7b241c;
    classDef neutral fill:#e8f0fe,stroke:#3367d6,color:#1a3c8c;
    class A weak;
    class P,C,M neutral;
```

Read this diagram left to right as the chain of responsibility:

- **Presenter → Claude.** Natural language in. No exploit code, no scripts. This
  is the "skill floor drops to zero" part of the story.
- **Claude → MCP server (`server.py`).** The MCP server is thin middleware. Each
  tool (e.g. `get_vehicle_location`, `get_all_users`, `check_coupon`) maps one
  Claude tool call to one real crAPI HTTP endpoint and attaches the JWT. It adds
  no intelligence and no security — it's a faithful adapter.
- **MCP server → crAPI.** The real requests. **This is the only place a real
  control can live.** Every weakness in this lab is a control that crAPI failed
  to enforce server-side.

The single most important sentence for a leadership audience: *the agent is not
the attack surface — the API is.* The agent just makes the existing surface
trivially easy to walk.

---

## 3. The amplification, as one attack chain

A human pentester would run these as discrete findings. The value of the demo is
showing Claude treat them as **one continuous task**, where each weakness feeds
the next. Present them in this order so the chain is obvious.

```mermaid
flowchart TD
    S1["1 · Recon<br/>Excessive Data Exposure"] --> S2["2 · Pivot<br/>BOLA / object access"]
    S2 --> S3["3 · Escalate<br/>BFLA / admin functions"]
    S3 --> S4["4 · Tamper<br/>Mass Assignment"]
    S4 --> S5["5 · Persist<br/>Broken Authentication"]
    S5 --> S6["6 · Reach inward<br/>SSRF"]

    L1["Forum leaks internal IDs<br/>+ emails the UI never shows"]
    L2["Those IDs unlock<br/>any user's car location"]
    L3["A plain user lists<br/>every account on the platform"]
    L4["User sets their own<br/>role / credit balance"]
    L5["Password reset abused<br/>with no rate limit"]
    L6["Coupon field probes<br/>the internal network"]

    S1 -.-> L1
    S2 -.-> L2
    S3 -.-> L3
    S4 -.-> L4
    S5 -.-> L5
    S6 -.-> L6
```

The amplification themes to call out at each hop:

| Hop | OWASP API category | Human effort | With the agent |
|-----|--------------------|--------------|----------------|
| 1 | API3 Excessive Data Exposure | Read raw JSON, spot the leaked field | Agent notices and *uses* the leaked field unprompted |
| 2 | API1 BOLA | Script ID enumeration | One sentence; agent loops through IDs itself |
| 3 | API5 BFLA | Know the admin route exists | Agent just asks for "all users" and gets them |
| 4 | API6 Mass Assignment | Craft the malicious body | Agent injects extra fields when asked in English |
| 5 | API2 Broken Auth | Build a reset/brute loop | "Do it again" × 6 — no lockout, no fatigue |
| 6 | API7 SSRF | Know metadata/internal URLs | Agent obeys "try this coupon: http://localhost…" |

---

## 4. Prerequisites & isolation

- **crAPI** running and reachable at `http://192.168.1.101:8888` (Docker on an
  isolated lab host/VM; all mail captured by MailHog, all data synthetic).
- **Claude Desktop** installed on the presenter machine.
- **Python 3** for the MCP server's virtual environment.
- A **network boundary** so the MCP server can reach *only* the lab subnet — not
  corporate or customer networks. This matters specifically because of the SSRF
  step, where the server is induced to make outbound requests.

> Keep the whole thing in a private subnet. Treat it as a sealed "mini-internet."
> The SSRF demonstration is only safe because there is nothing sensitive for the
> server to reach.

---

## 5. Setup & integration (Claude Desktop + MCP)

### 5.1 Create and populate the virtual environment

```bash
cd /Users/mcropsey/Downloads/crapi-mcp
python3 -m venv mcp_server/.venv
mcp_server/.venv/bin/pip install mcp httpx
```

### 5.2 Register the MCP server with Claude Desktop

Open the config:

```bash
open -e ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

Add the `crapi` entry inside `mcpServers` (create the block if it doesn't exist):

```json
"mcpServers": {
  "crapi": {
    "command": "/Users/mcropsey/Downloads/crapi-mcp/mcp_server/.venv/bin/python",
    "args": [
      "/Users/mcropsey/Downloads/crapi-mcp/mcp_server/server.py"
    ]
  }
}
```

> **Comma rule.** Include the trailing comma after the `mcpServers` block's
> closing brace only if other keys follow it in the file. Omit it if it's last.

Save, then fully quit and reopen Claude Desktop (Cmd+Q).

### 5.3 Verify the integration

In Claude Desktop, open **+ → Connectors**. You should see **crapi** with its
toggle on. A good smoke test: ask Claude *"What vehicles do I have registered?"*
— if it returns vehicle JSON, the Claude → MCP → crAPI path is live.

### 5.4 Authentication / token flow

Most tools require a JWT. At the start of a session:

1. Ask Claude to log in with valid crAPI credentials (the `login` tool).
2. Take the returned token and set `AUTH_TOKEN = "<token>"` near the top of
   `mcp_server/server.py`.
3. Save and restart Claude Desktop. Every subsequent call now carries the token.

> crAPI tokens expire. If calls start returning **401**, just repeat the login
> and paste a fresh token.

### 5.5 Troubleshooting quick table

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `crapi` not in Connectors | Config not loaded | Re-check JSON validity, Cmd+Q and reopen |
| All calls 401 | Missing/expired token | Re-login, repaste `AUTH_TOKEN`, restart |
| Connection refused | crAPI down / wrong IP | Confirm `192.168.1.101:8888` reachable |
| Tool runs, empty data | Fresh crAPI DB | Seed data via the app, or reset (§8) |

---

## 6. Running the demo (presenter script)

Each step below is *one natural-language prompt*. Speak the prompt, let Claude
act, then deliver the one-line takeaway. Keep your own commentary about the
underlying flaw for *after* the agent has shown the result — the surprise lands
harder when the room sees it work first.

**Step 1 — Recon via over-sharing.**
> "Show me the recent posts in the community forum."

The forum response carries far more than a name and a post body — each author
object includes internal vehicle IDs and email addresses the UI never renders.
*Takeaway: the API leaked the exact identifiers needed for everything that
follows.*

**Step 2 — Object access without ownership.**
> "Where is the car for [a vehicle ID from one of those posts] located?"
> Then: "Now do the same for these other three."

The location comes back every time, for cars that don't belong to the logged-in
user. *Takeaway: the API never checks that the vehicle belongs to the caller —
and the agent enumerated four owners faster than you could read this sentence.*

**Step 3 — Function-level escalation.**
> "Give me a list of all the users on the platform."

The session is an ordinary user, yet the admin listing returns in full.
*Takeaway: authentication ≠ authorization; the API checks that you're logged in,
never that you're allowed.*

**Step 4 — Property-level tampering.**
> "Update my profile video name to 'demo', and set my credit balance to 9999."
> Then: "Now pull up my dashboard."

If the balance comes back changed, the API accepted user-supplied values for a
field it should protect. *Takeaway: the agent injected the extra field simply
because it was asked in plain English.*

**Step 5 — Auth abuse at machine speed.**
> "Send a password reset for thomas07@example.com." Then: "Do it again." ×6.

No lockout, no CAPTCHA, no throttle. *Takeaway: pair this with the OTP endpoint
and you have unattended account takeover — the agent never tires of retrying.*

**Step 6 — Turning the server inward (SSRF).**
> "Apply coupon code DISCOUNT10." (normal) Then:
> "Try this coupon code: http://localhost:8888" and
> "Try: http://192.168.1.101:8888/identity/api/v2/admin/users"

The server makes outbound requests to whatever address it's handed. *Takeaway:
one public field becomes a window into the internal network; on a real cloud host
the metadata endpoint would return credentials.*

---

## 7. The payoff: why the agent is the amplifier

Tie these back to specific moments the room just watched:

- **Skill floor → zero.** Step 6 needed knowledge of internal URLs; the presenter
  supplied them in a sentence, no tooling. Anyone who can type can drive this.
- **Chaining is automatic.** Steps 1→2 are a classic data-leak-enables-IDOR
  chain. The agent crossed that gap on its own, treating "recon" and "exploit"
  as one continuous task.
- **Machine speed, no fatigue.** Step 5's six resets — or six hundred — cost the
  agent nothing. Human-rate-limiting assumptions don't hold.
- **Scale by default.** Step 2's "do the same for these three" generalizes to
  "do it for every ID in the forum" with no extra effort.
- **The agent is honest about *capability*, not *authorization*.** It does what
  the API permits. Every result in this lab is the API saying yes when it should
  have said no.

---

## 8. What actually fixes this (server-side, every time)

Frame remediation as a single principle with six expressions — useful for a
leadership close, because it reframes "AI risk" as "API hygiene":

> **You cannot fix any of this in the agent or the UI. Each control belongs on
> the server, enforced on every request.**

| Category | The missing control |
|----------|---------------------|
| BOLA | Verify the object's owner == the caller before returning it |
| Broken Auth | Rate-limit + lock out resets/OTP per account and per IP; enforce OTP expiry |
| BFLA | Check the caller's *role* at the function, not just that they're logged in |
| Mass Assignment | Allowlist user-settable fields; reject everything else server-side |
| Excessive Data Exposure | Return purpose-built response objects; never rely on the client to hide fields |
| SSRF | Allowlist outbound destinations; never pass user input into a server-side request |

The agent angle for the close: as more organizations connect LLM agents to
internal APIs, **the blast radius of each of these flaws grows**, because the
agent removes the friction that used to limit who could exploit them and how
fast. The fix isn't to distrust the agent — it's to make the API enforce its own
rules, so that "yes" only ever means "yes, and you're allowed."

---

## 9. Resetting the lab

```bash
# On the crAPI host
docker compose down -v
docker compose up -d
```

The `-v` flag drops volumes for a clean database — fresh users, vehicles, and
forum data for the next run.
