# IAM study plan

A self-study path through the three labs in this repo, from basics to advanced. Each phase has a goal, what to do, something to break on purpose, and questions to answer **in your own words, without looking at the code**. If you can't answer them, stay in that phase.

Budget: roughly 1–2 weeks per phase at a few hours a week. The [memo](#memo-iam-cheat-sheet) at the bottom is a one-page reminder of the key ideas.

## Learning path

```mermaid
flowchart TD
    P0["<b>Phase 0 · Foundations</b><br/>AuthN vs AuthZ, RBAC, tokens<br/><i>no code, reading only</i>"]
    P1["<b>Phase 1 · Workload identity & secrets</b><br/>conjur-sandbox-lab<br/>policies, app.py, rotation"]
    P2["<b>Phase 2 · Human mistakes & containment</b><br/>compromised-contractor exercise"]
    P3["<b>Phase 3 · Zero trust & isolation</b><br/>multi-tenant APIs, container hardening"]
    P4["<b>Phase 4 · Human IAM with Okta</b><br/>okta-iam-suite<br/>PKCE/OIDC, MFA, joiner-mover-leaver"]
    P5["<b>Phase 5 · Agent identity & delegation</b><br/>conjur-agent-identity<br/>signed grant chains, Cedar"]
    P6["<b>Phase 6 · Make it yours</b><br/>build a change without an LLM"]

    P0 --> P1 --> P2 --> P3
    P0 --> P4
    P3 --> P5
    P4 --> P5
    P5 --> P6

    subgraph M["Machines (Conjur)"]
        P1
        P2
        P3
    end
    subgraph H["Humans (Okta)"]
        P4
    end
    subgraph A["AI agents (Conjur + Cedar)"]
        P5
    end
```

Phases 1–3 and phase 4 are independent: if you want to start with human logins, do phase 4 first. Phase 5 uses ideas from both.

---

## Phase 0 · Foundations

**Goal:** know the vocabulary before touching code.

**Do:**
- Read the [memo](#memo-iam-cheat-sheet) below until every term makes sense.
- Paste any JWT (for example one from the Okta lab later) into a decoder like jwt.io and identify `iss`, `sub`, `aud`, `exp`.
- Read the "Architecture" sections of the three lab READMEs. Don't try to understand everything, just the boxes and arrows.

**Self-check:**
- What's the difference between authentication and authorization? Give an example where one succeeds and the other fails.
- Why is a signed token not the same as an encrypted token?
- What does "least privilege" protect you from?

---

## Phase 1 · Workload identity & secrets

**Lab:** [`conjur-sandbox-lab/`](conjur-sandbox-lab/README.md) · needs Docker

**Goal:** understand how a *service* (not a person) proves who it is and gets only its own secrets.

**Do:**
1. `make test` (offline), then `make up`, `make init`, `make test-app`.
2. Read the policies in order: [`policy/01-root.yml`](conjur-sandbox-lab/policy/01-root.yml) → [`02-app-identity.yml`](conjur-sandbox-lab/policy/02-app-identity.yml) → [`03-secrets.yml`](conjur-sandbox-lab/policy/03-secrets.yml). Draw who can read what.
3. Read [`app/app.py`](conjur-sandbox-lab/app/app.py): `_authenticate` (API key → short-lived token) and `check_permissions` (proves it *cannot* read the other service's key).
4. `make rotate` and watch `credential_version` change while the service keeps working.

**Break it:** in `03-secrets.yml`, give the checkout host read access to the fraud key. Reload policies and run `python app.py check` for checkout. It should now fail with "can read a forbidden secret". Undo it.

**Self-check:**
- Why does each service have its own host identity instead of sharing one?
- Why exchange an API key for a short-lived token instead of sending the API key every time?
- What happens to a running service when its secret is rotated?

---

## Phase 2 · Human mistakes & containment

**Lab:** [`docs/security-exercise.md`](conjur-sandbox-lab/docs/security-exercise.md)

**Goal:** see a real-world incident end to end: an over-granted contractor, an attack, containment, recovery.

**Do:** run all six steps of the exercise (`make exercise-init`, `make act ...`, `make exercise-expose`, `make exercise-contain`, `make exercise-recover`, `make exercise-report`).

**Break it:** after `exercise-contain`, try Eve's retained token. Work out *why* it still worked (or didn't) for its remaining lifetime.

**Self-check:**
- Why does revoking a user not instantly kill a token they already have?
- What's "separation of duties", and which roles in the exercise show it?
- Why must an additive policy POST never be used to *remove* a grant?

---

## Phase 3 · Zero trust & isolation

**Lab:** [`docs/zero-trust-multitenancy.md`](conjur-sandbox-lab/docs/zero-trust-multitenancy.md), [`docs/container-security.md`](conjur-sandbox-lab/docs/container-security.md)

**Goal:** understand that identity alone isn't enough: networks, tenants and containers are layers too.

**Do:**
1. `make tenants-init`, then send messages with curl to each tenant/environment.
2. Try sending to a tenant you're not scoped to, and read which layer refused it.
3. `make container-security` and read each probe it runs.
4. In [`docker-compose.yml`](conjur-sandbox-lab/docker-compose.yml), find `read_only`, `cap_drop`, `no-new-privileges`, `mem_limit`, `pids_limit` and explain each one.

**Break it:** remove `read_only: true` from one message backend, re-run the container check, and see what it reports.

**Self-check:**
- Why must the tenant never come from the request body or a header?
- If an attacker gets code execution inside a container, what do the hardening options stop them from doing?
- What does "zero trust" mean in one sentence?

---

## Phase 4 · Human IAM with Okta

**Lab:** [`okta-iam-suite/`](okta-iam-suite/README.md) · needs a free Okta Integrator org

**Goal:** understand how *people* sign in and how their access follows them through a job.

**Do:**
1. Follow [`docs/setup.md`](okta-iam-suite/docs/setup.md) carefully. Setting up the Okta org is half the learning.
2. `make okta-setup && make okta-test`, then `make okta-login`.
3. Read [`okta_lab/login.py`](okta-iam-suite/okta_lab/login.py): `pkce_pair`, `_authorization_url`, the `state` check in `_CallbackHandler`, and `_validate_jwt`.
4. Do all seven [exercises](okta-iam-suite/docs/exercises.md): joiner, MFA, mover, JIT, compromised credential, leaver, access review.

**Break it:** in `login.py`, skip the `state` comparison. Explain what attack that opens up (login CSRF). Undo it.

**Self-check:**
- Draw the authorization-code + PKCE flow from memory (the memo has the answer).
- What's the difference between the ID token and the access token, and who is each one for?
- In a "mover" scenario, why remove the old access *before* adding the new?

---

## Phase 5 · Agent identity & delegation

**Lab:** [`conjur-agent-identity/`](conjur-agent-identity/README.md) · Node 22+

**Goal:** the frontier topic: letting AI agents act for a human *without* handing them the human's power or secrets.

**Do:**
1. `make agent-setup && make agent-test && make agent-demo`. Read the demo output line by line.
2. Read [`src/delegation.mjs`](conjur-agent-identity/src/delegation.mjs) one function at a time: `root` → `verify` → `child` → `makeProof`/`verifyProof`.
3. Read [`policies/agents.cedar`](conjur-agent-identity/policies/agents.cedar): one `permit`, three `forbid`s. In Cedar, a matching `forbid` always beats a `permit`.
4. Do [`docs/security-exercises.md`](conjur-agent-identity/docs/security-exercises.md), especially the prompt-injection one.
5. Read [`docs/research.md`](conjur-agent-identity/docs/research.md): it states the four open questions the lab investigates.

**Break it:** in `attenuates()`, remove the `maxRecords` comparison. Run `npm test` and find which test catches a sub-agent granting itself more records.

**Self-check:**
- Why can't a prompt (even a convincing one) grant an agent permissions here?
- What stops an agent from copying another agent's grant chain and using it?
- Why does the gateway re-check revocation *after* fetching the secret?

---

## Phase 6 · Make it yours

Do at least one of these **without an LLM writing the code**. Use [`AGENTS.md`](AGENTS.md) as the checklist of everything a change must touch.

- Add a fifth tenant/environment to the message APIs.
- Add a third tool to the agent lab with its own Cedar rule.
- Add a Cedar `forbid` rule that blocks agents outside working hours (pass the hour in `context`).
- Write a one-page incident report for the compromised-contractor exercise, like you'd give a CISO.

---

## Memo: IAM cheat sheet

### The core split

| | Question | Example in this repo |
|---|---|---|
| **Authentication (AuthN)** | *Who are you?* | Okta sign-in with MFA; a Conjur host trading its API key for a token |
| **Authorization (AuthZ)** | *What are you allowed to do?* | Conjur policy grants; Cedar `permit`/`forbid` rules |
| **Audit** | *What did you do?* | Exercise reports, gateway audit log, Okta System Log |

### Identity types

- **Human:** a person signs in (Okta). Protected by passwords + MFA.
- **Workload / machine:** a service like `checkout` (Conjur host). No human to type an MFA code, so it gets its own identity and short-lived tokens.
- **Agent:** an AI acting *for* a human. Gets a narrowed, signed, expiring slice of the human's authority, never the human's credentials.

### Access-control models

- **RBAC:** permissions attached to roles; users get roles. *"Developers can read dev secrets."*
- **ABAC:** decisions use attributes. *"Allow if principal.tenant == resource.tenant."* Cedar does this.
- **Least privilege:** grant the minimum, for the minimum time.
- **Deny by default / fail closed:** anything unknown or broken means no.
- **Separation of duties:** no single person can both make and approve a risky change.

### Tokens

- **JWT** = `header.payload.signature`. It's **signed, not encrypted**: anyone can read the payload. Verifying the signature only proves it wasn't changed.
- Key claims: `iss` (who issued it), `sub` (who it's about), `aud` (who it's for), `exp` (when it dies).
- **Access token:** for the API. **ID token:** for the app, to know who logged in.
- A token stays valid until `exp` even after you disable the user. That's why lifetimes are short and containment is needed.

### OAuth 2.0 / OIDC authorization code + PKCE

```mermaid
sequenceDiagram
    participant U as User
    participant App as App (login.py)
    participant Okta
    participant API
    App->>App: make random verifier + challenge = SHA256(verifier)
    App->>U: open browser to /authorize (challenge, state, nonce)
    U->>Okta: sign in + MFA
    Okta->>App: redirect with code + state
    App->>App: check state matches (blocks login CSRF)
    App->>Okta: POST /token (code + verifier)
    Okta->>Okta: SHA256(verifier) == challenge? (blocks stolen code)
    Okta->>App: ID token + access token
    App->>App: verify signatures, iss, aud, exp, nonce
    App->>API: request with access token
```

- **PKCE:** a stolen authorization code is useless without the verifier.
- **state:** proves the redirect answers *your* login, not an attacker's.
- **nonce:** ties the ID token to *this* login, so an old one can't be replayed.

### Joiner / mover / leaver

- **Joiner:** create identity → then grant access.
- **Mover:** remove old access → then add new. Watch for stale tokens.
- **Leaver:** block access → revoke sessions → deactivate. Don't delete right away: you need the audit trail.
- **JIT (just-in-time):** temporary elevated access that expires on its own.
- **Access review:** regularly ask "does everyone still need what they have?"

### Delegation to agents (phase 5)

- **Attenuation:** each hop can only *narrow* permissions (fewer tools, fewer records, earlier expiry), never widen.
- **Signed chain:** each grant includes a hash of its parent, so the chain can't be reordered or forged.
- **Holder-bound proof:** an agent signs each request with its own key, so a stolen chain alone is useless.
- **Replay protection:** each proof has a one-time ID (`jti`).
- **PEP vs PDP:** the gateway *enforces* (Policy Enforcement Point); Cedar *decides* (Policy Decision Point).

### Attacks → defenses

| Attack | Defense |
|---|---|
| Stolen password | MFA |
| Stolen authorization code | PKCE |
| Login CSRF | `state` check |
| Stolen token | Short `exp`, audience check, revocation + containment |
| Over-granted user or service | Least privilege, access reviews, policy tests |
| Replayed request | One-time `jti`, short proof lifetime |
| Tenant hopping | Tenant fixed by deployment, never by the request |
| Compromised container | Read-only FS, `cap_drop: ALL`, non-root, resource limits |
| Prompt injection on an agent | Authority lives in signed grants + Cedar, never in prompt text |
| Secret leak via logs | Never log secrets; generic error messages |
