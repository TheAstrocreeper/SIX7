<img width="1983" height="793" alt="astro" src="https://github.com/user-attachments/assets/b92ea62c-8230-4c5b-9ddc-daae8bab5126" />

# SIX7

**Public discovery. Private conversations.**

SIX7 is a free, independently developed Chrome extension that brings private peer-to-peer messaging, file sharing and an optional Global Lobby to supported YouTube watch pages.

Watch a stream or replay, discover other SIX7 users on the same video, and communicate without posting personal contact information in public chat. No separate SIX7 account is required.

[Install SIX7 on the Chrome Web Store](https://chromewebstore.google.com/detail/dfeipmbhcoooojdgneapdmccillapgmd)

<img width="1586" height="992" alt="v2" src="https://github.com/user-attachments/assets/bae49672-86bb-4781-aaa9-51426109a639" />

## What SIX7 does

### Private peer-to-peer communication

- Discover other SIX7 users on the same video and request a private conversation.
- Exchange encrypted WebRTC messages and accepted files directly between connected peers.
- Keep temporary local chat history across refreshes of the same video, without a server-side private chat archive.
- Favorite or block peers, and enable or disable notification sounds for new private messages, DM invitations and favorite peer arrivals.

### Choose when to participate

Private P2P participation is off by default. Use the eye icon in the SIX7 masthead to enable or disable it. With P2P off, you can view available peers through read-only discovery without appearing in their private peer lists. DMs, DM invitations and file transfers are disabled.

The optional public Global Lobby remains available. P2P off is not an anonymity guarantee: public lobby participation and public messages are separate.

### Global Lobby and Watch Guide

- Opt into a public Nostr-powered lobby with an approximate online count, independent of individual video rooms.
- Discover videos shared by other SIX7 users, preview them and optionally share your current video.
- Send and receive watch invitations subject to user preferences and availability. Invitations share a video link, not a private chat request.
- Where available, see a video's live status and reported concurrent viewer count.
- Open creator-provided SuperTip links detected in video descriptions or pinned chat messages in a compact browser window.

### Speak your own language

Incoming private messages can be translated manually or automatically using Chrome's built-in, on-device language detection and translation features on supported browsers.

- Original messages remain visible and translations stay local.
- Chrome may prepare or download a language pack on first use.
- Automatic translation is optional.
- The interface supports English, Spanish (Español), German (Deutsch), Russian (Русский), and Japanese (日本語). SIX7 uses a supported Chrome interface language by default; a manual override is available in Settings.
- Interface localization and chat translation are independent. Request another interface language from Settings.

## Privacy-first by design

Private messages and accepted file transfers use encrypted WebRTC peer connections. SIX7 does not operate a private message or file storage server. Private history is temporarily retained in the local tab session for refresh continuity, and received files are assembled locally before Chrome saves them.

Cloudflare assists private peer discovery, presence, rendezvous and signaling. Read-only discovery while P2P is off requests the current video's roster without joining it.

The optional Global Lobby uses independent Nostr relays. Public chat and public Watch Guide listings may be retained by those relays; watch invitations are encrypted for their intended recipients, but delivery metadata may be retained. Do not post confidential information in the public lobby.

Local chat translation uses Chrome's built-in APIs, not a SIX7 translation server. Language packs are managed by Chrome.

SuperTip is an independent third-party service. SIX7 provides access to creator-supplied links; it does not process payments or handle payment or login information.

[Read the Privacy Policy](./PRIVACY.md)

## Getting started

1. Install SIX7 and open a supported YouTube watch page.
2. Confirm your detected YouTube identity and accept the privacy notice if prompted.
3. Open SIX7 from the masthead.
4. Enable P2P to discover, request DMs and share files with other peers on the same video.
5. Enter the optional Global Lobby to discover shared videos and join public conversations.
6. Customize notifications, interface language, and local DM translation in Settings.

## Release notes — v2.1.13

December 31, 2026. Store availability is subject to Chrome Web Store review.

- Private participation toggle with persistent opt-in and read-only peer discovery.
- Notification sounds for private messages, DM invitations and favorite peer arrivals.
- Local manual and automatic incoming DM translation.
- Five interface languages, with browser-language detection and a persistent override.
- Watch Guide and compact SuperTip access.
- Masthead, connection-state, and localized layout refinements.

## Notes

SIX7 is an independent project and is not affiliated with YouTube, Google, Chrome, Nostr relay operators or SuperTip. Features may be affected by changes to YouTube or browser capabilities.

## Support

SIX7 is free to use. Optional contributions help cover infrastructure, maintenance and development.

For issues, feedback, language requests or bug reports, use the repository Issues tab or contact:

[theastrocreeper@protonmail.com](mailto:theastrocreeper@protonmail.com)

> **Note:** The underlying transport and architectural patterns from this project have been refactored, decoupled, and evolved into a transport-agnostic peer-to-peer framework. Check out [Phantom-SDK](https://github.com/TheAstrocreeper/Phantom-SDK).

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/theastrocreeper)
