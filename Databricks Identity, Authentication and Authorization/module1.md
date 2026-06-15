# Module 1 — Hands-On Lab
# The Identity Model: From Zero to a Fully Configured Identity Landscape

> **Starting point:** A brand-new Azure subscription and no existing Databricks setup
> **End state:** A fully configured Databricks account with users, service principals, groups, identity federation, and workspace assignments — all concepts from Module 1 experienced firsthand
> **Time estimate:** 3–4 hours
> **Cost:** Minimal (workspace creation is free; DBUs are only consumed when compute runs)

---

## Prerequisites

Before you begin, ensure you have:

- An Azure account with a **Pay-As-You-Go** subscription (not a Free Trial — Databricks doesn't support Free Trial subscriptions)
- **Azure Contributor or Owner** role on the subscription
- Access to a user with the **Entra ID Global Administrator** role (needed only once, for establishing the first Databricks account admin)
- A terminal with Python 3.8+ installed (for CLI exercises later)

---

## What You're Building

By the end of this lab you will have:

```
Entra ID (your tenant)
     │
     ├── admin@<tenant>.onmicrosoft.com ───────► Databricks Account
     │   (native org user, account admin)          │
     │                                              │
     ├── testuser@<tenant>.onmicrosoft.com          │
     │   (second user for testing)                  │
     │                                              │
     └── sp-etl-pipeline                            │
         (Databricks-managed SP)                    │
                                                    │
                                         ┌──────────┴──────────┐
                                         ▼                      ▼
                                     WS-Dev                WS-Staging
                                     (identity-federated)  (identity-federated)
                                     
Groups (account-level):
  data-platform
  ├── data-engineers (you + sp-etl)
  └── data-analysts (testuser)

Unity Catalog grants on auth_lab catalog proven working
Workspace-local group failure demonstrated
```

---

## Phase 1: Establish the Account Level (The Top Tier)

This phase teaches you how the Databricks account — the top tier of the identity architecture — comes into existence and how the first admin is bootstrapped.

### Lab 1.1: Create Your First Azure Databricks Workspace

The workspace creation in the Azure portal triggers the Databricks account creation behind the scenes. No workspace, no account.

**Steps:**

1. Sign in to the **Azure portal** at `portal.azure.com`
2. Click **Create a resource** → search for **Azure Databricks**
3. Click **Create** and fill in:
   - **Subscription:** Your Pay-As-You-Go subscription
   - **Resource group:** Click **Create new** → name it `rg-databricks-auth-lab`
   - **Workspace name:** `dbw-auth-lab-dev` (this will be your "dev" workspace)
   - **Region:** Choose the region closest to you
   - **Pricing tier:** Select **Premium** (required for role-based access control and audit logs)
4. Click **Review + Create** → **Create**
5. Wait 2–3 minutes for deployment to complete

**What just happened conceptually:**
- Azure created a Databricks workspace resource in your subscription
- Behind the scenes, Databricks created (or linked to) an **account** — the top-tier identity container
- Your Azure user was automatically made a **workspace admin** of this workspace
- Unity Catalog was automatically enabled (for accounts created after Nov 2023), which also enabled **identity federation**

**Record these values — you'll need them throughout the lab:**
```
Workspace URL:  https://adb-<numbers>.<number>.azuredatabricks.net
Resource group: rg-databricks-auth-lab
Region:         _______________
```

### Lab 1.2: Create a Proper Organizational User in Entra ID

> **⚠ CRITICAL STEP — Do This Before Accessing the Databricks Account Console**
>
> If you created your Azure subscription with a personal email (Gmail, Outlook.com, Yahoo, etc.), you MUST create an organizational Entra ID user before attempting to log into the Databricks account console. Personal emails cannot resolve to a specific Entra ID tenant, and the Databricks login flow will fail.

**Why this is necessary:**

When you sign up for Azure with a personal email (e.g., `yourname@gmail.com`), Microsoft creates:
1. A **personal Microsoft Account (MSA)** linked to your email
2. An **Entra ID tenant** with an auto-generated domain (e.g., `yournamegmail.onmicrosoft.com`)

Your personal email is technically an *external guest* inside your own tenant. When the Databricks account console (`accounts.azuredatabricks.net`) tries to authenticate you, it needs to route to a specific Entra ID tenant. But `gmail.com` is Google's domain, not an Entra ID tenant — so the login flow routes to the "Microsoft Services" consumer tenant, where your account doesn't exist.

**The error you'll see if you try with a personal email:**

```
"Selected user account does not exist in tenant 'Microsoft Services'
and cannot access the application '2ff814a6-3304-4ab8-85cb-cd0e6f879c1d'
in that tenant. The account needs to be added as an external user in
the tenant first."
```

This happens because:
```
yourname@gmail.com
  → Entra ID: "gmail.com? That's not my tenant"
  → Routes to Microsoft Services consumer tenant
  → User not found → LOGIN FAILS
```

**Steps to fix this:**

1. Go to **Azure portal** → **Microsoft Entra ID** → **Users** → **New user** → **Create new user**
2. Fill in:
   - **User principal name:** `admin` (this becomes `admin@<yourtenant>.onmicrosoft.com`)
   - **Display name:** `Databricks Admin`
   - **Password:** Create a strong password and note it down
3. Click **Create**

4. Now assign this new user the **Global Administrator** role:
   - Go back to **Entra ID** → **Users** → click the new `admin` user
   - Click **Assigned roles** → **Add assignments** → search for **Global Administrator** → **Add**

5. Also give this user access to the Azure subscription:
   - Go to **Subscriptions** → click your subscription → **Access control (IAM)**
   - **Add role assignment** → **Contributor** → select the `admin` user → **Save**

6. **Find your tenant domain** (you'll need this):
   - Go to **Entra ID** → **Overview** → look for **Primary domain**
   - It will be something like `yournamegmail.onmicrosoft.com`

**Record:**
```
Org user:       admin@<yourtenant>.onmicrosoft.com
Tenant domain:  <yourtenant>.onmicrosoft.com
Tenant ID:      _______________
```

**Why `admin@...onmicrosoft.com` works but `yourname@gmail.com` doesn't:**

```
admin@yourtenant.onmicrosoft.com
  → Entra ID: "yourtenant.onmicrosoft.com? That's my tenant"
  → Finds the native user directly
  → Auth succeeds → passes identity to Databricks
  → LOGIN WORKS

yourname@gmail.com
  → Entra ID: "gmail.com? That's not any Entra ID tenant"
  → Routes to Microsoft consumer tenant
  → User not found
  → LOGIN FAILS
```

### Lab 1.3: Establish the First Account Admin

**Steps:**

1. **Sign out** of the Azure portal completely
2. **Sign in** with the organizational user you just created: `admin@<yourtenant>.onmicrosoft.com`
3. Navigate to **`https://accounts.azuredatabricks.net`**
4. Sign in with the same organizational credentials
5. Databricks automatically creates an **account admin** role for you upon first login

**What just happened conceptually:**
- You now have access to the **account console** — the management plane for the top tier
- Your organizational identity is now an **account admin**
- The Global Administrator role was only needed for this bootstrapping step — it's not needed going forward

6. Explore the account console:
   - **Workspaces** tab: You should see `dbw-auth-lab-dev` listed here
   - **User management** tab: Check which users appear
   - **Catalog** tab: A Unity Catalog metastore was auto-created for your region

**Record:**
```
Account console:  https://accounts.azuredatabricks.net
Account ID:       _______________ (find this in the URL or Settings)
```

### Lab 1.4: Understand the Ghost Admin Problem

> **Real-World Scenario:** When you created the workspace in Lab 1.1, you were signed in with your personal email. Azure passed that identity to Databricks as an admin. But that identity can't actually log into the account console. This creates a "ghost admin" — an admin who exists in the system but can never exercise their power.

**Steps:**

1. In the **account console** → **User management** → **Users** tab
2. Count how many users you see. You will likely see **two or three users**:

   | User | How It Got Here | Can Login to Account Console? |
   |------|----------------|------|
   | `yourname@gmail.com` | Azure workspace deployment pushed it | **NO** — gmail.com can't resolve to a tenant |
   | `yourname_gmail.com#EXT#@<tenant>.onmicrosoft.com` | Automatic identity management synced the #EXT# shadow from Entra ID | **YES** — the #EXT# UPN resolves to your tenant |
   | `admin@<tenant>.onmicrosoft.com` | You logged into the account console in Lab 1.3 | **YES** — native org user, clean resolution |

3. **Understanding the `#EXT#` user:**

   When you signed up for Azure with a personal email, Entra ID created a shadow representation of your account inside the tenant using the `#EXT#` convention:

   ```
   yourname_gmail.com#EXT#@yourtenant.onmicrosoft.com
   │                │     │                           │
   │  Original email│     │  Your tenant's domain     │
   │  (@ → _)       │     │                           │
   └────────────────┘     └───────────────────────────┘
         "Who you are"         "Which tenant you're in"
   ```

   The `#EXT#` marker means "external user" — your real identity lives outside this tenant (in Microsoft's consumer account system), but a local reference exists so you can participate in the directory. If you go to **Azure Portal** → **Entra ID** → **Users** → click on your personal account, you'll see:
   - **Identities:** MicrosoftAccount (federated)
   - **B2B collaboration:** "Current user is external"
   - **User type:** Member (despite being external)

4. **The security concern:** Your `yourname@gmail.com` identity is listed as an **Account admin** in Databricks but can never actually log in to exercise that power. This is an orphaned admin — it shows up in audit reports and counts against your admin inventory.

5. **Fix it:** Consider removing the account admin role from the Gmail identity (since it can never login anyway) and ensuring `admin@<tenant>.onmicrosoft.com` is your sole account admin:
   - Account console → **User management** → click on the Gmail user
   - **Roles** tab → toggle off **Account admin** (if possible)
   - Or leave it documented — you'll understand why it exists now

**What you've learned:** When you create an Azure account with a personal email, you become an external guest in your own house. The organizational user (`admin@...onmicrosoft.com`) is the native resident. For anything that needs clean tenant resolution (like the Databricks account console), use the native resident.

### Lab 1.5: Create a Second Workspace

To truly understand the two-tier model, you need multiple workspaces that share the same account-level identities.

**Steps:**

1. Sign into the **Azure portal** with `admin@<yourtenant>.onmicrosoft.com`
2. **Create a resource** → **Azure Databricks** again
3. Fill in:
   - **Subscription:** Same subscription
   - **Resource group:** Same `rg-databricks-auth-lab`
   - **Workspace name:** `dbw-auth-lab-staging`
   - **Region:** Same region as before (required to share the Unity Catalog metastore)
   - **Pricing tier:** **Premium**
4. Click **Review + Create** → **Create**
5. After deployment, go to the **account console** → **Workspaces** tab

**Verify:** You should now see both `dbw-auth-lab-dev` and `dbw-auth-lab-staging` listed. Both share the same account, the same identity pool, and the same Unity Catalog metastore.

**Record:**
```
Dev workspace URL:     https://adb-<numbers>.<number>.azuredatabricks.net
Staging workspace URL: https://adb-<numbers>.<number>.azuredatabricks.net
```

---

## Phase 2: Users — Human Identities

This phase teaches you how users enter the Databricks system, how they're managed at the account level, and how they get assigned to workspaces.

### Lab 2.1: Examine Your Own User Identity

**Steps:**

1. In the **account console** → **User management** → **Users** tab
2. Find `admin@<yourtenant>.onmicrosoft.com` in the list
3. Click on it and examine:
   - **User information** tab: Note the ID, External ID, Email
   - **Roles** tab: You should see **Account admin** toggled on
   - Look for the banner: *"Details for this user are managed externally by the Identity Provider"* — this indicates Entra ID is the source of record

4. Now check the workspace assignment:
   - Account console → **Workspaces** → click `dbw-auth-lab-dev` → **Permissions**
   - Verify your admin user appears in the permissions list

**Observe:** Your single identity exists at the account level and can be assigned to both workspaces. This is identity federation in action — one identity, multiple workspace assignments.

### Lab 2.2: Create a Second User at the Account Level

**Steps:**

1. First, create the user in **Entra ID** (so it's a proper organizational identity):
   - Azure portal → **Entra ID** → **Users** → **New user** → **Create new user**
   - **User principal name:** `testuser`
   - **Display name:** `Test User`
   - **Password:** Set a password and note it
   - Click **Create**

2. Now add this user to the Databricks account:
   - Account console → **User management** → **Users** → **Add user**
   - Enter: `testuser@<yourtenant>.onmicrosoft.com`
   - Click **Add**

3. **Observe at this point:** The user exists in the account but has **no workspace access, no data access, no compute access**. This is the "secure by default" principle — existence in the account grants nothing by itself.

4. Now assign this user to the **dev** workspace only:
   - Account console → **Workspaces** → click `dbw-auth-lab-dev`
   - **Permissions** tab → **Add permissions**
   - Search for `testuser` → set permission level to **User** → **Save**

5. Verify the user is **not** in the staging workspace:
   - Account console → **Workspaces** → click `dbw-auth-lab-staging`
   - **Permissions** tab → confirm the user is absent

**What you've demonstrated:** The same account-level user is selectively assigned to workspaces. The account owns the identity; workspaces get assignments.

### Lab 2.3: Understand Deactivation vs Deletion

> **Important Context:** The Databricks UI deactivation toggle only appears for users managed through SCIM or automatic identity management. For users created manually in the Databricks account console, the UI typically only shows a **Delete** option. This is a UI limitation, not a conceptual one — deactivation is always available via the API.

**Why the toggle doesn't appear for manually created users:**

When you click on `testuser` in the account console, you'll see:
- A **Delete user** button (top right)
- First name and Last name fields
- But **no deactivation toggle**

This happens because without SCIM or automatic identity management configured, Databricks treats the user as "manually managed." The deactivation toggle surfaces only when Databricks knows an identity provider is managing the user lifecycle.

This is an important Module 1 insight: **the full identity lifecycle management (including deactivation) requires the provisioning infrastructure covered in Module 2.** Manual management is limited.

**Experience deactivation via the API:**

1. You can still deactivate the user via the SCIM API. Open a notebook in the dev workspace or use `curl`:

```bash
# Find your account ID from the account console URL
ACCOUNT_ID="<your-account-id>"

# Find the user's Databricks ID from the account console
# (click on testuser → note the ID field, e.g., 140949398113299)
USER_ID="<testuser-databricks-id>"

# You'll need an access token — generate one from the workspace
# Settings → Developer → Access tokens → Generate new token
TOKEN="<your-token>"

# Deactivate the user
curl -X PATCH \
  "https://accounts.azuredatabricks.net/api/2.0/accounts/${ACCOUNT_ID}/scim/v2/Users/${USER_ID}" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "schemas": ["urn:ietf:params:scim:api:messages:2.0:PatchOp"],
    "Operations": [{
      "op": "replace",
      "path": "active",
      "value": false
    }]
  }'
```

2. After running this, go back to the account console → User management → Users
3. The testuser's status should now show as **deactivated** (or the user may be hidden from the default "active users" view — use the search to find them)

4. To **reactivate**, run the same call with `"value": true`

**What this teaches:** Deactivation is always available via the API. The UI toggle is a convenience that requires SCIM integration. In production, you never manually deactivate users — your IdP handles it automatically through SCIM sync (covered in Module 2).

5. **Reactivate the testuser** before continuing — you'll need them active for later labs.

---

## Phase 3: Service Principals — Machine Identities

This phase teaches you to create, configure, and use service principals — the non-human identities that should run your production workloads.

### Lab 3.1: Create a Databricks-Managed Service Principal

**Steps:**

1. Account console → **User management** → **Service principals** tab
2. Click **Add service principal**
3. Select **Databricks managed** under Management type
4. Enter display name: `sp-etl-pipeline`
5. Click **Add**

**Record the Application ID — you'll need it throughout:**
```
SP Display Name:  sp-etl-pipeline
Application ID:   _______________
```

6. Click on `sp-etl-pipeline` to explore its detail page:
   - **Roles** tab: No admin roles by default (good — least privilege)
   - **Permissions** tab: You (the creator) are listed as **Service principal: Manager**
   - **Workspaces** tab: Not assigned to any workspace yet

### Lab 3.2: Assign the SP to a Workspace and Configure Entitlements

**Steps:**

1. Account console → **Workspaces** → click `dbw-auth-lab-dev`
2. **Permissions** tab → **Add permissions**
3. Search for `sp-etl-pipeline` → set permission level to **User** → **Save**

4. Now configure entitlements for the SP in the workspace:
   - Open the **dev workspace** UI (launch from Azure portal or navigate to the workspace URL)
   - Go to Settings → **Identity and access** → **Service principals** → **Manage**
   - Find `sp-etl-pipeline` → click on it
   - Under **Entitlements**, enable:
     - `Workspace access` (can access the workspace)
     - `Databricks SQL access` (can use SQL warehouses)
   - Do NOT enable `Allow cluster creation` (following least-privilege)

### Lab 3.3: Generate an OAuth Secret

This is the credential the SP will use to authenticate via OAuth M2M.

**Steps:**

1. Account console → **User management** → **Service principals** → `sp-etl-pipeline`
2. Click the **Secrets** tab
3. Click **Generate secret**
4. **IMMEDIATELY** copy and save both values — the secret is only shown once:

```
Client ID (Application ID): _______________
Client Secret:               _______________
```

> **Security note:** In a production environment, this secret would go into Azure Key Vault or another secret manager. Never put it in a notebook, a repo, or a config file that might be committed to version control.

### Lab 3.4: Experience the Manager vs User Role Gotcha

This is the most commonly missed step. Let's observe the issue first, then fix it.

**Steps:**

1. Account console → **User management** → **Service principals** → `sp-etl-pipeline`
2. Click the **Permissions** tab
3. Observe: You have the **Service principal: Manager** role (auto-assigned to the creator)
4. Notice: You do **NOT** have the **Service principal: User** role

**What this means in practice:**
- You CAN configure the SP, generate secrets, manage its roles (**Manager**)
- You CANNOT set a job's "Run As" to this SP — you'll get a permission error (**needs User**)
- You CANNOT create PATs on behalf of this SP (**needs User**)

5. **Fix it:** Click **Grant access** → search for your own email (`admin@<tenant>.onmicrosoft.com`) → select **Service principal: User** → **Save**

6. Verify by checking the Permissions tab again — you should see two role entries for yourself:
   - Service principal: Manager
   - Service principal: User

**The lesson:** Manager and User are separate roles. The creator only gets Manager. You must explicitly grant User to anyone who needs to run jobs as this SP. Forgetting this step is the #1 reason "Run As" fails in production.

### Lab 3.5: Create an Entra ID Managed SP (Azure Only)

On Azure, you can also create a service principal that integrates with Entra ID, allowing it to access both Databricks and other Azure services with the same identity.

**Steps:**

1. Go to **Azure portal** → **Entra ID** → **App registrations** → **New registration**
   - Name: `sp-external-integration`
   - Supported account types: **Single tenant**
   - Click **Register**
2. Copy the **Application (client) ID** from the Overview page:
   ```
   Entra ID SP Application ID: _______________
   ```

3. Link it to Databricks:
   - Account console → **User management** → **Service principals** → **Add service principal**
   - Select **Microsoft Entra ID managed**
   - Paste the Application ID from step 2
   - Enter display name: `sp-external-integration`
   - Click **Add**

**Compare the two SPs:**

| Property | sp-etl-pipeline | sp-external-integration |
|----------|----------------|------------------------|
| Management type | Databricks managed | Entra ID managed |
| Auth methods | Databricks OAuth, PAT | Databricks OAuth, Entra ID tokens |
| Can access Azure services | No | Yes (if Azure roles assigned) |
| Managed in | Databricks only | Entra ID + Databricks |
| Best for | Databricks-only automation | Cross-platform (Databricks + Azure) |

---

## Phase 4: Groups — Permission Containers

This phase teaches you to create groups at the correct level (account), observe the workspace-local group trap, and build a practical permission hierarchy.

### Lab 4.1: Create Account-Level Groups

**Steps:**

1. Account console → **User management** → **Groups** tab
2. Create three groups by clicking **Add group** for each:

   **Group 1:**
   - Name: `data-engineers`
   - Add members: `admin@<tenant>.onmicrosoft.com` + `sp-etl-pipeline`

   **Group 2:**
   - Name: `data-analysts`
   - Add members: `testuser@<tenant>.onmicrosoft.com`

   **Group 3:**
   - Name: `data-platform` (this will be the parent group)
   - Add members: the group `data-engineers` + the group `data-analysts`

You've just created a **nested group hierarchy:**
```
data-platform
├── data-engineers
│   ├── admin@<tenant>.onmicrosoft.com
│   └── sp-etl-pipeline
└── data-analysts
    └── testuser@<tenant>.onmicrosoft.com
```

3. Assign the `data-platform` group to the dev workspace:
   - Account console → **Workspaces** → `dbw-auth-lab-dev` → **Permissions**
   - **Add permissions** → search for `data-platform` → set to **User** → **Save**

**What this does:** Every member of `data-platform` (including all members of nested sub-groups) now has access to the dev workspace. If you add someone to `data-engineers` tomorrow, they automatically get workspace access through inheritance.

### Lab 4.2: Create a Workspace-Local Group (The Anti-Pattern)

Now let's deliberately create the wrong kind of group to see the consequences.

**Steps:**

1. Open the **dev workspace** UI
2. Settings → **Identity and access** → next to **Groups**, click **Manage**
3. Click **Add group** → name it `local-test-group` → add your email → **Save**

4. Now go to the **account console** → **User management** → **Groups** tab
5. Search for `local-test-group`

**Observe:** The group does **NOT** appear at the account level. It's trapped inside the workspace. This is a workspace-local group.

6. Now test the Unity Catalog limitation. Open a SQL editor in the dev workspace and run:

```sql
-- First, create a test catalog and table
CREATE CATALOG IF NOT EXISTS auth_lab;
CREATE SCHEMA IF NOT EXISTS auth_lab.test;
CREATE TABLE IF NOT EXISTS auth_lab.test.sample (id INT, value STRING);

-- Try to grant access to the workspace-local group
GRANT USE CATALOG ON CATALOG auth_lab TO `local-test-group`;
```

**Expected result:** This will **fail** with an error indicating the group is not recognized. Workspace-local groups cannot be used in Unity Catalog GRANT statements.

7. Now try the same grant with the account-level group:

```sql
GRANT USE CATALOG ON CATALOG auth_lab TO `data-analysts`;
```

**Expected result:** This **succeeds**. Account-level groups are fully recognized by Unity Catalog.

**The lesson is visceral:** You've now seen firsthand why Databricks insists on account-level groups. Workspace-local groups look like they work, until you try to use them for data governance.

### Lab 4.3: Verify Group Nesting Inheritance

**Steps:**

1. In the dev workspace SQL editor, run:

```sql
-- Grant to the parent group
GRANT USE CATALOG ON CATALOG auth_lab TO `data-platform`;
GRANT USE SCHEMA ON SCHEMA auth_lab.test TO `data-platform`;
GRANT SELECT ON SCHEMA auth_lab.test TO `data-platform`;
```

2. Now check effective permissions:

```sql
-- Check grants on the catalog
SHOW GRANTS ON CATALOG auth_lab;
```

**Observe:** The grant was made to `data-platform`, but members of `data-analysts` (a nested sub-group) inherit the permission. One grant at the top flows down to all nested members.

### Lab 4.4: Clean Up the Workspace-Local Group

**Steps:**

1. Dev workspace → Settings → **Identity and access** → **Groups** → **Manage**
2. Find `local-test-group` → click the kebab menu → **Delete**

In a real environment, you'd migrate workspace-local groups to account groups rather than deleting them. Databricks provides migration tooling for this purpose.

---

## Phase 5: The Default `admins` Group and Admin Role Hierarchy

### Lab 5.1: Inspect the Built-In Groups

**Steps:**

1. Dev workspace → Settings → **Identity and access** → **Groups** → **Manage**
2. Find the **`admins`** group — this is a built-in group that cannot be deleted
3. Click on it and see who's in it

**Key understanding:** Membership in the `admins` group = workspace admin privileges. This is how workspace admin is technically implemented — it's a group membership, not a separate flag.

### Lab 5.2: Map the Admin Role Hierarchy

**Steps:**

1. **Account admin:** Account console → **User management** → **Users** → filter by "Only account admins"
   - List who has account admin: _______________
   - Include any ghost admins (personal email users who can't actually login) — document them

2. **Workspace admin (dev):** Dev workspace → Settings → **Identity and access** → **Groups** → check `admins` membership

3. **Workspace admin (staging):** Staging workspace → same check

4. **Metastore admin:** Account console → **Catalog** → click your metastore → check admin assignment

**Record your admin map:**
```
Account admins:            [list emails — note which can actually login]
Ghost admins:              [personal emails that can't access account console]
Dev workspace admins:      [list emails]
Staging workspace admins:  [list emails]
Metastore admin:           [email or "none assigned"]
```

---

## Phase 6: Verify Identity Federation End-to-End

This phase ties everything together by proving the identity model works across workspaces.

### Lab 6.1: The Cross-Workspace Identity Test

**Steps:**

1. Assign the `data-platform` group to the **staging** workspace:
   - Account console → **Workspaces** → `dbw-auth-lab-staging` → **Permissions**
   - **Add permissions** → `data-platform` → **User** → **Save**

2. Also assign `sp-etl-pipeline` directly to the staging workspace:
   - In the same Permissions tab → **Add permissions** → search for `sp-etl-pipeline` → **User** → **Save**

3. Now verify: In the **staging** workspace, go to Settings → Identity and access → Users:
   - All members of `data-platform` (including nested sub-group members) should be visible
   - The service principal `sp-etl-pipeline` should be visible

4. The testuser should now appear in BOTH workspaces — all through a single group assignment at the account level.

**What you've proven:** One identity definition at the account level → one group assignment → access to both workspaces. This is the power of identity federation combined with account-level groups.

### Lab 6.2: The Service Principal Cross-Workspace Test

**Steps:**

1. Install the Databricks CLI and SDK if you haven't already:
   ```bash
   pip install databricks-sdk databricks-cli --upgrade
   ```

2. Create a `.databrickscfg` profile for the service principal pointing at the dev workspace:
   ```bash
   cat >> ~/.databrickscfg << 'EOF'

   [sp-etl-dev]
   host = https://adb-<your-dev-workspace-numbers>.azuredatabricks.net
   client_id = <sp-etl-pipeline Application ID from Lab 3.1>
   client_secret = <secret from Lab 3.3>
   EOF
   ```

3. Test authentication against the dev workspace:
   ```bash
   databricks current-user me --profile sp-etl-dev
   ```
   **Expected:** Returns the service principal's identity details.

4. Now create a second profile pointing at the **staging** workspace:
   ```bash
   cat >> ~/.databrickscfg << 'EOF'

   [sp-etl-staging]
   host = https://adb-<your-staging-workspace-numbers>.azuredatabricks.net
   client_id = <same Application ID>
   client_secret = <same secret>
   EOF
   ```

5. Test authentication against the staging workspace:
   ```bash
   databricks current-user me --profile sp-etl-staging
   ```
   **Expected:** Same SP identity, different workspace. One service principal, two workspaces — exactly the pattern you'd use for a pipeline that promotes data from dev to staging.

**What you've proven:** A single service principal with a single OAuth secret can authenticate to multiple workspaces. The identity lives at the account level; the workspace assignment determines where it can operate. This is identity federation working end-to-end.

---

## Phase 7: Document Your Identity Landscape

This final phase consolidates everything into a reference document.

### Lab 7.1: Build Your Identity Map

Fill in this template with everything you've created:

```
=== DATABRICKS IDENTITY LANDSCAPE ===

ACCOUNT
  Account console: https://accounts.azuredatabricks.net
  Account ID:      _______________
  Tenant domain:   <yourtenant>.onmicrosoft.com
  Region:          _______________
  Metastore:       _______________

WORKSPACES
  ┌─────────────────────────────────────────────────────┐
  │ dbw-auth-lab-dev                                     │
  │ URL: _______________                                 │
  │ Identity federation: Enabled                         │
  │ Assigned: data-platform (group), sp-etl-pipeline     │
  │ Workspace admins: _______________                    │
  └─────────────────────────────────────────────────────┘
  ┌─────────────────────────────────────────────────────┐
  │ dbw-auth-lab-staging                                 │
  │ URL: _______________                                 │
  │ Identity federation: Enabled                         │
  │ Assigned: data-platform (group), sp-etl-pipeline     │
  │ Workspace admins: _______________                    │
  └─────────────────────────────────────────────────────┘

USERS
  ┌────────────────────────────────────┬──────────┬──────────────┬────────────┐
  │ Email                              │ Roles    │ Workspaces   │ Can Login? │
  ├────────────────────────────────────┼──────────┼──────────────┼────────────┤
  │ admin@<tenant>.onmicrosoft.com     │ Acct+WS  │ dev, staging │ YES        │
  │ testuser@<tenant>.onmicrosoft.com  │ User     │ dev, staging │ YES        │
  │ yourname@gmail.com                 │ Acct adm │ dev          │ NO (ghost) │
  │ yourname_gmail.com#EXT#@<tenant>   │ Acct adm │ -            │ YES        │
  └────────────────────────────────────┴──────────┴──────────────┴────────────┘

  Note: Gmail and #EXT# users are artifacts of personal-account setup.
  In production, only org users (@company.com or @tenant.onmicrosoft.com)
  should exist.

SERVICE PRINCIPALS
  ┌────────────────────────────┬──────────┬──────────────┬───────────────┐
  │ Name                       │ Type     │ Workspaces   │ Roles granted │
  ├────────────────────────────┼──────────┼──────────────┼───────────────┤
  │ sp-etl-pipeline            │ DB-mgd   │ dev, staging │ Mgr + User    │
  │ sp-external-integration    │ EntraID  │ (none yet)   │ -             │
  └────────────────────────────┴──────────┴──────────────┴───────────────┘

GROUPS (ACCOUNT-LEVEL)
  data-platform
  ├── data-engineers
  │   ├── admin@<tenant>.onmicrosoft.com
  │   └── sp-etl-pipeline
  └── data-analysts
      └── testuser@<tenant>.onmicrosoft.com

GROUPS (WORKSPACE-LOCAL)
  (none — deleted local-test-group after proving it can't
   be used in Unity Catalog)

UNITY CATALOG GRANTS
  auth_lab catalog:
    USE CATALOG → data-platform, data-analysts
  auth_lab.test schema:
    USE SCHEMA → data-platform
    SELECT     → data-platform
```

---

## Cleanup (Optional)

If you want to avoid ongoing costs:

1. **Delete both workspaces** in the Azure portal (Resource group → delete resources, or delete the entire resource group)
2. **Deactivate (don't delete)** the service principals and test users in the account console — preserves learning artifacts
3. The Unity Catalog metastore persists at the account level and incurs no cost on its own

**If you plan to continue to Module 2**, keep everything running — the next module builds directly on this infrastructure, adding SSO, SCIM provisioning, and automated identity lifecycle management.

---

## Lab Debrief: What You Experienced

| Lab | Module 1 Concept Demonstrated |
|-----|-------------------------------|
| 1.1 | Workspace creation triggers account creation behind the scenes |
| 1.2 | Personal emails can't resolve to Entra ID tenants — org users required for Databricks account console |
| 1.3 | First account admin bootstrapping via Entra ID Global Admin |
| 1.4 | Ghost admins, #EXT# shadow users, and duplicate identity problem with personal accounts |
| 1.5 | Multiple workspaces sharing one account |
| 2.1 | Users are account-level identities assigned to workspaces |
| 2.2 | Account-level user creation → selective workspace assignment |
| 2.3 | Deactivation requires SCIM/IdP integration; manual users only get Delete in UI |
| 3.1–3.3 | Service principal creation, workspace assignment, and OAuth secret generation |
| 3.4 | Manager ≠ User role gotcha (most commonly missed step) |
| 3.5 | Databricks-managed vs Entra ID managed SPs |
| 4.1 | Account-level groups with nesting |
| 4.2 | Workspace-local group failure in Unity Catalog GRANT |
| 4.3 | Privilege inheritance through nested groups |
| 5.1–5.2 | Built-in `admins` group and admin role hierarchy (including ghost admin mapping) |
| 6.1–6.2 | Identity federation: same identities across multiple workspaces, same SP secret for both |
| 7.1 | Identity landscape documentation as operational practice |

---

## Key Real-World Lessons from This Lab

1. **Always create an organizational Entra ID user before setting up Databricks.** Personal emails (Gmail, Outlook.com) create tenant resolution failures, ghost admins, and duplicate identities.

2. **The deactivation toggle requires SCIM/IdP integration.** Without it, you're limited to API calls or deletion. This is why Module 2 (SCIM setup) is the natural next step.

3. **Manager ≠ User on service principals.** You'll forget this at least once in production. When a "Run As" job fails with a permission error, check this first.

4. **Workspace-local groups are a trap.** They look functional until the moment you need them in Unity Catalog. Always create groups at the account level.

5. **Document your identity landscape.** The map you built in Phase 7 is the kind of artifact that prevents "who has access to what?" from becoming an unanswerable question.