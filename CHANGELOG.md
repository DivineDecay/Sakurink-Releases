# Changelog

The changes people will notice, newest first. The version is shown at the bottom of Settings.

## 1.0.1 (2026-12-15)

OpenReader is now **Sakurink**. Same app, same library and reading progress, with a new name. It installs straight over 1.0.0.

### New
- **Mark previous as read**: long-press a chapter, then tap **Mark previous as read** to mark it and every chapter before it as read.
- **Source updates at a glance**: the Sources tab shows a badge when your sources have new versions, and **Update all** updates them in one tap. Turn on **Update sources automatically** in Settings > Sources to have them update on their own.
- **Source icons in Browse**, the same ones the Sources tab shows.
- **Better image support** for sources that need extra decoding.

### Fixed
- Zooming in on a page in the Right to left, Left to right or Vertical modes no longer sometimes leaves the screen black.

## 1.0.0 (2026-12-10)

OpenReader 1.0 is here.

### New
- **Updates inside the app.** OpenReader checks for a new version now and then, shows what's new, downloads it with a progress bar and hands it to Android to install. Check any time, open the release page, or turn automatic checks off in Settings > Updates.
- Official releases are signed with OpenReader's permanent key, so every future version installs straight over the last one.
- **Support OpenReader**: a new button at the bottom of Settings opens our Patreon page, if you'd like to back the app.
- A one-time thank-you note for 1.0.

## 0.10.0 (2026-12-10)

### Improved
- **Quicker start-up**: sources and downloads now get ready in the background, so the first screen appears sooner.
- **Smoother scrolling** in Library, Updates, Browse, Sources, series pages and the long-strip reader. Lists and sorting are worked out away from the screen, and loading covers no longer make the whole grid redraw every frame.
- **Typing stays snappy** in the Library and Sources search bars, even with long lists.
- Nothing looks or works differently: this update is all under the hood.
- A one-time thank-you note on first launch of this version.

## 0.9.0 (2026-12-09)

### New
- **Search in Sources**: a search bar finds sources by name as you type, in both Installed and Available. It works with the language picker, and **Not installed only** hides what you already have.
- **Downloads for reading offline.** Tap the download button next to a chapter, or use the menu to download all unread chapters or the whole series. Downloaded chapters open instantly, even with no connection.
  - Long-press chapters to pick several, then download, delete, or mark them read or unread together.
  - **Downloads** in Settings shows the queue (pause, resume, retry or remove) and how much space each series takes, with a delete button for each and one to delete everything.
  - New options in Settings > Downloads: only download on Wi-Fi, delete chapters after reading (off by default) and download new chapters found by the background check (off by default).
  - Downloads keep going in the background, with a progress notification.
- **Backup and restore**: save your library, reading progress, history, categories, repositories and installed sources to one small file, and bring it all back on this phone or a new one. Restoring adds to what you have and never deletes anything. Sources reinstall on their own.
- **Opening animation**: the logo pops in with a little bounce and a burst of sparkles when the app starts. It takes under a second and doesn't slow the app down.
- A one-time thank-you note on first launch of this version.

## 0.8.1 (2026-12-09)

### Fixed
- **Continuous chapters are now truly seamless.** Chapters join into one long strip (or one run of pages), so you can scroll or swipe back into the previous chapter as well as on into the next. Nothing jumps when you reach the end of a chapter.
- The chapter name, page progress and read marks switch over only as you actually pass from one chapter into the next.

### New
- A slim one-line divider between chapters: "Finished Chapter 12 · Next: Chapter 13", with a note if some chapters seem to be missing.
- **Continue in long strip** brings you back to the exact spot on the page, not just the top of it.
- **Volume buttons turn pages** (volume down forward, volume up back). Turn it off in Settings > Reader.
- A one-time thank-you note on first launch of this version.

## 0.8.0 (2026-12-09)

### New
- **Themes**: dark (default), AMOLED black and light, or follow your phone's setting.
- **New colours** to match the logo: a warmer coral pink, flame orange highlights, and a flame-to-pink glow on the selected tab. The dark background stays.
- **Reader settings**: default reading mode for new series, tap zones on or off, page turn animation, and keep screen on.
- **Continuous chapters** (on by default): reading flows straight into the next chapter. Swipe past the last page, or keep scrolling in long strip, and the next chapter opens on its own. Turn it off in Settings to get the Read next chapter button back.
- **Library setting**: show or hide unread badges.
- **Storage**: see how much space saved pages and covers use, and clear either one.
- Background checks for new chapters and the 18+ switch now sit under clear Library and Content headings.
- A one-time thank-you note on first launch of this version.

### Fixed
- Tapping **Read next chapter** could freeze the app until Android said it wasn't responding. Moving between chapters is smooth again in every reading mode.

## 0.7.2 (2026-12-09)

### Faster reading
- **Continue opens your page straight away.** The page you're on loads first, then the pages after it, then the ones before. If you jump with the slider, loading follows you.
- Chapters you've read recently stay saved on the phone (up to 300 MB), so going back to them is instant.
- The first pages of the next chapter download while you finish the current one, so moving on is seamless.
- Pages download four at a time instead of three.
- Long-strip pages take their real size as soon as they load, so the strip doesn't jump around, and they use less memory.
- Covers stay saved on the phone, so Library and Browse don't reload them every time, and they show a soft placeholder while they load.

### Also
- A one-time thank-you note for testers on first launch of this version, with what's done and what's coming.
- A page that fails to load is tried again automatically once. If it still fails, its Retry button reloads just that page.

## 0.7.1 (2026-12-09)

### Fixed
- **Continue** now opens the last chapter you read, on the page where you stopped. If you'd finished it, you get the next unread chapter.
- The reader no longer jumps back to page 1 and loses your place when you open a chapter.

### New
- Tap the middle of the screen while reading to see the chapter you're on and your progress, like "Page 12 of 40 · 30%". This works in every reading mode, including long strip.

## 0.7.0 (2026-12-09)

### New
- **The reader** is here. Read right to left, left to right, vertically or as a long strip (webtoon). Your choice is remembered for each series.
- Tap the sides of the screen to turn pages, pinch or double-tap to zoom, and drag the slider to jump to a page.
- At the end of a chapter, the next one is one tap away.
- Your place is saved as you read. Chapters you finish are marked as read.
- **History** shows the last chapter you read in each series. Tap it to carry on.
- **Start reading / Continue** button on every series.
- **Open your own files**: CBZ, ZIP, PDF or a folder of images, from the folder button in Library.

## 0.6.0 (2026-12-09)

### New
- **Background checks for new chapters**, with a notification when some arrive. Choose how often in Settings, or turn it off, and limit it to Wi-Fi if you like.
- Settings shows the app version.

### Changed
- From this version on, new builds install over the old one without uninstalling. (Moving to 0.6.0 needs one last uninstall.)

## Early builds (all shown as 0.1.0)

- **Library**: grid or list, categories, unread badges, search, sorting and an unread-only filter.
- **Updates**: check your whole library for new chapters, listed by day.
- **Series details**: cover, description, genres, status and the full chapter list.
- **Browse**: your installed sources by language, pinned favourites, and search across every source. Inside a source: Popular, Latest, search and filters.
- **Sources**: add a repository by link, check its signing key, then install, update and remove sources.
- A setting to show or hide 18+ sources (hidden by default).
- The OpenReader logo and app icon.
- Fixed: installing a source sometimes made it disappear instead of installing.
- Fixed: some sources failed to load because of a missing network component.
