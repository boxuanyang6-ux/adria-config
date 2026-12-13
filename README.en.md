# Adria

[简体中文](README.md) · **English**

> Light as nothing, unmistakably its own.

Adria is a native Android browser developed by **Adrian** and published by **Adrian Studio**. Its name comes from Adrian and the Adriatic Sea.

Built around Material You design and Monet wallpaper-based dynamic color, Adria brings everyday browsing into a clean and restrained interface: a bottom toolbar with a card-grid tab overview, ad blocking, private browsing, reader mode, a built-in downloader, an offline dictionary, user scripts, and customizable icons and names.

## Download

The latest release is recommended:

- [Download the latest version of Adria](https://github.com/boxuanyang6-ux/adria-config/releases/latest)
- [View all previous releases](https://github.com/boxuanyang6-ux/adria-config/releases)

| Version | Highlights |
| --- | --- |
| [1.82.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.82.0) | Settings search polish: a summary line under the search box states total settings and groups, then matching settings and groups while searching, announced by screen readers, with a Clear button that appears only while searching and restores all settings with focus returned; typing no longer hides the search box itself; multiple keywords must each match with group name and row text combined, and download speed, save location and notification permission find their settings; the empty state points to clearing the search, and rows returning after a clear fade in briefly |
| [1.81.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.81.0) | Customize menu polish: tapping to show or hide flips the tile in place instead of rebuilding the whole grid and losing focus, with a short state transition; each tile announces its position and shown or hidden state, and hiding everything states that the main menu will show only Toolbox and Settings; Reset announces the current shown and hidden counts and is truly disabled and dimmed when already at the defaults, with counts in the confirmation; the first tiles stagger in on open, and dropping after a drag does not replay the entrance and returns focus to the drop target |
| [1.80.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.80.0) | Customize home page polish: a current home summary states the mode, background, how many elements are shown, the shortcut count and the custom URL status at once, the elements group says built-in elements are hidden while a custom home URL is set, shortcut rows announce their position, deleting a shortcut can be undone from the notice, an empty shortcut list explains itself, custom text shows Not set when empty, Add and Restore rows state the current count, and the mode and background rows announce tap to change |
| [1.79.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.79.0) | Icon and name polish: a current identity summary states the display name, preset icon and custom image status at once, the selected icon row regains its tinted background, icon rows announce their position and tap to switch with feedback on the current icon, the custom image preview opens the picker, creating a home-screen shortcut is truly disabled and dimmed until an image is chosen, and a chosen image can be removed |
| [1.78.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.78.0) | Ad rules polish: the custom rules heading is a focusable spoken heading, the list states its total with hide-element and block-domain counts and matches while searching, the built-in rule count is grouped, search no longer replays the entrance and Show more animates only new rows at 48dp or more touch height, tapping a rule copies it and long-press opens copy and delete with undo from the notice, and updating rules online shows its progress state and cannot be triggered twice |
| [1.77.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.77.0) | Import preview polish: the summary lists only categories with data with grouped numbers, settings on its own line and a clear note when nothing can be imported; each switch row is focusable and spoken once with name, note and on/off state with no repeated child text, the Tabs heading is a spoken heading and the three tab choices announce their selected state at 56dp or more touch height; Import announces the selected categories and counts and is truly disabled and dimmed when everything is off or tabs are set to do not import, Cancel and Import stack on small screens and large fonts, the options height follows screen height, and initial focus lands on the usable primary action |
| [1.76.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.76.0) | Scripts polish: the custom scripts heading is a focusable spoken heading, the list states its total and how many are on with matches while searching, each row subtitle carries the code character and line count, search no longer replays the entrance and Show more animates only new rows, Add and Import stack on small screens and large fonts, and the editor fields have spoken labels with a live code size, Save announcing the size and empty fields taking focus |
| [1.75.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.75.0) | Resources and log polish: section headings are focusable spoken headings, resources state their count and search matches while the log states its total and shown count, empty resources use the shared empty state, search no longer replays the entrance and Show more animates only new rows, resource kinds read as video/audio/image with long-press opening the row menu, and copy/clear are truly disabled on an empty log, announce the count, and stack on small screens and large fonts |
| [1.74.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.74.0) | Page source polish: page title, host, character count and line count sit above the source with grouped numbers spoken once when focused, no source yet explains itself instead of a blank card with a tappable copy, truncated large pages state that only the first 300,000 characters are shown and copied with a focusable note, copy announces the character count, body line spacing roomier with staggered entrance |
| [1.73.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.73.0) | Offline pages polish: count and total size lead the list with match counts while searching, row subtitles become host and size (large pages read in MB, long addresses no longer squeeze out size and date), deleting can be undone from the notice with the file removed only after the undo window, search no longer replays the list entrance and Show more animates only new rows, long-press opens open/copy URL/delete, missing rows are dimmed and labelled, and delete announces the entry name |
| [1.72.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.72.0) | QR panel polish: the page QR code grows with screen width and shrinks with landscape height, code, host, full address and incognito warning are focusable for screen readers, over-long addresses state their byte count and limit, image decoding shows progress, and decoded content is labelled link or text with its length and a matching open action |
| [1.71.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.71.0) | Article tools polish: read-aloud gains sentence progress and a current-sentence card, paused state, replay, stacked controls on small screens, trimmed speed labels and error skip, while AI summary gains an empty state, a two-line heading title, and positioned key sentences with staggered entrance |
| [1.70.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.70.0) | Recommended and About polish: recommended tiles announce their source and long lists no longer wait to appear, the developer card is spoken once with no repeated tile or brand-icon children, the version pill states the current version, intro and studio pills are focusable, and small screens get tighter card padding so the studio name never squeezes the developer name |
| [1.69.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.69.0) | Site panel polish: site switches stay in sync when tapped repeatedly, section headings are spoken headings and each row is announced once with no repeated child text, secure connections show the certificate expiry date and insecure ones explain the unencrypted risk, no cookies no longer shows red while existing cookies state the count and tap-to-clear, distinct location and camera/microphone icons |
| [1.68.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.68.0) | Toolbox polish: ad blocking and images toggle in place without closing the sheet, state flips on the spot for repeated taps, columns follow the sheet width on landscape and large screens so tiles stay roomy, current-page card and section headings spoken once with no repeated child text, custom ad rules row gains a navigation chevron |
| [1.67.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.67.0) | Update dialog and cloud social polish: dialog states current to new version, package size, download host and important-update note, buttons stack full-width on small screens and long labels, download gains a progress bar (indeterminate while size is unknown instead of a false 0%, spoken percentage, full bar while verifying), social heading focusable as a spoken heading, glyph placeholder kept when a remote icon fails, remote icons fade in |
| [1.66.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.66.0) | Home banner and announcement polish: banner capped and centred on landscape and large screens, aligned with header and news edges, long titles and body copy truncate instead of pushing search away, banner image shrinks on small screens, banner and announcement cards focusable with one spoken title, body and link, dismiss buttons focusable, banner entrance matches the home order |
| [1.65.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.65.0) | Settings sub-page row polish: switches and values spoken as one row with state and no repeated child text, values narrow on small screens instead of squeezing labels, background swatches wrap, wallpaper and menu grids follow width with a check on selection, shortcut, icon and script rows focusable with truncated long copy, rule information rows no longer pretend to be tappable |
| [1.64.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.64.0) | Home recent and recommended polish: shortcuts, recommendations and recent sections capped and centred on landscape and large screens, aligned with header and news edges, section titles focusable spoken headings, recommendation tiles share one minimum height and announce name and host, recent rows focusable with merged title, address and time plus long-press haptics |
| [1.63.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.63.0) | Search suggestion panel polish: each suggestion gains a source icon with source and host on one line so titles are no longer squeezed by a chip, network suggestions name the search engine instead of showing the whole search URL, Fill is sized to its label and announces the word, short landscape windows keep 2-3 rows so the keyboard stays put, typing keeps focus position and empty results animate out |
| [1.62.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.62.0) | Empty state polish: bookmarks, history, downloads, offline pages, resources, scripts and rules share one title-and-guidance layout, the whole block is focusable and spoken once, long copy truncates cleanly, padding tightens on small and short landscape screens, and no-results is told apart from nothing-here-yet |
| [1.61.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.61.0) | Home clock and greeting polish: greeting, clock and custom text capped and centred on landscape and large screens, long cloud titles and custom text wrap to two lines instead of pushing search away, minimal mode no longer repeats the brand name, the clock refreshes every minute, greeting focusable as the spoken heading |
| [1.60.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.60.0) | Overlay header polish: bookmarks, history, downloads and other pages capped and centred on landscape and large screens, header titles stay on one line as the spoken page heading, in-page search gains a focus stroke and the keyboard search key dismisses the keyboard keeping the query, About back and title focusable |
| [1.59.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.59.0) | Home news card polish: section capped and centred on landscape and large screens, source chip set apart from the time, items focusable with spoken title, summary, source and time, Refresh truly disabled while loading, empty state keeps a retry path |
| [1.58.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.58.0) | Dialog and toast polish: long messages scroll inside the card so buttons stay visible in short landscape windows, long buttons stack on small screens, danger buttons share the pill shape and proper foreground, inputs gain focus stroke and keyboard Next and Done, toasts are capped and centred with readable action colour and no reopen race, bottom sheets gain spoken names |
| [1.57.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.57.0) | Find-in-page bar polish: shares the bottom bar width cap and centring, tabular steady match count, no results in red with Previous and Next truly disabled, keyboard search key jumps to the next match, screen readers announce which match of how many, reopening during close no longer hides it |
| [1.56.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.56.0) | Menu and site panel polish: bottom sheets capped and centred on landscape and large screens, rows share a minimum height with two-line labels, informational rows no longer dismiss the sheet, toggling keeps details like the blocked count, cookie clearing and insecure connections marked red, rows focusable with spoken name, detail and switch state |
| [1.55.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.55.0) | Address capsule and bottom-bar polish: bar capped and centred on landscape and large screens, small-screen buttons share width so Forward never pushes Menu out, true disabled states, tab count spoken with its total, capsule focus stroke deepens as it expands, Cancel measured to its label, no mid-animation taps |
| [1.54.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.54.0) | About page polish: content capped and centred on landscape and large screens, feature and channel tiles use two columns on small screens, version pill gets a 48dp target and pills stack when narrow, tiles are focusable with spoken names, section titles and entrance order unified, intro matches the current layout |
| [1.53.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.53.0) | Tab overview cards: 3-4 columns in landscape and on large screens so cards and thumbnails no longer stretch, phones keep two columns; the current tab carries a Current badge with its outline; site icons sit in round containers, cards are focusable with screen-reader current/incognito/host, site group headers show counts, empty search explains itself, searching and regrouping no longer replay entrance animation |
| [1.52.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.52.0) | Settings grouping and row hierarchy: section titles align with row text and connected corners match the card edge, long labels, descriptions and values wrap to two lines, destructive actions are marked red, rows are focusable with accessibility descriptions, content is capped and centred on landscape and large screens |
| [1.51.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.51.0) | Home shortcut hierarchy: shortcuts and recommendations follow width with 3/4/5/6 columns, section titles share one rhythm with tiles aligned to the title edge, long labels wrap to two lines, host sits a step quieter, tiles are focusable with accessibility descriptions, empty shortcuts point to Settings > Custom home page, entrance order matches the layout |
| [1.50.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.50.0) | Download card polish: progress bar, icon and status text follow status colour so failures stand out, unknown totals show a sliding progress segment instead of looking stuck, cards show their source site, action buttons scroll sideways on small screens instead of clipping with Delete in red, progress animation is interruptible and no longer jumps |
| [1.49.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.49.0) | Toolbox sheet polish: toggle tiles show their on state with a check badge, outline and accessibility state instead of colour alone; current-domain card hierarchy; section titles, tiles and rules row share one left edge; columns follow width (3/4/5/6) and long labels wrap to two lines; rules row gains icon and count; in-app changelog languages fixed |
| [1.48.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.48.0) | Reader typography and component unification: clearer title hierarchy, body line width capped at 680dp so landscape does not stretch full width, extraction distinguishes headings, quotes, lists, code and image captions; font, spacing and theme options use the filter-chip tokens (36dp visual, 48dp touch, 8dp corners, check when selected); switching fades briefly and keeps reading position; extraction failure shows an explanation with a back button |
| [1.47.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.47.0) | List rows and filter chips: bookmark, history and download rows gain a 40dp leading container with a shared 72dp two-line height; filter chips are 36dp visually with a 48dp touch target and 8dp corners, outlined when unselected and checked when selected, with edge fading and the selected chip scrolled into view; folder, sort and history view switch in place keeping search and scroll, with a short list fade-through; empty states share a title and guidance |
| [1.46.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.46.0) | Interface and motion polish with a web address bar: web pages show an address capsule above the bottom bar with the current URL, tap to edit and go; evenly spaced lighter bottom bar, less grey overview and toolbox, unified settings row height; full-pill buttons, dialog and sheet corners aligned to Material 3, switch outline; forward button morph, suggestion exit animation, calmer list stagger; cached home background |
| [1.45.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.45.0) | Import and export integrity: merging preserves bookmark folders, truncated, duplicate-entry and future-version backups are rejected, repeat imports report only what was actually added, history URLs containing ## are not mistaken for rules, type-mismatched settings are not written, restored tabs and merged rules are capped, single-folder export carries no empty settings, failed exports leave no partial file |
| [1.44.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.44.0) | Download and update reliability: segment lengths verified before merging with segments kept for retry, long CJK filenames truncated by bytes, cross-host redirects drop the original site cookie, 408/429 retried; in-app update cancel during verification works, failures clean up, cancelling the installer no longer relaunches it, update package follows https redirects only with size checked |
| [1.43.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.43.0) | Motion consistency: toggling a switch no longer fades the whole page, returning from a Settings sub-page slides back symmetrically, tab-switch fade uses the medium tier, sheet and suggestion timings share motion tokens; Settings search also matches update, overview, grid, tabs and suggestions |
| [1.42.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.42.0) | Home page news: 3–5 clean articles from the public SSPAI and Solidot summary feeds, title plus one-or-two-sentence summary, source and time, tap to open the article itself; fresh on opening home, reused within 30 minutes, manual refresh, labelled cache when offline, incognito never fetches; on by default in standard mode, addable in minimal mode; Bing trending has no compliant public access so public summary feeds are used; retired tab-strip code removed |
| [1.41.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.41.0) | Bottom tab strip removed, Chrome style: one toolbar row, tab count opens a two-column card grid with thumbnails and current-tab highlight, new-tab and search on top; Settings is its own tab; fixed search box expanding past screen width and collapsing late, calmer expansion rising with the keyboard; Toolbox is a small button; update checks can use GitHub Releases directly |
| [1.40.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.40.0) | Search lives only on the new-tab page as a large capsule with keyboard-bound expansion; search suggestions on by default (never in incognito); bottom toolbar with a central Toolbox; minimal home by default; motion rebuilt to Material 3 Motion |
| [1.39.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.39.0) | Buttons share a 48dp touch target, so dialog and batch buttons are easier to tap; resetting site settings, restoring the default name, removing the background image, clearing the home URL and restoring the official config source now ask first; settings search understands greeting, custom text, concurrency, dictionary and version |
| [1.38.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.38.0) | Media resources on the Resources & log page can be searched and load in batches (first 50 rows); the network log shows the latest 50 lines first, copying still copies all, and clearing asks first; Customize menu shows shown/hidden counts and asks before resetting; shortcuts no longer accept duplicate addresses and existing duplicates can be removed in one tap |
| [1.37.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.37.0) | Offline pages and custom scripts can be searched and load in batches (search appears when there are many items, first 50 rows, deleting keeps the query); home element switches follow the order shown on the home page; settings search understands subpage words like clock, shortcuts, backup and rename |
| [1.36.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.36.0) | The tab overview renders in batches (first 50 rows, tap Show more for the rest, with New tab and Clear always visible); custom ad rules can be searched and load in batches, so the end of a long rule list can be found and deleted; the standard home page can add a date clock and custom text; on About, the changelog keeps only the version pill entry and the grid cell now checks for updates |
| [1.35.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.35.0) | Downloads render in batches (first 50, tap Show more for the rest); recommendations on the standard home page gain their own element switch; exported data now includes settings previously left out and importing a wallpaper mode no longer changes it; Settings search understands words like night, font and wallpaper; back buttons grow to a 48dp touch target |
| [1.34.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.34.0) | Long-press the cloud banner on the home page or the announcement on About for a menu (new tab, copy, share, add to home shortcuts, dismiss, or turn cloud announcements off); opening the banner now marks it read; minimal home can add recommendations as an element (off by default); toolbox page tools gain Find in page, Add bookmark, Share and Copy link |
| [1.33.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.33.0) | Long-press recommended shortcuts on the home page or official channels on About for a menu (new tab, copy, share, add to home shortcuts); recommendations can be hidden from there and turned back on in Settings; earlier system downloads can be copied, shared or removed by long-press, keeping the file; history date headers show entry counts |
| [1.32.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.32.0) | Long-pressing home shortcuts and recent entries now opens a menu (new tab, copy, share, edit/remove), matching bookmarks and history; reader mode joins the toolbox display & reading section; Toolbox and Customize menu move from Data to Browsing in Settings |
| [1.31.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.31.0) | Long-press a site group header in the tab overview to close that group or keep only it (with undo); the toolbox is grouped into page tools, site & privacy, and display & reading, and the offline dictionary joins it; bookmark/history batch actions fit in one scrolling row; the downloads summary shares a row with clearing finished records |
| [1.30.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.30.0) | Recently closed tabs can reopen as a group: long-press a site or date header to reopen or delete that group, entries from one site group by date, and all recently closed tabs can reopen at once (clearing asks first); history can open its latest 20 entries without searching (one tab per URL) |
| [1.29.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.29.0) | Clearing finished downloads now also follows the status filter and search text, so only what the list shows is cleared; long-press a date header in history to open or delete that group; bookmarks can open all at once without filtering first (one tab per URL) |
| [1.28.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.28.0) | Long-press a site header in the by-site history view to open all of that site's history or delete it; long-press the Ungrouped chip to open or export ungrouped bookmarks; clearing finished downloads is one entry scoped to the current source and type filters (files kept) |
| [1.27.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.27.0) | With a type filter selected, clear that type's finished download records in one batch (files kept); open all history search results as tabs (one tab per URL); long-press a folder chip to open every bookmark in that folder |
| [1.26.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.26.0) | Copy title from bookmark/history/recently-closed menus, and sharing recently closed includes the title; with a source filter selected, clear that source's finished download records in one batch (files kept); reopen all recently-closed search results from the overview |
| [1.25.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.25.0) | Remove duplicate bookmark URLs (newest kept), with a warning when editing a URL into an existing one; filter downloads by source site; sharing bookmarks/history includes the title |
| [1.24.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.24.0) | Download menu can open the source page; bookmarks can edit their URL (https:// may be omitted); long-press a folder chip to export just that folder |
| [1.23.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.23.0) | Long-press a download card for its menu (copy/share link, download again, copy file name); bookmarks can be renamed from the long-press menu; long-press a recently closed site header to delete that site's entries as a group |
| [1.22.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.22.0) | Long-press a tab or recently closed entry in the overview for its menu; recently closed entries can be deleted one by one; bookmark and history menus gain delete-this-entry; downloads show completed count and total size |
| [1.21.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.21.0) | Downloads can be sorted by recent, largest, or name (remembered); recently closed tabs group by site when there are many; filtered or searched bookmarks can all be opened as tabs (up to 20) |
| [1.20.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.20.0) | Downloads gain a type filter (images/video/audio/docs/apps/archives, combines with status filter) and one-tap clearing of finished records without deleting files; tab overview can group tabs by site (remembered) |
| [1.19.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.19.0) | History gains a by-site view (counts and latest visit, tap to expand, long-press to delete all history for that site); filtered or searched bookmarks and history can be deleted in one batch; long-press a tab to close other tabs from the same site (undoable) |
| [1.18.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.18.0) | Bookmarks sort by recently added, name or oldest first (remembered); move filtered or searched bookmarks to a folder in one batch; long-press history to delete all entries for that site (subdomains untouched) |
| [1.17.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.17.0) | Bookmark folders can be renamed or dissolved (long-press a folder chip; bookmarks are kept); history grouped by Today/Yesterday/Last 7 days/Earlier; Clear data left the toolbox, remains in Settings |
| [1.16.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.16.0) | Bookmark folders: long-press to move, filter by folder, kept through import/export; tapping a download-complete notification opens the file; notification-off state explained with a path to enable |
| [1.15.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.15.0) | QR image scanning handles uneven light, shadows and noise; close duplicate tabs from the tab overview; search suggestions pause automatically when the service fails |
| [1.14.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.14.0) | QR codes can be scanned from images on-device (no network, no camera permission); recently closed tabs list in the tab overview, incognito never recorded; resource sniffer and network log merged into one page |
| [1.13.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.13.0) | Selective clear browsing data by category and time range; site information shows location and camera/microphone status (denied by default); expired download-folder access is flagged; game mode merged into fullscreen |
| [1.12.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.12.0) | Bottom input expands immediately via editing state machine; downloads can save to a chosen folder; optional network search suggestions, off by default, never in incognito; Report site entry removed |
| [1.11.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.11.0) | One continuous tab-close animation; bottom input expands and rises with the keyboard; reader line spacing/theme memory, progress and reading time |
| [1.10.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.10.0) | QR code for the current page, generated on-device and savable as an image; incognito warning and long-address fallback; non-decoding scan entry removed |
| [1.9.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.9.0) | Search within Settings; search bookmarks and history when the lists grow; duplicate Downloads entry removed |
| [1.8.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.8.0) | Search and filter downloads by status; search open tabs in the overview; tap the lock icon for site information and per-site controls |
| [1.7.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.7.0) | Local address-bar suggestions for open tabs, bookmarks and history; automatic page recovery when the renderer is reclaimed; 48dp touch targets |
| [1.6.3](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.6.3) | Refresh icon uses the selected Preview 3 design: arc joins the lower wing, tip points upper-left |
| [1.6.2](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.6.2) | Counterclockwise refresh arrow; fixed arc and arrowhead alignment |
| [1.6.1](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.6.1) | Fixed refresh and orientation-lock arrow alignment |
| [1.6.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.6.0) | Unified Adria branding; customizable icon and name; redesigned About page; cloud configuration and in-app updates |
| [1.5.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.5.0) | Content release with ad-blocking rules, wallpapers, scripts, an offline dictionary, and shortcut icons |
| [1.4.4](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.4.4) | Customizable home page, minimal mode, and address-bar position |
| [1.0.1](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.0.1) | Early release; fixed a launch crash |

Each release includes a SHA-256 checksum file for its APK so downloads can be verified.

## Features

### Design and personalization

- Material You design with Monet wallpaper-based dynamic color and dark mode
- Chinese and English interface, with an option to follow the system language
- Standard and minimal home pages with adjustable backgrounds, shortcuts, and visible elements
- Custom in-app display name
- Four preset launcher icons with monochrome themed-icon layers
- Home-screen shortcuts with any image and a custom name
- An About page with a continuously rotating wave container that morphs when tapped

### Browsing

- Multiple tabs with drag-to-reorder, tab overview, and undo for closed tabs
- Bottom tab bar, with the address bar at either the bottom or the top
- Private mode, desktop mode, reader mode, and full-screen mode
- Bing, Baidu, Google, and DuckDuckGo search engines
- Bookmarks, history, and recent browsing
- Find in page, page text size, forced dark mode, and no-image mode
- Long-press links and images to copy, share, download, and more

### Tools

- Ad blocking with built-in EasyList and EasyList China rules
- Built-in downloader with resumable and multi-threaded segmented downloads
- Import Via history, bookmarks, tabs, and ad-blocking rules
- Export and restore Adria data
- User-script management and built-in scripts
- Offline dictionary
- Save pages, view source, sniff resources, and inspect network logs
- Page translation, local summaries, and text-to-speech
- Cache size display, cache limits, and one-tap cache clearing

### Cloud content and updates

Starting with Adria 1.6.0, the browser can read cloud configuration published from this repository to display:

- Official social links
- Announcements and changelogs
- Home-page title, subtitle, and banner
- Recommended shortcuts and an optional cloud wallpaper
- Download information for new versions

In-app updates verify the APK SHA-256 checksum when provided, package name, version code, and signing certificate. Packages that fail verification are rejected.

The cloud configuration contains only public presentation content and update information. It does not contain browsing history, bookmarks, cookies, or passwords.

## Installation

- Requires Android 8.0 or later
- Package name: `com.bxdigital.browser`
- Download the APK from GitHub Releases and install it directly
- If Android blocks installation from unknown apps, allow your file manager or browser to install apps in system settings
- New versions can be installed over older versions while keeping app data

## About this repository

This repository publishes Adria installation packages, release notes, and cloud configuration.

- `Releases`: Adria APKs and SHA-256 checksum files
- `adria-config.json`: Cloud configuration read by Adria

The cloud configuration is publicly readable, but only the repository owner can modify it.

## Known limitations

- Adria is based on the system WebView, so web compatibility and rendering depend on the device WebView version
- QR code support currently uses manual text entry; camera scanning is not built in yet
- Due to WebView limitations, cookies in private and regular tabs cannot be fully isolated
- On some launchers, the home-screen icon must be added again after switching preset icons

## Developer

**Adrian**  
Adrian Studio

Adrian Studio · AI Friend Owen
