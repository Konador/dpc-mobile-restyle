# Agent instructions

## Project and workflow
Unofficial mobile-first DPChallenge userscript, primarily tested in Firefox on Android with Tampermonkey. Keep one standalone `dpc-mobile.user.js`; increment its version for script changes. Use British English in UI copy. Never commit credentials, personal account data or photographs. After script updates, provide a copyable raw GitHub URL pinned to the actual commit SHA (not a query-string cache buster). Keep README aligned with implemented features.

## Design system
- Premium editorial photography magazine, not a dashboard.
- Aperture logo, Georgia wordmark, Bodoni Moda editorial titles with selective italics.
- Dark background #111115, light #f5f6f8; accents #8da5df and #526eaf. Persist theme in dpc-theme.
- Photograph surrounds: #242424 for voting, #151515 for homepage results; retain neutral surrounds in both themes.
- Light titles use optical size 6 and .35px stroke; dark 36 and .175px stroke. Fit titles without overlap or arbitrary shrinking.
- Use restrained blue accents, muted secondary metadata and consistent spacing; avoid excessive white or blue text.

## Homepage (implemented)
Order: Recent results, Voting now, Open for entries, Community talk.
- Shared header, theme toggle and navigation menu; welcome message belongs in the menu, not the content feed.
- Section headings: editorial serif, italic final word, thin square-ended accent line and divider.
- Recent results: challenge title, swipeable five-photo feature, thumbnail selection, clickable photograph, photographer credit with aperture ribbon for top three, and subtle View full results footer. Keep a stable gallery height based on the tallest photo, capped at square and 60% viewport height. No thumbnail ribbons. Preload full images; cache URL/ratio metadata for up to 30 days, maximum 200 records.
- Voting cards: show all challenges, blue titles, left-aligned descriptions, aligned editing rules and deadlines, muted vote counts, native continue/review links. Use a photograph behind a strong readable gradient; choose randomly from the top ten rated images available on the fetched page, or random available image if none rated. This is not yet a challenge-wide paginated ranking.
- Open entries: show all in a two-column grid, whole cards clickable, no redundant action button. Preserve descriptions, editing rules, deadlines and singular/plural entry counts; use “No description provided.” for missing descriptions.
- Community talk: native forum links and metadata; preserve navigation and native destinations. Further polish may be needed.
- Parse actual native DOM and URLs; never hardcode screenshot content. Preserve native fallback when parsing fails.

## Voting and commenting
- Challenge name top left, entry counter top right, photograph title below; no editing category.
- Preserve swipe carousel, adjacent preloading, pinch zoom, voting/comment tabs, favourites, reporting and native submission semantics.
- Keyboard-aware comment layout: keep the current photograph visible, shrink it without cropping, temporarily hide title, tabs, header, navigation and statistics. Restore normal layout on keyboard dismissal. Do not refit titles just because keyboard height changes.
- Submit comment button in both layouts, disabled until edited and while busy; uses native navigation-based save, advances to next photo (previous if no next). Swipe/Next still saves. Do not claim standalone in-place saving.
- Never automatically retry an uncertain submission. Handle final-entry redirects and verify saves where possible.

## Contact sheet and loading
- Group ratings, no redundant badges, client-side filters, incremental rendering and lazy images. Preserve return scroll/filter state and pagination.
- Suppress original-site flashes at document-start; retain timeout fail-safe and View original website escape route. Handle missing document root. Do not reintroduce favicon injection: Firefox shortcut experiment failed and coincided with a loading flash.
- Firefox home-screen icon is browser/launcher-controlled; custom shortcut icon is an optional external workaround, not a script feature.

## Current implementation baseline (5 December 2026, v6.30)
The following supplements the earlier design notes. Where they conflict, these newer decisions take precedence. Treat commit history and current code as the source of truth, not old screenshots.

### Homepage and scores
- Current submissions sit above the sticky, equal-width homepage tabs. Explicit Home navigation defaults to Results; Back restores the relevant previous tab.
- Support multiple submissions with consistent, edge-to-edge square thumbnail crops regardless of source aspect ratio. Score is prominent at top right, four decimal places, weight 730 in both themes; no AVG label. Editorial title fits available space and wraps before the score; title, challenge and compact secondary stats form a bottom-aligned group. Keep stats on one auto-fitting line. No timestamp.
- Refresh scores in place without reloading the site; animate changed values only. Robustly parse native submission rows and show missing values rather than inventing numbers.
- Entered challenges always sort first in the entry grid. Avoid a delayed layout change when entry status or background image resolves. Preserve native challenge descriptions and destinations.
- Comment progress excludes own and team entries from eligible totals; do not count them as unrated or uncommented obligations.
- New challenge alerts (v6.30): local indicators for newly opened entry challenges and newly voting challenges, surfaced on the shared menu and relevant navigation options. Keep the unread-message indicator available by the messages icon as well; derive unread state from native DPC information. Preserve local state and avoid claiming server push, global read synchronisation or background monitoring. Test initial visit, subsequent discovery, acknowledgement and navigation across pages.

### Gallery and navigation
- Homepage featured results remain a five-photo carousel, but entering an individual photo from it opens the full ranked challenge gallery, not a five-item collection. Show the actual challenge total, not a 10+ placeholder.
- Gallery context must reflect the route of entry: challenge results, photographer overview, selected, portfolio, recent, etc. Preserve explicit context tokens/manifests before page dispatch, including through pagination. Do not silently fall back to challenge context when a valid photographer collection exists.
- Prefetch neighbouring pages and images, load full-resolution images, preserve thumbnail-to-decoded-image crossfade, and allow swiping across page boundaries. Context indicator is stable from first paint, compact, includes challenge/photographer name when available, and must not shift content as it loads.
- Incoming swipe previews and settled photographs share identical top padding and vertical geometry; no jump when the swipe completes. Keep pinch zoom, fullscreen and native image links working.
- Read-only browsing uses staged navigation: retain outgoing content while incoming content is prepared, reveal atomically and preserve history/scroll. Only explicitly accepted staging frames run the restyle; native voting/action frames must not recursively instantiate it. Never route writes through generic read-only staging; keep native forms, validation, redirects and safe fallback.
- Give links immediate restrained tap/loading feedback; do not underline whole cards. Suppress native flashes without reintroducing a splash screen or hiding the site indefinitely.

### Results, entry preview and forms
- Restyle challenge results and live entry previews with shared editorial typesetting, compact options, appropriate padding and native critique links. Suppress mobile text inflation.
- Results photo comments open an inline editor using the existing native form (v6.29); avoid dropping users onto an unstyled standalone page. Preserve native form values, validation, submit behaviour and error handling. Keep a native escape route if the editor cannot load.
- Live entry comment routes and native fallback HTML must remain usable. Avoid nested soft-navigation/voting frames. Verify final photograph votes directly before leaving the gallery; distinguish own/team entries from votable unrated entries.
- On voting pages keep the VOTE/COMMENT tabs, own-entry treatment, grid/fullscreen controls and comment/score statistics. For distribution graphs exclude score zero, show counts above bars and animate bars in score order; do not sacrifice accuracy for decoration.

### Forums, profiles and private messages
- Forums: parse the native subject table and exact author/message row pairs rather than outer layout tables; never expose scripts or unrelated page text. Preserve pinned/unread hierarchy, breadcrumbs, native forum links, avatars, quotes, pagination and unread anchors.
- Incrementally load forum posts, support jump to unread and earlier pages, distinguish loaded count from actual end of thread, and provide Reply at the bottom. Keep native composer controls and validation. Ensure quote contrast in dark mode and prevent mobile text inflation.
- Profiles: expandable About section above photo tabs, including bio, cameras, lenses and correctly grouped stats. Use simple nested headings and inset content from blue accent strips. Keep gallery context and eager thumbnail loading. Enlarged animated membership icons precede real names where appropriate.
- Messaging: restyle inbox, threads, compose/reply and native response/redirect pages (including after sending a new message). Use clean text buttons instead of legacy toolbar icons, compact forum-like typography, clear participant controls and native unread folder markers. Preserve send/reply/delete semantics and never retry an uncertain send automatically.

### Typography and animated identity
- Sitewide: light/white backgrounds require slightly heavier serif typography than dark mode. Apply consistently to headings, titles and small serif labels, preserving existing dark weights. Maintain equal-width tabs, white/neutral challenge headings with blue left accent strips where appropriate, and consistent inset padding. Avoid mobile browser text inflation; do not globally increase body text.
- Membership icons reinterpret the original 2002 artwork: grey normal, blue paid, gold administrator, with bespoke Site Council variants. Identify roles from native labels as well as filenames. Neutral icons are featureless pawn silhouettes; no mouths. Keep clean rounded contours, relaxed shoulders and current outline thickness.
- Lottie character rigs use subtle asynchronous/randomised breathing, blinking, nods and faux-3D head turns; avoid rigid or excessive looping. Secondary motion (including pigtails and hats) follows the head naturally. Keep administrator sunglasses lower and isolate SVG clipping to avoid dark rectangular artifacts.
- Preserve bespoke council costumes, hats, hair and glasses. GeneralE has a broad rounded bicorne and raised scarlet collar. Konador's signature replaces the original user_id/2780.gif with the bespoke animated character: sunglasses, layered lifted messy brown curls with perspective/occlusion, short full-jaw beard, flame print extending to the shirt hem and edges. Keep standalone Lottie JSON and embedded rig in sync. Do not overwrite unrelated signature images.

### Security, compatibility and release practice
- README now explicitly covers community concerns: unofficial project, no independent security audit, optional installation, primary tested environment Firefox Android/Tampermonkey, other platforms unverified, small screens not necessarily suitable for judging photographs.
- Keep same-origin authenticated DPC requests limited to feature needs; no project backend, analytics, credential collection or external transfer of private DPC content. Browser storage is local; avoid unnecessary persistence of private content. Preserve @grant none and narrow @match scope. Existing external dependencies are GitHub distribution, pinned Lottie Light 5.12.2 via cdnjs and Google Fonts; disclose any new external dependency and its implications.
- Main raw URL is the public installation/update link; commit-pinned raw URLs are for testing specific revisions. Pinned installs can still auto-update according to metadata and manager settings. Provide a complete replacement script or copyable pinned raw URL for actual script changes, plus commit link. Documentation-only commits do not bump script version.
- Prefer inspecting real native DOM or supplied HTML, and regression-test shared helpers across all routes rather than creating narrowly targeted fixes. Do not claim live/device testing unless actually performed.

## Regression checks
Test authenticated homepage parsing, results carousel and image links, vote/entry metadata, first-load flash and native fallback, short/long titles, final vote, comment submit/swipe and uncertain saves, keyboard open/close on Firefox Android, narrow widths, filters, pagination, theme persistence and return state. Older flash and comment-submission fixes, and newer staged navigation, gallery pagination, inline editors, messaging redirects and alert acknowledgement, require authenticated live/device verification. Also check multiple submissions, score refresh, entered ordering, own/team exclusions, true gallery totals, swipe alignment, dark quotes, bottom forum reply, profile About, icon clipping and both themes. Verify native write actions once only, including failure and fallback paths. Test narrow Android widths and browser Back; do not present code inspection as device verification.
