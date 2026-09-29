# Slack Direct MCP Server & Model Context Gateway (MCG) Integration

## 1. Overview & Architecture

Slack natively provides an official, direct Model Context Protocol (MCP) server at:
```
https://mcp.slack.com/mcp
```

Model Context Gateway (MCG) integrates natively with Slack's direct MCP server using the **Hybrid Egress Model**, which supports both:
1. **Autonomous Background Agents (e.g., OpenClaw, CI/CD bots)**: Authenticate 24/7 without interactive browser prompts via a dedicated installer/service account User token (`xoxp-...`).
2. **Interactive Human Users (e.g., Developers, Admins)**: Authenticate individually via standard 3-Legged OAuth (3LO) redirect, granting fine-grained user delegation and personal audit trails.

### Core Capabilities
Connecting to `https://mcp.slack.com/mcp` provides direct access to Slack tools:
* **Search**: Global search across messages, channels, files, users, and emojis.
* **Canvases**: Read, create, and update rich formatted canvases with markdown export.
* **Lists**: Query, create, and modify structured records and databases.
* **Messaging & Collaboration**: Read/write public channels, private groups, threads, DMs, and reactions.
* **Files**: Two-step signed upload URLs and file completion.

---

## 2. The Hybrid Egress Delegation Model

In enterprise environments, AI gateways face conflicting requirements:
* **Autonomous SRE Daemons (e.g., OpenClaw)** operate 24/7 without a human in the loop. They cannot open interactive browser login prompts.
* **Human Engineers** must have their tool calls attributed to their individual identities in audit logs (channels posted to, search results scoped to user permissions, user avatars shown in Slack threads).

### 2.1 Resolution Hierarchy in MCG Transports

```mermaid
flowchart TD
    Req[Incoming Client Request to Gateway] --> AuthCheck{Is Interactive User Context Present?<br><i>Remote-User header</i>}
    
    AuthCheck -- "Yes" --> StoreCheck{Has User Completed 3LO Flow?<br><i>UserServerCredentials in DB/Vault</i>}
    StoreCheck -- "Yes" --> InjectUser[Inject User's Delegated Token<br><code>Authorization: Bearer xoxp-USER...</code>]
    StoreCheck -- "No" --> FallbackCheck
    
    AuthCheck -- "No (Headless / Background Agent)" --> FallbackCheck{Is Server ApiKey Configured?}
    
    FallbackCheck -- "Yes" --> InjectStatic[Inject Service Account User Token<br><code>Authorization: Bearer xoxp-SERVICE...</code>]
    FallbackCheck -- "No" --> Reject[Return 401 Unauthorized / Challenge with PRM]
    
    InjectUser --> Dispatch[POST https://mcp.slack.com/mcp]
    InjectStatic --> Dispatch
```

### 2.2 Transport Fallback Logic
In `HttpTransport.cs` and `SseTransport.cs`, MCG evaluates credentials hierarchically:
1. **Delegated 3LO Token**: If the request has an authenticated user context (`Remote-User`) and that user has authorized Slack via 3LO, their encrypted token is decrypted and injected into the outbound `Authorization: Bearer <token>` header.
2. **Static Fallback Key**: If no user token exists (or the caller is an autonomous daemon without user context), MCG automatically falls back to the server's static `ApiKey` (`xoxp-...`).

---

## 3. Protocol & Standards Specifications

Slack's MCP server enforces strict protocol compliance and introduces specific OAuth behaviors:

### 3.1 Trace Context Hygiene (`params._meta`)
The official TypeScript `@modelcontextprotocol/sdk` validates incoming JSON-RPC 2.0 requests using `JSONRPCRequestSchema.strict()`. Root-level properties other than `jsonrpc`, `id`, `method`, and `params` result in validation errors:
```json
{"jsonrpc":"2.0","id":null,"error":{"code":-32600,"message":"Invalid Request: Unrecognized key(s) in object: '_meta'"}}
```
**Requirement**: In MCG, OpenTelemetry and W3C trace context metadata (`traceparent`, `tracestate`) must **never** be injected at the JSON-RPC root. They are embedded inside `params._meta` (`BaseRequestParamsSchema` explicitly permits `_meta`).

### 3.2 Token Type Requirement: User Token (`xoxp-...`) Is Mandatory
Slack's MCP endpoint strictly verifies that the Bearer token belongs to an authorized user:
* Calling with a Bot Token (`xoxb-...`) returns:
  ```json
  {"jsonrpc":"2.0","id":null,"error":{"code":-32001,"message":"invalid_token_type"}}
  ```
* Calling without a token returns:
  ```json
  {"jsonrpc":"2.0","id":null,"error":{"code":-32001,"message":"missing_token"}}
  ```
* Calling with an authorized User Token (`xoxp-...`) succeeds.

### 3.3 OAuth Authorization Parameter (`user_scope`)
Under RFC 6749, standard OAuth requests supply requested scopes via `?scope=...`. When targeting `https://slack.com/oauth/v2_user/authorize`, passing `scope` requests bot scopes. To request user tokens, Slack requires:
```
https://slack.com/oauth/v2_user/authorize?client_id=...&user_scope=<scopes>&redirect_uri=...
```
MCG's `OAuthEgressController` automatically maps `OAuthScopes` to `user_scope` for Slack endpoints.

### 3.4 OAuth Token Response Payload (`authed_user.access_token`)
Slack returns the user access token nested inside `authed_user`:
```json
{
  "ok": true,
  "app_id": "A08...",
  "authed_user": {
    "id": "U08...",
    "scope": "channels:read,chat:write,...",
    "access_token": "xoxp-...",
    "token_type": "user"
  }
}
```
MCG's `OAuthEgressController` extracts `authed_user.access_token` and persists it securely.

### 3.5 Token Expiration
Slack `xoxp` user tokens are non-expiring by default (unless Token Rotation is explicitly enabled in app settings). MCG supports non-expiring tokens without failing expiration validations.

---

## 4. Slack App Manifest Configuration

In the Slack Developer Portal ([api.slack.com/apps](https://api.slack.com/apps)), create or update the App Manifest with the following JSON:

```json
{
  "display_information": {
    "name": "ModelContextGateway",
    "description": "Enterprise Model Context Gateway Slack Integration",
    "background_color": "#002045"
  },
  "features": {
    "bot_user": {
      "display_name": "MCG Assistant",
      "always_online": true
    }
  },
  "oauth_config": {
    "scopes": {
      "user": [
        "canvases:read",
        "canvases:write",
        "channels:history",
        "channels:read",
        "channels:write",
        "chat:write",
        "emoji:read",
        "files:read",
        "files:write",
        "groups:history",
        "groups:read",
        "groups:write",
        "im:history",
        "im:read",
        "im:write",
        "lists:read",
        "lists:write",
        "mpim:history",
        "mpim:read",
        "mpim:write",
        "reactions:read",
        "reactions:write",
        "search:read.files",
        "search:read.im",
        "search:read.mpim",
        "search:read.private",
        "search:read.public",
        "search:read.users",
        "users:read",
        "users:read.email"
      ],
      "bot": [
        "app_mentions:read",
        "channels:history",
        "channels:read",
        "chat:write",
        "groups:history",
        "groups:read",
        "im:history",
        "im:read",
        "im:write",
        "mpim:history",
        "mpim:read"
      ]
    },
    "pkce_enabled": false
  },
  "settings": {
    "interactivity": {
      "is_enabled": true
    },
    "org_deploy_enabled": false,
    "socket_mode_enabled": true,
    "token_rotation_enabled": false,
    "app_level_token_rotation_enabled": false,
    "is_mcp_enabled": true
  }
}
```

> [!IMPORTANT]
> Under `settings`, `"is_mcp_enabled": true` is required to activate Slack's native MCP server for your app.
> Under **OAuth & Permissions** -> **Redirect URLs**, register your gateway callback URL:
> `https://<your-mcg-host>/api/oauth/egress/callback`

---

## 5. Enterprise Replication Runbook

Follow these steps to deploy this configuration on a new network or enterprise environment:

### Step 1: Create the Slack App & Retrieve Credentials
1. Apply the manifest above in [api.slack.com/apps](https://api.slack.com/apps).
2. Register the Redirect URL: `https://<your-mcg-host>/api/oauth/egress/callback`.
3. Install the app to your workspace.
4. Record:
   - **Client ID** (under *Basic Information* -> *App Credentials*)
   - **Client Secret** (under *Basic Information* -> *App Credentials*)
   - **User OAuth Token (`xoxp-...`)** (under *OAuth & Permissions*)

### Step 2: Configure Reverse Proxy (Caddy / Nginx)
Exempt the OAuth callback endpoint from SSO / Forward Auth redirection:

```caddy
@protected {
    # Exempt OAuth egress callback from forward-auth
    not path /api/oauth/egress/callback*
}
forward_auth @protected http://tinyauth:3000 {
    uri /api/auth/nginx
    copy_headers Remote-User Remote-Groups Remote-Email
}
```

### Step 3: Configure MCG Server

#### Option A: Using the MCG Web UI
1. Navigate to **Servers** -> **Add MCP Server**.
2. Configure:
   - **Display Name**: `Slack Workspace`
   - **Connection URL**: `https://mcp.slack.com/mcp`
   - **Transport Type**: `HTTP`
   - **Category**: `chat, communication, infrastructure`
   - **Auth Format**: `Bearer Token`
   - **Static API Token / Secret (Fallback)**: `xoxp-...` (Your User token from Step 1)
   - Toggle **Enable 3LO User Delegation (OAuth 2.0)** to **ON**:
     - **OAuth Client ID**: `<Client ID>`
     - **OAuth Client Secret**: `<Client Secret>`
     - **Authorization URL**: `https://slack.com/oauth/v2_user/authorize`
     - **Token Exchange URL**: `https://slack.com/api/oauth.v2.user.access`
     - **OAuth Scopes**: All 28 comma-separated scopes from the manifest
     - **OAuth Redirect URI**: `https://<your-mcg-host>/api/oauth/egress/callback`
3. Click **Save Server**.

#### Option B: Using the Admin MCP `manage_servers` Tool
Dispatch the following tool call to `/admin/sse`:
```json
{
  "action": "create",
  "id": "slack",
  "displayName": "Slack Workspace",
  "url": "https://mcp.slack.com/mcp",
  "type": "http",
  "authShape": "bearer",
  "apiKey": "xoxp-YOUR-SERVICE-TOKEN",
  "enableOAuth3Lo": true,
  "oAuthClientId": "YOUR-CLIENT-ID",
  "oAuthClientSecret": "YOUR-CLIENT-SECRET",
  "oAuthAuthorizationUrl": "https://slack.com/oauth/v2_user/authorize",
  "oAuthTokenUrl": "https://slack.com/api/oauth.v2.user.access",
  "oAuthScopes": "canvases:read,canvases:write,channels:history,channels:read,channels:write,chat:write,emoji:read,files:read,files:write,groups:history,groups:read,groups:write,im:history,im:read,im:write,lists:read,lists:write,mpim:history,mpim:read,mpim:write,reactions:read,reactions:write,search:read.files,search:read.im,search:read.mpim,search:read.private,search:read.public,search:read.users,users:read,users:read.email",
  "oAuthRedirectUri": "https://<your-mcg-host>/api/oauth/egress/callback",
  "categories": ["chat", "communication", "infrastructure"],
  "enabled": true
}
```

---

## 6. Verification & Operational Testing

### 6.1 Headless Agent Verification
Execute a tool test without user context to confirm the static fallback token is operating:
```json
{
  "serverId": "slack",
  "toolName": "slack_list_user_channels",
  "arguments": {
    "limit": 5
  }
}
```
*Expected Output*: Returns list of public channels in the workspace.

### 6.2 Interactive Human 3LO Verification
1. Have an engineer navigate to:
   ```
   https://<your-mcg-host>/api/oauth/egress/authorize/slack
   ```
2. Click **Allow** on the Slack OAuth consent page.
3. Slack redirects to `/api/oauth/egress/callback`, where MCG encrypts and stores the user's specific `xoxp-...` token.
4. Execute a tool call (e.g. `slack_post_chat_message`) and verify the message is posted under the engineer's individual name and avatar.
