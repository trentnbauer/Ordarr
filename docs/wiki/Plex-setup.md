# Plex setup

Open **Settings → Manage Plex connections** after signing in. Enter a connection name,
a server origin such as `https://plex.example:32400`, and a token authorised to read
that server. Do not put credentials in the URL. The URL is resolved from Ordarr's
machine/container, so `localhost` inside Docker refers to the Ordarr container, not
Plex on your Docker host. Use a reachable LAN address or hostname when appropriate.

Ordarr validates the server's machine ID and reads its accessible library sections
before saving. Tokens are sent only in `X-Plex-Token` headers, never query parameters.
HTTPS verification stays enabled, redirects are refused, and a different server
machine ID cannot silently replace an existing destination. Private-network and
loopback Plex addresses are supported; link-local and known metadata addresses are
blocked. Direct connections check DNS results at dial time. When using an inherited
proxy, destination resolution/access control also depends on that proxy's policy.

HTTP requires explicitly allowing plaintext transport to a trusted server. It sends
the token without encryption; prefer HTTPS. Custom CA trust should be installed or
mounted through the deployment's supported trust configuration, never by disabling
certificate verification.

Use **Recheck** to refresh the library snapshot. Failed, partial or inconsistent
responses preserve the last good snapshot and show it as potentially stale. Token
replacement is validated before committing. A blank replacement keeps the current
token at the same URL; changing the URL requires supplying a token explicitly. Up
to ten connections and 1,000 discovered libraries per connection are supported.

**This checks connectivity and library read access only.** A server may allow read
access from a trusted network even with an invalid token. The check does not prove
Plex account identity, ownership or playlist write permission. Use account sign-in below
to verify the connected Plex identity. Other-user selection, matching and publishing are not implemented yet.
The [library browser](Library-browser) can fetch individual movie/episode pages; it
is not a complete matching scan. No Plex
media, users, server settings or playlists are modified by this milestone. Removing
an Ordarr connection is local only; revoke an exposed token separately through Plex.
Manual tokens may expire or be revoked; follow [Plex's token guidance](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/).

### Sign in with a Plex account

Choose **Sign in with Plex** on the Plex settings page. Ordarr creates a short-lived
strong PIN and an Ed25519 device key, then provides **Open Plex authorisation**. Sign
in on Plex's own website in the separate tab; Ordarr never collects your Plex password.
Return to the original Ordarr browser session and choose **Check Plex authorisation**.
There is no external callback URL or automatic account-changing GET request.

Each attempt belongs to that specific logged-in Ordarr session, expires within ten
minutes, and cannot be polled more than once every two seconds. Cancellation is local;
logout invalidates the pending attempt. A failed or abandoned attempt leaves any
existing account intact. Only one verified Plex account is connected per instance.

After Plex validates the token, Ordarr verifies the account using Plex's user endpoint
and discovers its available servers. Select a returned server address explicitly and
confirm plaintext HTTP if applicable. Ordarr verifies the selected server's machine ID
and library read access before saving it. The account token is sent only to the fixed
Plex account API origins; a media server receives its own server-scoped resource token.
Names, ownership indicators and server addresses come from the last verified account
resource response and are not claims of playlist write permission.

The flow uses Plex's recommended JWT/PIN/JWK protocol, including nonce-based device
refresh. Device assertions expire after five minutes. Plex account JWT expiry is used
only for refresh scheduling; account identity comes from an authenticated user API
response. **Refresh Plex account** requests a fresh token and resource list. Using an
account-linked connection refreshes an expired/nearly-expired token (within 15 minutes)
on demand, and verifies current account/resource access before contacting the PMS.
There is no idle polling worker. Failed refreshes retain encrypted credentials and last
good snapshots; an explicit reauthorisation is available if Plex revokes the device.

Reauthorisation must use the same Plex user ID, and may replace the device key. Linked
connections keep their local IDs and library snapshots but require a recheck after the
device changes. To switch users, explicitly disconnect the current account by typing its
Plex username. This removes local account credentials and account-linked connections;
manual connections and canonical collections remain. No Plex device, playlist or media
is remotely deleted. Revoke a device separately through Plex's authorised devices UI.

Account-linked server tokens are managed from the verified resource list rather than
manually overwritten. Removing a single connection does not disconnect the account.
Traditional opaque manual tokens remain supported; account sign-in requires the JWT
flow documented by Plex. Unsupported/incomplete authentication responses fail closed.
The account/resource and browser tests use disposable fixtures; no real Plex account
sign-in or server compatibility is claimed as live-verified.


See [Security and backups](Security-and-backups) for credential storage and recovery.

## Browse library metadata

Movie and show sections now offer a **Browse** link. See [Library browser](Library-browser) for explicit paging, cache behavior and limits.
