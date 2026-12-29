# Changelog

## [1.4.3](https://github.com/opencaves/opencaves-app/compare/v1.4.2...v1.4.3) (2026-11-18)

Steadier public pages.


### Fixes

* **Cave and cave system pages** no longer fail when a database read hangs on the server: they're shown within seconds, drawn in the browser, instead of an error after a minute (a few pages failed that way for three minutes on 11 November).
* **A stylesheet that doesn't load** no longer ends on the "Something went wrong" page: after one reload, the page shows without it.
* **360° photos** show flat, with zoom, in a browser that can't draw them (no WebGL 2), instead of an error.

### For the team

* The landing page's header photo for this release; the dependencies brought up to date, with their known security flaws fixed (`npm audit` clean in the app and both functions codebases; fixed versions held by overrides: workbox-build's `glob`, exceljs's `unzipper`, svgo's `css-select` and `css-what`); notes on what the OpenDives dive log would read from an OpenCaves API (`docs/opendives-data-needs.md`), and the photos' `author` and `licence` fields.

## [1.4.2](https://github.com/opencaves/opencaves-app/compare/v1.4.1...v1.4.2) (2026-10-18)

A steadier first look on phones, and search engines pointed at the pages worth reading.


### Changes

* **The landing page's header photo** shows from the first moment and stays: a cave's photo built into the site (a new one each release), no longer a placeholder replaced a few seconds later. Returning visitors get it at once, offline too.
* **On phones**, the app bar has its phone layout from the start, instead of the computer one for a few seconds.
* **Search engines:** the sitemap lists the caves with a photo, a description or Further reading; a cave with nothing on it yet (no position, text or photo) isn't offered to them until it has something.

### For the team

* `scripts/hero-photo.js` picks the release's header photo (run before each release's build); the maintenance guide says "Audits", the page's title.

## [1.4.1](https://github.com/opencaves/opencaves-app/compare/v1.4.0...v1.4.1) (2026-10-17)

A fix for the app's update message.


### Fixes

* **"A new version is available":** its Refresh button works again on an installed app left open through two updates in a row (it did nothing, the message stayed open). It now closes at once, and the app switches to the latest version.

## [1.4.0](https://github.com/opencaves/opencaves-app/compare/v1.3.1...v1.4.0) (2026-10-17)

Caves and cave systems shared with their own picture, distances measured on the map, one look for every page - the same frame, the same titles, breadcrumbs on the dashboard's pages - and quicker tools for the team: error reports deleted in a few clicks, changes opened with a click on their line.


### Features

* **Share images:** a cave's link shared on WhatsApp, Facebook or elsewhere shows its photo - or, without one, a map of where it is with its name; a cave system's shows the map of its caves. Search engines get them too.
* **Measure on the map:** the ruler button measures distances - click or tap to add points, each stretch's length and magnetic bearing (as a compass reads it) and the total in metres or feet (a switch, for the measurement alone); the next stretch shows beside the cursor, a double-click ends the line; a point near a cave goes right on it, and points can be moved or deleted.
* **Error reports:** each error on its own card, a checkbox for each one with Select all, and Delete selected - the reports of several errors gone at once.
* **Audits:** a click anywhere on a change's line opens it; a Select all checkbox before Undo selected; the time right after the author's name.
* **Breadcrumbs on the dashboard's pages:** Home > Dashboard > the page, always in the same place.
* **Log in:** the way you signed in last on this device - Google, Microsoft or email - is marked "Last used".

### Changes

* **One frame for every page:** the same photo behind a see-through page, the same borders and corners - the landing page, About, your account, the edit pages and the dashboard's pages included.
* **One look for page titles:** larger, with a yellow bar under them. A page with a search keeps its search field in view as you scroll; a page without one, its title.
* **The error page** sits in the page's frame, under the app bar, with its own title.
* **Feedback** is called Feedback everywhere, as its address says.
* **What's new:** its filters on a card, the line saying what it lists under them.
* **A cave system's edit form:** its name edited in place, as its title.
* **The map's edit button** opens on a click only, no longer when the pointer passes over it, and closes when you pick an action, press Escape or click elsewhere; while open, it shows a cross.
* **A cave with an unknown access** no longer asks to confirm it: its Access card says "Access unknown" and offers Update the access, the list of values to propose.
* **No Still accurate on a cave's description:** its access and getting there keep theirs.
* **Unconfirmed coordinates** have their own icon - a crosshair with a question mark, as the map's pin - and a dimmed "(unconfirmed)", on the cave's page too.
* **Cave names:** "Entrada" left out of the names of cenotes that are entrances (the diver icon says so; the old name still finds them), and names that were only a map's labels replaced.
* **Survey maps:** sharper copies of Actun Chen's and Mino Mi's maps, and two maps misnamed after another system renamed (Sistema Ojos, Maravilla); caves that were only placeholders or duplicates removed.
* **The cave layer:** Ox Bel Ha's two surveys (GEO 1999 and J. Coke 2011) line up - the 2011 map bent onto the 1999 one, the better placed: their passages now within about 6 m of each other instead of 16, up to 85 m before.
* **Search engines:** a cave's and a cave system's page titles say what's on them ("Nariz: cenote cave diving, location & map"); each cave and system is described as a place - its area, its system, its coordinates once confirmed, its rating; and the sitemap lists each cave's photos, for image searches.

### Fixes

* **Search engines:** the map's page has a shorter description, and About, the privacy policy and the terms have their own.
* **The map's pane** no longer ends with a dark band under its details.
* **For admins:** the "Source: ..." line under a text is back in small print in the map's pane.

### For the team

* No first-generation function left among the Node 24 ones (a deploy stopped on them before Hosting); a deleted account's cleanup has its own small Node 22 codebase.
* `submit-to-search.js` asks Bing (its daily quota) and the IndexNow engines to crawl the pages; `sync-from-production.js` now really deletes the local-only files. `apply-edits.js` can delete records too, each kept whole in its audit entry. The map layer can warp a map onto another survey (`warp.py`); the map's loading shells show the Measure button.
* New guides: every key, secret and token the app uses - its name, where it's kept, what uses it, how to replace it (`docs/keys-and-secrets.md`); and a design rule: no text under 12px.
* Where styles go, written in the design system (the theme, one SCSS file per component, `sx` for small or dynamic styles), and the longest `sx` blocks moved to SCSS files, the look unchanged; the theme's motion durations as CSS variables in ms; the unused Carousel removed (its Show all pane in its own file); `submit-to-search.js --sitemap` resubmits the sitemap to Bing.

## [1.3.1](https://github.com/opencaves/opencaves-app/compare/v1.3.0...v1.3.1) (2026-10-16)

Fixes for pages that showed "Something went wrong".


### Fixes

* **A date the app can't read** no longer takes a page down: Ba'ab Zooz's and the Baab Zotz system's pages showed "Something went wrong".
* **After an update**, a page left open from before reloads itself once to get the new version, instead of failing when it opens another page.
* **Offline:** when the app can't reach its database, it shows the offline page with Try again, not "Something went wrong".

## [1.3.0](https://github.com/opencaves/opencaves-app/compare/v1.2.0...v1.3.0) (2026-10-16)

Further reading in a pane of its own on the map, a search that finds anything by its id, more survey maps, and a smoother, more polished interface - from the photo galleries to the sign-in pages.


### Features

* **Further reading on the map:** a cave's documents open in a pane of their own beside the cave's on a computer (the map makes room for it), and slide in over it on a phone. Each document shows its cover - a PDF's first page, or a cover drawn from the title for a link. A cave or system with no document yet shows Add a document right away.
* **Search by id:** the search in the app bar finds a cave or a cave system by its id, or a piece of it; a whole id also finds the survey map, document or photo it belongs to and opens it. The caves, systems and Ideas and fixes lists find their own records by id too.
* **More survey maps:** maps found in public archives added to Ax Puk, Carita, Heder, Mul Tun Spring, Boca Paila, Borges, Katu Balam, Alux, Grutas de las Palmas and Quebrada, with what they tell of each system's exploration. Carita, Heder and Mul Tun Spring have their cenote at last.
* **For the team:** a survey map uploaded again is recognised - the upload offers to attach the existing map instead - and each new map gets a task on the new Tasks page (possible duplicates, whether its system is already in the map layer), emailed to the admins. Draft with AI writes a first summary of a new document, in its own language, for its editor to review.

### Changes

* **Photo galleries:** switching between Photos, Videos and Survey maps slides, and the height changes smoothly; the 3D strips' scrollbar follows their curve, its ends rounded.
* **What's new:** a newly added survey map, document or photo reads "New survey map", "New document"... with who added it.
* **Pages:** What can I do?, What's new, Log in and Sign up have the background of the caves and systems lists. On Log in and Sign up, the email field is ready to type in on computers, and the Google and Microsoft buttons look alike.
* **Map layer:** slopes are drawn as the survey maps draw them, a line with its ticks, instead of V's.
* **Links that open a new tab** show an icon saying so; Open the original map opens the map viewer instead of downloading the file.
* **Survey map captions:** the title and the year sit together, the year smaller.
* **The map's pane:** the Description has its heading, footnotes a smaller one, and the pane's placeholder while it loads matches the page that comes.
* **Leaving an edit page** no longer leaves it in the browser's history, so Back doesn't return to it.

### Fixes

* **Survey map uploads:** SVG maps uploaded in the app are processed again (they failed on the server).
* **Galleries:** no more white bands, lines or corners around the photos and maps of the 3D strips, no black bands while dragging, and dragging with a finger is smooth again.
* **Dark mode:** the logo, the "or" between the sign-in buttons, and the map layer's drawing card follow the dark theme.
* **The search** no longer warns in the console about two caves of the same name, and a page reached from the keyboard no longer shows a focus ring around its title.
* **The error page** shows its message on its own card.
* **Search engines:** a photo's, a survey map viewer's, an edit page's and the members' pages' addresses are no longer listed as empty pages - they're marked not to index; the caves' and systems' pages carry their photos and maps.

### For the team

* The functions run on Node.js 24, like the local tools; the map-layer scripts leave no CRLF and keep stable ids for unnamed cenotes; a deploy stops when the build is older than the code; `apply-edits.js` can create records; the design rules are written down in docs/design-system.md.

## [1.2.0](https://github.com/opencaves/opencaves-app/compare/v1.1.0...v1.2.0) (2026-10-15)

Further reading: papers, articles, reports and books about a cave or a cave system, right on its page - starting with some thirty scientific papers about the caves of the Yucatán. Plus news emails you can turn off, and a smoother map on phones.


### Features

* **Further reading:** cave and cave-system pages, and the map's pane, have a Further reading section. Members add a document by uploading a PDF or pasting a link. Its title, authors, year and DOI are filled in from the file, the page or the paper's DOI, and checked before saving. A PDF opens in your browser, and is checked and cleaned by the server before anyone sees it (protected PDFs are refused). A cave also shows its cave system's documents.
* **Summaries:** each document can have a summary of what it says, shown three lines at a time with a More button.
* **Scientific papers:** some thirty papers about Hoyo Negro, Chan Hol, Naharon, Zapote, Carwash, The Pit, Tortugas and the Ox Bel Ha, Camilo and Nohoch Nah Chich systems - prehistoric humans, Ice Age animals, cave life and cave mapping - each with a summary written for divers.
* **News emails:** OpenCaves can send its news by email to members. Your account page has a switch for them, and every news email has its own unsubscribe link.

### Changes

* **Map on phones:** the results pane is a new, lighter bottom sheet, and the map loads less code.
* **Sagitario:** the cave system's survey map, from MacDonald et al. (2020), is on its page.
* **Privacy policy:** it explains which emails OpenCaves sends, and names the service that sends them.
* **For the team:** the Audits page shows its times like the rest of the app, and its trash cards no longer show account ids.

### Fixes

* **Photo strips:** images with transparent parts no longer show bands in the 3D strip.

## [1.1.0](https://github.com/opencaves/opencaves-app/compare/v1.0.0...v1.1.0) (2026-10-14)

The caves near each cave, the most popular caves and systems on the home page, and a simpler way to tell the team what changed at a cave - which the team can now apply in one click.


### Features

* **Nearby caves:** a cave's page lists the caves closest to it, with their distance (in kilometres or miles, following your units) and their cave system.
* **Popular caves and systems:** the home page shows the most visited ones, and its Discover cards appear at once with the page.
* **What changed?:** the arrow beside Still accurate lists the cave's other access, accessibility and fees values, each with its icon and its meaning, sorted by name in your language - pick the one that's now true. A cave reported as Access forbidden or Permission needed shows a warning at once.
* **For the team:** a report that proposes a new value shows it next to the cave's current one, and Accept the change updates the cave and closes the report.

### Changes

* **Still accurate:** one button at the foot of each card confirms the whole card, and its arrow opens What changed? - instead of separate Still accurate and Report a change buttons under each part.
* **What's new:** added caves and systems are labelled New cave and New system.
* **Search engines:** the sitemap lists the caves and systems that have something to show (a photo, a description, directions, maps...), so search engines read those first; the others stay reachable from the lists.

### Fixes

* **Guided tours:** a tour that moved the map ends with the map back on its default view.
* **Usage statistics:** the details recorded with tours, ratings and media actions are named the same way as in the statistics' reports.

## [1.0.0](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-16...v1.0.0) (2026-10-14)

OpenCaves 1.0: out of beta. A page that shows how you can help, a guided tour of the app, a "Still accurate?" check under each part of a cave's page, filters that find the caves needing help, menus on every photo, video and map, and pages that open much faster.


### Features

* **What can I do?:** a new page (in the app bar, the menu and the home page) shows what you can do with OpenCaves - explore caves, systems and maps, help where it's needed, and what's good to know before diving.
* **Guided tours:** Take the tours (in the menus) walks you through the app - finding a cave, the map's filters and layers, a cave's actions and media, your account, What's new, installing the app (pointing at your browser's own install button) and using it offline; first-time visitors are offered it.
* **Still accurate?:** under each part of a cave's page - access, getting there, fees and facilities, description - members confirm it's still right, and everyone sees when it was last confirmed; press it again to take your confirmation back.
* **Report a change:** beside it, tell the team a cave closed, went private, changed its fees or its road, or anything else; a closed or private cave shows a warning at once.
* **Needs help filters:** the cave list and the map find the caves missing coordinates (or a confirmed position), a name, a photo or video, a description, directions, fees or facilities, a cave system, or a recent confirmation - combined with the entrance, area, access and accessibility filters, and shared by their address.
* **Media menus:** every photo, video and map has a ⋮ menu - Share and Download for photos and maps, Report for all; Use as cover and Delete for those allowed.
* **Reorder media:** editors arrange a cave's photos, videos and maps by drag and drop.
* **Search:** the app bar's search opens from an icon, lists caves first and the most visited first among equal matches, and has a clear button.
* **Cave pages:** the cover photo with a small map beside it, and an Add photos button in its place when a cave has none yet.
* **Galleries:** a photo grows out of its tile when opened; pages slide between lists and their items; the viewers' "3 / 12" counter sits at the bottom; no Show all for a single item.
* **Map:** the passages switch is named Show underwater passages, and the page's splash shows while the map loads.
* **Faster pages:** the database code loads only when a page needs it, the app's code after the page has painted, and a cave's cover photo first; the map now shows its first content in about a second instead of several.

### Changes

* **Out of beta:** the beta notices and wording are gone.
* **Privacy policy:** it now explains the usage statistics OpenCaves collects with Google Analytics, how long they are kept, and how to turn them off.
* **Page titles:** every page is titled "<page> / Open Caves", and only pages with their own description have one.

### Fixes

* **New caves:** fees and facilities start as unknown - they were saved as "no fees, no facilities" - and editors choose Unknown, Yes or No; editing a cave on the map no longer turned an unknown into "no".
* **Map filters:** the area and accessibility switches work again, and the area list follows the data.
* **Accessibility:** focus comes back where it was after a dialog or menu closes; older dates are read out with their time; photos, maps and cover photos have text alternatives.
* **Search engines:** pages that aren't drawn on the server still have their heading, and private pages say not to index them.
* **Reliability:** when something goes wrong, the error is reported to the team so it can be fixed.

## [1.0.0-beta-16](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-15...v1.0.0-beta-16) (2026-10-12)

Directions that take you through the cave's entrance to its parking, a What's new page that opens at once, and seven more connections between cave systems.


### Features

* **Directions:** the Directions button plans the route through the cave's entrance to its parking, in Google Maps on every phone, iPhones included.
* **What's new:** the page opens at once - its list is prepared on the server ahead of time - and shows the last list it had when you're offline.
* **Cave-system data:** seven connections between systems reported by the Quintana Roo Speleological Survey are added, with their dates (Ramon to Naranjal, Regina to Ox Bel Ha, Kiix Pepem to Sac Pepem, Borges to Swan Lake, Mul Tun Spring to K'oox Baal, Chac Ah to Zebra, X'cacel Pequeña to Xunaan Ha).

### Changes

* **Guided tours:** set aside for the 1.0 release; first-time visitors get the welcome dialog again.

## [1.0.0-beta-15](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-14...v1.0.0-beta-15) (2026-10-11)

A guided tour of the app, galleries in 3D on every page, a full-screen video player on phones, and much more cave-system data: newer lengths and 82 new systems from the Quintana Roo Speleological Survey.


### Features

* **Guided tours:** Take the tour (in the menus) walks you through the app - finding a cave, the map's filters and layers, a cave's actions and media, your account, What's new, installing the app and using it offline; first-time visitors are offered it.
* **Galleries in 3D:** a cave's or a system's page shows its photos, videos and survey maps on the same 3D strip as the map's pane, with Show all under each; the strips scroll one item per wheel notch, glide naturally on a touch swipe, and no longer show thin lines between slices.
* **Video player on phones:** a video opens full screen out of its card, with a back arrow, and starts playing; it stays full screen when the phone is turned.
* **Cave-system data:** with the Quintana Roo Speleological Survey's permission, 42 systems get their newer surveyed length (339 km more in all), 82 systems are added, depths are filled or updated, names corrected, and duplicate systems merged.
* **Length dates:** a system's explored length shows when it was surveyed or reported, e.g. "379,569 m (December 2024)".
* **Sticky titles:** on a cave's or a system's page the title stays in view as you scroll (on phones, in the top bar, with its back arrow).
* **System pages:** caves that are entrances into the system are marked in its caves list.
* **What's new:** bigger icons at the top of each item, and the changed fields on a line of their own.
* **Editing:** a cave's name is edited in place on its page; saving a cave only writes what changed; a system's form hints wrap within their fields.
* **Map legend:** opens and closes smoothly, stays above the map's markers, and remembers its state in your account.
* **Look:** surfaces, panes and cards follow Material 3's tones, in light and dark mode; the splash screen and the account page's sections (each with its own link) are refreshed.
* **Phone menu:** the language picker sits compactly at the bottom.

### Fixes

* **Lists:** a section's # link keeps your search; a cave's breadcrumb no longer shows its area (an area is a section of the cave list).
* **Feedback:** the Idea kind is now Idea / comment.
* **Data:** saving a cave no longer turned an unknown fee or facility into "no".
* **Uploads:** the count and size of files being added are right.
* **Reliability:** many small fixes found by type checking.

## [1.0.0-beta-14](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-13...v1.0.0-beta-14) (2026-10-10)

Feedback becomes a conversation: the team answers by email and you can answer back, members can follow the ideas and fixes, What's new tells what changed, and the public pages open faster.


### Features

* **Feedback replies:** the team answers a report from the app, and its author gets the whole conversation by email; replying to that email adds to it. Admins can answer the "new report" email the same way.
* **Ideas and fixes:** signed-in members can read every report and the team's replies (read only), from the account menu and the dashboard - to follow what's coming.
* **Feedback pages** look like a project's issue tracker: Open and Closed tabs, search, filters, a page per report with its timeline; a whole row opens its report.
* **Feedback emails:** members can turn off the team's reply emails in their account (Emails), or with the link at the bottom of an email.
* **New reports** show as a count on the admins' account button, beside Dashboard in its menu, and on the dashboard.
* **What's new** says whether each item was added, modified or removed, with the fields changed; filter by change, and share a filtered list by its address.
* **Parking:** a cave can have a parking point; Directions lead to it. Coordinates list the cave, parking, entrance and key in that order.
* **Icons:** a new entrance icon (two flared posts), a cenote with a bigger opening, the Map entry in the app's gold, and system icons in their system's colour on What's new.
* **Dates** like "3 minutes ago" update by themselves and show the exact date on hover or keyboard focus.
* **Tooltips** follow Material 3 and wait a moment before showing on hover.
* **Public pages** (the home page, caves, systems) are rendered on the server: they show at once and search engines read them fully.

### Fixes

* **Photos:** a gallery's photos and the photo viewer show them in the same order; photos load in the installed app; scrolling the strips is smooth again.
* **Videos:** adding a video works again, the same video can't be added twice, and adding or deleting one says so.
* **Accessibility:** a skip link that reaches the content, a readable Open chip, clearer scrollbars in dark mode, no console errors on missing pages.
* **Reliability:** the app recovers from a browser database error by itself; the public pages no longer run out of memory or break during an update.

## [1.0.0-beta-13](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-12...v1.0.0-beta-13) (2026-10-09)

Smoother and easier to reach: the map flies to a cave without a jump, new pins and icons, and the photos, videos and survey maps work well with a keyboard.


### Features

* **Map pins** take Material's pin shape, the cave drawing inside; a selected cave's entrance and key show as their icon alone, in the pin's colour, labelled Entrance and Key.
* **Entrance icon:** an arrow going into a door instead of the fence, on the map, in the detail pane, on the cave's page and in the edit form.
* **Picking a cave on the map:** the camera flies there smoothly and the pin's bounce starts with it; panning and picking a cave do less work.
* **Opening the app:** the map's loading screen looks like the map and goes away sooner; every page waits until it's styled before showing, so no more flash of unstyled text.
* **Detail pane:** on a computer it grows and shrinks smoothly as it opens, closes and its content changes; in a system's tree, an arrow in the system's colour leads to each one.
* **Photos, videos and survey maps:** each strip settles with an item in the middle; with a keyboard, the focused item scrolls to the middle and the down and up arrows leave the strip (and come back).
* **Keyboard focus** shows clearly on the tabs, photos, videos and survey maps (it was cut off).
* **Icon buttons** follow Material 3's sizes, with a larger touch area everywhere.
* **Dashboard:** the Admin group sits under Caves, with Reference data beside them.
* **Editing notes stay with the editors:** a text's Source line shows to admins only, and an exploration's notes (its sources) only in the edit forms.

## [1.0.0-beta-12](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-11...v1.0.0-beta-12) (2026-10-08)

A usability pass over the whole app: clearer words, easier on a phone and with a keyboard, a cave page with its address and directions, and a fresh look for the icons.


### Features

* **Cave pages** show the cave's address and a Getting there section with its directions; empty sections say so (No photos yet) instead of showing only an Add button.
* **Cave and cenote:** the app says "cave" (grotte, cueva) wherever it means any cave, and "cenote" only for the Yucatán's cenotes and their entrances; a cave's title no longer starts with "Cenote".
* **OpenCaves** is spelled the same everywhere: the app bar, the page titles and the installed app's name.
* **Language** is easier to change: in the account menu (on the map too), the phone's menu and every page's footer.
* **Searches** find names however they're typed (Chac-Mol, chacmol, dzonot for D'zonot) and say when nothing matches; the map's search works with the keyboard's arrows and Enter; caves without a confirmed position show a crossed-out pin.
* **The map:** the Map button and Open the map show the whole area again; Back after a search returns to the map; the map opens without a white flash; Mapbox's own buttons speak your language.
* **Landing page:** a single search field, the buttons lined up, and a centred footer on phones.
* **Sign-in and account:** an email already used by an account says so; an action that needs an account explains why before asking you to sign in; the forgotten-password form checks the email; un-saving a cave can be undone.
* **Editing:** the edit page's small map opens on the cave and Center the map here keeps it in view; forms check dates, depths and lengths and say what's wrong; Name is required says so; exploration teams are a list of names; a new system gets a colour; Use my current location says why when it can't.
* **Photos and maps:** dropping a file that isn't a photo says so, and Add map takes images and PDFs only; the photo and map viewers work with the keyboard; videos load when you press play.
* **Phones:** larger touch targets, no more cut-off labels, the Add map dialog fits the screen, and the app bar's search opens with an animation and closes when you tap outside it.
* **Accessibility:** a Skip to content link, headings on every page, the focus kept after moving between pages, better contrast in dark mode, and less motion when your device asks for it.
* **Words:** one name for each thing (Topographies for survey maps, région in French), and the remaining English and typos in French fixed.
* **Icons** in one rounded style, the cave and cave system icons and the map pins included.
* **Faster on phones:** less code to download before a page shows.


### Bug Fixes

* **A latitude out of range** no longer crashes the edit page.
* **Unrated caves** no longer look rated five stars in dark mode.
* **Cave pages** no longer jump while they load.
* **Pins** of a system without a colour are no longer white on white.
* **The 404 page** keeps the app bar and offers the cave lists.

## [1.0.0-beta-11](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-10...v1.0.0-beta-11) (2026-10-08)

Tell us what you find: a Feedback button on every page, a What can I do? page for the beta, and emails that keep testers and the team in touch.


### Features

* **Send feedback** from any page: a yellow Feedback tab on the right edge (the map, the forms and the photo and map viewers included) opens a form for a bug, something misleading or an idea, with a hint for each (a bug: the steps to reproduce it); the page you were on and your browser are added for you.
* **What can I do?** (in the menu, before What's new): what to report, what to try in the beta, and how to report well.
* **Welcome email** for new accounts, with what to try and how to report, in your language.
* **You hear back:** when the team closes your report as done or rejected, you get an email with their note.
* **Admins:** every new report is emailed to them; the Feedback page (on the dashboard, with the count of new reports) moves each report through its stages - new, confirmed, in progress, done, rejected, duplicate - with a note.
* **Emails** look like the app: logo, colours, cards and buttons (the welcome, feedback and account emails).
* **Unnamed caves and systems** read "(Unnamed cave)" and "(Unnamed system)" everywhere, in every language.
* **Sign-in buttons** in Google's and Microsoft's own colours, in light and dark mode.
* **Areas** no longer have a page of their own: an area is its section of the cave and system lists (/caves#akumal), where its links and old addresses lead.
* **Accesses and accessibilities** are read-only for editors.
* **Audits:** the filters' lists are in alphabetical order.
* **French:** a cave system is a "réseau".

## [1.0.0-beta-10](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-9...v1.0.0-beta-10) (2026-10-07)

The new cave icon on the map, and a fix for photos that wouldn't open.


### Features

* **Map pins** show the new cave icon.
* **Map pane:** the coordinates rows work as the pages' Location card (copy on a click, directions); the cave system's name in its header opens the dropdown instead of leaving the map.
* **Cave data:** caves named with their coordinates are now unnamed; fixes in a few caves' texts (directions, access details, copied text removed).


### Bug Fixes

* **Photos on the map:** opening a photo no longer crashes and reloads the page over and over ("Something went wrong") when a cave has a single photo or the browser can't go full screen.

## [1.0.0-beta-9](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-8...v1.0.0-beta-9) (2026-10-07)

What's new shows the photos and videos added to caves, and every page section has its own link.


### Features

* **What's new: photos and videos** added to caves, by cave and day, with their thumbnails; the filters take several kinds at once; an entry opens the cave page's section (#photos, #videos) or a system's connections.
* **Section links:** every section of the cave, cave system and area pages has an anchor (#location, #access, #photos, #videos, #maps...; each area of the cave lists its own), with a # beside its title; a link to a section scrolls there once the page has loaded.
* **Smooth scrolling** on the pages (unless your system asks for less motion).
* **New cave icon:** a cave mouth with a stalactite and its water, clearer at small sizes.
* **Photo uploads** are in the audit log (Audits), with who added them; undoing one moves the photo to the trash.


### Bug Fixes

* **What's new** shows a loading placeholder shaped like the page.

## [1.0.0-beta-8](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-7...v1.0.0-beta-8) (2026-10-07)

A search in the app bar, a What's new page, and every cave text now says where its words come from.


### Features

* **What's new** (/whats-new, in the app bar): the caves, cave systems, connections and maps people added in the app, newest first by day, with filters by kind and who added each; an entry opens what it's about (a map in its system's viewer).
* **Search in the app bar** on every page but the map: caves and cave systems as you type; on phones, a search button opens it over the bar.
* **Text sources:** each description, "Getting there", access and accessibility text says where its words come from ("Source: ..."), picked under the text in the edit forms. The guidebook's texts were rewritten in OpenCaves' own words.
* **Cave and cave system pages:** a Location card - a click copies a point's coordinates, a button gives directions (location, entrance, keys); a Videos section on the cave page, with Add videos; Add pictures and Add maps right on the pages.
* **Edit forms:** the coordinates show only those set, with an Add menu for the others; Exit instead of Save when nothing changed; the source pickers sized to their longest choice.
* **Videos:** 33 dive videos added to 30 cave entrances.
* **Lists:** each area's name stays in view as its caves scroll by.
* **Access:** the icons grouped and centred.
* **Map viewer:** natural pinch zoom and finger panning on phones.
* **Mobile app bar:** Log in and Sign up in one account menu.
* **About** opens as a dialog over the page you're on (its address still /about), with the light logo in dark mode.
* **Privacy and Terms** links on every page.
* **Languages and colours** are edited by admins only.


### Bug Fixes

* **Emptied fields are saved:** clearing a description, directions, source, access, coordinates... and saving no longer brings the old value back (cave page, map pane, system form).
* **Cave systems with a length** can be saved again ("sistema is not defined").
* **Typing coordinates** no longer drops zeros.
* **Dark mode:** teal links and buttons readable on the dark background; the splash screen's logo blends in.
* **Map pane's edit form:** margins on both sides, and a real Delete/Save/Exit bar on desktop.
* **Edit button's menu:** its labels are clickable and keep it open.
* **Find my location:** a real, translated tooltip.

## [1.0.0-beta-7](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-6...v1.0.0-beta-7) (2026-10-06)

OpenCaves works offline - for a diver on a trip with no signal - and photos and maps open in their own galleries on the cave and cave system pages.


### Features

* **Offline editing:** changes to caves, cave systems, connections, maps and reference data are kept on the device and sync once back online, each saying so ("saved on this device", then "synced" or "couldn't save").
* **Photos and maps added offline** are kept on the device as "Waiting to upload" (with a button to cancel) and upload by themselves once the app is open on Wi-Fi; signing out with uploads waiting asks first.
* **Cave passages layer offline:** its tiles are kept as viewed and, with the Offline setting, downloaded around saved caves; a new build of the layer is downloaded again.
* **Offline hints:** a cave not saved says what's missing offline and how to keep it; a photo or map not on the device shows a "not available offline" cloud; sign-in and sign-up say they need a connection.
* **Galleries on the cave and cave system pages** (and the cave's edit page): a photo or map opens over the page, going through that page's photos or maps only, with "3 / 12" and each map's name, year and cartographers; editors keep their tools (cover photo, delete, edit map, trash).
* **Cave lists:** a cave icon before each cave, a system's line arrow on its name's first line, the map icons' labels as tooltips, the area cards outlined.
* **Forgot password?** sends a reset email, in the app's language.
* **Cave edit page:** an X deletes a photo; the back arrow and Cancel go to the cave's page; deleting a cave says so.


### Bug Fixes

* **Editors offline** keep their role when the app starts offline with an expired session.
* **Offline storage:** pictures and maps downloaded for offline use are no longer stored twice (~78 MB saved).
* **Pages with maps** no longer crash ("Picture is not defined").
* **Sign-in:** the email form's password field no longer duplicates its id.
* **Accessibility:** confirm dialogs no longer open with focus left behind the page.
* **Edit pages** have their item page's background; closing a map's Edit dialog no longer leaves the map twice in the history.

## [1.0.0-beta-6](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-5...v1.0.0-beta-6) (2026-10-06)

Galleries in the installed app follow the phone more naturally.


### Bug Fixes

* **Galleries (installed app):** turning the phone sideways still opens a photo or map full screen, but turning it upright leaves full screen only if the turn entered it - a full screen chosen with the viewer's button stays, and one left by hand isn't undone.

## [1.0.0-beta-5](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-4...v1.0.0-beta-5) (2026-10-06)

Search engines can now index every cave's page, and a few fixes on the map.


### Bug Fixes

* **Search engines:** a cave's page (`/caves/<id>`) was marked "noindex" once the app started, so Google left it out; it's indexable again, with its own description. A cave's place on the map (`/map/<id>`) now names that page as its canonical URL, and the sitemap lists each cave once.
* **Map:** the open cave's pin shows whatever the filters - picking a cave the filters hid (e.g. not a cenote entrance, with "Show other cenotes" off) moved the map to it with no pin.
* **Map:** the location button coloured as the map's other buttons, in both themes.

## [1.0.0-beta-4](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-3...v1.0.0-beta-4) (2026-10-06)

The fourth beta: a welcome for first visits, Material Design 3 throughout (app bar, search bars, carousels, snackbars), better galleries on phones, faster cave lists, keyboard access everywhere, and the dashboard on translucent pages.


### Features

* **Welcome dialog** on a first visit: what OpenCaves is, an invitation to create an account and help keep the cave data complete, and the beta's notice (changes aren't permanent yet - a good time to try editing).
* **App bar** as Material Design 3's: compact items with the current page on a pill, the title in title large; a teal bar in the light theme, a surface bar in the dark one. On phones, a 64dp bar with a sign-in menu where Log in and Sign up don't fit, and a menu with the logo and a close button.
* **Search bars** as MD3's (56dp, 24dp icons), with the menu button in the map's search bar.
* **Photo and map carousels** on cave and cave system pages (phones), with a Show all pane of every item.
* **Galleries:** pan only when zoomed, double tap zooms in steps, the left and right arrow keys move between pictures, full screen when the phone turns sideways in the installed app, the back arrow first in the map viewer's bar; landscape allowed in the installed app.
* **Keyboard:** every control reachable and visibly focused.
* **Dashboard and index pages** on translucent pages over cave photos, their sections on opaque cards; loading skeletons shaped like each page.
* **Snackbars** as MD3's, in both colour schemes; a page's button moves up out of their way.
* **Cave systems' line arrow** beside their names on cave and cave system pages.
* **Lengths and depths** as whole numbers; exploration histories with lengths and depths, and who drew the map, on their own lines.
* Breadcrumbs on one line; the reference lists show their descriptions (sources too).


### Bug Fixes

* Cave lists (/caves, /sistemas) much faster to show and to search; typing fast no longer loses letters.
* An area's edit page no longer waits for all the cave data.
* Snackbars: a next one now shows after one is dismissed; a missing message text.
* The installed app's icons (most were missing from its manifest).
* Multiline fields' resize handle in their corner; reference list text no longer runs under the edit icon.
* The back arrow no longer overlaps the page's frame.

## [1.0.0-beta-3](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-2...v1.0.0-beta-3) (2026-10-05)

The third beta: public pages for every cave, cave system and area, a landing page, a dark mode that works everywhere, the maps' cartographers credited, and cleaner explorer names.


### Features

* **Landing page** at `/`: a cave search, the map, live figures, the cave diving safety warning and disclaimer up front, a Discover strip of caves, the regions and how to contribute - in English, French and Spanish.
* **Public pages** for each cave (`/caves/<id>`: cover, area, system, location, access, description, photos, maps and exploration history), each cave system (`/sistemas/<id>`) and each area, plus the cave and cave system lists - searchable, with breadcrumbs, rendered on the server for search engines and listed in the sitemap.
* **Map credits:** a Maps section on cave and cave system pages (each map's name and year over its thumbnail, "Cartography: …" under it), and the cartographers named in the Maps tab and the map viewer.
* **Cave systems' colour as a cave diver's line cookie** beside their names.
* **Appearance setting** on the account page: Automatic, Light or Dark, kept on the device and in the account.
* **Map layer:** maps added in the app are listed "to process" for admins; more maps traced (Vaca Ha, the Taj Mahal banner), with the gold (cavern) line, and map symbols in the maps' own conventions (overlined depths, circled heights, penetrations, restrictions).
* **Panoramas:** the view on screen can be used as the thumbnail or cover.
* **Map preview zoom** around the pointer in the Edit map dialog.
* **French:** cave systems are *réseaux*, the cave divers' word.
* **App bar:** icons, the current page marked, the page's title in the bar once its heading scrolls away (phones); the phone menu groups the dashboard and About apart.
* SVG maps stored about 90% smaller.


### Bug Fixes

* **Dark mode:** pages, the dashboard and admin pages, menus, map controls, buttons and icons all follow it (many stayed light).
* A new page opens at its top, and back returns to where it was; another cave opens at the top of the details pane.
* Dragging a photo within a gallery no longer starts adding a photo.
* "Remove map" (which hid a map without deleting it) removed from the maps' menus.
* Caves without coordinates: a crossed-out map icon, and the disabled Show on the map button says why.
* Only an access item itself shows its tooltip on the cave page; bigger photos there.
* Descriptions no longer save an empty line as a literal `<br />`.
* Explorer and cartographer names unified (e.g. "B. Phillips", "Bill Phillips" → Bil Phillips).

## [1.0.0-beta-2](https://github.com/opencaves/opencaves-app/compare/v1.0.0-beta-1...v1.0.0-beta-2) (2026-10-05)

The second beta: a full security audit and its fixes, an audit log with undo and a trash for photos and maps, and more cave maps traced.


### Security

* **Database and storage rules rewritten and tracked in git:** visitors can no longer change or delete photos, deletes are admin-only (caves, sistemas, photos, maps, reference data), and every edit from the app is checked: only known fields, with their types and sizes.
* **Editor role:** never for anonymous sessions, and only with a verified email (the emailed sign-up link, Google or Microsoft).
* **Admin safeguards:** an admin can't remove their own admin role, nor anyone the last admin's; freezing an account takes effect at once.
* **Privacy:** ratings are private to their author (everyone sees each cenote's average), and a photo's uploader and original file name are no longer public.
* **Script injection closed** in the search results and in the server-rendered cave pages; the cave page no longer trusts the request's host.
* **Uploaded SVG maps are cleaned** of scripts and outside links, and a map's links can only point to the project's own storage.
* **Security headers** (anti-framing, nosniff, referrer and permissions policies, a content security policy in report-only mode).
* **Keys:** the Firebase key is restricted to the site, the Mapbox token is a restricted one of its own, and cave addresses come through a function of ours, keeping the Google key on the server.
* **Production backups:** point-in-time recovery, daily backups and delete protection.
* A vulnerable library in the Cloud Functions updated, the unused `/v1` API removed, and App Check wired in (off until a site key is set).


### Features

* **Audits (admins):** a log of every change made in the app - who, when, and each field's before and after in a GitHub-style diff - filtered by collection, author, kind of change and dates. Any change can be undone (one, several, or everything one person did since a date), with conflicts shown when the record changed since; an undo can itself be undone. Entries are kept 12 months.
* **Trash:** deleting a photo or a map moves it to the trash, from which an admin restores it or deletes it for good; a trashed cover hands the cover to another photo.
* **Videos:** the Add video dialog explains what to paste and only accepts YouTube, Vimeo and Facebook videos (their regular links now play too); each video gets a menu to edit it, or delete it (admins).
* **Maps:** the Edit map dialog at its own address, and an options menu (Edit, Delete) on each map in the viewer's list.
* **Sistemas:** an exploration history under the system tree, on a timeline, and a sticky section header.
* **Directions** from any location line (address, coordinates, key, entrance).
* **Offline:** a progress bar while a cenote downloads, and a clear "Ready offline" state.
* **Accounts:** sign-in with Microsoft; admins can freeze an account (the person is told by email).
* **Map layers (admins):** a page listing every traced map, with a switch to hide or show its drawing for everyone and its original scan beside the drawing.
* **Cave pages rendered on the server** for search engines.
* **More cave maps traced**, with Arianne lines drawn as their own continuous line, and only entrances the maps actually name as entrances.


### Bug Fixes

* PNG photos are processed again (their upload never created the photo), and photos are upright again (camera orientation applied).
* A photo deleted while its upload was finishing no longer comes back as an empty record.
* Photo viewer: no flicker between photos, the photo centred, the list following the photo shown.
* The cover picture no longer flickers, and the search bar can't stay stuck hidden on phones.
* Confirmation messages all show the green check.
* The error page's development details on their own panel.

## [1.0.0-beta-1](https://github.com/opencaves/opencaves-app/compare/v0.4.0...v1.0.0-beta-1) (2026-10-02)

The first beta of the new OpenCaves. It covers all the work since 1.2.0: the app now runs on Vite with its data in Firestore, can be edited in the app, and shows the cave passages traced from published survey maps.


### Features

* **Cave passages on the map:** the passages, water, drawn details and symbols traced from more than 60 published cave survey maps, shown as vector tiles. A layer button shows or hides them, shows every system or only the selected cenote's, and colours by system or in one colour; a legend explains the marks.
* **Map edit mode for editors:** pointing at a drawing shows which map it comes from (title and date). A drawing can be hidden for everyone, and shown again.
* **Data in Firestore, edited in the app:** caves, sistemas, connections, sources and the other reference data are edited from in-app forms (dashboard, cave and sistema pages), with unsaved-changes protection; saving stays on the form.
* **163 cenotes found on the cave maps** added, with their positions to be confirmed, cenote-entrance flags, and new sistemas and exploration histories.
* **Cenote entrances:** caves used to enter a cave system are flagged and shown.
* **Coordinates:** each one has a validity (valid, unconfirmed, invalid) shown on the map pin. A coordinate can be placed with a map cross, a place or cenote search, or "Use my location".
* **Units:** metric, imperial, or automatic by region, chosen on the account page. Depths, the legend and sistema lengths follow it.
* **Lengths in descriptions:** a length tag (`:length[45 m]`) shows each reader the length in their units (m, km, ft, yd, mi), keeping the written precision. In the editor, it's a chip edited in place; lengths typed by hand become tags.
* **Markdown editor:** a rich editor for descriptions and directions, with links to web pages or to other cenotes.
* **Languages:** English, French and Spanish, plus partial Yucatec Maya. The language is chosen on the account page.
* **Account and menus:** a reworked account page and a Google Maps–style account menu. Editors get an auto-granted role, and a script sets admin roles.
* **Ratings:** editors and admins can rate cenotes.
* **Privacy policy and Terms of service** pages.
* **SEO:** per-page titles and meta, structured data, and a sitemap.
* **Offline:** the app can be made available offline, and it prompts when an update is ready.
* **Phone:** the details sheet keeps its position on reload, and editing works on phones (coordinates, forms).


### Bug Fixes

* Links underlined in the secondary colour again, and colours, shadows and transitions that were silently missing restored (old `--md-*` CSS variables renamed to `--mui-*`).
* Reopening a cave link after moving the map flies back to its pin.
* Access icons in the detail pane have tooltips and line up with their labels.
* Markdown cave links navigate within the app instead of reloading the page.

## [0.4.0](https://github.com/opencaves/opencaves-app/compare/v0.3.0...v0.4.0) (2026-09-21)

A snapshot before the 1.0 betas: the functions on Firebase Functions v7 and its Node runtime.

## [0.3.0](https://github.com/opencaves/opencaves-app/compare/v0.2.0...v0.3.0) (2023-07-23)


### Features

* Detection of updates appening while the app is open ([1af8c61](https://github.com/opencaves/opencaves-app/commit/1af8c61cfa684598965295bfc4f8ac1be9223da6))


### Bug Fixes

* Long URLs in result details don't break layout ([4855b10](https://github.com/opencaves/opencaves-app/commit/4855b1039516a5de46534f2b2694bdd94b0ef854))

## [0.2.0](https://github.com/opencaves/opencaves-app/compare/v0.1.1...v0.2.0) (2023-07-20)


### Features

* **app:** New custom window title bar ([529ac6c](https://github.com/opencaves/opencaves-app/commit/529ac6c44a0a0878f5365198261eebfff3d41341))

## [0.1.1](https://github.com/opencaves/opencaves-app/compare/v0.1.0...v0.1.1) (2023-07-19)


### Bug Fixes

* Clicks where not working in the result pane on small devices ([698fd98](https://github.com/opencaves/opencaves-app/commit/698fd98704a00094b6c6982913b8c933411acd07))
* Fixed quick actions colors on hover ([b3e0194](https://github.com/opencaves/opencaves-app/commit/b3e01941c8a57a83cac6a1ec3855a017f7555c81))
* Fixed wrong primary color on the map location button ([5f998bf](https://github.com/opencaves/opencaves-app/commit/5f998bfb49be2d4a5cdbf193068bb28efeca5373))
* Hide snackbar on clipboard copy on Android devices since they use their own ([5e7ee06](https://github.com/opencaves/opencaves-app/commit/5e7ee063bb5457ca897a5de3dea8e2456e9ab94b))
* Result pane did not fill the viewport height ([7998082](https://github.com/opencaves/opencaves-app/commit/7998082c286c49dbb7b69140f81350b040e99343))

## [0.1.0](https://github.com/opencaves/opencaves-app/tree/v0.1.0) (2023-07-18)


### Features

* Initial release ([136d467](https://github.com/opencaves/opencaves-app/commit/136d467d972d40b87287f3820b5769eeedbf0450))


### Bug Fixes

* Removed unused dependencies ([1b90119](https://github.com/opencaves/opencaves-app/commit/1b9011912df89e994f3553e22bbec3fb83c9f982))


### Miscellaneous Chores

* release 1.0.0 ([36ff89e](https://github.com/opencaves/opencaves-app/commit/36ff89ecb214d7dbb144da7c5084d7ecc7b9f364))
