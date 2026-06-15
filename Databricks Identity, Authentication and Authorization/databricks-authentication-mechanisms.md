# Databricks Authentication Mechanisms

> **Databricks IAM · Pillar 2 of 3 (Authentication)**
> Grounded in official [docs.databricks.com](https://docs.databricks.com/aws/en/) (AWS), verified June 2026. Cloud differences flagged. IAM features change often — reconfirm version-sensitive details against the linked docs before acting.

**Authentication = proving who you are.** Authorization — what you're then allowed to do — is a separate pillar.

> *Analogy: authentication is showing your passport at the front desk; an OAuth token is the wristband a tool wears so it doesn't have to show the passport every minute.*

---

## 1. The big picture: two questions first

Before any mechanism makes sense, separate two questions people constantly conflate.

### Who is logging in?

- **User account** — a human, for interactive work.
- **Service principal** — a non-human identity (app, script, job, CI/CD pipeline). A "robot user."

### What are they logging into?

- **Account level** — the account console and account-level APIs (`accounts.cloud.databricks.com`). Identities, SSO, and billing live here.
- **Workspace level** — one workspace's UI and its APIs (`https://<workspace>.cloud.databricks.com`).

### Two families of authentication

Every mechanism falls into one of these. Mixing them up is the **#1 source of confusion**.

```mermaid
flowchart TD
    A[I need to authenticate to Databricks] --> B{Who / what is it?}
    B -->|Human in a browser| C[Family 1: Human UI login]
    B -->|Tool / API / automation| D[Family 2: Programmatic auth]

    C --> C1[SSO: SAML 2.0 or OIDC]
    C --> C2[MFA in your IdP]
    C1 -.account level.-> C3[(Account console<br/>+ workspaces via unified login)]

    D --> D1{Human or machine?}
    D1 -->|Human using a tool| D2[OAuth U2M<br/>browser login, short-lived tokens]
    D1 -->|Machine / automation| D3[OAuth token federation<br/>recommended, no stored secret]
    D3 -->|federation unavailable| D4[OAuth M2M<br/>service principal + client secret]
    D4 -->|last resort| D5[PAT — legacy]
```

| Family | Trigger | Mechanism |
|---|---|---|
| 👤 **Human UI login** | A person reaching the browser console | **SSO (SAML / OIDC) + MFA** |
| ⚙️ **Programmatic / token-based** | CLI, SDKs, Terraform, JDBC/ODBC, REST API | **OAuth & PATs** |

---

## 2. Family 1 — Human login to the UI *(account level)*

### Single Sign-On (SSO)

**Plain version:** instead of a Databricks-specific password, you log in through your company's identity provider (IdP), which vouches for you.

- **Protocols:** SAML 2.0 *or* OpenID Connect (OIDC). Your IdP needs at least one.
- **Unified login (modern default):** a single SSO configuration covers the account console *and* all workspaces. Accounts created after **June 21, 2023**, or that hadn't configured SSO before **Dec 12, 2024**, have it on and it **cannot be disabled**.
- **Emergency access:** once account SSO is on, *everyone — including admins — must use it*. Configure emergency access for up to **20 users** (password + security key) to avoid lockout.

**Configure it** *(account admin required)*: Account console → **Settings → Security → Single sign-on** → enter IdP settings → **Test SSO** → **Enable SSO**.

> **Cloud difference:** On **Azure Databricks**, identity is backed by **Microsoft Entra ID** natively — Entra *is* the IdP, so you don't wire up SAML/OIDC the same way. The flow above is the AWS/GCP pattern.

### Multi-Factor Authentication (MFA)

- If you use **SSO**, do MFA **in your IdP** (where you already enforce policy). Databricks-native MFA can only be enabled when SSO is *not* configured.
- Native MFA lives at Account console → **Security → Authentication**, with three modes: **Recommended** (default), **Required**, **Disabled**.

### Provisioning identities (the prerequisite)

SSO proves *who* you are, but the user/group must **exist** in Databricks first:

- **Automatic identity management** (newest, recommended) or **SCIM provisioning** — sync users/groups from your IdP.
- **Just-in-time (JIT) provisioning** — create the account on first successful SSO login.

---

## 3. Family 2 — Programmatic auth (OAuth & tokens)

How tools authenticate. Databricks wraps these in **unified authentication** (standard env vars + a `.databrickscfg` profile) so you configure credentials once. Listed below in Databricks' **recommended order**.

### 3.1 OAuth token federation — *most recommended*

**Idea:** your IdP or CI/CD runtime already issues a trusted JWT (JSON Web Token). Federation **exchanges that JWT for a Databricks OAuth token** — you never create or rotate a Databricks secret.

Two flavors:

- **Account-wide token federation** — all users/SPs use IdP tokens; usually paired with SCIM.
- **Workload identity federation** — automated workloads (e.g. GitHub Actions) authenticate as a service principal with *no stored secret*.

**Best for:** CI/CD and automation where storing secrets is a liability.

### 3.2 OAuth M2M (machine-to-machine) — service principals

**Idea:** a service principal authenticates with a **client ID + OAuth secret** (the OAuth 2.0 *client-credentials* flow) to get a short-lived token.

- **Token lifetime:** each access token is valid **~1 hour**; tooling auto-refreshes.
- **Scope:** mint at the **account level** to call account + workspace APIs, or **workspace level** for a single workspace.
- **Setup:** create a service principal → generate an **OAuth secret** → supply client ID + secret.

```ini
# .databrickscfg profile for OAuth M2M (service principal)
[my-sp]
host          = https://<workspace>.cloud.databricks.com
client_id     = <service-principal-client-id>
client_secret = <oauth-secret>
```

#### The OAuth M2M handshake (client-credentials flow)

```mermaid
sequenceDiagram
    autonumber
    participant SP as ⚙️ Service Principal<br/>(your job / app)
    participant OA as 🔐 Databricks OAuth<br/>token endpoint
    participant API as 📦 Databricks API<br/>(account / workspace)

    Note over SP,OA: Setup (one-time): admin creates the SP<br/>and generates an OAuth secret

    SP->>OA: client_id + client_secret<br/>(client-credentials grant)
    OA->>OA: Validate credentials
    OA-->>SP: access_token (valid ~1 hour)
    SP->>API: Authorization: Bearer <token>
    API->>API: Token valid & not expired?
    API->>API: Authorization check —<br/>what may this SP do? (grants / entitlements)
    API-->>SP: ✅ response (or ⛔ if not permitted)
    Note over SP,OA: On expiry, SDK/CLI silently repeats<br/>the request — no secret ever leaves config
```

### 3.3 OAuth U2M (user-to-machine) — humans using tools

**Idea:** you authenticate **interactively in your browser**; the CLI/SDK manages short-lived tokens for you.

- **Token lifetime:** tokens expire in **under an hour** — far safer than a long-lived PAT if leaked.
- **Best for:** a developer running the CLI or an SDK from a laptop.

```bash
databricks auth login --host https://<workspace>.cloud.databricks.com
```

### 3.4 Personal Access Token (PAT) — *legacy*

**Idea:** a long-lived string you paste into tools. Workspace-level only.

- **Why avoid:** long-lived = high blast radius if leaked, and you rotate it manually.
- **Still fine for:** quick tests, or tools that only accept a raw token.

---

## 4. Comparison at a glance

| Method | Identity | Level | Token life | Stored secret? | Best for |
|---|---|---|---|---|---|
| **SSO (SAML/OIDC)** | User (human) | Account (+ workspaces via unified login) | Session | No (IdP-managed) | UI login |
| **OAuth token federation** *(rec)* | User or SP | Account or workspace | Short-lived | **None** (exchanges JWT) | CI/CD, automation |
| **OAuth M2M** | Service principal | Account or workspace | ~1 hour | Yes (client secret) | Jobs, automation |
| **OAuth U2M** | User | Workspace / account | < 1 hour | No (browser flow) | Devs using CLI/SDK |
| **PAT** *(legacy)* | User or SP | Workspace | Long-lived (you set) | Yes (the token) | Legacy / quick tests |

---

## 5. Common mistakes & gotchas

- **Account vs. workspace admin.** SSO, MFA, and identity provisioning are **account-level** (account admin) — not in workspace admin settings.
- **"SSO secures my API calls too."** No. SSO is for *UI login*. CLI/SDK/REST calls still need OAuth or a PAT — a different family entirely.
- **Treating a PAT as the default.** It's now the *fallback*. Prefer OAuth U2M (humans) and federation / M2M (machines).
- **Account-token vs workspace-token scope.** A workspace-level OAuth token *cannot* call account APIs. Mint at the account level if you need both.
- **Forgetting the identity must exist.** SSO authenticates, but the user/SP must already be provisioned (SCIM / automatic identity management / JIT) or login fails.
- **MFA + SSO double-config.** If SSO is on, enforce MFA in your IdP — native Databricks MFA is only for the no-SSO case.
- **Lockout risk.** Once unified-login SSO is enabled, everyone uses it — set up emergency access *before* enabling.
- **Cloud assumptions.** Azure uses Entra ID natively (managed identities, Entra SPs); AWS/GCP use SAML/OIDC SSO config. Don't copy an Azure flow onto AWS.

---

## Sources — official Databricks documentation (AWS), verified June 2026

- [Authorize access to Databricks resources](https://docs.databricks.com/aws/en/dev-tools/auth/)
- [OAuth token federation](https://docs.databricks.com/aws/en/dev-tools/auth/oauth-federation)
- [OAuth M2M (service principals)](https://docs.databricks.com/aws/en/dev-tools/auth/oauth-m2m)
- [OAuth U2M (users)](https://docs.databricks.com/aws/en/dev-tools/auth/oauth-u2m)
- [Configure SSO in Databricks](https://docs.databricks.com/aws/en/security/auth/single-sign-on/)
- [Configure multi-factor authentication](https://docs.databricks.com/aws/en/security/auth/mfa)
