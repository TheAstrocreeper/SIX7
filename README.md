<img width="1983" height="793" alt="astro" src="https://github.com/user-attachments/assets/b92ea62c-8230-4c5b-9ddc-daae8bab5126" />




# SIX7

**Private peer-to-peer DMs for YouTube rooms.**

SIX7 is a Chrome extension that adds temporary private messaging and peer-to-peer file sharing between SIX7 users on the same YouTube watch page.

It is built for quick, in-the-moment conversations during a live chat or replay session without needing to post contact info publicly.

<img width="1586" height="992" alt="v2" src="https://github.com/user-attachments/assets/bae49672-86bb-4781-aaa9-51426109a639" />

## What SIX7 does

* Adds a private DM panel to supported YouTube watch pages
* Lets SIX7 users in the same room discover each other
* Supports direct peer-to-peer chat when connected
* Supports simple peer-to-peer file sharing
* Uses your visible YouTube identity only for in-room display
* Does not store chat messages or files on a SIX7 server

## Privacy-first by design

SIX7 is designed around temporary room presence and direct peer-to-peer communication.

Messages and shared files are sent directly between connected users when possible. SIX7 does not operate a message-storage server and does not store private chats or files.

Cloudflare infrastructure may be used for limited presence, rendezvous, and signaling so users can find and connect to each other. It is not used to store chat messages or files.

Read the full policy here:

[Privacy Policy](./PRIVACY.md)

## Install

SIX7 is available on the Chrome Web Store:

[Install SIX7](https://chromewebstore.google.com/detail/dfeipmbhcoooojdgneapdmccillapgmd?utm_source=item-share-cb)

## Basic usage

1. Install the extension.
2. Open a supported YouTube watch page.
3. Set your SIX7 handle / accept the privacy notice if prompted.
4. Open the SIX7 panel from the masthead button.
5. Connect with another SIX7 user in the same room.
6. Chat privately without posting contact info publicly.

## Current status

### Current Chrome Web Store version: v2.0.6

Six7 now includes a rebuilt peer-to-peer connection system, a redesigned interface, direct file sharing, typing indicators, stronger block and unblock handling, customizable accent colors, cleaner teardown, and more reliable recovery across refreshes, tab closes, browser closes, room changes, and YouTube layout changes.

Recent work has focused on making the connection lifecycle deterministic: preserving healthy chats through refresh, removing peers cleanly when they leave, rebuilding SYS connections without stale state, and preventing false disconnects when YouTube moves live chat between side-panel and under-video layouts.

Current development is focused on long-session reliability, reducing remaining transport churn, refining room and chat presentation, and closing edge cases exposed by real-world multi-peer testing.
## Notes

SIX7 is an independent project and is not affiliated with YouTube, Google, or Chrome.

YouTube page behavior can change over time, so some features may need updates as the site changes.

## Support

For issues, feedback, or bug reports, use the repository Issues tab or contact:

[theastrocreeper@protonmail.com](mailto:theastrocreeper@protonmail.com)


> **Note:** The underlying transport and architectural patterns from this project have been completely refactored, decoupled, and evolved into a transport-agnostic, secure peer-to-peer framework. Check out [Phantom-SDK](https://github.com/TheAstrocreeper/Phantom-SDK).


[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/theastrocreeper)
