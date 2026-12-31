# SIX7 Privacy Policy

**Last updated:** December 31, 2026  
**Applies to:** SIX7 v2.1.13

SIX7 is an independent Chrome extension for peer-to-peer messaging, file sharing and optional public discovery on supported YouTube watch pages.

## Privacy at a glance

- **P2P is opt-in:** P2P participation is off until you enable it.
- **Private conversations:** Messages and accepted files travel over encrypted WebRTC connections. SIX7 does not operate a private message or file storage server.
- **Public lobby:** The optional Global Lobby and Watch Guide use independent Nostr relays. Public activity may be retained by those relays.
- **Local translation:** Supported Chrome installations translate incoming private messages on-device. SIX7 does not send them to an external translation service.
- **No advertising or tracking:** SIX7 does not sell user data, use third-party analytics, or use user data for advertising or profiling.

P2P off is not a guarantee of anonymity. Public lobby activity and normal network connections remain subject to the disclosures below.

---

## 1. Identity and local settings

SIX7 uses your visible YouTube @handle, display name and avatar as your in-room identity. You review and confirm your detected identity before using the extension. No separate SIX7 account is required.

SIX7 also handles the current YouTube watch page or video identifier to identify the room, display its overlay and manage the active session.

Settings, favorites, block lists, room and connection state, notification preferences, and language preferences are stored locally as needed for the extension to function. Persistent preferences may remain until you clear the relevant local data.

SIX7 does not require your real name, email address, phone number, home address, precise location, government identifiers, health or financial information, payment information, passwords or authentication credentials. You may voluntarily disclose personal information in messages, display names or shared files.

## 2. Private peer-to-peer communication

### Discovery and presence

Cloudflare-hosted SIX7 services assist with temporary peer discovery, presence, rendezvous and connection signaling. These services do not store private message or file contents.

Private P2P participation is off by default. Your choice to enable or disable it using the masthead toggle is retained locally.

When P2P is off:

- You do not join the private peer roster or appear in other users' private peer lists.
- Private DMs, DM invitations and file transfers are disabled.
- The Peers panel may request a read-only roster using the current video identifier, without submitting your handle or routing identifier.
- The separate public lobby and Watch Guide remain available.

Cloudflare and other network services may receive IP addresses and technical connection information as part of normal network operations. Connecting directly to another peer can also expose network and connection information to that peer.

### Private messages

Private messages are exchanged with the selected connected peer through encrypted WebRTC connections. SIX7 does not upload them to a private message server or maintain a server-side conversation archive.

To support continuity across a refresh of the same video page, private conversation and relationship data is temporarily kept in the local tab session. It is not a permanent chat archive. Browser session recovery may retain or restore this data. Recipients may independently copy or save messages they receive.

### File transfers

File names, sizes, types and contents are exchanged between connected peers. Incoming transfers require the recipient's acceptance.

Accepted files are assembled temporarily in extension-owned browser-local disk storage (the origin private file system). SIX7 verifies received chunks and the total byte count before passing the completed file to Chrome's native download mechanism.

- No destination download is created for an incomplete peer transfer.
- Chrome may ask where to save the file, depending on your download preferences. SIX7 suggests a SIX7 subfolder of the configured downloads directory.
- SIX7 may retain local transfer status and the Chrome download identifier to monitor and reveal its own downloads. The identifier is not sent to the other peer; refresh snapshots do not contain file contents.
- Temporary assembly files are intended to be removed after saving, cancellation or failure. Interrupted files are subject to cleanup at browser startup or the next staging initialization. A crash or failed cleanup may leave temporary data until cleanup succeeds or relevant extension storage is cleared.

Completed files remain on your device. Chrome may retain its normal download records, including file names and local paths. Clearing SIX7 data does not delete files you have already saved.

## 3. Global Lobby and Watch Guide

### Public lobby

The Global Lobby is optional. SIX7 does not connect to Nostr relays merely because you open a supported YouTube page. Lobby participation requires your choice to enter and is separate from private P2P.

Public messages are signed, publicly readable Nostr events containing the sender's displayed handle, message text, timestamp and temporary Nostr public key. Your handle is visible to participants and relay operators when you post.

SIX7 creates a temporary Nostr identity for the lobby session, without requiring a separate Nostr account. Temporary signed presence and watch-invitation availability events support the approximate online count and invitation controls.

### Watch Guide

The Watch Guide displays videos voluntarily shared by lobby participants. Sharing is off by default and requires a preview and explicit confirmation.

A shared listing includes the current public YouTube video identifier, title, channel, live status and reported concurrent viewer count when available, together with signed Nostr event metadata.

Viewing the guide or opening a listing does not publish a listing on your behalf. Stopping sharing or changing videos removes the active listing in SIX7, but cannot erase copies of earlier public events.

### Independent Nostr relays

SIX7 v2.1.13 uses the following third-party relays:

- `relay.damus.io`
- `nostr.mom`
- `relay.snort.social`
- `relay.primal.net`

Public events and encrypted invitations are transmitted over secure WebSocket connections to these relays. Public messages and listings are not encrypted against relay operators or other readers.

Relays may receive IP addresses and connection information, log activity or retain events under their own policies. Other Nostr clients and participants may also read, copy or retain public events.

SIX7 does not operate or control these independent services and cannot guarantee their retention periods or deletion of events. SIX7 does not maintain its own permanent lobby archive; leaving ends the local lobby session but does not delete third-party copies.

**Do not post confidential or sensitive information in the public lobby.**

### Watch invitations

A watch invitation sends a YouTube video link to a selected lobby participant. It does not automatically open a video or create a private conversation.

Receiving watch invitations is optional and off by default. Invitation contents, including the sender's handle and chosen URL, are encrypted for the intended recipient using Nostr NIP-44 encryption. Relays may retain encrypted events and delivery metadata, such as public keys and timestamps.

Invitations expire in SIX7 after a short period; this does not guarantee deletion from third-party relays. Recipients decide whether to open the video.

## 4. On-device processing

### Local chat translation

On supported Chrome installations, you can translate incoming private messages manually or opt into automatic translation using Chrome's built-in Language Detector and Translator APIs.

- Incoming message text is processed using Chrome's on-device translation features.
- SIX7 does not send it to an external translation service.
- The original message remains intact; translations are not sent to peers or retained in private chat history.
- Chrome may obtain, store and update language models according to its own browser behavior.

Translation preferences are stored locally. Interface localization is separate and uses bundled dictionaries, without a translation service.

### Notifications

Optional sounds for private messages, DM invitations and favorite peer arrivals use local preferences and bundled audio. No additional notification server is used.

## 5. Third-party links and services

SIX7 may detect creator-provided SuperTip links in YouTube video descriptions and pinned chat messages and present them in the extension.

Selecting a link opens the independent SuperTip service in a browser window. SIX7 does not process payments or collect payment details or login credentials for that service. SuperTip and its payment or authentication providers handle information according to their own policies.

External support links and language-request email links open at your direction. Any information you submit to an external service is handled by that service.

## 6. Browser permissions

SIX7 requests the following permissions solely for its user-facing functionality.

| Permission | Purpose |
| --- | --- |
| YouTube host access and scripting | Identify supported watch pages, integrate with the video and live chat interface, and display the SIX7 overlay. |
| Tabs and webNavigation | Manage the active SIX7 session and connection recovery when a page or tab changes. |
| Storage | Retain local identity, preferences, block lists and temporary session state. |
| Downloads | Initiate, monitor, cancel and reveal SIX7's own completed or active downloads. |
| Offscreen | Assemble received files locally and keep temporary file URLs available until Chrome finishes saving them. |

SIX7 does not use these permissions to collect unrelated browsing activity or analyze unrelated downloads. It does not access the general file system to read unrelated files.

## 7. Data use, sharing and Limited Use

SIX7 uses handled data only to provide and improve its stated communication functionality: private messaging, file sharing, temporary presence, peer discovery, connection setup, the optional public Global Lobby and Watch Guide, watch invitations, local translation, interface localization, notifications and creator-provided SuperTip link access.

Data is shared as needed for these features, as described above:

| Recipient | Information |
| --- | --- |
| Cloudflare-hosted SIX7 services | Limited discovery, presence, rendezvous and signaling information; read-only video roster requests. |
| Connected peers | Private message contents and accepted files; technical connection information. |
| Independent Nostr relays | Public lobby events, presence, explicitly shared video listings, encrypted watch invitations and event metadata. |
| Intended invitation recipient | Decrypted watch invitation contents. |
| External services you choose to open | Information you submit to those services, subject to their own policies. |

SIX7 does not sell user data, share it with advertisers, data brokers, analytics providers or marketing companies, or use it for advertising, analytics, tracking, profiling, credit, lending, eligibility decisions, resale or unrelated purposes.

SIX7 may disclose data if required by law or necessary to protect against abuse, fraud, security issues or misuse of the extension.

## 8. Retention, control and deletion

SIX7 does not maintain a server-side private message, shared-file or private conversation archive. Local session data, persistent preferences, temporary file assembly and third-party relay retention are described in the sections above.

You can:

- Disable private P2P, leave the public lobby, stop sharing a Watch Guide listing, disable incoming watch invitations or automatic translation.
- Close the supported YouTube page, disable or uninstall the extension to stop its respective activities.
- Reset your SIX7 identity or clear relevant Chrome extension storage and YouTube site data to remove locally retained SIX7 information.
- Manage saved files and Chrome download history through the browser and operating system.

Closing the tab normally ends its temporary session, although browser session recovery may vary. Resetting or uninstalling SIX7 does not necessarily remove browser-restored session data, saved files, download records, or copies retained by other users or third-party relays.

There is no SIX7 server-side private chat or file archive to delete. SIX7 cannot delete events retained by independent Nostr relays or messages and files independently saved by other users.

## 9. Contact

For privacy questions or requests concerning SIX7, contact:

[TheAstrocreeper@protonmail.com](mailto:TheAstrocreeper@protonmail.com)
