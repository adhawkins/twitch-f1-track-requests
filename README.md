# streamer.bot-utils

## F1 track requests

The standalone `track-requests` web app lets Twitch viewers request configured
F1 circuits. It keeps the queue in memory, blocks duplicate users and tracks,
and allows the channel streamer to mark requests complete. A moderator can clear
the track list or allow users to request again while keeping the queue.
The page header shows the configured channel's Twitch profile picture and,
while live, its stream title.

### Setup

1. Create a Twitch application in the [Twitch Developer Console](https://dev.twitch.tv/console/apps).
   Set its OAuth redirect URL to
   `https://trackrequests.gently.org.uk:7000/auth/callback`.
2. Edit [`track-requests/config.json`](./track-requests/config.json): set
   `channel` to the channel's Twitch login, set `port` to the internal HTTP port
   Traefik will forward to (default `3000`), and set `baseUrl` to the public
   HTTPS URL of the page. This URL is included in the `!track` help whispers.
   Optionally set `chatUser` to a different Twitch login to send chat replies
   from that account. Leave it empty or omit it to use the channel account.
   Set `twitch.clientId` and `twitch.clientSecret` in the config file. The
   callback URI is inferred as `<baseUrl>/auth/callback`; register that exact
   HTTPS URL with Twitch. The app serves plain HTTP only; TLS terminates at
   Traefik. The ordered track list and matching aliases are maintained in
   `track-requests/server.js`.
3. From the `track-requests` directory, run `npm ci` and then `npm start` with
   Node.js 18 or newer. The app listens on `http://localhost:3000` by default.
   Access it through Traefik at `https://trackrequests.gently.org.uk:7000`.
4. Chat is received through Twitch EventSub WebSockets and sent with Twitch's
   Send Chat Message API. If `chatUser` is empty, choose
   **Connect channel account** and authorize `moderation:read`,
   `user:read:chat`, `user:write:chat`, and `user:manage:whispers`. If
   `chatUser` names a different account, connect the channel account with
   `moderation:read` and
   `channel:bot`, then choose **Connect chat account** while signed in as the
   configured user and authorize `user:read:chat`, `user:write:chat`,
   `user:manage:whispers`, and `user:bot`. The streamer should use their
   channel account to mark requests completed. The authorized accounts'
   access and refresh tokens are stored in
   `track-requests/.track-request-auth.json` and refreshed as needed, so they
   do not need to reconnect after a server restart. Keep this file private; it
   is excluded by the app's `.gitignore` and is not served by the web server.

Protect the Twitch client secret, and do not expose it publicly. Keep the
backend HTTP port reachable only by Traefik and trusted local services.

### OBS track status dock

Open `<baseUrl>/dock.html` as an OBS custom browser dock. It displays each
track selected by a user in red until a moderator marks its request complete,
then green. The dock updates live and, when the list is taller than the dock,
scrolls the first incomplete request near the center.

### Verbose logging

Routine server logs are disabled by default. Start the server with `--verbose`
to enable them:

```sh
node server.js --verbose
```

When using the npm start script, pass the option through with
`npm start -- --verbose`. Server errors remain logged without this option.
To log each Twitch EventSub keepalive and the interval since the previous one,
start the server with `--log-keepalives`. This can be used without `--verbose`:

```sh
node server.js --log-keepalives
```

With npm, use `npm start -- --log-keepalives`. Keepalive timeout and socket
refresh events continue to be logged without either option.

To enable browser diagnostics, add the `verbose` query parameter to the page
URL, for example `https://trackrequests.gently.org.uk:7000/?verbose`, then check
the browser developer console. Remove the parameter to disable browser logs.

### systemd user service

The supplied service file assumes the repository is located at
`~/software/twitch-f1-track-requests`. Install it as a user service and enable
it to start now and on future logins:

```sh
mkdir -p ~/.config/systemd/user
cp ~/software/twitch-f1-track-requests/server/f1-track-requests.service \
  ~/.config/systemd/user/f1-track-requests.service
systemctl --user daemon-reload
systemctl --user enable --now f1-track-requests.service
```

The unit optionally reads command-line arguments from
`~/software/twitch-f1-track-requests/server/f1-track-requests.env`—the file
belongs in the repository's `server` directory, not beside the installed unit.
Create it there if you need extra arguments, for example:

```ini
EXTRA_ARGS=--verbose
```

The environment file is optional and ignored by Git. After changing it, restart
the service:

```sh
systemctl --user restart f1-track-requests.service
```

Check service status and logs with:

```sh
systemctl --user status f1-track-requests.service
journalctl --user -u f1-track-requests.service
```

If the repository is in a different location, edit `WorkingDirectory` and
`EnvironmentFile` in the installed unit to match.

### Running the installed `dist` server with systemd

The server distribution includes this README, the service unit, and
`f1-track-requests.env-example`. After installing with
`cmake --install build --prefix "$HOME/software/twitch-f1-track-requests/dist"`,
configure the server:

```sh
cp "$HOME/software/twitch-f1-track-requests/dist/server/config.json-example" \
  "$HOME/software/twitch-f1-track-requests/dist/server/config.json"
```

If you want to supply extra command-line arguments, copy the example
environment file:

```sh
cp "$HOME/software/twitch-f1-track-requests/dist/server/f1-track-requests.env-example" \
  "$HOME/software/twitch-f1-track-requests/dist/server/f1-track-requests.env"
```

Edit `f1-track-requests.service` in `dist/server` before linking it. Set
`WorkingDirectory` to the installed server directory. If you copied the
environment example, also change `EnvironmentFile` to point to that file. For
the prefix above, use:

```ini
WorkingDirectory=%h/software/twitch-f1-track-requests/dist/server
EnvironmentFile=-%h/software/twitch-f1-track-requests/dist/server/f1-track-requests.env
```

Use the corresponding absolute path for any other install prefix. The
environment-file path is not resolved relative to the symlink or unit file.
If you do not need an environment file, you can leave that setting unchanged:
its leading `-` makes a missing file optional. If you copied the example,
uncomment `EXTRA_ARGS=--verbose` only when verbose logging is wanted.

Link the distributed unit into the user's systemd configuration, then reload
and enable it:

```sh
mkdir -p ~/.config/systemd/user
ln -s "$HOME/software/twitch-f1-track-requests/dist/server/f1-track-requests.service" \
  ~/.config/systemd/user/f1-track-requests.service
systemctl --user daemon-reload
systemctl --user enable --now f1-track-requests.service
```

The unit runs `server.js` from the installed `dist/server` directory. After
changing the unit or environment file, restart the service with
`systemctl --user restart f1-track-requests.service`.

### Traefik routing

Configure a TLS-enabled Traefik entrypoint listening on `:7000`, then route the
whole hostname to the app's internal HTTP port. Do not strip or rewrite paths:
the website, Twitch callback, and HTTP API endpoints all use the same
host router. For a Docker deployment, add labels like these to the app
container, replacing the entrypoint name and certificate resolver to match
your Traefik configuration:

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.trackrequests.rule=Host(`trackrequests.gently.org.uk`)"
  - "traefik.http.routers.trackrequests.entrypoints=websecure7000"
  - "traefik.http.routers.trackrequests.tls=true"
  - "traefik.http.routers.trackrequests.tls.certresolver=letsencrypt"
  - "traefik.http.services.trackrequests.loadbalancer.server.port=3000"
```

The `websecure7000` entrypoint must be configured in Traefik with
`address: ":7000"` and made reachable on port 7000. If Traefik is not using
Docker labels, configure the equivalent router rule
`Host(`trackrequests.gently.org.uk`)` with TLS on that entrypoint and a service
whose backend URL is `http://<app-host>:3000`.

### HTTP API

The HTTP API can operate queue actions without a Twitch browser session.
Configure one random token in `track-requests/config.json` under `httpApi`:

```json
"httpApi": {
  "token": "replace-with-a-random-token-of-32-or-more-characters"
}
```

Use one unpredictable token of at least 32 characters and keep it secret.
Anyone holding this token can perform every HTTP API action. It does not
replace Twitch moderator/streamer authorization in the web UI.

Send HTTPS `POST` requests with the token in an `Authorization` header as
`Bearer <token>`. No request body is required:

| Action | Method and path |
| --- | --- |
| Clear the requested track list and viewer limits | `POST /api/reset-tracks` |
| Allow users to request again (queue remains) | `POST /api/allow-new-requests` |
| Disable track selection | `POST /api/disable-track-selection` |
| Enable track selection | `POST /api/enable-track-selection` |
| Disable new requests | `POST /api/disable-requests` |
| Enable new requests | `POST /api/enable-requests` |
| Mark the oldest pending request complete | `POST /api/complete-next` |
| Mark a specific request complete | `POST /api/requests/{requestId}/complete` |

Clearing the track list removes all queued requests, makes those tracks
available again, and clears viewer limits. Allowing new requests clears viewer
limits while keeping the current queue intact.
Disabling track selection hides the picker and rejects requests from both chat
and the web form. Disabling new requests keeps the web interface and picker
visible and rejects new requests from chat and the web form, except requests
submitted by the channel owner. These switches are independent and reset to
enabled when the server restarts.

The specific request ID is the `id` field on an item returned by
`GET /api/state`. The `complete-next` endpoint completes the next request that
is not already marked completed. Successful calls return JSON with `ok: true`;
completing the next request also returns its `requestId` and `trackName`. If no
request is pending, `complete-next` returns HTTP `409`. Missing or invalid tokens return
HTTP `401`.

For example, send an HTTPS `POST` to the desired endpoint URL with the
`Authorization` header set to `Bearer <token>`. Use the same authorization

### Twitch chat command

The app receives chat through an EventSub `channel.chat.message` subscription
and sends replies through the Helix Send Chat Message API. It uses the persisted
authorization for `chatUser`, or for the channel account if `chatUser` is
empty. It announces when the track list is cleared, when new requests are
allowed, and when a track is requested through the web client. Viewers can
send `!track` without a track name to receive separate private whispers
describing each chat command. The chat account needs `user:manage:whispers` to
send these help messages; the account must also meet Twitch's whisper
requirements. Viewers can request a track with:

```
!track <track name>
!added <track name>
!tracks
!trackrequests
!tracksclear
!tracksnewrequests
!trackselectionoff
!trackselectionon
!requestsdisable
!requestsenable
```

To troubleshoot a missing help whisper, run the server with `--verbose` and
check for `chat.command_help.requested`, `chat.command_help.whisper.started`,
and `chat.command_help.whisper.api_accepted` in the server logs. Whisper API
errors are logged even without verbose mode. An API-accepted whisper is not
proof of delivery; Twitch may silently drop whispers or users may block
whispers from strangers.

`!tracksclear` clears the track list and resets request limits.
`!tracksnewrequests` resets request limits while keeping the current track list.
`!trackrequests` lists requested tracks, who requested them, and whether each
track has been marked as added.
The reset commands and the track-selection/request availability switches are
available to channel moderators only. `!trackselectionoff` and
`!trackselectionon` disable and enable the track picker for everyone.
`!requestsdisable` and `!requestsenable` disable and enable new requests without
hiding the rest of the web interface. The switches operate independently.

Channel moderators can also assign a request to a chatter who has been seen in
chat recently:

```text
!track <track name> @username
```

`!tracks` lists the configured circuits in chat. If a name cannot be matched,
the bot suggests this command.

Track matching is case-insensitive, tolerates common small spelling errors,
and recognizes common circuit names: `Silverstone` selects Great Britain,
`Barcelona` selects Catalunya, `Marina Bay` (or `Singaporte`) selects
Singapore, `COTA` selects Texas, and `Madring` selects Madrid. The reverse
circuits also accept names such as `Silverstone Reverse`. A regular viewer can
request one track per round; if they have already requested one, the bot
replies that their request was already used. A track already in the queue is
also rejected with a chat reply. Channel moderators may request multiple
distinct tracks, consistent with the web form. Moderators can assign requests
to chatters seen during the last 30 minutes (up to the 100 most recent); an
assigned request counts toward that chatter's one-request limit. The moderator
assignment checkbox and chatter list are available in the web request form.

Track requests (including requester details), user request limits, and track
selection/request-queue availability persist in `.track-request-state.json`
beside `server.js`. The file is private, excluded by Git, and restored at startup;
changes are sent to connected clients. Login sessions and recent chatter history
remain in memory and are cleared when the server restarts. Twitch account
authorizations persist separately in `.track-request-auth.json`.

### Stream Deck plugin

The `streamdeck-plugin` directory contains a plugin for the Stream Deck app.
It provides toggle buttons for track selection and new requests, plus buttons
to reset tracks, allow new requests, complete the next request, and complete a
specific request by ID. The plugin connects to `/api/events` without a token to
receive the current state and live updates. Green means enabled, red means
disabled, and gray means the server cannot be reached. Commands are sent over
that WebSocket and require the configured `httpApi.token`; it is not needed to
connect or receive updates. The web interface uses the same WebSocket to
receive user-specific state and live queue updates.

### Building and packaging

Build the server and Stream Deck installer with CMake 3.20 or later, Node.js,
npm, and the dependencies declared in the package lockfiles. The Stream Deck
plugin installs Elgato's CLI locally and uses it to validate and package the
installer:

```sh
cmake -S . -B build
cmake --build build
```

The Stream Deck manifest version is composed from the top-level CMake project
version and `PLUGIN_BUILD_VERSION` (currently `20`). Change the final component
by editing `PLUGIN_BUILD_VERSION` in `streamdeck-plugin/CMakeLists.txt`:

```cmake
set(PLUGIN_BUILD_VERSION "21")
```

The source `manifest.json` keeps its default version for direct source-tree
copies. CMake generates a manifest with the configured version at
`build/streamdeck-plugin/generated/com.gently.f1-track-requests.sdPlugin/manifest.json`.
For a manual plugin-directory install, use the built plugin directory at
`build/streamdeck-plugin/package/com.gently.f1-track-requests.sdPlugin/`, which
contains the configured manifest.

The build stages a runnable server in `build/server` and creates the installer
in `build/streamdeck-plugin/` (named
`com.gently.f1-track-requests.streamDeckPlugin`). To install both build products
as a single tarball, run:

```sh
cmake --build build --target package
```

This creates `build/f1-track-requests-1.0.0.tar.gz`. It contains the runnable
server under `server/` and the Stream Deck installer at the archive root. The
server embeds the top-level CMake project version in `server.js` and displays
it in the web interface footer.
Extract it to the desired distribution directory, then copy `server/config.json-example`
to `server/config.json` and configure it before starting the server. Open the
included `.streamDeckPlugin` installer with Stream Deck to install the plugin;
it requires Stream Deck 7.1 or later. To install the same contents directly
under a prefix without making a tarball, run `cmake --install build --prefix dist`.

### Configuring the Stream Deck plugin

Select any plugin action and configure the HTTP API server URL (for example
`https://trackrequests.example.com`) and the same 32-character-or-longer token
configured under `httpApi.token` in the server's `config.json`. These settings
are shared by all plugin buttons and stored as Stream Deck global settings.
For the Complete Request action, also enter the request's ID from
`GET /api/state`. The property inspector loads Elgato's `sdpi-components`
library from its CDN when editing settings.
