# SIX7 Privacy Policy

Last updated: December 31, 2026  
Applies to SIX7 version 2.1.13

Six7 is a Chrome extension that adds temporary private messaging and peer-to-peer file sharing to YouTube watch pages, along with an optional public Global Lobby, Watch Guide, watch invitations, local translation and access to creator-provided SuperTip links.

This policy explains what data Six7 handles, how that data is used, how it is stored, how it is transmitted, and when it is shared.

**Privacy upfront:** Private messages and accepted files are exchanged through encrypted peer-to-peer connections. Six7 does not operate a private chat or file storage server. Private chat history is temporarily retained in the local browser tab session, and incoming files use temporary extension-local disk storage before being saved through Chrome. The optional Global Lobby is public: independent Nostr relays may retain public messages, presence information and encrypted watch invitation events. Users do not need a separate Six7 account; they confirm their detected YouTube identity. Private peer participation is off by default; read-only roster requests do not announce the requesting user to other peers. Public lobby participation is separate from private peer participation. Local translation does not send private messages to a Six7 translation service.

## Data Six7 handles

Six7 handles data needed to provide its communication and file sharing features.

Six7 may handle:

* The current YouTube watch page or video identifier, used to group Six7 users into a temporary room.
* The user's visible YouTube @handle and display name, used as the user's Six7 identity, and visible avatar, used for in-room display. Users review and confirm their detected identity before using Six7.
* Local Six7 settings, block list, room state, session state, and connection state.
* Private message contents and file data exchanged between connected peers, including file names, sizes and types. The receiver chooses whether to accept a file.
* Local file transfer status, temporary received file data and the Chrome download identifier for completed Six7 downloads. This download identifier is used locally to reveal the saved file; it is not sent to the other peer.
* Temporary peer discovery, presence, rendezvous and signaling data used to help Six7 users connect.
* When the user joins the optional Global Lobby, public messages, temporary Nostr public keys, signed events, timestamps, presence information and watch invitation availability.
* When the user sends or receives a watch invitation, the sender's handle, selected YouTube video URL and information needed to address and deliver the invitation.
* When the user explicitly shares a video in the Watch Guide, public video metadata, including the video identifier, title, channel, live status and reported concurrent viewer count when available, along with Nostr event metadata.
* Local language and notification preferences, and incoming private message text supplied locally to Chrome's built-in language detection and translation features when enabled or requested.
* Creator-provided SuperTip URLs detected in the current YouTube video's description or pinned chat message, used to offer a link to that service.

Six7 does not require users to provide real names, email addresses, phone numbers, home addresses, payment information, government identifiers, passwords, authentication credentials, precise location, health information or financial information. Users may voluntarily include personal information in messages, display names or shared files. Network services and connected peers may receive IP addresses and other technical connection information as part of normal network operations.

## How Six7 uses data

Six7 uses handled data to provide its user-facing features:

* Detecting eligible YouTube watch pages and showing the Six7 in-page overlay.
* Grouping Six7 users into temporary room-based sessions.
* Displaying users' visible YouTube identities.
* Discovering peers and establishing peer-to-peer connections.
* Sending private messages and user-approved file transfers, temporarily assembling received files locally and using Chrome's download system to save and reveal completed files.
* Providing the optional public Global Lobby, displaying its approximate online count and enabling public conversation.
* Sending and receiving user-controlled watch invitations.
* Providing optional public Watch Guide sharing and discovery.
* Providing read-only peer discovery when private participation is off.
* Providing optional local translation of incoming private messages, interface localization and notification sounds.
* Detecting creator-supplied SuperTip URLs and opening them in a browser window when selected by the user.
* Maintaining local settings, block lists and temporary room/session state, including continuity across a page refresh.

Six7 does not use user data for advertising, analytics, tracking, profiling, credit, lending, eligibility decisions, resale or unrelated purposes.

## Private message and file handling

Private messages and accepted file transfers are exchanged over encrypted WebRTC peer connections. Six7 does not operate a private message or file storage server, upload shared files to a Six7 storage server, or maintain a server-side private conversation archive.

Private conversation history is kept temporarily in the browser tab's local session so that it can survive a refresh of the same video page. This is local session storage, not server storage or a permanent chat archive. Temporary file transfer presentation information may also be restored; the refresh snapshot does not contain the transferred file contents.

Accepted incoming files are assembled temporarily in extension-owned browser-local disk storage (the origin private file system). After the transfer's received chunks and total byte count are verified, Six7 hands the file to Chrome's native download mechanism. Six7 does not create a destination download for an incomplete peer transfer. Chrome uses its normal download preferences and may prompt the recipient for a save location. Six7 suggests a SIX7 subfolder of the browser's configured downloads directory. The completed file remains on the recipient's device.

Six7 uses Chrome's downloads permission to initiate, monitor, cancel and reveal Six7's own file downloads, and the offscreen permission to perform the local file assembly and keep temporary file URLs available during saving. Six7 does not use these permissions to collect or analyze unrelated downloads or browsing history. The browser may retain its normal download records, including file names and local paths.

Six7 is designed to remove its temporary assembly file after saving, cancellation or failure. Six7 attempts to clear interrupted-session temporary files at browser startup or the next initialization of its file staging component. If the browser crashes or local cleanup fails, temporary data may remain until cleanup succeeds or relevant extension storage is cleared. This temporary local storage is not a server upload or a permanent Six7 file archive.

Recipients can independently save or copy messages and files they receive. Clearing Six7 storage does not delete files already saved through Chrome.

## Private peer participation and read-only discovery

Private P2P participation is off by default. Users can enable it with the masthead toggle, or disable it again. Their choice is retained locally. When P2P is off, Six7 does not announce the user to the private peer roster and disables private DMs, DM invitations and file transfers. The Peers panel may make a read-only request to Six7's Cloudflare-hosted discovery service containing the current video identifier, but not the requesting user's handle or routing identifier. As with other network requests, the service may receive IP addresses and connection information. P2P off is not a guarantee of anonymity. The optional public Global Lobby and Watch Guide remain separate from the private peer roster.

## Global Lobby (public)

The Global Lobby is optional. Six7 does not join the lobby or connect to its Nostr relays merely because a supported YouTube page is opened. The user chooses to enter the lobby.

Unlike a private Six7 conversation, lobby messages are public. They are sent through independent Nostr relays as signed, publicly readable events. A message includes the sender's displayed handle, message text, timestamp and temporary Nostr public key. The handle is therefore visible to other lobby participants and Nostr relay operators when a user posts a public message. Six7 also publishes temporary presence and watch invitation availability information to provide an approximate online count and indicate invitation availability.

Six7 creates a temporary Nostr identity for the lobby session; no separate Nostr account is required.

The relays used in Six7 2.1.13 are:

* relay.damus.io
* nostr.mom
* relay.snort.social
* relay.primal.net

These are independent third-party services. They may receive IP addresses and other connection information, log activity, and retain public events according to their own policies and practices. Other Nostr clients and participants may read, copy or retain public events. Six7 does not operate or control these relays and cannot guarantee deletion or a particular retention period.

Six7 does not maintain its own permanent lobby message archive. Leaving the lobby ends the local lobby session but does not erase copies retained by third parties.

Do not post confidential or sensitive information in the public lobby.

## Watch Guide

The Watch Guide shows videos shared by other lobby participants. Sharing a video is optional and off by default. Users preview and confirm a listing before it is published through Nostr. A listing contains public YouTube video information, such as its video identifier, title, channel, reported concurrent viewer count when available and live status, together with signed event metadata. These public events may be read and retained by independent relays and other Nostr clients. Stopping sharing or changing videos removes the active listing in Six7 but does not guarantee deletion of previously published events. Merely viewing the guide or selecting a listing does not publish a listing for the user.

## Watch invitations

A watch invitation shares a YouTube video link with a selected lobby participant. It does not automatically establish a private chat or join the recipient to a video.

Receiving watch invitations is optional and controlled by the Watch invites toggle, which is off by default. Invitation contents, including the sender's handle and selected video URL, are encrypted for the intended recipient using Nostr NIP-44 encryption. The invitation is delivered through Nostr relays, which can see delivery-related metadata, such as public keys and timestamps, and may retain encrypted events.

Invitations expire in the application after a short period. Expiration does not guarantee deletion from third-party relays. Recipients choose whether to open the shared video.

## On-device translation and interface language

On supported Chrome installations, users may request manual translations of incoming private messages or opt into automatic translation. Six7 uses Chrome's built-in Language Detector and Translator APIs for this feature. Incoming message text is processed using Chrome's on-device translation features; Six7 does not send it to an external translation service or retain translated text in private chat history. The original message remains intact. Chrome may obtain, store or update language models according to its own browser behavior. Six7 stores language and automatic-translation preferences locally. Interface localization uses bundled language dictionaries and does not require a translation service.

## SuperTip and external links

When a supported creator-provided SuperTip URL is detected in a video's description or pinned chat message, Six7 may present access to that URL. Selecting it opens the independent SuperTip service in a browser window. Six7 does not process payments or collect the user's payment details or login credentials for SuperTip. SuperTip and its payment or authentication providers process information according to their own policies. External links, including optional support links and language-request email links, are opened only when the user chooses to follow them; any information the user submits to an external service is handled by that service.

## Browser permissions

Six7 requests browser permissions for the functionality described above:

* YouTube host access and scripting: detect supported watch pages, display the overlay, and integrate with the YouTube live chat or replay interface.
* Tabs and webNavigation: identify supported YouTube pages, manage the active Six7 session, and recover connections when a page or tab changes.
* Storage: retain local identity settings, preferences, block lists and temporary session state.
* Downloads: initiate, monitor and cancel received Six7 file downloads and reveal completed files in the operating system's file manager.
* Offscreen: assemble received files in extension-owned local storage and keep temporary file URLs available until Chrome finishes saving them.

Six7 uses these permissions for its communication features, not to collect unrelated browser activity. It does not access the user's general file system to read unrelated files.

## Storage and retention

Six7 uses Chrome extension storage and browser-local storage for identity preferences, settings, block lists and the state needed to operate.

Persistent preferences may remain until the relevant local data is cleared. Private conversation and relationship data used for refresh recovery is temporary and scoped to the browser tab's session. Browser session retention or recovery behavior may vary. Received files use the temporary extension-local storage described above while they are being assembled and saved. Chrome's own download history is managed by the browser.

Six7 does not maintain a server-side database of private messages, shared files or private chat history. Temporary discovery and signaling information is used to provide presence, rendezvous and connection setup. Public lobby events, Watch Guide listings and encrypted watch invitation events may be retained by independent Nostr relays as described above.

## Transmission

Peer discovery, presence, rendezvous and signaling use Six7 network services currently hosted through Cloudflare to help users discover and connect to one another. These services are not used to store private message or file contents.

Private messages and file transfers use browser-provided encrypted WebRTC connections. Establishing these connections can expose network and connection information to connected peers and supporting network services.

Public lobby events, public Watch Guide listings and encrypted watch invitations use secure WebSocket connections to independent Nostr relays. Public lobby messages are not encrypted against relay operators or other lobby readers.

## Sharing

Six7 does not sell user data, share it with advertisers, data brokers, analytics providers or marketing companies, or use third-party analytics.

Data is shared only as needed for the features described in this policy:

* Limited presence, rendezvous and signaling information with Cloudflare-hosted Six7 network services.
* Private messages and accepted files with the selected connected peer.
* Public lobby events, presence information, explicitly shared Watch Guide listings and encrypted watch invitation events with independent Nostr relays when the user participates in the optional lobby.
* Watch invitation contents with the intended recipient.

Six7 may disclose data if required by law or if necessary to protect against abuse, fraud, security issues or misuse of the extension.

## User control and deletion

Users can disable private P2P participation, leave the public lobby, stop sharing a Watch Guide listing, disable incoming watch invitations and automatic translation, close the supported YouTube page, disable Six7 or uninstall Six7 to stop the respective activities.

Users can reset their Six7 identity and clear relevant Chrome extension storage or YouTube site data to remove locally retained Six7 information. Closing the tab normally ends its temporary session. Resetting or uninstalling Six7 does not necessarily remove browser-restored session data, independently saved files, browser download history or copies held by other participants or third-party relays. Users can manage saved downloads and Chrome download history using the browser and their operating system.

Because Six7 does not maintain a server-side private chat or file archive, there is no such Six7 archive to delete. Six7 cannot delete public messages or invitation events retained by independent Nostr relays, or messages and files retained by other users.

## Limited Use

Six7's use of user data is limited to providing and improving the extension's stated communication functionality: private messaging, temporary room presence, peer discovery, connection setup, peer-to-peer file sharing, the optional public Global Lobby and Watch Guide, watch invitations, optional on-device translation, interface localization, notifications and creator-provided SuperTip link access.

Six7 does not use user data for purposes unrelated to its stated single purpose.

## Contact

For privacy questions about Six7, contact:

[TheAstrocreeper@protonmail.com](mailto:TheAstrocreeper@protonmail.com)
