# DPChallenge Mobile Restyle

A free, unofficial, mobile-first restyle of [DPChallenge](https://www.dpchallenge.com/), created by Konador as a personal project and shared with the DPC community. It aims to make browsing photographs, checking scores and participating in the community more enjoyable on a phone.

**This is not a separate website, a replacement for DPChallenge or a service that hosts your photographs.** It is a userscript (a small browser-based customisation in principle, although this project has grown into a substantial script) that changes how the existing website looks and behaves in your own browser.

[Install the userscript](https://raw.githubusercontent.com/Konador/dpc-mobile-restyle/main/dpc-mobile.user.js) · [Read the source code](dpc-mobile.user.js) · [View change history](https://github.com/Konador/dpc-mobile-restyle/commits/main/) · [Community discussion](https://www.dpchallenge.com/forum.php?action=read&FORUM_THREAD_ID=1470153)

## What it does

- Puts current submission scores prominently on the homepage, with support for multiple entries and in-place score refreshes.
- Presents challenge results, open challenges and voting information in a mobile-friendly editorial layout.
- Adds swipe navigation through challenge results and photographer galleries, full-screen viewing and pinch-to-zoom.
- Restyles voting, commenting, challenge entry and preview pages, results, profiles, forums, private messaging and the sign-in page.
- Adds 1–10 voting controls to the vote overview and a labelled return button on individual photographs.
- Opens an inline comment editor on results photographs, using DPChallenge's existing form to post.
- Provides responsive contact sheets, image preloading, light and dark themes and an option to view the original website.

Voting, comments, messages, submissions and sign-in use DPChallenge's existing functionality and your existing account. The script changes more than CSS: it also uses JavaScript to rearrange pages, fetch relevant DPC content and improve navigation. It does not change the competition rules or how DPChallenge calculates scores.

Mobile viewing is a convenience, not a recommendation to judge photographs on a small screen. Fine detail, colour and composition may be easier to assess on a larger, suitably calibrated display. You can use the restyle simply to check scores or browse, and continue voting on your computer.

## Installation

### Android (tested platform)

1. Install [Firefox](https://play.google.com/store/apps/details?id=org.mozilla.firefox) from Google Play.
2. In Firefox, open the three-dot menu and select Extensions.
3. Install [Tampermonkey](https://addons.mozilla.org/en-US/firefox/addon/tampermonkey/).
4. Open the [userscript installation link](https://raw.githubusercontent.com/Konador/dpc-mobile-restyle/main/dpc-mobile.user.js) in Firefox.
5. Review the script and installation information, then select Install if you are comfortable proceeding.
6. Visit [DPChallenge](https://www.dpchallenge.com/) and sign in as usual.

You can optionally add DPChallenge to your home screen through Firefox for a more app-like experience. The shortcut may retain DPC's original icon.

### iPhone, iPad and desktop

Firefox on Android is the primary development and testing environment. Other browsers and userscript managers may work, but compatibility has not been established here. iOS userscript extensions exist, including Tampermonkey, but this project has not been tested on iPhone or iPad. Some extensions may be paid; please do not purchase one solely on the assumption that this script will work.

## Security, privacy and permissions

It is sensible to ask questions before installing a browser extension or running somebody else's code. Installing this project is entirely optional.

### What is Tampermonkey?

[Tampermonkey](https://www.tampermonkey.net/) is a third-party browser extension that manages userscripts. It is not developed or controlled by this project. A userscript is JavaScript that a browser runs on specified web pages to customise their appearance or behaviour.

Tampermonkey itself may request broad browser permissions because it supports many different scripts and websites. Those permissions should not be confused with the scope of this particular script. Review the extension's own permissions and [privacy policy](https://www.tampermonkey.net/privacy.php) separately, and install extensions only from sources you trust.

### What can this particular script access?

| Setting | Meaning |
| --- | --- |
| `@match` | Restricts normal script execution to specified DPChallenge pages, including its homepage, galleries, challenges, forums, profiles, messaging and sign-in. It is not configured to run across unrelated websites. |
| `@grant none` | Requests no additional privileged Tampermonkey APIs. Ordinary JavaScript can still access and modify the page and make browser-permitted requests. |
| `@require` | Loads the Lottie animation library, pinned to version 5.12.2, from cdnjs. |
| `@updateURL` / `@downloadURL` | Points to this public GitHub repository for script updates. |

These settings limit scope but are not a guarantee of security. Code running on an authenticated page can potentially access information displayed there and perform actions using that session. Only install code you trust.

### What happens to my data?

- You remain on DPChallenge, using its normal login and existing account. There is no separate account or login for this project.
- The script uses authenticated requests to DPChallenge for features such as score refreshes, photograph loading, navigation and unread-message indicators. It can read information already available to your signed-in browser.
- Browser local storage and session storage hold preferences, navigation state, cached photograph URLs and gallery information, and request-management state. These are stored locally, not in a separate project database.
- The project is not designed to collect passwords, export session cookies, track users, or upload their photographs, votes, scores or messages to an author-operated server. There is no separate analytics service or project backend.
- Your actions on DPChallenge remain subject to DPC's own privacy policy and terms.

### External resources

For transparency, the script is not entirely free of third-party network requests:

| Provider | Purpose |
| --- | --- |
| GitHub / raw.githubusercontent.com | Installation and updates of the public userscript. |
| cdnjs.cloudflare.com | Lottie Light 5.12.2, used for animated icons. |
| Google Fonts | Bodoni Moda typography, loaded via Google Fonts CSS and font assets. |

These services may receive ordinary request metadata, such as your IP address and browser information, according to browser behaviour and their own policies. The animation library is executable third-party code; pinning a version reduces unexpected changes but does not eliminate dependency risk. Normal DPChallenge pages may also load resources of their own.

### Automatic updates and control

The main installation link follows the latest code on GitHub. If automatic script updates are enabled, future changes can be installed without manually reviewing each version. This requires ongoing trust in the author, repository and distribution chain.

If you prefer more control, disable automatic updates for this script in Tampermonkey, review the [commit history](https://github.com/Konador/dpc-mobile-restyle/commits/main/) before updating, or install a specific revision using a commit-pinned raw file link. Check update settings even for a pinned installation, since the script metadata points to the main branch.

You can inspect the entire [source code](dpc-mobile.user.js) before installation. The project has not undergone an independent formal security audit, and no guarantee of absolute security is made.

### How to return to the original website

Open Tampermonkey in your browser and disable or delete the DPChallenge Mobile script, then reload DPChallenge. You can also use the script's original-site option for temporary access. Uninstalling Tampermonkey is an option if you do not use it for anything else.

Disabling the script does not delete your DPC account, photographs or activity, nor does it undo actions already submitted to DPC. Browser-stored preferences and caches may remain until cleared. Be aware that clearing all DPChallenge site data may also sign you out or remove native site preferences.

## Copyright and relationship with DPChallenge

This is an independent community project, not an official DPChallenge application, and no endorsement by the site owner or Site Council is implied.

The restyle displays photographs and other content from the existing website in the user's own browser, using DPChallenge's existing pages and image sources. It does not operate a separate gallery, mirror or photo-hosting service. The GitHub repository distributes the customisation code, not a copy of the DPChallenge photograph archive.

Photographers retain their respective copyrights. This project does not grant permission to download, redistribute or reuse their work beyond what is otherwise permitted. DPChallenge's Terms of Use and site rules continue to apply.

## Current status and feedback

This is an evolving personal project, shared in good faith, rather than a supported commercial product. Some pages or browser configurations may not work correctly, and changes to DPChallenge's original HTML may break features. If a vote, comment, message or submission appears not to work, verify it on the original site before relying on it.

The current version is recorded in the `@version` field at the top of the [userscript](dpc-mobile.user.js), rather than duplicated here.

Feedback is welcome in the [DPC discussion thread](https://www.dpchallenge.com/forum.php?action=read&FORUM_THREAD_ID=1470153) or through [GitHub Issues](https://github.com/Konador/dpc-mobile-restyle/issues). Include your browser, device and a description or screenshot of the problem, but please redact private messages, account details and unpublished competition entries.

## Development

See [AGENTS.md](AGENTS.md) for design decisions, implementation constraints and regression checks. The project uses a single standalone userscript with the external resources described above.
