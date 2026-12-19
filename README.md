This is the first project I have made public, and I am unfamiliar with git-hub as a platform so please be patient.

# nc_bot_webhooks

Webhook bridge that forwards Discord webhook-style and Apprise payloads into Nextcloud Talk rooms, with image attachment support and per-room authentication tokens.

Accepts Discord webhook-compatible JSON payloads (embeds, fields, images) and Apprise notification payloads, maps them to Nextcloud Talk Chat API v1 format, and posts them as the `talk-bot` user.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [Step 1: Create the bot user](#step-1-create-the-bot-user)
  - [Step 2: Install the app](#step-2-install-the-app)
  - [Step 3: Configure the app](#step-3-configure-the-app)
  - [Step 4: Set up webhook URLs](#step-4-set-up-webhook-urls)
  - [Step 5: Verify](#step-5-verify)
- [Updating](#updating)
  - [Deployment Paths](#deployment-paths)
  - [Updating using git](#updating-using-git)
  - [Local update](#local-update)
- [Webhook URLs](#webhook-urls)
- [Payload Formats](#payload-formats)
  - [Discord Webhook Format](#discord-webhook-format)
  - [Apprise Format](#aprise-format)
  - [Slack Format](#slack-format)
  - [curl Examples](#curl-examples)
- [Payload Mapping](#payload-mapping)
- [Sender Name Resolution](#sender-name-resolution)
- [Image Management](#image-management)
- [Security](#security)
- [Known Limitations](#known-limitations)
- [Debug Endpoint](#debug-endpoint)
- [Logging](#logging)
- [Debugging](#debugging)
- [Integrations](#integrations)
  - [Home Assistant](#home-assistant)
  - [TrueNAS SCALE (Slack alert service)](#truenas-scale-slack-alert-service)
- [Future Features](#future-features)
- [AI Disclosure](#ai-disclosure)

---

## Prerequisites

- Nextcloud 33 with the **Talk** app enabled
- PHP 8.1+
- Access to the Nextcloud server (SSH or direct file access)

---

## Installation

### Step 1: Create the bot user

The app posts messages as a dedicated `talk-bot` user using the Talk Chat API (Basic auth). This user must be created before configuring the app.

Create the bot user:

```bash
php occ user:add --password-from-env --display-name="Webhook Bot" talk-bot
```

### Make the bot user an admin

The bot must have admin privileges to list all Talk rooms. Grant admin access:

1. Go to **Menu → Accounts**
2. Find **talk-bot** and click it
3. Add talk-bot to the **admin** user group
4. Save

### Generate an app password for the bot

1. Log in as the **talk-bot** user (or set a password for it as admin, then log in)
2. Go to **Personal Settings → Security**
3. Under **Devices & sessions**, click **Add device**
4. Enter a name (e.g., "nc_bot_webhooks") and click **Create new app password**
5. Copy the generated password. You'll need it in [Step 3](#step-3-configure-the-app)

---

### Step 2: Install the app

Nextcloud no longer supports installing custom apps via the web UI. Install via CLI:

```bash
cd /path/to/nextcloud/custom_apps
git clone https://github.com/Mr-Newlove/nc_bot_webhooks.git
php occ app:enable nc_bot_webhooks
```

---

### Step 3: Configure the app

1. Log in to Nextcloud as **admin**
2. Go to **Administration** → **Additional settings** → **nc_bot_webhooks**
3. **Bot App Password**: paste the app password from Step 1
4. **Default Sender Name**: set the name that appears as the message sender (default: "Webhook Bot")
5. **Room Selection**: click **Fetch Rooms** to list available Talk rooms
6. Check the rooms you want to accept webhooks for
7. For each room, click **+ Generate Auth Token** to create a webhook URL
8. Click **Save Configuration**

---

### Step 4: Set up webhook URLs

Each configured room gets three webhook URLs:

#### Discord format

```
https://your-nextcloud-server/apps/nc_bot_webhooks/discord-webhook/<room-token>/<auth-token>
```

#### Apprise format

```
https://your-nextcloud-server/apps/nc_bot_webhooks/apprise-webhook/<room-token>/notify/<auth-token>
```

> **Note:** The `notify` segment is required in the final URL, but do not type it yourself: Apprise's `apprises://` scheme inserts it into the path automatically, and typing it as well produces `/notify/notify` and a 404. Notification clients that rewrite webhook URLs (changedetection.io among them) are covered in Troubleshooting.

#### Slack format

```
https://your-nextcloud-server/apps/nc_bot_webhooks/slack-webhook/<room-token>/<auth-token>
```

Works with any service that POSTs a Slack-format JSON body to an incoming webhook URL, including Slack incoming webhooks and TrueNAS SCALE's Slack alert service.

#### Multiple auth tokens per room

Each room can have multiple auth tokens, useful for rotating keys or sharing the webhook across multiple services. Generate additional tokens in the admin settings UI.

---

### Step 5: Verify

Send a test message through the Discord webhook. You should see it appear in the corresponding Nextcloud Talk room with the configured sender name.

Test with curl:

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"content":"Test message from nc_bot_webhooks","username":"CI Bot"}' \
  https://your-nextcloud-server/apps/nc_bot_webhooks/discord-webhook/<room-token>/<auth-token>
```

---

## Updating

### Deployment Paths

The table below lists common Nextcloud install locations. Replace `/var/www/html/custom_apps/` with your environment's path in all commands below.

| Environment | Nextcloud root | App path | Data dir |
|---|---|---|---|
| Docker (standard) | `/var/www/html/` | `/var/www/html/custom_apps/` | `/var/www/html/data/` |
| TrueNAS Scale (app) | `/var/www/html/` | `/var/www/html/custom_apps/` | configurable (set at install) |
| Ubuntu/deb package | `/var/www/nextcloud/` | `/var/www/nextcloud/custom_apps/` | `/var/www/nextcloud/data/` |
| Manual LAMP (official) | `/var/www/nextcloud/` | `/var/www/nextcloud/custom_apps/` | configurable (set in config.php) |

### Updating using git

> **Note:** The paths below assume a Docker install. See [Deployment Paths](#deployment-paths) for your environment.

```bash
cd /var/www/html/custom_apps/nc_bot_webhooks
git pull
cd /var/www/html
php occ app:disable nc_bot_webhooks
php occ app:enable nc_bot_webhooks
php occ maintenance:repair
```

### Local update

> **Note:** The paths below assume a standard Docker install (`/var/www/html/`). See [Deployment Paths](#deployment-paths) for environment-specific adjustments.

This workflow is for when you keep your local development copy synced to your server via the Nextcloud desktop client. Edit files locally, then deploy with the script below.

```bash
cd /var/www/html
php occ app:disable nc_bot_webhooks

rm -rf /var/www/html/custom_apps/nc_bot_webhooks/*
mkdir -p /var/www/html/custom_apps/nc_bot_webhooks

# Update from your synced Nextcloud files directory; adjust this path to match your setup.
cp -r "/var/www/html/data/<username>/files/<Path on your Nextcloud sync>/nc_bot_webhooks/"* /var/www/html/custom_apps/nc_bot_webhooks/

chown -R www-data:www-data /var/www/html/custom_apps/nc_bot_webhooks
chmod -R u+rX,go+rX /var/www/html/custom_apps/nc_bot_webhooks

cd /var/www/html
php occ app:enable nc_bot_webhooks
php occ maintenance:repair
```

> **Note:** The path `"/var/www/html/data/<username>/files/<Path on your Nextcloud sync>/nc_bot_webhooks/"` is where your Nextcloud user's synced files land on the server. Replace `/var/www/html/data` with your environment's data dir from [Deployment Paths](#deployment-paths).

---

## Webhook URLs

Each configured room gets three webhook URLs:

### Discord format

```
https://your-nextcloud-server/apps/nc_bot_webhooks/discord-webhook/<room-token>/<auth-token>
```

### Apprise format

```
https://your-nextcloud-server/apps/nc_bot_webhooks/apprise-webhook/<room-token>/notify/<auth-token>
```

> **Note:** The `notify` segment is required in the final URL, but do not type it yourself: Apprise's `apprises://` scheme inserts it into the path automatically, and typing it as well produces `/notify/notify` and a 404. Notification clients that rewrite webhook URLs (changedetection.io among them) are covered in Troubleshooting.

### Slack format

```
https://your-nextcloud-server/apps/nc_bot_webhooks/slack-webhook/<room-token>/<auth-token>
```

Works with any service that POSTs a Slack-format JSON body to an incoming webhook URL, including Slack incoming webhooks and TrueNAS SCALE's Slack alert service.

### Multiple auth tokens per room

Each room can have multiple auth tokens, useful for rotating keys or sharing the webhook across multiple services. Generate additional tokens in the admin settings UI.

---

## Payload Formats

### Discord Webhook Format

```json
{
  "content": "Build #1234 passed",
  "embeds": [
    {
      "title": "Deployment",
      "description": "Successfully deployed to production",
      "color": 3066993,
      "image": { "url": "https://example.com/screenshot.png" },
      "thumbnail": { "url": "https://example.com/thumb.png" },
      "fields": [
        { "name": "Duration", "value": "2m 34s" },
        { "name": "Environment", "value": "Production" }
      ]
    }
  ],
  "username": "CI/CD",
  "avatar_url": "https://example.com/icon.png"
}
```

### Apprise Format

Apprise sends a JSON wrapper containing a `notifications` array:

```json
{
  "version": 0,
  "subject": "Build #1234",
  "title": "Deployment",
  "type": "info",
  "notifications": [
    {
      "subject": "Build #1234",
      "title": "Deployment",
      "body": "Successfully deployed to production",
      "type": "info",
      "attachments": [
        { "path": "https://example.com/screenshot.png" }
      ]
    }
  ]
}
```

Apprise also supports form-encoded payloads. The app auto-detects the content type (JSON, `multipart/form-data`, or form-encoded).

### Slack Format

The endpoint accepts Slack incoming webhook payloads. The primary target is not Slack itself but any service that POSTs a Slack-format JSON body: Slack incoming webhooks, and TrueNAS SCALE's Slack alert service (see [Integrations](#integrations)).

**Text-only payload (what TrueNAS SCALE posts):**

```json
{
  "text": "TrueNAS @ truenas\n\nDisk failure on /dev/dsk/da-0 (zfs: pool tank) (scsi_da) (da0)"
}
```

The `text` field uses Slack mrkdwn. Conversion is minimal: HTML entities are unescaped (TrueNAS HTML-escapes its alerts before posting), `<url|label>` links unwrap to `label (url)`, and `<@U...>` / `<@W...>` mentions are dropped. Slack `*bold*` and `_italic_` pass through unchanged (Talk markdown is limited; partial conversion would mangle more than it helps).

**Block Kit payload (what Slack itself posts):**

```json
{
  "text": "fallback text",
  "blocks": [
    { "type": "header", "text": { "type": "plain_text", "text": "Alert" } },
    { "type": "divider" },
    {
      "type": "section",
      "text": { "type": "mrkdwn", "text": "Disk degraded on pool tank" },
      "fields": [
        { "type": "mrkdwn", "text": "*Status*\ndegraded" }
      ],
      "accessory": { "type": "image", "image_url": "https://example.com/alert.png", "alt_text": "alert" }
    },
    { "type": "image", "image_url": "https://example.com/chart.png", "alt_text": "chart" }
  ]
}
```

Block handling: `section` (fields first, then text), `header`, `divider` (rendered as `---`), and `image`. Image block URLs, including section `accessory` images, are downloaded, uploaded to NC, and shared inline. Unknown block types are skipped.

Legacy `attachments` are also supported: `pretext`, `title` (rendered bold), `text`, `fields[].title` / `value` as `Title: value` lines, and `image_url` / `thumb_url` for images.

**Display semantics:** when `blocks` or `attachments` render visible text, the top-level `text` is Slack's notification fallback and is dropped. If nothing else renders (or only image blocks are present), `text` becomes the message body.

**Identity fields:** `username`, `icon_emoji`, `icon_url`, and `thread_ts` are accepted but ignored. Talk messages post as the configured bot participant, and Talk has no per-message avatar, so the sender name always comes from the [configured default](#sender-name-resolution).

### curl Examples

**Text-only notification (JSON):**

```bash
curl -X POST "https://<your-nextcloud-server>/apps/nc_bot_webhooks/apprise-webhook/<room-token>/notify/<auth-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "version": 0,
    "subject": "Build Complete",
    "body": "Successfully deployed to production",
    "type": "info"
  }'
```

**Text-only notification (form-encoded):**

```bash
curl -X POST "https://<your-nextcloud-server>/apps/nc_bot_webhooks/apprise-webhook/<room-token>/notify/<auth-token>" \
  -d "subject=Build Complete" \
  -d "body=Successfully deployed to production" \
  -d "type=info"
```

**With a remote image attachment:**

```bash
curl -X POST "https://<your-nextcloud-server>/apps/nc_bot_webhooks/apprise-webhook/<room-token>/notify/<auth-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "version": 0,
    "subject": "Camera Snapshot",
    "body": "Motion detected at front door",
    "type": "info",
    "attachments": [
      { "path": "https://nextcloud.com/c/uploads/2026/04/Nextcloud-10-anniversary-logo.png" }
    ]
  }'
```

The app downloads the image, uploads it to the bot user's storage, creates a public link, and embeds it inline in the Talk message.

**With a local file (multipart/form-data):**

```bash
curl -X POST "https://<your-nextcloud-server>/apps/nc_bot_webhooks/apprise-webhook/<room-token>/notify/<auth-token>" \
  -F "subject=Camera Snapshot" \
  -F "body=Motion detected at front door" \
  -F "type=image" \
  -F "file01=@/path/to/snapshot.jpg"
```

The app reads the uploaded file from `$_FILES['file01']` and attaches it directly without an intermediate HTTP download step.

**Slack-format text payload (TrueNAS style):**

```bash
curl -X POST "https://<your-nextcloud-server>/apps/nc_bot_webhooks/slack-webhook/<room-token>/<auth-token>" \
  -H "Content-Type: application/json" \
  -d '{"text":"TrueNAS @ truenas\n\nDisk failure on /dev/dsk/da-0 (zfs: pool tank) (scsi_da) (da0)"}'
```

**Slack Block Kit payload:**

```bash
curl -X POST "https://<your-nextcloud-server>/apps/nc_bot_webhooks/slack-webhook/<room-token>/<auth-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "fallback",
    "blocks": [
      { "type": "header", "text": { "type": "plain_text", "text": "Alert" } },
      { "type": "section", "text": { "type": "mrkdwn", "text": "Disk degraded on pool tank" } }
    ]
  }'
```

---

## Payload Mapping

| Field | Nextcloud Talk action |
|---|---|
| `content` | Sent as text message |
| `embeds[].title` | Included as **bold** line |
| `embeds[].description` | Included in message body |
| `embeds[].image.url` | Downloaded, uploaded to NC, shared inline |
| `embeds[].thumbnail.url` | Downloaded, uploaded to NC, shared inline |
| `embeds[].fields[].name` + `value` | Formatted as `name: value` lines |
| `username` | Sender display name (prepended to message) |
| `avatar_url` | Ignored (NCTalk doesn't support per-message avatars) |
| `subject` / `title` (Apprise) | Used as bold title line |
| `body` (Apprise) | Sent as message body |
| `attachments[].path` (Apprise) | Downloaded, uploaded to NC, shared inline |
| `type` (Apprise) | Maps to icon prefix: ✅ `success`, ⚠️ `warning`, ❌ `error`, no icon for `info`/`image`/other |
| `text` (Slack) | Sent as message body; dropped when `blocks` / `attachments` render visible text. HTML entities unescaped, `<url\|label>` unwrapped to `label (url)`, `<@U...>` mentions dropped |
| `blocks` (Slack) | `section` / `header` text and `fields` rendered into the body, `divider` → `---`, `image` (and section `accessory`) downloaded, uploaded to NC, shared inline |
| `attachments[]` (Slack) | `pretext`, **`title`**, `text`, `fields[].title: value` lines; `image_url` / `thumb_url` downloaded, uploaded to NC, shared inline |
| `username` / `icon_emoji` / `icon_url` / `thread_ts` (Slack) | Ignored (Talk has no per-message identity or avatar; sender name comes from the configured default) |

---

## Sender Name Resolution

When posting to Talk, the app prepends a bold sender name line to the message (since Talk doesn't support per-message avatars). The sender name is resolved in this order:

1. `username` field from Discord payload
2. `subject` / `title` from Apprise payload
3. Configured default sender name (Settings → Default Sender Name)

Slack payloads have no sender name field (the `username` override does not exist for incoming webhooks, and Talk has no per-message identity), so Slack messages always use the configured default sender name.

---

## Image Management

- Images from webhooks are downloaded via HTTP and uploaded to the bot user's files
- Stored at `/nc_bot_webhooks-images/<room-token>/` under the bot user's personal storage
- A public link share is created for each image so Talk can resolve the rich object and display the inline attachment
- **Quota trim** (`trimToQuota()`) runs after every image upload; if the bot account's usage is over 95% of its quota it deletes the oldest images in `nc_bot_webhooks-images/` until usage is back to 85% (accounts with no quota are capped at 10 GB)
- Images count toward the bot user's storage quota
- Purge operates on the bot user's personal storage directory only; it does not scan other users' files

---

## Security

| Mechanism | Description |
|---|---|
| **Auth tokens** | Each webhook URL contains a unique secret token; the endpoint validates it before processing |
| **Bot password** | Encrypted at rest using Nextcloud's crypto layer (`ICrypto`) |
| **No CSRF** | Webhook endpoints are marked `#[PublicPage]` + `#[NoCSRFRequired]`; the auth token is the sole access control |
| **Local address blocking** | Image downloads use Nextcloud's HTTP client with `allow_local_address: true`; this allows private/local addresses that would otherwise be blocked by default (needed for Docker/container deployments where Nextcloud is accessed via localhost or private IPs) |
| **Path traversal protection** | Uploaded filenames use `basename()` to prevent directory traversal |
| **Rate limiting** | Not built in; handle at the web server or reverse proxy level |

---

## Known Limitations

- Auth tokens generated from the settings UI use client-side generation (`btoa(Math.random() + Date.now())`); for higher security, regenerate them via the server API
- The webhook endpoint has no rate limiting; consider placing it behind a reverse proxy rate limiter if exposing to untrusted sources
- NCTalk doesn't support per-message avatars; the `avatar_url` field in Discord payloads and the `icon_url` field in Slack payloads are ignored
- Slack mrkdwn `*bold*` / `_italic_` pass through unchanged; Talk markdown is limited, so they may not render as formatting
- The `talk-bot` user must have admin privileges to list all Talk rooms
- Images count toward the bot user's storage quota

---

## Debug Endpoint

The `/apps/nc_bot_webhooks/debug` endpoint exposes internal configuration, database schema, and bot credentials. It is **disabled by default**.

> **Security note:** This endpoint requires **admin authentication** and is **disabled by default**. **Never leave it enabled in production.** Disable it as soon as troubleshooting is complete.

```bash
# Check status
php occ nc_bot_webhooks:debug:toggle --status

# Enable (WARNING: exposes sensitive data, no auth gate)
php occ nc_bot_webhooks:debug:toggle --enable

# Disable (default)
php occ nc_bot_webhooks:debug:toggle --disable

# Toggle current state
php occ nc_bot_webhooks:debug:toggle
```

The endpoint also auto-disables itself after a configurable TTL. Set it with `--ttl <seconds>` on `debug:toggle` (default 7200 seconds / 2 hours); use `--ttl 0` to keep it enabled until you disable it manually.

After troubleshooting, disable it immediately:

```bash
php occ nc_bot_webhooks:debug:toggle --disable
```

> **TODO:** Add auto-disable timer (2-hour TTL) or re-enable the admin gate to prevent accidental prolonged exposure.

---

## Logging

Responses include a `X-Webhook-Status` header:

| Header value | Meaning |
|---|---|
| `ok` | Forwarded successfully |
| `unauthorized` | Invalid auth token |
| `bad_request` | Invalid JSON payload |
| `no_content` | No message content in payload |
| `error` | Check server logs for details |

---

## Debugging

Enable debug logging by setting the log level to `0` (debug) in your Nextcloud `config.php`:

```php
'loglevel' => 0,
```

Or via `occ`:

```bash
php occ config:app:set --value=0 core log_level
```

The default log file on a TrueNAS Scale Nextcloud Docker install is `/var/www/html/data/nextcloud.log`. Adjust based on your environment's data dir from [Deployment Paths](#deployment-paths).

### Diagnostic grep examples

Each section below covers a common symptom, what to grep for, and what to look for.

---

#### Webhook endpoint is being hit

Confirm the webhook URL is receiving traffic:

```bash
grep 'nc_bot_webhooks: receiveApprise raw request' /var/www/html/data/nextcloud.log
grep 'nc_bot_webhooks: webhook processed successfully' /var/www/html/data/nextcloud.log
```

**What to look for:** A `receiveApprise raw request` entry followed by a `webhook processed successfully` entry. If neither appears, the webhook isn't reaching the server (check your Discord/Apprise webhook URL, network routing, or reverse proxy).

---

#### Invalid auth token

A webhook is being rejected with `401 unauthorized`:

```bash
grep 'nc_bot_webhooks: invalid auth token for room' /var/www/html/data/nextcloud.log
```

**What to look for:** The room token in the log entry. Compare it against the tokens shown in **Settings → Admin → nc_bot_webhooks**. If the token in the webhook URL doesn't match any configured token for that room, the webhook will be rejected. Regenerate the token in the admin settings and update your external service's webhook URL.

---

#### Invalid JSON / malformed payload

The webhook is being rejected with `400 bad_request`:

```bash
grep 'nc_bot_webhooks: invalid JSON from webhook' /var/www/html/data/nextcloud.log
grep 'nc_bot_webhooks: invalid payload from apprise webhook' /var/www/html/data/nextcloud.log
```

**What to look for:** The parsed payload snippet in the log entry. Verify the JSON structure matches the [Discord Webhook Format](#discord-webhook-format) or [Apprise Format](#aprise-format) documented above.

---

#### Message not appearing in Talk

The webhook succeeded but the message didn't show up in the Talk room:

```bash
grep 'nc_bot_webhooks: failed to post.*message to Talk' /var/www/html/data/nextcloud.log
grep 'nc_bot_webhooks: webhook processed successfully' /var/www/html/data/nextcloud.log
```

**What to look for:**
- If you see `failed to post.*message to Talk`, the app couldn't reach the Talk Chat API. Check that the bot user has an app password configured and that the bot is a participant in the target room.
- If you see `webhook processed successfully` but no error, the message was posted but Talk may have silently dropped it. Verify the bot user is listed as a participant in the Talk room.

---

#### Image download/upload fails

Images from webhooks aren't appearing inline:

```bash
grep 'nc_bot_webhooks: Failed to download image' /var/www/html/data/nextcloud.log
grep 'nc_bot_webhooks: Failed to upload image' /var/www/html/data/nextcloud.log
grep 'nc_bot_webhooks: uploadImage: bot user not found' /var/www/html/data/nextcloud.log
grep 'nc_bot_webhooks: image processing failed' /var/www/html/data/nextcloud.log
```

**What to look for:**
- `Failed to download image`: the source URL is unreachable, blocked by local address filtering, or returned an error. Verify the image URL is publicly accessible.
- `Failed to upload image`: check the error message for details (quota exceeded, filesystem error, etc.).
- `uploadImage: bot user not found`: the `talk-bot` user doesn't exist. Re-run Step 1 of installation.
- `image processing failed`: image download succeeded but upload failed. Check the bot user's storage quota and permissions.

---

#### Bot user not found

Errors referencing the `talk-bot` user:

```bash
grep 'nc_bot_webhooks: uploadImage: bot user not found' /var/www/html/data/nextcloud.log
```

**What to look for:** This confirms the `talk-bot` user doesn't exist in Nextcloud. Create it via `php occ user:add --password-from-env talk-bot` (Step 1 of installation).

---

#### Config save fails

Admin settings not saving:

```bash
grep 'nc_bot_webhooks: saveConfig failed' /var/www/html/data/nextcloud.log
```

**What to look for:** The error message from the crypto layer. Common causes include an invalid bot password (contains characters that break encryption) or a misconfigured Nextcloud crypto backend.

---

#### Room listing empty

The "Fetch Rooms" button returns no rooms:

```bash
grep 'nc_bot_webhooks: getAvailableTalkRooms' /var/www/html/data/nextcloud.log
grep 'nc_bot_webhooks: found.*rooms' /var/www/html/data/nextcloud.log
grep 'nc_bot_webhooks: room listing exception' /var/www/html/data/nextcloud.log
```

**What to look for:**
- `found 0 rooms`: the bot user may not have admin privileges. Re-grant admin access (Step 1 of installation).
- `room listing exception`: check the exception details for the root cause (Talk app not installed, database error, etc.).

---

#### Quota trim not running

Images are not being trimmed when the bot account exceeds its quota:

```bash
grep 'nc_bot_webhooks: quota trim complete' /var/www/html/data/nextcloud.log
```

**What to look for:** A `quota trim complete` entry after image uploads, once the bot account's usage is over 95% of its quota (it deletes the oldest images in `nc_bot_webhooks-images/` until usage is back to 85%). If nothing appears, the account is probably under the 95% trigger (nothing to trim); check the bot account's storage usage against its quota, or run the trim on demand with `php occ nc_bot_webhooks:trim [--dry-run] [--force]` (`--force` bypasses the 95% trigger and trims straight to the 85% target).

---

#### Payload mapping inspection

See exactly how the webhook payload was mapped to Talk format (verbose):

```bash
grep 'nc_bot_webhooks: DEBUG mapped' /var/www/html/data/nextcloud.log
```

**What to look for:** The full mapped payload JSON. This is useful when a message appears incorrectly in Talk. Compare the mapped payload against the expected Talk Chat API format.

> **Note:** Debug logging is verbose and impacts performance. After troubleshooting, restore your log level to `2` (warning) or higher.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| **"talk-bot user not found"** | The `talk-bot` user doesn't exist. Re-run Step 1 of installation. |
| **"Bot password not configured"** | You haven't entered the bot password in admin settings, or it was cleared. Re-enter it. |
| **Messages not appearing** | Check the Nextcloud log (`data/nextcloud.log` or Settings → Admin → Logging) for errors from the `nc_bot_webhooks` app. |
| **Image upload fails** | Verify the bot user has file storage quota and the `nc_bot_webhooks-images` folder can be created. |
| **Apprise 500 error** | Check the Nextcloud log for the specific error; may indicate a missing or misconfigured dependency. |
| **Bot not listed in room participants** | The `ensureBotParticipants()` method runs automatically on save, but you may need to re-check the room in admin settings to trigger it. |

### Pretty-URL 404s on self-hosted Nextcloud

On a self-hosted Nextcloud (for example a docker compose stack built on the official `nextcloud:latest` image), URLs without `/index.php` can return 404: `/login`, `/apps/<app>/...`, and webhook endpoint URLs such as `https://<host>/apps/nc_bot_webhooks/webhook/...`. Paths that are real files keep working (`status.php`, `remote.php/dav/...`, static assets). This commonly appears after migrating away from an app-managed instance (such as TrueNAS SCALE ix-apps): the app's Apache render supplied the URL routing, and the official image does not.

**Cause:** the `.htaccess` shipped with Nextcloud has no catch-all rule for requests that are not real files. The docroot `.htaccess` itself is honored (the base image's Apache config sets `AllowOverride All` on `<Directory /var/www/>`); it just lacks the catch-all.

**Fix:** append a four-line catch-all to the Nextcloud code's `.htaccess`. For a custom Dockerfile based on `nextcloud:latest`:

```dockerfile
RUN printf '%s\n' '' 'RewriteCond %{REQUEST_URI} !^/index.php/' 'RewriteCond %{REQUEST_FILENAME} !-f' 'RewriteCond %{REQUEST_FILENAME} !-d' 'RewriteRule ^(.*)$ index.php/$1 [L]' >> /usr/src/nextcloud/.htaccess
```

The image entrypoint rsyncs `/usr/src/nextcloud` into `/var/www/html` at start, so the rule lands in the live docroot on every start and survives container recreates and rebuilds. On non-Docker hosts, the same four lines can be appended directly to the Nextcloud docroot `.htaccess`; a Nextcloud upgrade may overwrite that file, so re-check the catch-all after upgrades.

**Verify:** `curl -I https://<host>/login` should return `200` (not a 404, and not a redirect to `/index.php/login`). Then send a real webhook payload to the configured endpoint and confirm it lands. The first `RewriteCond` is the loop guard: it stops a rewritten `/index.php/...` URI from matching the rule again.

### Your notification tool rewrote the webhook URL (this app is not the culprit)

Some notification clients do not send the webhook URL you copied. They pull it apart and rebuild it their own way. changedetection.io's `apprise://` scheme is not a generic "POST to this URL" tool but an Apprise API client, so it reconstructs the request the way an Apprise API server expects. It inserts the `/notify` segment itself and, by default (`version=2`), moves your auth token out of the path and into a header this app never reads.

So the URL you need is not the one from the settings page. Type `/notify` in as well and you get `/notify/notify`, which matches no route (404). Leave the version unpinned and the auth token leaves the path (401 Unauthorized). The only URL shape that gets a response:

```
apprise://<host>/apps/nc_bot_webhooks/apprise-webhook/<room-token>/<auth-token>?version=1
```

No `/notify` (the plugin adds that itself), and `version=1` pinned so the auth token stays in the path where this app can see it. Drop either one and you are back to 404s and 401s.

---

## Integrations

### Home Assistant

Use the built-in `rest_command` integration to send notifications from Home Assistant to Nextcloud Talk.

#### 1. Define the REST command

Add this to your Home Assistant `configuration.yaml`:

```yaml
rest_command:
  notify_nextcloud_apprise:
    url: "https://<your-nextcloud-server>/apps/nc_bot_webhooks/apprise-webhook/<room-token>/notify/<auth-token>"
    method: post
    content_type: application/json
    payload: >
      {{ {
        'message': message,
        'sender_name': sender_name | default('Webhook Bot'),
        'subject': subject | default('Notification'),
        'type': type | default('info'),
        'attachments': attachments | default([])
      } | to_json }}
```

Replace `<room-token>` and `<auth-token>` with your values from the Nextcloud admin settings.

#### 2. Call the command from an automation or script

**Text-only notification:**

```yaml
action: rest_command.notify_nextcloud_apprise
data:
  message: "Garbage collection complete"
  sender_name: "HA - Valetudo"
  subject: "Vacuum"
  type: info
```

**Notification with a remote image attachment:**

```yaml
action: rest_command.notify_nextcloud_apprise
data:
  message: "{{ title | default('Notification') }} => {{ message | default('') }}"
  sender_name: "HA - Valetudo"
  subject: "{{ title | default('Notification') }}"
  type: image
  attachments:
    - path: https://<your-home-assistant-server>/local/camera.front_door.jpg
```

The app will download the image from the URL, upload it to the bot user's storage, create a public link, and embed it inline in the Talk message.

**Direct file upload (multipart/form-data):**

To send a file directly from Home Assistant (e.g., a sensor-generated image or log), use `data` with `Content-Type: multipart/form-data`. The app accepts files under the key `file01`:

```yaml
action: rest_command.notify_nextcloud_apprise
data:
  message: "Sensor snapshot"
  subject: "Camera"
  type: image
  content_type: multipart/form-data
  data:
    file01: !secret camera_image_path
```

> **Note:** When using `multipart/form-data`, the app reads the uploaded file from `$_FILES['file01']` on the server side. The file is uploaded directly to the bot user's storage without needing an intermediate HTTP download step.

---

### TrueNAS SCALE (Slack alert service)

TrueNAS SCALE's built-in Slack alert service (System Settings → Alerts → Alert Services → Slack) posts each alert as a plain `{"text": "..."}` JSON body, with the alert text HTML-escaped. Point its webhook URL at the room's Slack-format URL:

```
https://<your-nextcloud-server>/apps/nc_bot_webhooks/slack-webhook/<room-token>/<auth-token>
```

The HTML entities in the alert body are unescaped automatically, so alerts arrive readable in the Talk room.

---

## Future Features

Planned features include:

- **Inbound messages** (`apprise-request` endpoint): poll Talk for new messages and return them in Apprise-compatible format
- Message filtering / pattern matching
- Outbound webhook dispatch (trigger → external service)
- Slash command support
- Thread / conversation support
- Extended rich object types (file shares, Deck cards, Calendar events)

---

## AI Disclosure

A LOCAL-only LLM was used to help write parts of this project.

I feel a bit of personal shame about using a bot to write code, but I couldn't find an existing Nextcloud way to do this and I have other work I should be working on. I just wanted to get all my internal service chat bots off Discord.
