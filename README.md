<img width="1983" height="793" alt="astro" src="https://github.com/user-attachments/assets/b92ea62c-8230-4c5b-9ddc-daae8bab5126" />




# SIX7

**Private peer-to-peer DMs, file sharing, and a global lobby for YouTube.**

SIX7 is a Chrome extension that adds temporary private messaging and peer-to-peer file sharing between SIX7 users on the same YouTube watch page.

It is built for quick, in-the-moment conversations during a live chat or replay session without needing to post contact info publicly. The optional Global Lobby connects SIX7 users beyond individual video rooms and lets them exchange watch invitations.

<img width="1586" height="992" alt="v2" src="https://github.com/user-attachments/assets/bae49672-86bb-4781-aaa9-51426109a639" />

## What SIX7 does

* Adds a private DM panel to supported YouTube watch pages
* Lets SIX7 users in the same room discover each other
* Supports direct peer-to-peer chat when connected
* Supports simple peer-to-peer file sharing
* Uses your confirmed YouTube identity without requiring a separate SIX7 account
* Offers an optional public Global Lobby powered by Nostr, with an approximate online count
* Lets users send and optionally receive watch invitations across video rooms
* Does not store private messages or shared files on a SIX7 server

## Privacy-first by design

SIX7 is designed around temporary room presence and direct peer-to-peer communication.

Private messages and accepted files are exchanged over encrypted WebRTC peer connections. SIX7 does not operate a private message or file storage server. Private chat history is temporarily retained in the local tab session for refresh continuity, and incoming files are temporarily assembled locally before being saved through Chrome.

Cloudflare infrastructure is used for limited presence, rendezvous, and signaling so users can find and connect to each other. It is not used to store private messages or file contents.

The optional Global Lobby is public and uses independent Nostr relays. Public messages and presence events may be retained by those relays. Watch invitations are encrypted for the intended recipient; receiving invitations is optional and disabled by default.

Read the full policy here:

[Privacy Policy](./PRIVACY.md)

## Install

SIX7 is available on the Chrome Web Store:

[Install SIX7](https://chromewebstore.google.com/detail/dfeipmbhcoooojdgneapdmccillapgmd?utm_source=item-share-cb)

## Basic usage

1. Install the extension.
2. Open a supported YouTube watch page.
3. Confirm your detected YouTube identity and accept the privacy notice if prompted.
4. Open the SIX7 panel from the masthead button.
5. Connect with another SIX7 user in the same room.
6. Chat privately or share files without posting contact info publicly.
7. Optionally enter the Global Lobby to meet users outside your current video room and exchange watch invitations.

## Current status

### Current Chrome Web Store version: v2.0.21

Released December 27, 2026.

v2.0.21 highlights:

* An optional Nostr-powered Global Lobby for public conversation beyond individual video rooms, with an approximate online count.
* User-controlled watch invitations, allowing lobby participants to share YouTube videos and choose whether to accept an invitation.
* Native Chrome download handling for received files, including local staging and transfer verification before saving.

Six7 now includes a rebuilt peer-to-peer connection system, a redesigned interface, direct file sharing, typing indicators, stronger block and unblock handling, customizable accent colors, cleaner teardown, and more reliable recovery across refreshes, tab closes, browser closes, room changes, and YouTube layout changes.

Recent work has focused on making the connection lifecycle deterministic: preserving healthy chats through refresh, removing peers cleanly when they leave, rebuilding SYS connections without stale state, and preventing false disconnects when YouTube moves live chat between side-panel and under-video layouts.

## Notes

SIX7 is an independent project and is not affiliated with YouTube, Google, or Chrome.

YouTube page behavior can change over time, so some features may need updates as the site changes.

## Support

For issues, feedback, or bug reports, use the repository Issues tab or contact:

[theastrocreeper@protonmail.com](mailto:theastrocreeper@protonmail.com)


> **Note:** The underlying transport and architectural patterns from this project have been completely refactored, decoupled, and evolved into a transport-agnostic, secure peer-to-peer framework. Check out [Phantom-SDK](https://github.com/TheAstrocreeper/Phantom-SDK).


[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/theastrocreeper)
