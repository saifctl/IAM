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
    P6["<b>Phase 6 · Make it yours</b><br/>build a change without an LLM<br/>incl. runtime tenant onboarding"]
    P7["<b>Phase 7 · Beyond IAM: multi-tenant SaaS</b><br/>tenant data, lifecycle, limits, federation"]

    P0 --> P1 --> P2 --> P3
    P0 --> P4
    P3 --> P5
    P4 --> P5
    P5 --> P6 --> P7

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

- Add a third tool to the agent lab with its own Cedar rule.
- Add a Cedar `forbid` rule that blocks agents outside working hours (pass the hour in `context`).
- Write a one-page incident report for the compromised-contractor exercise, like you'd give a CISO.
- **Main exercise:** the tenant onboarding script below.

### Exercise: onboard a new tenant at runtime

Today the lab has exactly four scopes (`acme`/`globex` × `dev`/`prod`), hard-coded on purpose. Write `conjur-sandbox-lab/scripts/onboard-tenant.py` so an admin can run:

```bash
make onboard-tenant TENANT=initech
```

and get `initech/dev` and `initech/prod` working end to end, **without editing any file by hand and without touching the existing tenants**.

**What the script must do** (the list in [`AGENTS.md`](AGENTS.md) is your checklist):

1. **Validate the input first.** The tenant name is untrusted text that ends up in policy IDs, file paths, URLs and container names. Allow only something like `^[a-z][a-z0-9-]{1,30}$` and reject names that already exist.
2. **Load the Conjur policy** for the new branch, modeled on [`policy/05-tenants.yml`](conjur-sandbox-lab/policy/05-tenants.yml): API host, sender host, the four groups, two variables per environment. Adding is a POST; never use it to change existing grants.
3. **Create the secrets** (ingress token, signing key) at runtime. Reuse the provisioning logic in [`scripts/tenants.py`](conjur-sandbox-lab/scripts/tenants.py) rather than rewriting it. Never print them.
4. **Start the API containers** with the same hardening as the others (`read_only`, `cap_drop: ALL`, `no-new-privileges`, limits, own network). Generate a Compose override file rather than editing [`docker-compose.yml`](conjur-sandbox-lab/docker-compose.yml).
5. **Add the gateway routes** to [`config/tenant-nginx.conf`](conjur-sandbox-lab/config/tenant-nginx.conf) and reload the gateway.
6. **Make validation accept the tenant:** [`config/tenants.json`](conjur-sandbox-lab/config/tenants.json), [`app/message.py`](conjur-sandbox-lab/app/message.py), [`scripts/send-message.py`](conjur-sandbox-lab/scripts/send-message.py).
7. **Prove isolation before reporting success:** `initech/dev` must accept its own sender and reject every other tenant's (and vice versa). Then `make test-tenants` must still pass for the original four.
8. **Be safe to re-run.** Running it twice must not rotate secrets or duplicate anything, and a failure halfway must leave a clear state (all or nothing, or resumable).

**Then write `offboard-tenant.py`**, which is harder: revoke with explicit PATCH deletion statements (not POST), stop and remove the containers and routes, remove the secrets, then prove the old token gets **401**. Decide what you keep for audit.

**Design questions to answer in writing:**
- Who may run onboarding, and how does the script prove the caller is that admin?
- The repo currently says tenants are "intentionally explicit, not dynamically provisioned untrusted input". What changes in the threat model once they're dynamic?
- Every tenant still shares one Conjur account, so the account admin can reach all of them. When would a customer require a separate account?

---

## Phase 7 · Beyond IAM: multi-tenant SaaS

**When:** after phases 0–6. Your repo covers the *security* side of multi-tenancy (identity, isolation, scoped secrets). A real SaaS product needs more. These are the gaps, in a sensible order, with a small build exercise for each.

**Reference to read alongside:** [SAP-archive/btp-cap-multitenant-saas](https://github.com/SAP-archive/btp-cap-multitenant-saas) (archived). Read its multitenancy concepts and tenant-container guides for how a vendor does this. Skip the SAP-specific deployment.

| # | Gap | What to learn | Build exercise |
|---|---|---|---|
| 1 | **Tenant data** | Isolation models: shared tables with a `tenant_id` column (pool), schema per tenant (bridge), database per tenant (silo). Trade-offs in cost, isolation, and backups. | Store accepted messages in PostgreSQL. Do it with schema per tenant, then with row-level security on a shared table, and try to read another tenant's rows in both. |
| 2 | **Tenant lifecycle** | Subscribe → provision → upgrade → suspend → offboard, as one state machine. | Extend your phase 6 scripts into states (`provisioning`, `active`, `suspended`, `offboarded`) recorded in one registry file, with a `suspend` that blocks access without deleting data. |
| 3 | **Upgrading every tenant** | Rolling database migrations across many tenants; what happens when one fails. | Add a column to the messages table and write a script that migrates every tenant schema, stopping safely if one fails. |
| 4 | **Noisy neighbors** | Per-tenant rate limits and quotas so one customer can't slow down the rest. | Add a per-tenant request limit at the gateway and prove one tenant hitting it doesn't affect the others. |
| 5 | **Usage metering** | Counting usage per tenant for billing, without leaking one tenant's numbers to another. | Count accepted messages per tenant per day; expose a report only the provider admin can read. |
| 6 | **Customer identity federation** | Each customer signs in with *their own* identity provider (SAML/OIDC), mapped to the right tenant. | In Okta, add a second identity provider for one tenant and route its users to that tenant only. Check a user from one company can't sign in to another's tenant. |
| 7 | **Tenant admins** | Delegated administration: each customer manages its own users, never other tenants'. | Give each tenant an admin role that can manage that tenant's Okta group only. Try to cross the boundary. |

Self-check at the end:
- Which isolation model would you pick for 10 large customers, and which for 10,000 small ones? Why?
- Where in your system could one tenant's data still leak to another (logs, caches, backups, error messages)?
- What does offboarding a customer legally and technically require you to delete, and what must you keep?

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
