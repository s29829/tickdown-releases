# TickDown – changelog

## 0.3.83 – 2027-01-02

- AI Monitor: Current shows the article list on the left and the text on the right; an article is marked as read only after you click it.
- AI Monitor: “Article list” shows the latest headlines from your sources.
- AI Monitor: the Archive is now a table with the date read and article removal, with the text alongside.
- AI Monitor: action buttons replaced with icons with tooltips.

## 0.3.82 – 2027-01-02

- Space appearance: new app styles – Swiss, Editorial, Technical and Terracotta (replacing Minimal and Soft), next to Classic, Glass and Bento.
- Your own appearance schemes (“Custom”): colours, fonts, corners, borders, shadows and spacing – save, export and import them, and choose which styles are listed.
- New colour themes, arranged in pairs: every light theme has a dark counterpart.
- 30 new tile skins. Skins come in light and dark versions – the tile picks the one matching the theme.
- Shorter skin lists: 6 chosen skins plus “Custom”, where you set up your own selection.
- Fonts are now changed in an appearance scheme, for the whole app or a space; old per-tile fonts are no longer applied.
- Starter sets now default to the Classic style and a dark theme.

## 0.3.81 – 2027-01-01

- AI Monitor: a separate large reading window – Current (full articles), Article list and Archive. Monitor settings are now behind the settings icon.
- AI Monitor: copy the text of a news item straight from the box or the reading window.
- AI Monitor: 6×2 and 6×3 boxes have a third column with the latest articles from the sources.
- AI Monitor: a “Refresh” button on the box, with the time of the last and next check.
- AI Monitor: news is grouped by day (newest first); the box is now at least 2×2.
- AI Monitor: fixed the 👍 / 👎 ratings and the article buttons.

## 0.3.80 – 2027-01-01

- AI Monitor: a “Check now” button in the Monitor window and in the box header, with the time of the next check.
- AI Monitor: after a manual check an every-few-hours cycle starts over; daily and weekly checks keep the planned time unless it falls within a quarter of the period.
- AI Monitor: a manual check no longer moves the day of the weekly check.

## 0.3.79 – 2027-01-01

- AI Monitor: a new “What's going on in the sources” section – up to 3 latest headlines from each source plus the number of new and picked entries, so you can see why there is no news.
- AI Monitor: entries that a source publishes with a date before the previous check (up to 2 days) are no longer skipped.

## 0.3.78 – 2027-01-01

- Security: exam results in a shared space are created as “Only for me”, so other people don't see the addresses or grades. Boxes created earlier can be switched in the box menu.
- Online games: a move from the opponent that breaks the rules now ends the board with a message instead of freezing it.
- Offline translator: after an error or a timeout, the next translation works without restarting the app.
- Security: extra checks for theme colors from an imported file and for the game link limit.

## 0.3.77 – 2026-12-31

- Security: copied events and events from an imported file no longer take over the Google Calendar link, so deleting a copy leaves the original untouched.
- Games: a link to a game or a daily score asks before joining.
- Security: Literature no longer fetches other people's addresses that lead to the local network without your consent.

## 0.3.76 – 2026-12-31

- Accounts: signing in, registering and adding another account no longer merge with local work. Spaces from the local account can be merged into or moved to a chosen account in Account settings → Sync; moved ones go to the local Trash only after they have been uploaded.
- Security: in the desktop app the sign-in token is no longer accessible to the interface, and the mini window has no access to the account.
- Security: additional protection of server services (AI Monit, AI study materials, online translator).
- Security: specially crafted content (study gaps and pairs, Gantt links, recurring events) no longer freezes the app.

## 0.3.75 – 2026-12-30

- Security: the limit on guessing game codes now covers every room action, and one account has a limited number of simultaneous live connections.
- Security: large or specially crafted data files (YAML, numbers in tables) no longer freeze the preview, and an oversized .env file does not show its values on the card.
- Quote summaries: a saved version no longer reads the current content of other quotes, also after importing damaged data.
- Calendar: .ics export writes line breaks in descriptions correctly.
- Study modules website: a moderator cannot dismiss reports about their own module.

## 0.3.74 – 2026-12-29

- Short exam with a time limit: the server counts the time from the start, answers are sent automatically when it runs out, and late ones are marked in the results.
- Quotes: the seller in a new quote comes only from your own quotes, and saved versions no longer change when other quotes are edited.
- Security: the no-copying rule of a shared space now also covers quotes and the block and hex editors.
- Security: file imports and content from other people are checked more thoroughly and can no longer freeze or stop the app.

## 0.3.73 – 2026-12-28

- Sound: study effects and signals work again after the computer sleeps or you switch headphones / speakers, without restarting the app.
- Security: “Only mine”, links in lists and learning from files now protect private data in shared spaces better.
- Security: content from other people (tables, Markdown, nested lists) can no longer freeze or stop the app.
- A fault in one box no longer stops the others from being drawn or their alarms from ringing.

## 0.3.72 – 2026-12-28

- Files: a hidden file (e.g. .env) dragged onto the board is now added – before, it could vanish without any message in the app.

## 0.3.71 – 2026-12-28

- Security: stronger protection of content and keys on accounts with encryption turned on (testing stage).
- Security: better protection of files and links in shared spaces.
- “Lock on this device” now works in all open tabs.

## 0.3.70 – 2026-12-28

- Block editor: the “Save” button in the large window works again.
- Block, hex and text editors: the unsaved changes dialog now has a “Save” button.
- Block editor: typing “1.” and a space no longer creates a group; the “/” menu creates a named list, and Enter on its name adds the first item.
- Opening websites: the app shows the full address and asks before opening it (⌘ / Ctrl + click skips the question).
- Security: fetching data from a local network address needs your consent, and protection against redirects to such addresses is stronger.
- Web version: request limits on the server have been completed.

## 0.3.69 – 2026-12-28

- Account security: signing out in the browser also removes downloaded files and upload history, and applies to all open tabs.
- Account security: switching accounts no longer mixes data, and signing in again goes to the server of that account.
- Content encryption (test stage): the app no longer accepts unencrypted content where encrypted content is expected.
- Desktop app security: stricter rules for skins, windows and downloads from web addresses.
- File transfers: upload history is now kept separately for each account (older entries are no longer shown).

## 0.3.68 – 2026-12-27

- Safer file previews: a link in a Markdown preview opens in the browser, and values in .env and similar files are masked.
- “Data” tile: very complex YAML files no longer freeze the app – a message is shown instead.
- Optional modules: withdrawn versions are replaced more reliably, also when offline.

## 0.3.67 – 2026-12-27

- Safer and faster “Data” tile and file previews (also with very large files).
- “Data” tile: when converting to TOML or INI needs a top-level object, the app now offers to wrap the data for you.
- Files saved to Downloads are marked by the system as coming from the internet.
- Server stability improvements: live sync, public lists and the online translator.

## 0.3.66 – 2026-12-27

- New games: Five letters (Polish and English, also a race) and Battleships (vs computer, hot-seat or over the network).
- Memory and Hangman can now be played with another person over the network.
- “Daily score”: everyone you invite gets the same puzzle, one try a day and a shared ranking.
- Matches to 2, 3 or 5 wins.
- Tin March: 5 new levels (8 in total), a classic 8-bit look and a network race.
- Every game has a picture in the “Add new” window and instructions behind the “?” on its tile.

## 0.3.65 – 2026-12-26

- New games: Memory (pairs of icons or your own flashcards and dictionary, solo or for two) and Hangman.
- New game Tin March: lead little tin robots to the lift by handing them tools (3 levels).
- Study modules from the catalogue can now be rated and commented on; reviews show in the catalogue and on the modules site, and inappropriate ones can be reported.
- Updated terms and privacy policy with rules for ratings and comments.

## 0.3.64 – 2026-12-26

- New “Search…” field after the tabs on computers (⌘F / Ctrl+F): find boxes by name, type and content, in all spaces or in the current one. Set the scope below the field or in Settings → General.
- Clicking a system notification opens the space or group and shows the tile it is about.
- AI Monitor: each news item now starts with a plain explanation of what the subject is.

## 0.3.63 – 2026-12-26

- “Open in app” now works only for safe file types (such as documents, images, recordings and archives); other files can be downloaded.
- Copies opened or downloaded from the File tile are marked as coming from the internet, so your system can warn you before running them.

## 0.3.62 – 2026-12-26

- Emails sent by TickDown (invitations, parcels, exams, links) show the sender’s name and address, and web addresses typed into titles and messages are not clickable in them.
- Nobody can use up someone else’s message limit with sends that fail anyway.
- The Trial account type is given only to a person who creates the account from the link in the modules email.
- Learning-module parcels waiting for their recipients have a combined size limit – withdrawing one or the recipient’s answer frees the space.
- Trial learning links show only the learning sample and have a limit that depends on the account type.
- Recently used sharing addresses are kept separately for each account and are removed in the browser after signing out.

## 0.3.61 – 2026-12-26

- “Only me”: such items no longer go into view links, and items added or moved later into an “Only me” group or stack no longer reach the team board.
- A link to a single box in the Learning space now shares only that box.
- Before collaboration is turned on, the table shows everything that will be shared.
- Ideas with an attached layout publish settings, and content only from the items you tick, without e-mail addresses.
- In a team space without copy permission, content can no longer be taken out through a module link or “Only me”.
- Fixed: a broken study pack could block saving and the app menu.

## 0.3.60 – 2026-12-25

- When an account limit is reached, a window lets you review the Trash, empty it or ask for a different account type.
- AI Monitor: the same matter from several sources and replies in the same thread are now one item with an “Also reported” list, including reports that arrive with a later check.
- AI Monitor: less noise in the list – minor information and permanent site pages are skipped, and entries from sites without an RSS feed take their date from the address when it has one.
- Web addresses in names and messages inside emails sent by TickDown are replaced with […].
- Stronger protection of accounts, sharing and the server.

## 0.3.59 – 2026-12-25

- Stronger protection of accounts, email messages and data saved on the server.
- Sign-up without an invitation: the number of new accounts is limited; if the limit is reached, try again later.
- Backup address: a new confirmation link can be sent after a minute, with hourly and daily limits.
- Invitations, module sending, exams and games: a limit message may appear after very many messages.

## 0.3.58 – 2026-12-25

- Stronger security in the app and on the server.
- Table CSV export and copying: cells that look like formulas are escaped so a spreadsheet will not run them.
- Online translator: there is now a per-minute character limit; a very large box may show a limit message.
- AI Monitor: sources are checked one by one and faulty feeds are handled better.

## 0.3.57 – 2026-12-25

- AI learning: fixed an error that stopped a finished module from being placed on the board ("course.course.ai"). If such a tile is still waiting, click "Insert again".
- AI learning with an account: Claude Opus 5.6 and Sonnet 5.6 models replace 5.5.

## 0.3.56 – 2026-12-25

- Web version: stronger server security. Nothing changes in the app.

## 0.3.55 – 2026-12-25

- Monit AI: in News and History you can select or deselect all items and copy the selected ones – titles only, or titles with text.

## 0.3.54 – 2026-12-25

- Files needed by older versions of a box or of shared boards are no longer removed by the server cleanup, so a restored version keeps its file. A replaced file counts towards your storage while a version still holds it.

## 0.3.53 – 2026-12-24

- The module and learning sites have a new shared layout: categories and filters in a sidebar, list or tile view, and a handy menu on phones.
- What’s new comes first: new modules and recently added courses.
- The module and learning sites are now available in Polish, English, German, French, Italian and Spanish. Instructions and course content in the new languages are in English for now.

## 0.3.52 – 2026-12-24

- Timers: new “When time is up” settings – a sound or melody of its own for each timer and the number of repeats, including ringing until you stop it (up to 2 minutes).
- A large window with the message can appear when time is up: stop, remind me in 5 minutes or start again.
- You can write your own alarm message and turn off the system notification for a chosen timer.

## 0.3.51 – 2026-12-23

- Module site: propose new modules, rate other proposals and follow what happens to them (also from the app: Ideas → Module).
- Module site: “My things” – your testing, proposals, reported bugs and watched modules in one place.
- Module site: “Notify me” about a module release, the number of additions and a news feed.
- Extra modules: testers of test versions can report bugs straight from the app and see the team’s reply.
- Terms and privacy policy now cover module proposals, bug reports and notifications.

## 0.3.50 – 2026-12-23

- Behind the scenes: disaster recovery procedures and an extra copy of the technical documentation. The app works as before.

## 0.3.49 – 2026-12-23

- Extra modules: some modules may require a higher account type – the list in Settings shows which one.
- Extra modules: you can test new versions – selected modules have a “Beta versions” switch.
- Modules site: take part in module testing; the terms and privacy policy now cover testing.
- Modules site: clicking a screenshot no longer opens the image on a separate page.

## 0.3.48 – 2026-12-23

- Test accounts: a new experimental “Content encryption” option (Account settings → File encryption) – tile content is stored encrypted on the server. Nothing changes for other accounts.
- Test accounts: you can change the encryption password, create a new recovery key and lock the key on a device.
- After resetting the account password by e-mail, the app reminds you that encrypted files still need the encryption password or recovery key.

## 0.3.47 – 2026-12-23

- More about TickDown: Settings → General, the sign-in screen, the menu and the extra modules section now link to the modules site and the learning library.
- TickDown sites: you can now move between the main site, the modules site and the learning library; the main site has a new “Find out more” section.

## 0.3.46 – 2026-12-23

- Module site: sign in with your TickDown account and use “Add to TickDown” – the app asks whether to download the module. Adding from the site requires signing in; without an account, download it in Settings → General → Extra modules.
- Extra modules: when a newer version is available, the tile shows an update button, and after a version change TickDown offers to reload.

## 0.3.45 – 2026-12-23

- Exercises: a new setup – mark parts of the spine, pick your need (relaxation, less pain, mobility, strength), then how often and how long. The app proposes “My series”.
- Exercises: new figures – woman and man, plus a more detailed outline, spine with bones and stick figure.
- Exercises: a new tile starts with a “Set up” button. You can get the new module version after updating the app.
- “Add new”: a new “Health” tab with medication and exercises.
- Module site: a guide (spaces, sync, sharing, backups) and screenshots.

## 0.3.44 – 2026-12-23

- New downloadable module “Exercises”: 24 spine exercises in 7 areas (neck, upper and lower back, core, hips, at the desk, whole back). A drawn figure with the direction of movement, a guided series and a log of completed series.
- Exercises: a plan with days and times, a series reminder and entries in the space calendar; the small tile shows the next exercise and its time. These are general exercises, not medical advice.
- New “Quote” tile (“Projects” tab): a cost estimate for a client with categories, items, discount and VAT, in net prices, gross prices or both. Cost, margin and notes are visible to the author only.
- Quote: client preview, print and PDF, Excel export, saved versions with comparison and restore, a copy for another client and a reminder before it expires.
- Self-hosted server: an optional module site with descriptions, guides and change history (MODULES_DOMAIN, see the documentation).

## 0.3.43 – 2026-12-22

- File encryption (test accounts): before every upload the app checks with the account whether encryption is on, also on a second device; a missing key on the account stops the upload.
- Turning encryption on requires the account password, and the encryption password and recovery key must differ from it. Signing out removes the unlocked key from the device.
- Clearer descriptions of what is and is not encrypted; a warning before encrypted files are sent to AI; a note when a link is e-mailed and in shared spaces.
- Optional modules (Dances, Games, offline translator): the app installs only signed versions compatible with its release.
- Self-hosted server: encryption of settings and database backups, plus a daily encrypted backup (see the web version documentation).

## 0.3.42 – 2026-12-22

- File encryption (test accounts): choose a password (min. 12 characters), a generated recovery key, or both. The key can be saved as a .tdkey file, copied, printed on a card or shown as a QR code (with a warning – no image saving); it reaches the account only after you retype the last group of the code. The password prompt also accepts a key from a file, a photo or a PDF with the QR code.
- Account settings: a new “File encryption” category with a large state badge (on / off / locked), a description of the protection and recommendations; a missing password or key can be added later (requires the account password).
- Account settings: a new “File transfers” category – upload queue with progress and the reason for errors, history of recent uploads, “Upload now”, “Show”, “Replace file” (the tile stays, and so do its note and list) and “Delete file”.
- File names are cleaned when added: accents and special characters are replaced with standard ones, 100-character limit, Windows reserved names get a prefix.
- Upload fix: “Upload now” takes over a stuck run instead of waiting for a restart.
- Monit AI: the list of AI models loads immediately in the new-Monit wizard too.

## 0.3.41 – 2026-12-22

- “Add new”: a new “AI tools” tab (Monit AI, Outline, Learning module, translators); tabs reordered; the window opens on the last tab you used (AI tools at first), and the last tab “Structure” holds a new group and space.
- Monit AI: a new setup wizard – steps on the left (topic and scope, settings, sources, run), settings as buttons, custom message language, up to 3 extra AI source searches, model picker at the bottom; the box is created only after “Run the first check” and shows progress.
- Monit AI: a pop-up with new news (new alert level “all new ones”), read items are only dimmed, and the settings window follows the wizard order.

## 0.3.40 – 2026-12-21

- Media player: disk library – pick a music folder (mp3, flac, m4a…) and the tracks are catalogued on this device only, without uploading; import progress bar. “Send selected / all to server” buttons, icons tell disk tracks from account tracks.
- Media player: write ID3 tags into the MP3 file after editing tags (manually or automatically).
- Media player: playback history (pause time and track minute) and listening statistics; audiobooks (marked manually) resume 15 s earlier after a pause longer than 5 minutes.
- Media player: fixed double-click – playing a track in the library window and opening the library from the tile (including its upper part).

## 0.3.39 – 2026-12-20

- New box type “Literature”: collect sources with a page address, name, thumbnail and description (name, description and thumbnail are fetched from the page in the desktop app).
- Media player: a single TickDown skin; double-clicking no longer resizes the box.
- Media player: progress bar and per-track markers while adding files and uploading them to your account, with retry on failure.

## 0.3.38 – 2026-12-20

- Monit AI: pierwszy przegląd wybiera najważniejsze tematy z każdego źródła, a potem układa z nich ok. 20 pozycji (po 1–2 ze źródła); codziennie pokazuje najwyżej 10 nowych. Przyciski 👍 / 👎 przy źródłach zmieniają, ile pozycji z nich trafia do wyników. W Źródłach widać wynik ostatniego sprawdzenia każdego źródła i można ponownie przejrzeć historię.

## 0.3.37 – 2026-12-20

- Monit AI: wiadomości pochodzą teraz ze wszystkich wybranych źródeł, nie tylko z najbogatszego; strony bez kanału RSS też są czytane; źródła, które nie odpowiadają, są zgłaszane do wyłączenia. Po zakończeniu sprawdzenia dostajesz komunikat (także przy zamkniętym oknie), a najmniejszy kafelek pokazuje pasek oczekiwania.

## 0.3.36 – 2026-12-20

- Monit AI: pasek pokazuje, że serwer sprawdza źródła; możesz wybrać język komunikatów (polski / angielski / jak aplikacja); tytuły wiadomości mówią, czego dotyczą i której wersji, np. „PHP 8.3 – krytyczna podatność”. Nowy Monit przyjmuje nazwę od tematu zamiast numeru.

## 0.3.35 – 2026-12-20

- Naprawiono Monit AI w aplikacji na komputer: zapis ustawień i uruchomienie pierwszego sprawdzenia kończyły się komunikatem o niedostępnym serwerze.

## 0.3.34 – 2026-12-20

- Monit AI: do wyboru tylko tanie modele (Claude Haiku i Gemini Flash), bez trybu myślenia – niższy koszt raportów. Komunikaty i błędy są teraz widoczne także nad otwartymi oknami.

## 0.3.33 – 2026-12-20

- Monit AI: możesz wybrać model AI (albo zostawić automatyczny) i uruchomić pierwsze sprawdzenie źródeł od razu z okna Monitu.

## 0.3.32 – 2026-12-20

- Monit AI: przycisk „Wybierz wzorzec” znów otwiera okno z gotowymi wzorcami i ustawieniami zakresu.

## 0.3.31 – 2026-12-20

- Monit AI: a new, empty Monit now shows the ready-made templates right away (cybersecurity, law, health, technology, finance, career, travel, custom) – with descriptions, on the tile and in the window. After picking a template you go straight to choosing sources.

## 0.3.30 – 2026-12-20

- New **Monit AI** tile (“Tools” tab, account required): give a scope (e.g. cybersecurity) and details (Apple, Linux, nginx, PHP) and Monit picks sources, checks them on a schedule and surfaces what matters. Entries carry an importance level, a summary, “why it matters” and a suggested action.
- The AI proposes sources and every address is verified; you can switch them on or off and add your own (public pages only). Running research again suggests new sources and ones worth dropping.
- History with an adjustable period, a summary of the last month and half-year on first run, and an alert for important news.
- Turn an entry into an event, a deadline, a to-do list or a note.
- Ready-made scopes: cybersecurity, law, health, technology, finance, career, travel and custom.

## 0.3.29 – 2026-12-20

- Test accounts: encryption of files on the account (trial version) – files are encrypted on the device with an encryption password; the server sees neither their contents nor their names
- Account settings → E-mail and password: turning file encryption on, unlocking and locking it (test accounts only)
- Test accounts: resetting the account also removes the files and the encryption key

## 0.3.28 – 2026-12-20

- The “New event” window uses the settings layout: categories (General, Date and time, Details) on the left, fields on the right. Unchanged on phones – a single form.
- Test account: “Reset account content…” is no longer limited to 6 times per hour (the limit stays on regular accounts).

## 0.3.27 – 2026-12-19

- Kalendarz Google: synchronizacja nie wysyła już lekcji kursów nauki do Google. W Ustawieniach konta → Kalendarz Google nowy przycisk „Sprawdź pozostałości po lekcjach” pokazuje wydarzenia „N. Lekcja: …” wysłane dawniej i usuwa je po potwierdzeniu.

## 0.3.26 – 2026-12-19

- Harmonogram nauki → Lekcje w kalendarzach modułów: nowa sekcja pokazuje wydarzenia po usuniętych modułach nauki i usuwa je jednym kliknięciem.

## 0.3.25 – 2026-12-19

- Google Calendar: a “Sync now” button in Account settings sends a space’s events to its Google calendar and moves them when the calendar assigned to the space changes.
- Google Calendar: the class schedule (“Studies” tile) is sent to Google as separate events – every class and exam. Plan changes update the entries, new dates are added, outdated ones are removed.
- Google Calendar: “Event” tiles now sync fully – new ones, edits, moving to another calendar and removal (Trash, completed).

## 0.3.24 – 2026-12-19

- The study schedule and the course list are now two separate boxes: "Study schedule" (plan, draw cards, week) and the new "Courses" (all courses with statistics: progress, accuracy, streak, weekly minutes)
- New graphical schedule settings: mode cards with icons, toggles, round day buttons, "Avoid" tiles; select-all / select-none icons above the course list
- Suggested draw: when another course already has a few lessons behind it, courses not studied yet move to the top
- A learning module shows its creation date and – for AI modules – the materials it was built from
- Fixed double-click on tiles: it works after a tile redraw, on the study schedule, the "Learning" box and tiles without their own handling (opens settings)

## 0.3.23 – 2026-12-19

- Google Calendar: only calendars with a chosen word in the name are synced (default “tick”, e.g. “Work tick”); the others are listed as skipped.
- Events written from TickDown to Google calendars, and TickDown alerts also for events added outside the app.
- Default calendar to write to and a separate calendar for each space; “Refresh list” button for calendars.

## 0.3.22 – 2026-12-19

- Information site: https://info.tickdown.kurde.click/ (overview, downloads, changelog).
- Privacy policy and terms of use are available on the site and in the online version.
- The GitHub Pages site now redirects to the new address; update checks work as before.

## 0.3.21 – 2026-12-19

- New collecting space “Today”: it gathers today’s plans from other spaces on its own, has a “Today” tile (nearest countdown, meds, lessons, events and tasks, with limits) and a “Today” area in the tile menu.
- Collecting spaces in the sidebar as a row of icons; Settings → General: choose the space of the phone menu’s middle button.

## 0.3.20 – 2026-12-19

- Phone: the bottom menu has a middle button for your chosen space (Learn, Work or Private) and a Notes button that switches between the other general spaces; on first run you can pick what you use the app for and get example spaces (changeable in Settings).

## 0.3.19 – 2026-12-18

- List archive now also works in work-time, free-time, "In the week" and "Weekend" lists and in the studies list: the down arrow next to an item moves it to the list's archive.
- Browse the archive in a tile's settings (the "Archive" category): restore, delete, or make a new list from it.
- Settings → General → "Archive cleanup": how often (30–365 days, or never) old list-archive items and work-history days are removed.

## 0.3.18 – 2026-12-18

- New "Player" box: your own music files (MP3, M4A, FLAC, OGG, WAV…), added with a button or by drag and drop.
- Grouping by tags (artist, album, genre, year), search and your own playlists; tag editing.
- Winamp-style look: 10-band equalizer, balance, visualiser and 5 skins (classic, silver, dark, light, neon) – chosen under the palette icon.
- The full player works right in the box (from size 6×2); smaller sizes are a compact tile.

## 0.3.17 – 2026-12-18

- Phone: the spaces bar has more room at the top, dots below it, fading edges and a hint of the next board at the screen edge
- Phone: the header submenu has a circle icon and a labelled list (layout, view, files, device view)
- Phone: longer space-switch animations (520 ms, tiles slide in one by one)
- Desktop: space tabs unused for 24 hours close automatically

## 0.3.16 – 2026-12-18

- Offline translator: no more endless "Translating…" – engine errors and timeouts are reported with their cause; outdated or incomplete translator modules refresh automatically before use
- Translator window: copy icons now use the text colour (they were black on dark backgrounds)

## 0.3.15 – 2026-12-18

- Optional modules: a module downloaded incompletely (missing files) is now recognised as "changed" – it can be downloaded again, and the offline translator repairs it automatically

## 0.3.14 – 2026-12-18

- Offline translator: incomplete language modules are repaired automatically (re-downloaded with progress) instead of a "module:absent" error
- Translator window: the "Close" button is now an outline button

## 0.3.13 – 2026-12-18

- Offline translator: fixed loading of the engine and models in the app ("Load failed" error) – module files are now read through the native side

## 0.3.12 – 2026-12-18

- Offline translator: fixed the engine failing to start on the device ("could not start" message)
- Translator window (offline): a "Translator modules" panel – module status, download progress, Download / Update, "Check for updates" and "Verify files" (checksum verification)
- Module download percentage is also shown on the tile; engine errors now show their cause

## 0.3.11 – 2026-12-18

- New “Online translator” tile (Tools): server-side translation (needs an account), 11 languages – Polish, English, German, French, Spanish, Italian, Portuguese, Dutch, Ukrainian, Russian, Czech – any pair
- New “Offline translator” tile: translation on your device, no internet and no text sent anywhere; the engine and each language are downloaded separately, on demand (Settings → General → Additional modules)
- Translation history, copying the original or the translation; a double-click opens a full translator window with history grouped by day
- Tile menu “Translate…”: a copy of a box with translated content (from language, to language, engine)

## 0.3.10 – 2026-12-18

- Phone: the first menu button is now a fixed “Spaces” – it opens the last viewed space; swiping sideways switches between neighbouring spaces
- Phone / desktop view switch – an icon next to the app name (on at once for test accounts, others enable it in Settings → General)
- Settings → Advanced: diagnostic log, error log and an error report to copy or save to a file

## 0.3.9 – 2026-12-17

- Ustawienia na telefonie: nowy wygląd listy kategorii (ikony w ramkach, pole szukania na całą szerokość, większe odstępy) i arkusza szybkich ustawień, który poprawnie mieści się przy każdym poziomie detali.

## 0.3.8 – 2026-12-17

- Sharing window: the mode categories (Recipients / Content / Settings) are now listed in the left column under the active mode, and the action button is always on the right

## 0.3.7 – 2026-12-17

- Phone settings: quick toggles in the sheet (notifications, sound, quiet hours, dark theme) and a full-screen category list with separate screens

## 0.3.6 – 2026-12-17

- Nowy kafelek „Tańce”: 14 tańców (cha-cha, rumba, walc, tango, fokstrot, quickstep, samba, jive, salsa i inne), kroki partnera i partnerki na parkiecie, obroty pary, odtwarzanie krok po kroku, podkład muzyczny i ustawienia wyglądu z przyciskiem przywracania domyślnych.

## 0.3.5 – 2026-12-17

- Account and server security fixes: changing the backup address now requires your current password (and the main address gets a notification), a blocked account loses access immediately, and the limits on invitations, preview links, game nudges and snapshot restores are enforced more strictly.
- The desktop app no longer follows redirects from the account server, and files opened in the system app are copied to a private folder.

## 0.3.4 – 2026-12-16

- Guest game link: page fitted to phones – the board uses the available screen height and width, and the start overlay is no longer clipped.
- A guest opening the link sees only a "Start" button (no "Play with others", which needs an account).

## 0.3.3 – 2026-12-16

- Game link for people without an account: a "Guest link" button in the game window – the guest plays in the browser (solo or against the computer) and you set the number of games per person and in total, plus the link's validity (1–30 days).
- A guest page with a games-left bar and an invitation to create an account; expired and revoked links stop working.
- The "Guest link" window lists your links with usage and lets you revoke them.

## 0.3.2 – 2026-12-16

- Games on tiles: Snake, Tetris, 2048, tic-tac-toe, Connect 4, checkers, Minesweeper, 15-puzzle, Lights Out and Pong – solo, against the computer, on one screen or online (e-mail invitation, races on the same layout).
- New game Gems (match-3): choice of classic 8-bit or full-colour graphics, swap, match and row-clearing animations, online race.
- New game Bubbles (bubble shooter): guide line, aiming with the mouse or keyboard (← → with smooth acceleration, Shift – fine, space – fire), 8-bit or full-colour graphics, online race.
- The game icon bar in the game window is a single row with sideways scrolling.

## 0.3.1 – 2026-12-15

- New app icon: a colourful stopwatch drawn as a vector – sharp at any size (Dock, Finder, Android, PWA).
- Settings → App icon: pick the icon from thumbnails, Colour / Light / Dark mode, ready-made background gradients and a custom colour.
- Settings → Dock icon: icon type, colour scheme and hand colour chosen from swatches, badge with timer counts.
- System alerts: a red dot on the Dock icon when the app needs your attention (an invitation, something sent to you, changes to decide, a new version).

## 0.2.100 – 2026-12-15

- Block editor: a new “Page” block – a separate document inside a document, with breadcrumbs, a page list in the side panel and Markdown export. You can build multi-page documents (pages within pages).
- The block editor now works right inside the box: on large tiles (6×2 and bigger) the whole editor – toolbar, pages, search, navigation – sits in the tile with automatic saving. Smaller tiles keep the preview and the window on double-click.
- Ready-made filled documents in “Add new” → Block editor: feature tour, multi-page notebook, team wiki, course notes, trip plan, journal and weekly plan.
- Block editor: monochrome icons instead of emoji, larger task checkboxes, more spacing between rows on the tile and in the window.

## 0.2.99 – 2026-12-15

- New app icon: a notebook with a fountain pen on a purple, glossy 3D background.
- Settings → Dock → “App icon style”: 12 icons to choose from (notebook with pencil / brush, planner, checklist, stopwatch, hourglass, tiles and more). The default icon also stays when the app is closed; the others show while the app is running.
- New editors: block, hex and plain text.

## 0.2.98 – 2026-12-15

- Learning statistics: new “Statistics” button next to “Schedules” in the space bar. The window shows courses, lessons, study time, accuracy and streak overall (7 days / 30 days / all time) and details of a chosen course: lessons with state and score, topics, rounds, practice exams and recent sessions.

## 0.2.97 – 2026-12-14

- Sketch editor: tools in a horizontal bar above the canvas, buttons (Background, Save as…, Export, Close) in the footer.
- Phone: full-screen editor, tools from a single button, a separate “File” menu (save version, background, export) and close.
- PNG export with comments (markers and a list below the image) or just the image with the drawn marks; copy the image or the comments as text.
- “Save as…” saves a new version of the drawing as a separate tile.
- New “Review & mark up” button in the image and PDF preview opens the file in the sketch editor.

## 0.2.96 – 2026-12-14

- Okno „Harmonogramy” ma układ jak Ustawienia: tytuł i wyszukiwanie u góry, kategorie po lewej, przyciski na dole po prawej.

## 0.2.95 – 2026-12-14

- Okno „Harmonogramy” zawiera tabelę pór lekcji wszystkich kursów (kolizje, zbiorcze czyszczenie i ustawianie cykli, usuwanie lekcji z kalendarzy). Kurs może mieć tryb „bez stałych pór”.

## 0.2.94 – 2026-12-14

- Okno „Harmonogramy” pokazuje listę. Na kafelku harmonogramu przycisk „Przenieś pod harmonogram” zdejmuje kursom własne godziny i oddaje je harmonogramowi.

## 0.2.93 – 2026-12-14

- Kafelek harmonogramu nauki pokazuje też własne pory lekcji kursów (te z kalendarza i przypomnień), także w trybie losowym.

## 0.2.92 – 2026-12-14

- Nowy przycisk „Harmonogramy” na przestrzeniach z modułem nauki: lista wszystkich harmonogramów nauki z ustawieniami, przejściem do kafelka i usunięciem do Kosza.

## 0.2.91 – 2026-12-14

- Okno Udostępnianie ma po lewej tryby Link, Udostępnianie i Inspiracja. W Linku i Udostępnianiu kroki to: Do kogo (pole z przeciąganiem pliku CSV, lista osób z dostępem i prawami), Zawartość, Parametry. Inspiracja to jeden krok.

## 0.2.90 – 2026-12-13

- Moduł nauki wygenerowany z AI dostaje krótki tytuł dotyczący zagadnienia (AI proponuje nazwę 1–3 słowa) zamiast długiego opisu tematu. Poprawki w udostępnianiu boxów.

## 0.2.89 – 2026-12-13

- Sharing window: “Links / e-mail” and “Collaboration” now show a table of items to share – checkbox, icon and name, type and content, like the board list view.
- Links: unchecked items (a group together with its contents) are left out of the view; new items join automatically.
- Collaboration: before enabling, unchecked items stay only with you; once enabled, the checkbox decides whether an item is on the team board or “only me”.

## 0.2.88 – 2026-12-13

- A “Share for viewing” icon on tiles that can be shown to others (notes, tables, lists, calendar, projects, countdowns, learning material). Personal data – medication, voice notes, work time, learning progress – does not have it.
- View links: choose which items are included. Unchecking a group also removes its contents, and new items join the link automatically.
- Board statistics are no longer shared (in links and in Inspiration).
- Collaboration: new menu item “Only me” – an item of a shared space stays only in your account and disappears from the team board. “Show on the team board” brings it back.

## 0.2.87 – 2026-12-13

- New Sharing window (icon in the space row): a link to copy or sending by email with an open history, collaboration, and inspiration with element and link selection.

## 0.2.86 – 2026-12-13

- The bottom bar (palette) now shows only the most used items: group, Gantt, statistics, calendar, file, Markdown, note, sticky note, to-do list, scrolling phrases, week and work hours.
- Settings → General → “Palette items”: choose what appears in the bottom bar, with “Restore defaults”. Other items are still available in the “Add new” window.
- New “Sketch and review” tile: a canvas with pen, marker, arrows and shapes, an image or PDF background, and numbered comments with a task list.

## 0.2.85 – 2026-12-12

- The “Create with AI” window now uses the settings layout: categories on the left (General, Material, Study days, Additional & prompt), model, Cancel and Generate at the bottom. The same window opens from “Add AI learning” and from files or file groups.
- Drop files into the window: they appear on the board as a file tile or group, and the list shows their state and upload progress.
- New “Material” tab: what to create, amount, where to put the result, number of items and areas.
- “Study days”: no lesson assignment by default; choose your own days or add the module to a study schedule (random or manual).
- Study schedule: remove lessons of started courses from module calendars (all or selected) so they do not duplicate the space calendar.

## 0.2.84 – 2026-12-11

- Server fix: the exam page route clashed with an existing link route and PocketBase failed to start after updating to 0.2.83.

## 0.2.83 – 2026-12-11

- Short exam from a learning module: send an exam from the module menu to chosen email addresses, including people without a TickDown account. Each person gets their own link, takes the exam in a browser and clicks “Send” at the end. Results (address, status, points, grade, who has not replied) appear in an “Exam results” box next to the module.

## 0.2.82 – 2026-12-11

- Wyszukiwanie po nazwie w oknie „Dodaj nowy” i „Nowa przestrzeń” (lupa w nagłówku); precyzyjniejsze i płynniejsze przeciąganie kafelków na tablicy.

## 0.2.81 – 2026-12-11

- Licznik zużycia: pod dużym procentem widać teraz procent dopełniający – przy „pozostałego czasu” ile upłynęło, przy „upływu” ile zostało.

## 0.2.80 – 2026-12-11

- Panel boczny: oko przy Home, Kalendarzu, Pracy, Prywatnych, Notes i Nauce ukrywa przestrzeń – zostaje mała ikonka nad „Home” (przytrzymanie – „Pokaż w panelu”). Menu przestrzeni ma submenu Udostępnianie i Zakładka. Liczniki: nowa opcja procentów w widoku pierścienia i paska – ile minęło, ile zostało, albo oba z wyróżnionym.

## 0.2.79 – 2026-12-11

- **Statistics** (Account settings → Statistics): how you use the app and create content by week, month and year – active days, time in the app, launches, items created, edited and deleted (by type), completed lessons, and a comparison with the previous period. Only daily counters are stored (never item content) and they sync between your devices with an account. “Clear statistics” resets them everywhere.
- Collecting spaces “Work” and “Private” and tile areas (tile menu → “Area”).

## 0.2.78 – 2026-12-10

- The "Add new" window is organised by purpose: Counters, Daily plan, Calendar, Notes, Tools, Learning, Projects and Space – tabs with sections, every kind in one place.
- The "Learning" tab now gathers modules from packs, study materials (flashcards, tests, gaps, pairs, arranging) and studies, courses, the study schedule and the "Next lesson" counter.
- The palette at the bottom of the board has the same groups as the "Add new" window.
- 32 colour themes – 16 light and 16 dark, with a Light / Dark switch above the thumbnails.
- New background setting (Settings → Colours → Background): solid, medium or high contrast.
- Clock fonts: a choice of 10 – five widths of Open Sans and five original typefaces.
- TickDown Learn library: a module management panel for moderators (starts working after the server update).

## 0.2.77 – 2026-12-10

- TickDown Learn library (learn.tickdown.kurde.click): an "Add to TickDown" button – sign in with your TickDown account and choose a place for the module in the app: the Learn space, another one or a new one. You enter your password only in the app. It starts working after the next server update.
- The library site shows which modules you already have, and the list can be ordered by most added.
- Full modules from the "Catalog" section now load after you sign in to an account; without one you can try them on the library site.
- Fix: on a new account, choosing a starter set no longer removes a learning module accepted from a link.

## 0.2.76 – 2026-12-10

- A public library of learning modules, "TickDown Learn": a site with categories, search, filters and a description of every module, in Polish and English, also on phones. It opens at learn.tickdown.kurde.click after the next server update.
- "Try" on a module page: trial learning in the browser without an account – lessons from two topics of the module, up to 3 sessions a day.

## 0.2.75 – 2026-12-10

- Sharing a learning module in the catalog: the module is now published under the CC BY 4.0 licence – anyone may use and adapt it with attribution. The submission window says so.
- Groundwork for a public library of learning modules on its own site: categories, search and the built-in courses on the server side. The site itself will arrive in one of the next versions.

## 0.2.74 – 2026-12-09

- New "Study schedule" tile: lessons of several courses without overlaps – daily within a time window, every few days, one after another, manually or as cards to choose from for today (with "Start" and "Draw again" buttons). It takes classes, calendar events and working hours into account and measures lesson time by itself.
- Larger schedule tiles show course statistics next to the plan: progress, accuracy, day streak and minutes from the last week; 6×2 – a plan for the whole week.
- The Learn space gets a schedule straight away, set to "cards to choose from" across all courses – ready with no setup; 2×2 with 1–5 courses, 2×4 from 6 courses.
- New "Next lesson" countdown to the nearest lesson of the space's courses; lessons also appear in the calendar.
- The Learn space arranges itself: schedule and statistics at the top, then started courses, not started ones and folders; modules from other spaces are regular tiles on this board.
- A lesson can be put off with "Later" – the course waits for its next time and a started lesson is remembered.
- A space can have a short description shown next to its name above the board.

## 0.2.73 – 2026-12-09

- New look for the learning module tile: a big "Study now" button and round Pause, AI and Course settings buttons; progress as a ring with a percentage; a layout fitted to every tile size (1×1, 2×1, 1×2, 2×2, 4×2, 2×4), course status at the bottom centre.
- Module tiles 2×2, 4×2 and 2×4: choose "Daily activity" in the tile popover – study bars for the current week (Monday to Sunday; 4×2 – two weeks).
- A course with no progress yet shows what it contains: the number of tests, flashcards, cheat sheets and other materials.
- The module name stays on one line and is shortened on small tiles.
- Box settings in the tile menu have a new gear icon (different from App settings), course settings – a calendar-with-clock icon.
- A learning module link shows just the module tile in the middle of the page (4×2 on a computer, 2×4 on a phone).

## 0.2.72 – 2026-12-09

- Tile menu (right click) tidied up: all icons are monochrome and the same size; items available on the tile itself (edit, rename, type, inspiration, idea) are gone.
- Submenus ("Copy as", "Move to", "Create with AI") open on hover – no extra click.
- New "Share…" (invite to collaborate in the space, or send a copy of a learning module) and "Send link…" (preview link to a module, group or space) – also in the space menu.
- "Create with AI" gathers learning material and summary from files in one place.
- Group settings in the new layout: categories on the left, options on the right; a group with files has a "Files" category. Editing a learning module opens the course settings.

## 0.2.71 – 2026-12-09

- Send learning modules to a specific person: module tile menu → “Send to a person…” or the space menu → “Send modules to a person…”. Up to 5 addresses at once, with a short message. The recipient gets a copy of the modules – without your progress and scores.
- A recipient with an account gets an email and an in-app notice, then chooses where to add the modules: the Learn space, any space or a new one (optionally in a “From: …” folder). The parcel waits for 30 days.
- A person without an account gets an email with a “Try learning” link: for 7 days they see the course scope and get up to 3 short sessions a day – random, from a chosen topic or a tour of all ways of learning. An account created with that address sees the parcel right away.
- A view link to the whole Learn space shows all its modules, each with its own course and progress.
- The Learn and Notes spaces are personal – collaboration can't be turned on there; for learning together use a regular space with modules.

## 0.2.70 – 2026-12-08

- Share a learning module with a view link for a chosen time (e.g. a week): in space settings → Links pick the module (🎓) in the “Scope” field. In the Learn space the list also includes modules from other spaces.
- The recipient, without an account, goes through the whole course – lessons, reviews, a practice exam – and their progress is saved in their browser until the link expires. Your own progress and scores are not shared.
- In the module view, the “Download module” button saves a .tdlearn file – drop it on a board in TickDown to keep the module.

## 0.2.69 – 2026-12-08

- Automatic or manual board layout – a switch above the board (next to the tiles / list icons; in the header on a phone), separately for each space and group. Automatic layouts: newest, oldest, best fit (no gaps), by type; the Learn space also has a “Learn” layout.
- Your manual arrangement is not lost when you switch to automatic – switching back restores it. Dragging a tile in the automatic layout switches to manual with the current arrangement.
- Learn space: the “Learn” tile (active courses) and “Statistics” at the top across the full width, started and not started courses below – including modules from other spaces as board tiles (drag one onto a folder to file it there).

## 0.2.68 – 2026-12-08

- Learn space – new layout: a “Statistics” tile with learning statistics at the top (active, not started and mastered courses, lessons waiting, lesson progress, next lesson), active courses below it (nearest lesson first), courses not started further down, then folders.
- Learn space: your own tile arrangement (dragging) or adding a folder is remembered separately for phone, browser and desktop app; the “Automatic layout” button restores the default order.
- Learn space: modules from other spaces are split into “Active courses” and “Not started”.
- Fix: the “Import” button in the learning module import window (a `.tdlearn` file dropped on the board) adds the module again.

## 0.2.67 – 2026-12-08

- Learning – module export: “Save as pack…” saves a `.tdlearn` file (one file with the whole module, easy to send to someone else).
- Learning – drag-and-drop import: a `.tdlearn` file dropped on the board opens the “Import a learning module” window with the module description; after you confirm, the module goes where you dropped it or into the group you dropped it on. “Plain file” adds it as a “File” tile.
- “Learning” tab of the “Add new” window: the “Upload a file” button also accepts `.tdlearn` files.

## 0.2.66 – 2026-12-08

- Sync: the “Learning” tile in the Learning space no longer triggers the “Changes to decide” window (“Nauka” ↔ “Learning”) on a device that updated later – the name is shared by all devices and shown in the app language.
- Phone – Account settings → Usage: the account types comparison fits the screen – type buttons above the table, one type shown at a time (yours at first).

## 0.2.65 – 2026-12-08

- “Create with AI” window: the new exercise types (glossary, true / false, concept map, timeline) are now checked by default, also for people who generated materials before. Your earlier choice of the other types is kept.

## 0.2.64 – 2026-12-08

- Learning – hints: questions, gaps and “Arrange” tasks have a short hint folded under the content (click to expand), and lessons also offer the “Topic cheat sheet”.
- Fill in the gaps: choose from a few options instead of typing the answer.
- New exercises in modules: true / false with a justification (keys T / F), timeline (put events in order, dates shown after checking), concept map (a concept with several features) and a glossary of the whole course.
- Course: spaced repetition – wrong questions and flashcards come back after 1, 3 and 7 days; practice exam – random questions, a time limit and a score at the end.
- Course settings: study every N days or on chosen days of the month, choose the topics to learn, module description (short and long), author, category and course length.
- Learning modules have a version number (“learn 0.04”) – a pack from a newer TickDown version is recognised and does not break on loading.
- A learning module can be saved as a pack file and submitted to the materials catalogue (test stage); published modules are in the “Learning” tab of the “Add new” window → Catalogue.

## 0.2.63 – 2026-12-07

- Account: a new account without an invitation is active right after confirming the email address (up to 5 new accounts per day – the next ones wait for approval). Such an account gets the “Free” type: the same limits as Standard, without AI learning generation in TickDown – you can still copy the prompt into your own AI chat.
- Account settings → Usage: the account type comparison now also shows the daily Learn with AI limit (Standard 3, Extended 10, Trusted 20 requests per day).
- New “Learning” tile: a list of started courses from all spaces – the nearest lesson on top, state, progress, ▶ learn, settings and a jump to the course. The Learning space gets it automatically.
- Table: sorting with the arrow in a column header (numbers, dates, times, text) and No. numbering – sorting by No. restores the manual order; the numbering can be included in copies and exports.

## 0.2.62 – 2026-12-07

- Table: double-clicking anywhere on the tile (cell, header, toolbar, border) opens the large table window – like other boxes with an editor.
- Table: when you resize a column by hand, the columns to its right adjust to the box width so the whole table fits (on release – optimally, with the lowest rows).
- Table: select multiple cells – by dragging, Shift + click or Shift + arrows; ⌘A (or the table corner) selects the whole table.
- Table: ⌘C / ⌘X / ⌘V on selected cells – the copy pastes into Excel (cells) and into Word / e-mail (a bordered table); a grid from a spreadsheet pastes from the selection corner, a single value fills all selected cells. Delete clears the selected cells.

## 0.2.61 – 2026-12-07

- Table: double-clicking the tile (also a cell) opens the larger edit window – right in the same cell.
- Table: copy buttons side by side – “Excel” (cells for a spreadsheet), “Word” (a bordered table for Word and e-mail) and “MD” (a Markdown table).
- Table: column widths change by dragging the header edge and no longer change while typing – rows adjust their height to the content. New “Equal column widths” and “Fit optimally” buttons (widths chosen so rows are as low as possible).
- Table: a “+” in the column header adds a new column to the right; a bigger column drag handle.
- Table: menus (e.g. “Download”) in the editor window now show above the window and can be used.
- Table: tile sizes 2×2, 3×2, 4×2, 5×2, 6×2 and 3×3, 4×3, 5×3, 6×3.

## 0.2.60 – 2026-12-07

- Phone – a new bottom menu: Start, Notes, Learn, Calendar, Settings. “Notes” always opens the Notes space, “Learn” the Learn space. On any other space the “Start” button shows its icon and name, and tapping it returns to the spaces overview.
- Phone: the app remembers where you left it (a space or the overview) and returns there on the next start. The space picker opened from the name in the header now slides in from the top.
- Learn space: modules from other spaces can be filed into folders of this space (folder icon on a module tile) – your own learning folder structure, while the module stays in its own space.
- Calendar: a studies tile with sync shows separate “Classes” and “Exams and tests” layers – each can be turned off.
- Studies: items with a due date on the studies tile list create “Deadline” tiles on the board and in the calendar; with a subject name in the text – with that subject’s icon.
- Several tiles at once: ⌘ / Ctrl / Shift + click or “Select” in the tile menu, then “Group into a folder”, move, copy or delete the selection.
- Group menu: “Ungroup” – the contents go one level up and the folder disappears.

## 0.2.59 – 2026-12-06

- A new “Usage meter” tile: how much time is left (or has elapsed) of a period – a week, a month, 7 days, a 5 h session – counted from the start of the period or from your own start moment. It can track two periods at once, e.g. a 5 h session and a week. On a 1×1 and 2×2 tile the shorter period is shown as a ring, bar, time or battery, the longer one as smaller info; on a 2×1 and 1×2 tile both side by side in different colours. A session ends with a notification, “New session” starts it from now.
- A new “IP calculator” tile: an address with a mask → netmask, network address, broadcast, first and last host, host count – in decimal and binary. Subnetting, VLSM, range → CIDR, IPv6 and warnings about addresses that may cause trouble.
- The calculator has a simple form: digits and four operations, bigger buttons, no tape – a switch in the result field.
- Folders with their own icon show it in the middle of the folder, with the contents below. New topic icons (science, humanities, technology, business, arts, sport, everyday life) – in the group window and for study subjects.

## 0.2.58 – 2026-12-06

- Studies: subject folders are created right after adding the tile (wizard, palette, starter set, .ics import) – no need to save the plan first.
- Studies plan window – new “Subjects” category: all subjects and their folders in one place. For each subject: folder on / off, folder state, Open, Restore from Trash or New folder; in bulk – all with / without a folder.
- Subject folders can sit on the board next to the tile or together in one “Subjects” folder – the board stays tidy.

## 0.2.57 – 2026-12-06

- Study plan: each subject has its own icon and colour – shared by all classes with the same name (e.g. a lecture and exercises). When the plan is saved, a subject folder in its icon and colour appears next to the tile – for notes, files and lists (you can turn this off in the plan window → General).
- The calendar on the “Studies” tile shows 5 hours and scrolls for the rest; once an hour the current hour is placed at 1/3 of the height. A new 4×4 size – a schedule with about 10 hours in view, also outside class days. The 2×2 tile has a new “day calendar” layout.
- After the subject name in the calendar: the date of an exam or test, and if there is none – the next event from the subject folder, its status, to-do list progress or the number of items in the folder.
- A new “Status” tile (1×1, like a folder): a state icon – a click changes the step, the tile colour is the icon frame. Sets: Traffic light (OK, warning, danger), Approval, Priority, Progress and Work stage.

## 0.2.56 – 2026-12-06

- “Studies” 4×2 tile: the class schedule shows only the days that matter – weekdays for full-time studies (Mon–Fri, Saturday and Sunday only when they have classes), the session weekend for part-time studies (Friday only when it has classes).
- A “Week / Day” switch above the schedule (“Weekend / Day” for part-time studies) – the single-day view shows classes with times, room and teacher. The tile remembers the choice; it is also in the plan window → General.
- The ‹ › arrows go to the previous / next week, the nearest session weekend with classes (weekends without a session are skipped) or class day; clicking the date returns to today.

## 0.2.55 – 2026-12-06

- Import and export of iCalendar (.ics) files for “Calendar” and “Studies” tiles: from the tile menu, the calendar settings and the studies plan window. Exporting a studies plan saves all classes (with rooms), tests and exams – ready to open in another calendar.
- Importing a university timetable: the subject, class type (lecture, exercises, language class…) and room are recognised from event names, and classes are arranged automatically into session weekends or weekly classes (missing dates as cancelled). Exams and tests go into the plan as separate dates or as a mark on classes.
- Before importing: rename subjects, merge similar names (suggestions for typos and different spellings), skip selected ones, and check the file – repeated, past and overlapping events, events without a name and other notes. A preview shows the plan that will be created.
- An .ics file dragged onto the board opens the import window – into a new or existing calendar or studies plan, with adding it as a plain file as one of the options.

## 0.2.54 – 2026-12-06

- New “Studies” tile (counters): a class timetable for full-time and part-time studies. Classes with hours, room and teacher, repeated weekly (or every 2–4 weeks) on chosen days between dates, or on chosen session weekends. Exams and tests as separate dates or as a mark on specific classes.
- “Studies” tile during classes: 1×1 – the current class with a countdown to its end or its hours (swap on hover or in settings), 2×1 – the current and next classes, 2×2 – today's plan or the current class with a to-do list, 4×2 – the week of classes and “Studies” / “Outside studies” lists. On days without classes – the date of or time until the next class; on 2×2 and 4×2 also the time until the next exam or test.
- Classes, exams and tests can appear in the space calendar – choose when adding the tile and later in its settings. A new space from the “Learning” sets (pupil, student, exams, languages) gets a studies tile with a calendar right away.
- Notifications when classes start, at breaks and when the class day ends.

## 0.2.53 – 2026-12-06

- New “Table” tile (Notebooks): columns and rows edited right on the tile, drag rows and columns, sorting and swapping columns with rows. A totals row calculates the sum, average, minimum, maximum, median or count. Import and export: CSV, TSV, JSON, Markdown, HTML and Excel (import also ODS); paste a range from a spreadsheet straight into the cells.
- Phone: tap the space icon or name at the top to open a list of spaces and switch quickly – as a list with icons and names or as board thumbnails.
- Phone: at the end of the space header there is a tiles / list switch (the list view now works on the phone too) and a “Files” icon that opens the files window.
- Every space always keeps one empty row with “+ Add new” below the last tile – also with many tiles on a computer.
- Fix: with many tabs the tab bar no longer overlaps the tiles / list switch and the mini window switch.

## 0.2.52 – 2026-12-05

- Learn space: a new “Learn” button in the sidebar below “Notes”. Add learning modules and groups of modules on its board; above the board you see the learning modules from all other spaces – click one to open it in its space. The button can be hidden in Settings → General.
- To-do lists – archive: the down arrow next to an item moves it (with its sub-items) to a collapsible “Archive” below the list. From the archive you can restore or delete an item, turn the whole archive into a new list or delete everything at once. Archived items don’t count towards the list progress.
- Wider space tabs and more room between the tabs and the tiles / list switch.

## 0.2.51 – 2026-12-05

- Space as a list: a tiles / list switch next to the tab bar. The list shows a tree (folders expand with an arrow), sorts by custom order, name, type or content, and each row has the box colour, the palette icon and the same icons as the tile (settings, history, Trash).
- List: drag rows to reorder, drop into a folder or pull items out of a subfolder one level up – also onto the path above the board and the sidebar.
- Dominant colour on tiles: a strip in the box colour, placed according to the space style (left, top or right).
- 1×1 folder: name at the top left, folder tab on the right, room for colours at the bottom. A new group starts as a 1×1 folder, a group of several dropped files as 2×1.
- Files: the tile appears right after dropping, with an upload progress bar, a “Waiting to upload” note and a “Retry” button when the upload fails; a group shows the progress of the files inside.
- Files: sharper thumbnails matched to the tile size and proportions; when there is no good thumbnail – a file type icon. Choose thumbnail or icon per tile, per space or for the whole app. A tooltip with the full file name.
- Account settings → Usage: today’s “Learn with AI” requests and the daily limit.

## 0.2.50 – 2026-12-04

- Learning with AI from files: fixed generating from larger files (e.g. a lecture PDF) – the server rejected material longer than about fifteen thousand characters.
- Clearer generation errors: material too large, no network or the server’s response code instead of the generic “Could not generate the pack”.

## 0.2.49 – 2026-12-04

- Files: select several File tiles (⌘ / Shift + click) and use a menu for the selection – move, copy, the Files window, learning with AI, Trash.
- Tile menu: new “Move to” and “Copy to” submenus (spaces and folders, “More…” opens a picker); the Files window gets a “Copy to…” button.
- Folder: a 1×1 group looks like a folder icon with the item count and quick colour choice.
- Account settings → Usage: clearer bars (values aligned with labels, limits without a bar in their own group) and a new “Backups, history and saving” column – every account-type limit is now visible.
- Learning with AI from PDF files: instead of the generic “Could not generate the pack”, the app shows the model provider’s reason and separate messages for a rejected file and for material that is too large.

## 0.2.48 – 2026-12-04

- Clicking the account name in the sidebar (on a phone – Settings → account) opens Account settings. Further accounts are tabs at the top: a click switches the account, “＋ Add account” adds another one.
- New categories in Account settings: “Sign out” and “Home screen” – choose whether the “Home” button shows all spaces or the chosen space straight away. By default Home shows tiles of all spaces.
- On a phone Home has two views: small tiles (default) and a list.
- On a phone there is a palette icon next to the space name at the top – change the space’s look (style, theme, font).
- The calendar on a phone fills the whole screen, without the description and frame; spaces are picked in a single row of icons instead of several lines.
- Learning on a phone: the lesson window fills the screen, with a learning menu at the bottom – lesson progress, back to the app, settings, “Later”, “Skip” and “Next”. Fixed unreadable vertical text during a lesson.

## 0.2.47 – 2026-12-04

- You can install the web version as an app: Settings → General → “Install app” (on a phone – Settings in the bottom menu). TickDown then opens in its own window with an icon on the home screen or in the Dock, without an address bar, also offline. On iPhone and iPad the app shows how: Share → “Add to Home Screen”; in Safari on a Mac: File → “Add to Dock”.
- The installed app updates itself, just like the website – a new version downloads in the background and a pop-up offers to reload.
- The system bar on a phone takes the background colour of the chosen theme.
- Fix: on a phone the items in the settings sheet (App settings, Account settings, Sign out) work again.

## 0.2.46 – 2026-12-04

- Offline work in the web version: after the first visit the app stores its files in the browser and opens without a network – also after closing the browser and reloading the page. You can keep working and learning, and changes are sent to the account when the internet is back.
- A new app version on the server installs in the background – a “new version” pop-up offers to reload.
- The status bar shows the connection state: “Offline”, the number of changes waiting to be sent, or sending; on a phone – a small pill above the bottom menu.
- Learning on two devices (e.g. a phone and a computer without internet) no longer loses progress: completed sessions, scores, rounds and test attempts from both devices merge after syncing, and an ongoing lesson doesn't get mixed with the other one.
- PDF and Office previews, saving recordings as MP3 and the built-in courses also work offline.

## 0.2.45 – 2026-12-03

- Voice note – a new tile in the “Notebooks” tab of the “Add new” window and in the palette: short recordings from the microphone in one box. Record with the red button on the tile, play back, rename (click the name), delete and download as an audio file – in the recorded format (M4A / WebM), MP3 or WAV. A new recording gets the date and time in its name.
- Recording length and the number of recordings depend on the account type: Trial – 10 s, 2 per box, 10 per account; Standard – 30 s, 5, 20; Extended – 1 min, 10, 50; Trusted – 5 min, 20, 100. Recordings in the Trash count too. The limits are shown in Account settings → Usage.
- Recordings sync with the account like files. On macOS the app asks for microphone access at the first recording.

## 0.2.44 – 2026-12-03

- New “Work” tab in the “Add new” window: the Work card – a task as in an IT, marketing or design team. It has an owner, related people, a description, priority, a due date and a timeline: opened, every change, follow-up entries, due date and closed. Change the status with one click on the tile. 10 ready templates with a description outline: new feature, bug, tech debt, release, incident, campaign, article, social media, UI / UX design and branding.
- People list of a space: people you share the space with appear on it by themselves, you add the others (name, role, e-mail). Work cards pick people from this list, and each person shows the number of their open cards. A copy of the list takes only the added people.
- Kanban: a tile with tasks in columns – any items of the space and its groups. Drag cards between columns and combine them into groups (the same as on the Gantt chart); a ticked list, a completed event or a closed work card moves to “Done” by itself. Set columns, WIP limits and the layout in the Kanban window.
- Notepad editor window (sticky note, note, Markdown, “Data”, calculation sheet) – double-click the tile: line numbers, find and replace, indentation, hidden characters, side preview, undo / redo, status bar.
- Markdown on the tile is edited like formatted text – with shortcuts, while typing (e.g. “# ” makes a heading) and from the “/” menu; Markdown source – in the editor window.
- The file tile shows the beginning of the content (text, code, Markdown, CSV tables, JSON, YAML, XML); the Markdown file preview has Preview / Text tabs.
- The “Aa” icon changes the font size for the whole tile type at once.

## 0.2.43 – 2026-12-03

- Settings → Diagnostics: a diagnostic log that helps find out why list items disappear (to-do lists, shopping, “Work time” / “Free time”, “Weekdays” / “Weekend”) when using several devices. It records every disappearing item with its cause (change on this device, account version and the device that wrote it, list settlement, undo), sending a version with fewer items, and conflicts. The log stays on the device; it can be copied or saved to a file.
- Changes to decide window: each entry has a collapsible “Diagnostics” section – device and account versions, the device that wrote the account version, list item counts and items missing on each side, with copying.

## 0.2.42 – 2026-12-03

- Work hours and Week / weekend: the tile layout follows its size – 1×1 and 2×2 show just the clock (the list is behind an icon on the bar), 4×2 shows the clock on the left and the list on the right, 2×4 the clock on top and the list below. A new work-hours counter starts as 4×2 with the list, also with the analog clock from the templates.
- Signing in with “Merge”: work history and the work list from the computer no longer disappear when the same space exists on the account – entries from both sides are joined into one list and one history.
- Phone: the space button in the bottom menu shows the space name, e.g. “Notes”.

## 0.2.41 – 2026-12-02

- Box history in shared spaces: box window → “History” shows up to 20 previous versions from the last 30 days, each with who saved it. A new version starts after a pause in editing, every 10 minutes of writing and after a change by another person. People who can edit can restore a version or turn it into a new box.

## 0.2.40 – 2026-12-02

- Shared spaces: after joining you are no longer asked how to connect the work list – there are two lists right away, “Team” and “Mine”, with a switch in the header.
- On a work list item: the down / up arrow moves it to the other part of the list (Work time ↔ Free time, Weekdays ↔ Weekend), and in a shared space the right arrow moves it from the team list to yours, the left arrow – from yours to the team list.
- Font size (small / medium / large) separately for lists, lists of working-hours and week timers, notes, and data, calculations and file previews. Change it with the “Aa” icon on a tile (for the whole type in that space), in space settings, or in Settings → Look – for the whole app or a chosen space.
- The Markdown tile no longer has a formatting toolbar – format with shortcuts (⌘B, ⌘I, ⌘K), while typing and with the “/” menu.
- An empty board cell only reacts to the “+ Add new” label, not to a click anywhere in the cell.

## 0.2.39 – 2026-12-02

- Box history: every box’s settings have a new “History” tab with previous versions – preview the differences, restore one or copy it as a new box next to it. A new version starts after a pause in editing, every 10 minutes of writing, after a big change at once and after a change on another device. The number of versions depends on the account type (Standard 2, Extended 5, Trusted 10); you can lower it in Account settings → Snapshots.
- Safer sync: a write based on an older version (e.g. from a tab left open for days) no longer overwrites newer changes in your account – the app first downloads the newer version and merges the changes.
- Several TickDown tabs in one browser no longer undo each other’s entries.
- Empty board cell: clicking anywhere in the cell opens the “Add new” window, not just clicking the label.
- List font size (small / medium / large) – for the whole app or for a chosen space; quick change with the “Aa” icon in a list tile’s menu.
- Shared spaces: move work-list items between the team list and your own list with an arrow.

## 0.2.38 – 2026-12-02

- New “Notes” space – a place for a few lists and notes at hand, made for use on your phone. It starts with four modules: a to-do list, shopping, a sticky note and a note. On a computer its board is a centred column of four tiles – just like on the phone. The former “mobile” space is now called Notes.
- Sidebar: a new “Notes” button below “Calendar” (creates the space if it doesn’t exist yet). You can hide both buttons in Settings → General → Sidebar.
- Working-hours timer: the list is now split into “Work time” and “Free time” (instead of Today / Later); the part matching the current time comes first and new items go there.
- Sync: when several items or a whole space disappear from a device at once without going through the Trash (e.g. after data was overwritten by an older copy), the app asks whether to delete them from your account too or restore them – instead of removing them on all devices right away.

## 0.2.37 – 2026-12-01

- Interchangeable lists have one switch that stays in place: team list / mine (shared spaces), Weekdays / Weekend (week timer) and – in the list window – All / Today / Later and All / Weekdays / Weekend. A new item goes to the selected part of the list, and the switch no longer moves when you change lists.
- Learning – new “Arrange” notebook: put words into a sentence or process steps into the right order (click or keys 1–9).
- Learning – courses in rounds: after the whole path you see your score; below the pass mark (85% by default) another round starts, and after the required number of passed rounds the course is mastered. Set the pass mark, rounds, level and skipped exercise types in the new course settings window (also from the lesson window).
- Learning – “New with AI” / “Level up”: a new module generated from the current one – easier, at the same level or harder.
- Learning packs: a cheat sheet for the whole course (a “Summary” session at the end of the path) and “Fact of the day” – a short tip that changes once a day.
- Learning with the keyboard: in a quiz, letters a–d pick an answer, Enter confirms and moves on; in pairs – a letter and a digit.

## 0.2.36 – 2026-12-01

- Shared spaces: the work list of a working-hours timer (and the topics of a week timer) now reaches the team. Everyone except the owner first sees the team list greyed out and chooses “Use this list” or “My own list” – you can change it later with the switch in the list header. Late arrivals, overtime, history and reports are available to every team member and stay personal; only items you ticked off yourself go to your history.
- Shared spaces: “Due” tiles (from list item due dates) and file thumbnails no longer disappear for other people.
- Phone: a new bottom menu – Home, Space (on first start a “mobile” space with a to-do list is created), Learning (modules from all spaces), Calendar and Settings. The Small / Medium / Large level of detail shows 4, 3 or 2 tiles across the screen; below the last tile there is always an “Add new” row.
- The screen layout (home screen, sidebar, grid, level of detail) is remembered in your account separately for phone, browser and app – a second phone or computer of the same kind looks the same right away.

## 0.2.35 – 2026-11-30

- The “Inspiration” of the “Allowance per period” counter now also credits the author of the idea – the teasing counter (10 a day, but 30 a month) that started it all.

## 0.2.34 – 2026-11-30

- A new “Allowance per period” counter: how many times a day, week, month or year – e.g. 3 stretches a day or 4 smiles a week. Your own topic, icon, amount and frequency, plus an optional second total limit (e.g. 10 teasing remarks a day, but 30 a month). Tapping an icon on the tile uses one up, tapping a used one gives it back; link a list and every new item uses one up by itself. 15 ready-made suggestions to start with – sports, office and everyday life.
- Account settings → Beta info: the version number, what's new and update checks in one place. On the Mac you can set up a permanent app signature once – after an update the system no longer asks again for keychain access.
- Google Calendar touches the keychain less often (refreshing access no longer saves it every time), so there are fewer system prompts after an update.
- Restarting after an update on the Mac waits until the previous version has closed – two versions never run at once.
- In the tile and space menus the “Copy as” submenu arrow is now on the right.

## 0.2.33 – 2026-11-30

- A new occasional box – Christmas: pick an animation (Santa, dancing reindeer, the Green Grump) with a background matching the animation or in your theme colours, and a countdown to Christmas Eve or Christmas Day; at Christmas the tile sends its wishes. 1×1 and 2×2 – animation with a countdown, 4×2 – animation and a Christmas to-do list. Until Christmas the app reminds you about it with a window where you can add it to a board of your choice right away.
- New notebooks: “Calculations” (each line is a calculation with its result next to it – variables, percentages, sums, times like 17:30 − 8:15 and dates like “today + 14 days”) and a “Calculator” with a keypad and a tape of recent results.
- A new “Data” notebook for CSV, JSON, XML, YAML, TOML, INI and .env files: validates them (errors with line numbers), formats them to a standard, converts between formats, previews them as a table or a tree and saves them to a file.
- Data file previews on the “File” tile: JSON, YAML, TOML, XML and INI as an expandable tree with search, CSV, TSV and iCalendar as a table with sorting and a filter.
- Markdown like in Notion: formatting as you type, a “/” menu, heading shortcuts, tables with row and column editing, and collapsible headings.
- Menu bar on the Mac: new menu layouts – tiles of the nearest timers or “Today” with the task list from working hours, with a choice of tile style (list, two columns, large tile).
- After switching to a lower account type, extra snapshots disappear only at the time of the next full snapshot, and Account settings show when that will happen.

## 0.2.32 – 2026-11-29

- The “Event” tile has a new layout: a smaller illustration, below it a large countdown to the start (while it is on – to the end), and buttons underneath: mute the alert, done (the event leaves the calendar and can be restored), change the date in a calendar popup (like on a list item) and stack.
- Event stacks: “Gather” collects all events on the board into an automatic stack – the nearest on top, past and done ones at the bottom, and new events on that board join it on their own. An event dropped onto another one makes a separate stack.
- An event stack tile shows 2–3 illustrations with arrows – the chosen event grows and shows its date, countdown and buttons below.
- Stack settings (events and sticky notes): a table with icon, name, date and a checkbox – checked ones are in the stack, unchecked ones stay outside; “Gather all” and “Spread”. Sticky notes also get a “Gather” icon.
- AI generation: right after “Generate” a “Generating with AI” tile appears next to the files with time and progress; the finished material takes its place, and a failure can be retried from the tile.
- The Mac app installs updates by itself – “Install” in the new version notice downloads it and restarts the app (works from this version on).
- New Settings → Notifications and alerts tab: alert volume and repeats, plus quiet hours (no sound and no system notifications).
- Icons: a new “Colourful” style (colour emoji) next to single-colour icons and white icons on a coloured background, plus a custom icon colour.
- Account settings are now organised in tabs: Usage (with a comparison of account types), E-mail and password (change your password and e-mail address, a backup address for account recovery), Files (used space by file type), plus Google Calendar and User ideas. Keyboard shortcuts have their own tab in Settings.

## 0.2.31 – 2026-11-29

- “Create with AI”: a new “Send whole files” option – PDFs and images go to the model as originals, so the AI also sees page layout, tables, charts and scans. Off by default; the window warns about higher usage.
- AI generation on the server now also supports OpenAI (ChatGPT) models – alongside Claude and Gemini.
- Fixed reading text from PDFs: a correctly read document no longer ends with an error message.

## 0.2.30 – 2026-11-28

- Dropping a file onto another file creates a group – both files go into it and the group takes the target file’s place.
- New “Create with AI” window for files: before generating you choose the output language, level, scope (cheat sheet, flashcards, test, gaps, pairs), amount of material, the AI model and where the result goes – a group next to the files or a new space. Without an account you can copy the prompt into any AI chat and paste the answer in the same window.
- Summary from a file or a group of files (tile menu, file window, “Files” window): a summary (short, medium or detailed), a schedule as a Gantt chart, calendar events, and roles and responsibilities – you tick what should be created.
- The schedule from a summary creates a new Gantt space or a Gantt group next to the files – with phases, tasks in working days, links and a milestone; you can set the project start date yourself.
- The Mac app asks for keychain access less often after an update.

## 0.2.29 – 2026-11-28

- Files on the board: drag a file from your disk onto the board – a "File" tile with a thumbnail appears; several files at once or a folder go into a new group, a file dropped on a group goes into it. You can also add files from the palette ("File").
- Click a file tile to preview it: images, video, audio, text and code (with search), PDF (pages and search), Word (.docx and .doc), Excel and CSV (sheets as a table), PowerPoint (every slide, approximately), OpenDocument files and the contents of ZIP archives.
- From the preview, save the file to Downloads or open it in your own app (desktop app; TickDown does not open programs or scripts).
- On the Mac, thumbnails and previews also for older formats (.ppt, .xls) and Keynote, Pages and Numbers files – via the system Quick Look.
- Files on your TickDown account: they go to the server and are available on all your devices – another device downloads a file only when you open it. Limits depend on your account type (the largest file and file storage – Account settings).
- A file works like any other item: a row on a Gantt chart, an item on a to-do list (click to preview), and a note or a list next to the file – on the right of a 4×2 tile, in the preview window or as a separate tile.
- The "Files" window: all files from your spaces and the Trash in one place – sort by name, size or structure, search, see how much space they take; move, group, add to a list or delete the selected ones.
- Learning with AI from files: create study material from PDFs, documents and presentations (the file tile menu or the "Files" window).

## 0.2.28 – 2026-11-28

- Undo / Redo: ⌘Z and ⇧⌘Z (also in the Edit menu) undo and redo the last 10 changes on your boards – moving, deleting, editing, adding items.
- Backups: export spaces to a `.tickdown` file (optionally encrypted with a password) and load them back – added to or replacing the current ones.
- Snapshots: your TickDown account keeps copies of its state on the server; in Account settings you can see what changed and restore everything, chosen spaces or a copy alongside.
- The Trash empties itself according to your account type – oldest items first.
- Ideas: a new Settings tab – suggest a layout, a new tile kind or content, attach your own layout, star other people's ideas and try an attached layout yourself.
- To-do lists: nested lists – an item can be a separate list (n/m progress, click to jump to it); a tile dropped on a list becomes a link item; a new list starts with three items.
- Pick a list item's due date in a new popup with a large month calendar – your choice saves itself.
- Calendar of all spaces: space buttons at the top show or hide events from chosen spaces.
- Gantt chart tiles get more sizes (from 3×2 to 5×4).
- "Copy as" → "Image" (Mac app): the tile goes to the clipboard as a PNG image.
- Credits: author descriptions can be corrected without waiting for a new app version.

## 0.2.27 – 2026-11-27

- Calendar: a new "Calendar" button in the sidebar (below "Home", which now has a house icon) opens the calendar of all spaces full screen. Week view by default; there is a new year view – 12 months on one screen, days with events marked with a dot, click a day or a month to open it. Large calendar tiles (6×2 and bigger) get the year view too.
- Home now shows only spaces. Large tiles: numbers next to a smaller board preview; small tiles: the nearest end and list progress; list view: space statistics in one line.
- Home and the calendar get a statistics bar for all spaces at the bottom – just like on a board.
- Delete buttons look like the other buttons, without a bright red background.
- Sticky notes: a new sticky note is 1×1 by default and gets a colour different from the notes already on the board.
- "Copy as": a list item due on a date (without a time) shows the right day.

## 0.2.26 – 2026-11-27

- "Copy as" in the tile and space menu: Markdown or formatted text (pastes with formatting into text editors and email). Each kind copies in its own way: lists with checkboxes and due dates, tests and gaps with an answer key, flashcards and Gantt as a table, a calendar as a plan of the visible week or month. A calendar and an event can also be copied as iCalendar.
- Calendar: pasting content into another calendar adds the events instead of replacing the existing ones; "Event" tiles from the same space are copied too. You can paste iCalendar text into a calendar.
- Inspiration: every module and kind of space shows who suggested the idea and how the module changed (tile or space menu → "Inspiration…", the wizard, starter sets, Settings → General). When signed in, you can send the author a thank-you – they get an email.

## 0.2.25 – 2026-11-27

- Learning with AI: a new "Add AI learning" button under "Add new" in the sidebar opens the learning pack window with the AI prompt right away. When the server has no model keys yet, a "Coming soon" note replaces the model picker – you can still copy the prompt into any AI chat.
- Sticky notes: 6 colours in the bottom-left corner for a quick paper change, the title in the same font as other tiles, a shorter default name ("Sticky 1"). Drop a sticky note on another one to make a stack – browse it with ‹ › and use "Spread the stack" in the tile menu to lay it out again.
- 4×2 and 6×2 calendar in month view: the month on the left, the event list on the right; click a day to list events from that day.
- Due dates of to-do items show up on the board as "Deadline" tiles and in the calendar; a new "Dates" section in space settings.
- The week counter has a topic list "Weekdays" / "Weekend" with history and a report; work history gets "Today" and "Later" items.
- Deleted items go to the Trash (together with group contents) and can be restored from there. Account matters and the Trash live in a separate "Account settings" window.
- Menu bar: counter and space icons match the app – monochrome or colour.
- The web version starts faster – straight from the copy on the device, without waiting for the server.

## 0.2.24 – 2026-11-26

- Learning with AI (test phase): in the "Prompt for AI" window a signed-in account can pick a model – Claude or Gemini – and click "Generate". The learning pack is created on the TickDown server and loads by itself, with no copying of the prompt or pasting of the answer.
- Generation has daily limits. When a limit runs out, the app shows "No limits left for this period" with a countdown to the refresh; the model comes back on its own.
- Generation can run in the background – you can close the window and the finished pack lands in the packs window.

## 0.2.23 – 2026-11-26

- Sidebar: drag the divider to change its width (double-click restores the default); each space has a share icon – coloured when the space is shared; no item counts next to the names
- Share (formerly “Team”): a new icon and limit bars – shared spaces, people in a space, joined spaces
- The app version is shown under the app name in the sidebar (“beta · v…”)
- New accounts (beta): after confirming the address, a short form for the administrators; an account awaiting approval can ask for invitations
- Signing up with an invitation: the account becomes active when you click the link in the email – the person who invited you gets an activation message
- Invitations: copy the activation link or send it yourself (e.g. via a messenger), and the list shows whether the person has created an account and whether it is active yet

## 0.2.22 – 2026-11-26

- Account invitations: when the server cannot send the email, the app says so instead of “Sent” – the invitation stays valid
- The number of available invitations refreshes when you open Settings – new invitations granted by the administrator show up without signing in again

## 0.2.21 – 2026-11-25

- Team: invite people to a space as editors or viewers – everyone sees the same items and changes show up for others after a moment (space settings → Team)
- In a shared space lists merge item by item, everyone turns alarms on for themselves, and work history, learning scores and dose confirmations stay private
- Trash and history of a shared space: restore items deleted or overwritten by others in the last 30 days; medication is shared only after consent, copying out of the space is allowed by the owner
- View link: show a board or a group to someone without an account – read only and until the date you choose, with encrypted content; a list of links with open counts, extending and revoking (space settings → Links)
- The same content on the computer and in the browser: changes from both places merge by themselves, and when the same item was changed in two places, the “Changes to review” window shows the differences – keep one or both versions
- Signing in with local work: choose which spaces to merge with the account, on board thumbnails
- Account type and limits are shown in the status bar and in Settings → Account
- Reminders in one window: several pending things (lessons, doses, lists) instead of many pop-ups; the medication window also shows unconfirmed doses from the last day
- Learning modules: a course from a pack is a group with its own course – several modules on one board
- A space dragged onto another in the sidebar becomes a group in it
- Monochrome icons by default (colourful – Settings → Appearance), short sounds in flashcards and quizzes (can be turned off)
- You can also move the app window by the header of an open window and by the sidebar; double-click maximises it

## 0.2.20 – 2026-11-24

- Faster sign-in: signing in from a new device or network (e.g. your phone) no longer takes up to 15 seconds
- Web version: after you tap “Sign in” you immediately see that sign-in is in progress, then that your account data is loading; if the server doesn't respond, you get a message and “Try again”
- The web version starts faster, especially on mobile networks; on a phone the sign-in window has larger fields and buttons and doesn't move when the keyboard hides
- Sign-in window on the first launch of the desktop app: sign in or choose “Work locally”; 5 sign-in panel colors to choose from
- “Add account” button on the left, above the user name
- Working hours: the “Late”, “Overtime” and “Report” buttons are always at hand – at work, after work and on days off
- Working hours: a work list (to do and done) next to the clock on horizontal tiles; you can also show it as a separate tile
- Deadlines in to-do lists: a day and optionally a time, colored “overdue”, “today”, “tomorrow”
- Web version on a phone: a 3–4 column board and a menu at the bottom of the screen

## 0.2.19 – 2026-11-23

- TickDown account in the app: sign in with the same account as in the web version, and your boards, lists, notebooks and archive stay the same on the computer and in the browser
- On the first launch of the new version you choose: sign in, create an account, or use the app locally – you can add an account later
- Creating an account in the app and in the browser: after you confirm your email address, the account starts working once the administrator approves it; people with an invitation get their account right away
- Invitations: if you have a quota, you can invite friends from Settings → Account (the link is valid for 14 days)
- Several accounts on one device – the account panel on the left, above Settings: account list, switching, local work; each account has its own data
- When an account already has data, the first time you open it on a computer you choose: download from the account, upload the computer's data, or merge – your local work stays untouched
- Security: you're signed out after 14 days without use and asked for your password again every 90 days

## 0.2.18 – 2026-11-22

- The “Study” window is now split into sections: ★ Favourites (star on a pack tile), Recommended, Languages, Computing, Management
- New study packs: Linux commands, ML – decision trees, ML – linear regression, ML – classification, Projects – metrics and quality
- All study packs are bilingual (PL and EN) – flashcards, tests, cheat sheets, gap fills and pairs are created in the interface language; in the English courses the English version has explanations and definitions in English; your own packs can include English content too (`_en` fields)

## 0.2.17 – 2026-11-22

- New “Event” tile – meeting, call, deadline, birthday, party, trip, appointment, sport, exam – with a large illustration of its type, date, countdown and alarm
- A tile dropped on a calendar opens the event window with an alarm on the day it was dropped on (the calendar no longer moves aside while dragging); notes and lists can also remind you “in a moment”, without a calendar entry
- All-day events can remind you “on the day at 9:00” or the day before
- A calendar of all spaces on the home screen and a “Calendar” button in the sidebar
- Layers icon next to a calendar’s name: turn events, timers and lists on or off, and in a Gantt project also milestones, stages, starts, ends and task ranges
- One colour per item: the colour set on a tile or on the Gantt chart also shows on the chart bar and icon, in the calendar and in linked events
- New Material-style tile type icons throughout the app – colourful or simple (Settings → Appearance)
- Events saved to Google Calendar are regular events there, and TickDown remembers which space they belong to
- The mini window shows one space – a space switcher at the top in every layout; the icon after a space name opens its configurator: main module and visible thumbnails
- The mini window’s main module always shows something: the nearest countdown, or the clock when nothing is counting; up to 6 thumbnails below it, up to 9 in the list and strip
- Learning course in the mini window: path progress, current session, ▶ opens the lesson, ■ stops the course
- Gantt project in the mini window: time left until the project ends, elapsed time, current and next stage

## 0.2.16 – 2026-11-22

- Fixed loading of built-in learning packs and courses in the launcher (“Could not load the pack” message)

## 0.2.15 – 2026-11-22

- Space tabs above the board: several spaces open at once, switch with Cmd/Ctrl+1…9 and Ctrl+Tab, remembered after restart (option in Settings); the palette icon on a tab changes the space’s look
- Right-click space menu (sidebar, tab, home screen): open, rename in place, settings, paste box, duplicate, close tab, delete
- Duplicate a tile (a group – with all its content) or a whole space with its board layout
- Keyboard shortcuts on tiles: copy / paste box and content, duplicate, edit, rename (F2), delete; a click selects a tile, Enter edits it, Esc deselects; the shortcut list is in Settings → General
- Rename a card by double-clicking its name right on the tile; the icon at the end of the name opens the bubble with type, proportions, skin and colour
- To-do lists: edit items right on the tile, Enter adds the next one, Tab / Shift+Tab makes sub-items, the ⋮⋮ handle drags an item together with its sub-items
- Gantt: custom bar colour (click a bar or use the schedule window) and link colour; double-click a bar to open its schedule
- Home screen: choose tiles, small tiles or a list of spaces
- The About window and the website footer show the author and idea contributors

## 0.2.14 – 2026-11-22

- Learning: the “Course” tile plans study sessions (a path topic by topic, reviews), reminds you when it’s lesson time and shows progress; a lesson opens in its own window with the materials
- Learning: new practice notebooks – multiple-choice quizzes with explanations, gap-fill sentences and matching pairs; your last and best score are kept
- Learning: 13 ready courses (English B1 and B2, Python, SQL, Git, Scrum, PRINCE2, UML, statistics…), your own packs from a JSON / ZIP file or a web address, and an AI prompt that prepares a course on any topic
- Tiles: rest the pointer on a card’s name (on touch – tap it) to change its type (clock view, note or list kind), proportions, skin and dominant colour
- Tiles: every kind has its own allowed proportions and default size (e.g. round clock – square, digital – wide rectangle, calendar also 6×2); Settings → Tiles lets you narrow them and change the default
- Right-click menu on a card: copy and paste box, copy and paste content (including text from other apps into notes and lists), edit, delete and move to another space or group

## 0.2.13 – 2026-11-21

- Gantt chart: every new board item (counter, list, notebook) appears on the chart right away – an item without its own time gets one working day
- Gantt chart: in each row ✎ edits the time, working hours and links, and ✕ removes the item from the chart (it stays on the board)
- Gantt chart: the + button brings removed items back; you can also drag a card onto the chart – if it's already there, you'll see a message
- Chart tile settings: a table of all items – visibility, order, name, date range, work time, working hours and links in one place, plus “Import all” and “Clear chart”
- macOS: the installer image now includes installation instructions (PL/EN)

## 0.2.12 – 2026-11-21

- Status bar at the bottom of the board: space or group, number of items and the nearest countdown end; hovering slides out the item palette
- Palette: grab items faster – a short press or a move up towards the board is enough
- Google Calendar: its own category in Settings, loading the OAuth client JSON file and the list of calendars on the account; once connected, calendar tiles get the primary calendar right away
- Settings: clearer descriptions of a space's own look and of your own skins, colour fields fully filled with the swatch
- TickDown website: preview as a slider (notes, project, timer), page colour picker, language switch with flags and an English changelog

## 0.2.11 – 2026-11-21

- Free-form board: drag a card by any free spot to any cell – neighbouring cards make room on their own and empty cells may stay; Esc cancels the drag
- Resize a card by dragging its bottom-right corner – it snaps to the available sizes
- Palette at the bottom of the window: icons of timers, lists and notebooks – click to add an item in the first free cell, or press and hold to drop it anywhere on the board
- Notebooks: sticky note (handwriting, paper colour), plain text, Markdown (bold, lists, tick-off tasks, safe links – visual or source editing), rotating phrases and flashcards flipped with a click – all written right on the tile
- Groups: a group tile is another board on the board – drop timers, lists and notes into it and nest groups; the path above the board and the sidebar tree help you find your way
- Gantt charts: a group or a whole space can be a project with a timeline – move and stretch task bars with the mouse, link tasks with dependencies (hard links push the following tasks), working hours are respected; ready-made projects in the new space window
- Statistics: a tile with the state of the board or a group – every new space gets one automatically
- Home screen: an overview of all spaces with board previews and statistics, or start straight in a chosen space
- Quick skin change: rest the cursor on a card for 2 seconds – skin thumbnails appear, hovering previews, clicking saves
- Mini window: moves without the “snap to half of the screen” frame, stops at the screen edge, and pushed against the left or right edge it hides as a small tab with the time – click to expand it
- Menu bar: timers in the icon menu grouped by space (with many timers – a submenu per space); notebooks and groups no longer appear there
- Starter sets: before the board is created you can change what is on it – card sizes, item settings, duplicates, removing and adding items
- Calendar: a tile with month, week and day views – events with reminders and repeats, plus the deadlines of timers and lists; optionally connected to Google Calendar
- Updates: TickDown checks for a new version by itself (daily, weekly or only manually – Settings → General → Updates) and offers the download in the corner of the window; you can skip a chosen version
- New TickDown website: board, lists, notes, calendar and project management with a Gantt chart – with an interactive preview

## 0.2.10 – 2026-11-20

- Starter sets on first launch: Pupil, Student, Office work, Remote work, Millennials, Parent, Senior, Sport and health – ready timers and lists with a matching style, font and skins
- After choosing a set: board preview, app style and colour scheme thumbnails (recommended ones first) – changes are visible right away
- You can also pick a starter set later in Settings → General (current timers go to the archive or stay)
- New layout of the starter set window: choices on the left, a scaled-down board with cards in their final sizes and a list of contents on the right
- Cards in the sets are arranged by importance – the main timer and the main list are the largest, and together they fill the board with no gaps
- Larger app window at launch (1240×800), with settings and starter set windows to match
- New timer tile layout: on a small square the clock and ring fill the whole card (no icon or caption) and the smaller Start and Reset buttons fit inside the dial; on large wide tiles the clock is centred with buttons on the sides; on tall tiles the buttons sit right below the clock; timers without buttons show a larger icon and caption next to the clock; on a 2×2 tile the clock takes the full height with buttons in the corners below; digital, flip, seconds, bar and words views fill the full width or height of the tile
- Lists on the tile: add items with the field at the bottom of the list (in shopping lists “2 kg potatoes” fills in the quantity) and remove them with ✕ – also when the list is empty
- Spaces: in the sidebar below the app name you can create separate boards, e.g. “Main”, “School”, “Home” – each with its own timers and lists
- New space on one screen: name, icon, type (Pupil, Student, Senior… or an empty board), style and colours; the name fills itself in – with a number when it already exists (e.g. “Student 2”); a space can have its own look (colours, style, clock font)
- Move a timer to another space in its settings; alarms and reminders work in all spaces at once

## 0.2.9 – 2026-11-19

- Lists on the tile: list name and a scrollable list with checkboxes – tick items off as done or untick them without opening a window
- Time for lists is now optional: a new list has no reminder by default; with a reminder the clock is smaller than on timers and list items use a larger font fitted to the tile
- New tile layout: only the name and small icons at the top (shape, edit, archive, delete), icon and caption at the bottom
- Change the tile shape and size from the popover under the shape button – it no longer covers the icons or buttons
- Even buttons on all tiles (Start, Pause, Reset, Take now, Open list) – their size depends on the tile size
- Ready medication schedules come with sample medicines (e.g. 3× a day: Tablets 1 and Syrup 2) – just change the names and doses
- The medication tile uses space better: larger text and pills on large tiles, on a wide tile the clock on the left and medicines on the right
- macOS menu bar: when a timer has its own icon, the app icon hides; without a timer icon (or without a timer) the app icon is shown
- The floating mini window adjusts its height to the number of timers, and shrinks the main timer when the screen runs out of space
- Settings → General: app reset – timers go to the archive, settings return to defaults

## 0.2.8 – 2026-11-19

- New sidebar on the left: New timer, New list, Archive, Mini and Settings – with labels or icons only
- New timer in two steps: pick a type from the tiles (the name is optional), then the settings
- Ready suggestions for every type: wake-up, lunch, bedtime, timers from 5 s to 2 h, work 8–4 and 9–5, stretching every 45 min, upcoming holidays, seasons, shopping lists – settings and colours fill in by themselves
- Medication configurator: choose how many times a day – the times are suggested automatically; then the same set of medicines at every time or a separate one for each

## 0.2.7 – 2026-11-19

- New floating mini window layout: one large main timer (name, until when, countdown and start / pause / reset buttons) with the other timers below as small tiles with a short time, 3 per row
- Clicking a tile makes it the main timer; set the tile order in Settings → Mini window
- The main timer can have its own view, font and accent colour
- The ⇄ button in the mini window switches layouts: list, bar, floating

## 0.2.6 – 2026-11-19

- Medication timer: a schedule for each medicine (set times, every X h with a night break, with meals), days of the week / month, every N days, cycles such as 21/7, treatment from–to, ready templates
- Dose alarm with confirmation and history; a missing medicine can be added to the shopping list right away
- To-do and shopping lists (quantity, unit, group) with a reminder – type “2 kg potatoes” and the rest fills in by itself
- Archive of closed timers: restore and delete
- Work and week timers: separate skins for work and free time, default names “Work” / “Free time”

## 0.2.5 – 2026-11-18

- New name: TickDown (formerly Odliczacz) – settings and skins move over automatically
- Always-on-top mini window: a list in 1–3 columns or a bar in 1–3 rows, text scales with the window
- Menu bar icon menu: show window, mini window, timers with their display format, quick theme change
- Working hours: a separate timer name during and outside work
- Settings and the timer window split into categories, with Save / Cancel buttons
- Skin colour configurator, choice of Dock icon colours

## 0.2.4 – 2026-11-18

- English interface – the language follows the system settings
- Live Dock icon: a stopwatch with progress or the countdown digits of the nearest timer
- Countdown start time – progress is measured from the moment the timer was set

## 0.2.3 – 2026-11-17

- “Week / weekend” timer: until Friday 5 pm, then until Sunday midnight – notifications at each switch, automatic work / weekend skins
- Five app styles: Classic, Glass, Bento, Minimal, Soft (Settings → App appearance)
- Eight new colour themes: Midnight, Aurora, Snow, Mint, Lavender, Sorbet, Coffee, Modern graphite
- 15 new clock fonts, 12 of them built into the app (OFL licence)
- 14 new skins (including LCD, Terminal, Nixie, Cyber, Bauhaus) and 77 icons in themed groups

## 0.2.2 – 2026-11-17

- Countdown to holidays: Poland (10), Europe, the UK, the USA and China (5 each) plus your own occasions (one-off or yearly)
- Countdown to the next (or a chosen) season – the astronomical start, accurate to the minute
- 17 holiday skins picked automatically for the holiday / season
- Six card sizes: small square, square, small tall and wide, large tall and wide; views scale to the card
- For countdowns longer than a day all views show the number of days; “1 week” and “1 day” reminders before a holiday

## 0.2.1 – 2026-11-16

- Dock icon badge: the number of active timers and the time to the nearest end (e.g. `3 · 12:34`)
