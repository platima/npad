# Changelog

All notable changes to npad will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.36.0] - Unreleased

### ✨ Highlights
- **Saving can no longer cost you the file** (Windows and Linux). A save is
  flushed to disk before it replaces the original, so a power cut just after
  Save cannot leave an empty file. It keeps the file's permissions, owner and
  attributes (on Linux an SSH key stays private and a script keeps its execute
  bit; on Windows a downloaded file keeps its Mark-of-the-Web), and it saves
  through a symbolic link instead of replacing it. A file in a folder you
  cannot write to now saves in place, with a safety copy. npad asks before
  overwriting bytes it could not read exactly, auto-save never overwrites a
  change another program made, and on Windows lines ending in CR CR LF are no
  longer joined when such a file is opened and saved.
- **Unsaved work and settings are kept in more cases** (Windows and Linux). On
  Linux, logging out, shutting down or closing the terminal npad was started
  from now keeps unsaved documents and brings them back on the next start, as
  Windows already did. Recovered documents are no longer deleted when the
  "npad may have closed unexpectedly" question is dismissed or interrupted.
  With several npad windows open, closing one no longer undoes settings
  changed in another, and importing the wrong file in Preferences > Backup no
  longer wipes your preferences.
- **Windows: non-English file and user names work.** Files such as Résumé.txt,
  or Japanese names on a Western system, now open when double-clicked in
  Explorer, chosen with Open with or Send To, or named on the command line.
  Users whose profile folder has a name like `C:\Users\José` keep their
  settings, recent files and crash recovery, and can update npad with unsaved
  work.
- **More like Notepad** (Windows and Linux). A file whose first line is `.LOG`
  gets the time and date added at the end each time it is opened. Starting
  npad with a file that does not exist offers to create it, and
  `npad /p file.txt` prints straight to the default printer. The Insert key
  no longer switches on a hidden overtype mode, and Ctrl+E no longer changes
  the line ending. On Windows, tab characters line up every 8 characters as
  in Notepad, and printing shows its progress with a Cancel button.
- **Tab can insert spaces instead of a tab character** (Windows and Linux).
  Turn on *Insert spaces up to the next tab stop* under *Tab key* in
  Preferences > Editor, and Tab types just the spaces that reach the next stop
  (*Tab width* 1-16, default 4), so text lines up whatever it follows. Off by
  default, as in Notepad; a selection is replaced, one Tab is one undo step,
  Shift+Tab is untouched, and the Markdown Spaces indent follows the same
  width.
- **Linux: more ways to install and update npad.** Each release has a native
  pacman package for Arch Linux (x86_64, aarch64 and riscv64), served by the
  signed repository at <https://pkg.npad.dev> so `pacman -Syu` keeps npad
  current (an `npad-bin` AUR package is ready to publish), and a portable
  `npad-v<version>-portable-linux-<arch>.tar.gz` for any glibc distro with
  GTK 3 that has no npad package. Help > Check for Updates tells you when a
  newer npad is out and how to get it the way you installed it; it never
  installs anything itself, and the launch check is off by default, as on
  Windows. For automatic updates, the apt, dnf and pacman repositories remain
  the recommended route.

### 🆕 Features
- **Tab inserts spaces** (Windows and Linux; `tab_inserts_spaces`, default
  off, and `tab_width`, default 4, range 1-16). With it on, a plain Tab
  types the spaces up to the next multiple of the width, measured in
  characters from the start of the line - not a fixed count - and a tab
  character already on the line advances to the next stop like any other.
  A selection is replaced, exactly as Notepad replaces it with a tab. One
  press is one undo step. Ctrl, Alt and Shift+Tab are left alone. It is a
  general editing option, so it sits on Preferences > Editor (*Tab key* >
  *Insert spaces up to the next tab stop*, with *Tab width*) rather than the
  Markdown page, and works without Basic Markdown support. The arithmetic is in
  `core/tab_stops` with unit tests, shared by both builds; both apply it
  live to every open instance.
- **The Markdown tools' Spaces indent uses the same width** while Tab
  inserts spaces is on (Tab on a selection, Ctrl+] / Ctrl+[ and the Indent
  menu), so Tab and the list tools agree. With it off the Spaces format is
  four spaces as before. Marker nesting stays two spaces and the *Tab*
  format stays a tab character.
- **Linux: Check for Updates that notifies but never installs**
  (`ui_gtk_update.c`). Help > Check for Updates and an Updates page in
  Preferences with the Windows keys and defaults (`update_mode`,
  `update_check_on_launch`, `update_skipped_version`, all opt-in): Check Now,
  Skip This Version, the Help-menu ● and the item that turns into "Update
  Available", and the launch check (the first npad window only, since each
  Linux window is its own process). There is no download-and-install mode and
  no Install Now; a settings file carrying the Windows `auto` mode behaves as
  `prompt`. The result dialog and the page say how this copy updates, decided
  in core (`update_install_source`, unit-tested) from who owns the executable
  (`dpkg -S`, `rpm -qf`, `pacman -Qqo`, asked only for a binary in `/usr/bin`)
  and which repositories are configured (an apt or dnf source naming
  pkg.npad.dev, `[npad]` in `pacman.conf`, an AUR `npad-bin` / `npad-git`
  package). Everything runs in a worker thread and needs no root. The lookup
  is HTTP/1.1 over GIO's TLS - no new library; without glib-networking at run
  time the check says to install it.
- **Linux: Arch package** (`make pacman`, `scripts/build-package.sh arch`):
  `npad-<version>-1-<arch>.pkg.tar.zst` for x86_64, aarch64 and riscv64, built
  by nfpm's archlinux packager from the same `packaging/linux/nfpm.yaml` as the
  .deb and .rpm. It depends on `gtk3` and the libraries the binary links
  directly, carries the licence under `/usr/share/licenses/npad/`, and has no
  install scriptlets (pacman's hooks refresh the icon and desktop caches).
  CI compares its binary with the .deb's, checks `.PKGINFO`, and installs it
  with `pacman -U` after a full `pacman -Syu` in the official `archlinux`
  image (x86_64) and in images imported from Arch Linux ARM's and the Arch
  RISC-V port's own rootfs tarballs (`scripts/ci-arch-rootfs.sh`: the former's
  signature is verified against its pinned Build System key, the latter's
  SHA-256 is pinned), then runs `npad --version`. Releases attach the packages
  with `.sha256` files, validation reads each package's `.PKGINFO` and ELF
  architecture, and the release notes list them. The pacman repository itself
  is built by `platima/npad-packages`.
- **Linux: AUR package `npad-bin`** (`packaging/arch/aur/npad-bin`): the
  PKGBUILD installs the release's portable tarball for the machine's
  architecture. `scripts/aur-update.sh <tag>` points it at a release (version,
  sums from the release's own `.sha256` files) and regenerates `.SRCINFO`; CI
  checks that `.SRCINFO` matches the PKGBUILD in a real Arch. release.yml's
  `publish-aur` job pushes it to the AUR when the `AUR_SSH_KEY` secret is set
  and is skipped otherwise; `packaging/arch/README.md` has the one-time
  account and key setup.
- **Linux: portable tarball** (`make tarball`, `scripts/build-package.sh
  tar`). It unpacks to `npad-v<version>-portable-linux-<arch>/` with `npad`,
  `README.txt` and `share/` (the launcher, hicolor icons and AppStream
  metainfo, laid out as under `/usr/share`), and is built reproducibly (fixed
  order, owner and timestamps). No static build and no AppImage: GTK cannot
  usefully be linked statically, and bundling it is against npad's lightness.
  The README states the GTK 3 requirement and the glibc floor (Debian 12 /
  Ubuntu 22.04 for amd64 and arm64, Debian 13 / Ubuntu 24.04 for riscv64).
- CI builds it beside the .deb and .rpm for each architecture, checks that its
  binary is byte for byte the .deb's, and install-tests it on Ubuntu 22.04 and
  Arch (amd64), Debian 12 (arm64) and Debian 13 (riscv64) with only GTK 3
  installed: it runs `./npad --version` in place and follows the README's
  `~/.local` steps. Releases attach it with a `.sha256` (so `CHECKSUMS.txt`
  lists it), release validation checks each tarball's ELF architecture, and
  the release notes list it under Linux downloads.
- **Notepad's .LOG** (Windows and Linux, as in Notepad). A file whose first
  line is exactly `.LOG` gets a line break, the current time and date (as
  Edit > Time/Date inserts them) and another line break at the end each time
  it is opened, with the caret there, ready for the next entry. It is one
  undoable edit, and nothing is written until you save. Reload from disk and
  crash recovery do not add a stamp.
- **A missing file named on the command line can be created** (Windows and
  Linux). Starting npad with a file name that does not exist now asks, as
  Notepad does, "Cannot find the ... file. Do you want to create a new
  file?". Yes creates the file and opens it, so Save goes straight back to
  that name; No starts an Untitled document.
- **Print without a dialog** (Windows and Linux). `npad /p file.txt`
  (Windows) and `npad --print file.txt` (both) print a file straight to the
  default printer, with no print dialog, then exit, as `notepad /p` does.
  Before, `/p` was opened as a file name. It uses the Defaults page's font and
  Page Setup's margins, paper and header/footer, and exits with 0 when
  printed, 2 when cancelled and 1 when it could not print (on Linux, "There
  is no printer to print to." when there is none). On Windows, Explorer's Print
  command for the file types npad is registered for runs it, from both
  installers and Preferences > Associations.
- **Printing shows its progress** (Windows and Linux). On Windows a small
  window shows which page is being sent and has a Cancel button; before, npad
  simply stopped responding until the job had spooled. On Linux, GTK's
  progress window, with Cancel, is shown while the job is sent.
- **Paste as Markdown understands more** (Windows and Linux): tables
  (including cells copied from Excel) become Markdown tables, code copied from
  VS Code or Windows Terminal becomes a fenced code block, and Word's bullet
  and numbered lists become Markdown lists.

### 🔄 Changed
- **Preferences gain an Editor page** (Windows and Linux): *Fill Find with
  the selected text*, *Wrap around by default* (Find and Replace) and the
  Tab key's *Insert spaces* and width, gathered from General and Defaults.
  *Auto-update defaults in real time* moves to Appearance beside *Sync
  view*, the two view-sharing options. The settings keys are unchanged.
- **Windows: Appearance spacing.** The application icon choices are one per
  row at an even spacing, and the checkboxes above them no longer leave
  uneven gaps.
- **Linux: About matches Windows** - the author is named in the text, and
  GTK's Credits button, which the Windows About box has no counterpart for,
  is gone.
- **Windows: tab characters line up every 8 characters**, as in Notepad,
  instead of every half inch, so Makefiles, TSV files and tab-indented code
  look the same at any font size, zoom level and display scale.
- **Ctrl+E no longer cycles the line ending** (Windows and Linux). It changed
  the file in a way Undo could not reverse, on the key Windows 10 Notepad uses
  for Search with Bing. Use Format > Line Endings, or click the line ending in
  the status bar.
- **F3 after closing Find or Replace** searches for whatever was in the Find
  box, even if you never pressed Find Next (Windows and Linux). Before, this
  depended on whether Highlight all matches was on.
- **Reset All Preferences now also resets "Wrap around by default"** to off
  (Windows and Linux). The other Find/Replace options and the search history
  are still kept, and both platforms now reset from one shared list.
- **Crash-recovery snapshots are written only when the document has
  changed** since the last one (Windows and Linux), so a large unsaved file no
  longer briefly freezes the window every 30 seconds.
- **Linux: undo history is also capped at 256 MB of text.** The oldest steps
  go first and the newest is always kept, so long sessions of Replace All on
  a big file cannot use unbounded memory.
- **Print Preview takes the same keys on Windows and Linux**: Page Up/Down,
  Home/End and +/- each work with or without Ctrl, and + also works on the =
  key and the keypad.
- **Windows: Page Setup shows margins in millimetres on metric systems**, as
  Notepad does. Saved margins keep their exact values.
- **Linux: File > Open starts in the current document's folder**, or in the
  folder of the most recent file.
- **A settings.json that cannot be read in full is kept** as
  `settings.json.corrupt` before npad saves a repaired file, so nothing in it
  is lost for good (Windows and Linux).
- **Pre-release (rc) builds are told about newer pre-releases** as well as
  final releases, and "View the release notes" opens that release's own page
  (Windows and Linux).
- **Windows: the Install now question says what will happen**: unsaved
  documents come back as they were, and windows with nothing unsaved are not
  reopened.
- **Windows: npad's manifest** now declares that it supports Windows 10 and
  11, runs without elevation (asInvoker) and accepts long paths.
- **Checking downloads**: the release notes and `CHECKSUMS.txt` now say to run
  `sha256sum -c --ignore-missing CHECKSUMS.txt` in the download folder, which
  checks just the files you downloaded instead of failing on the ones you did
  not (on Windows, compare `Get-FileHash` or `certutil -hashfile` with the
  file's line).

### 🐛 Fixed
- **Arch package: a pre-release no longer looks like the final release.**
  nfpm's archlinux packager dropped the pre-release from `pkgver`, so
  `npad-0.36.0-rc2-1-x86_64.pkg.tar.zst` said `pkgver = 0.36.0-1` and pacman
  never offered the final 0.36.0 to someone who had installed the candidate
  (the .deb and .rpm already sorted correctly). `scripts/build-package.sh
  arch` now gives nfpm Arch's own spelling, a suffix with no hyphen
  (`0.36.0rc2`), which `vercmp` sorts after 0.35.0, rc1 before rc2 and before
  0.36.0; the file name keeps the tag's spelling. The build checks the
  declared `pkgver` for a release tag and for made-up pre-release tags, and
  the Arch container check asserts the `vercmp` ordering. The AUR script and
  job already skipped pre-releases.
- **Linux: Ctrl+Tab / Ctrl+Shift+Tab in Preferences** now step to the next /
  previous page, wrapping round at either end, as in the Windows property
  sheet. GTK's notebook only binds Ctrl+PageUp / PageDown, and only while
  focus is on its tabs, so Ctrl+Tab just moved the focus.
- **A release candidate knows it is one** (Windows and Linux). A build from
  a pre-release tag called itself `v0.36.0-dev` in About and `v0.36.0` on the
  Updates page; it now says `v0.36.0-rc2` in both. The update check also
  ranks a pre-release before its release (`0.36.0-rc2` < `0.36.0`, and rc2 <
  rc10), so a release candidate is offered the final release, which it
  previously treated as the version it already had. Ordinary releases
  compare exactly as before.
- **Release: a pre-release tag now builds a complete release.** The Windows
  installer, MSI and portable exe took their file names from `src/main.h`
  (`npad-v0.36.0-...`) while every Linux file and the validation used the
  tag (`v0.36.0-rc1`), so `v0.36.0-rc1` failed validation and published no
  `CHECKSUMS.txt`. `build-installers.ps1 -FileVersion` (passed the tag by
  installers.yml) now names the files; the version inside them stays the
  numeric one MSI and Inno Setup require.
- **Saving and opening files**
  - Linux: saving no longer changes a file's permissions or owner. A private
    0600 file (an SSH key, `.netrc`, `.env`) stays private, scripts keep their
    execute bit, set-uid and set-gid bits survive, and ACLs and extended
    attributes are kept.
  - Windows: saving keeps a file's permissions, owner, Hidden/System
    attributes, creation date and Mark-of-the-Web, so a downloaded script
    still triggers SmartScreen after you edit it.
  - Saving through a symbolic link edits the file the link points to and
    leaves the link in place (dotfile managers such as stow and chezmoi), and
    saving one name of a hard-linked file updates every name.
  - Saves are flushed to disk before they replace the original, so a power
    cut just after Save can no longer leave an empty or zero-filled file. This
    also covers crash-recovery snapshots.
  - Files you can edit but whose folder you cannot write to (a web root,
    `C:\ProgramData`, a Docker bind mount, a log another program holds open)
    can now be saved, as in Notepad. npad writes them in place, keeps a safety
    copy in its recovery folder while it does (not in `/tmp` or `%TEMP%`, so
    the copy survives a power cut and reboot), and puts the original back if
    anything goes wrong.
  - Files with very long names or paths (about 80 CJK characters on Linux,
    deep OneDrive folders on Windows) can now be saved.
  - Files that npad cannot save back byte for byte now get a question before
    Save overwrites them, and auto-save leaves them alone: UTF-8-with-BOM
    files with invalid bytes, UTF-16 files with an odd byte count or broken
    surrogate pairs, and on Windows ANSI files with invalid multi-byte
    sequences.
  - Windows: files containing characters the edit control cannot hold exactly
    (the Unicode line and paragraph separators U+2028/U+2029, U+FFFD, U+FFFC,
    BEL and some noncharacters) are no longer silently saved with
    substitutes. Save explains this and asks for a different file name, and
    auto-save leaves such files alone.
  - Windows: lines ending in CR CR LF (common after a file went through Python
    text mode, git autocrlf or an FTP ASCII transfer) are no longer joined
    when the file is opened, reloaded, restored, pasted above a line or
    inserted with Ctrl+drop, so saving no longer fuses them. Vertical tab
    characters are kept on save instead of quietly becoming line breaks.
  - Save As onto the file that is already open gets Save's protections: npad
    asks before writing over bytes it could not read exactly, and refuses to
    overwrite a file it could load only part of (binary data) instead of
    relying on the system's "replace?" prompt.
  - Save As on a file npad could only partly load (one with binary data)
    suggests "<name> (text).txt" and refuses to overwrite the original under
    any name, including a hard link.
  - A Save As that failed or was declined no longer switches the document to
    the encoding chosen in the dialog, so the next Ctrl+S cannot silently
    rewrite the original in that encoding.
  - Documents restored after a crash, an update or a restart keep these
    protections. npad remembers (or checks the original again) whether the
    file was only partly loaded, held bytes it could not decode or, on
    Windows, characters the edit control cannot hold, so neither Save nor
    auto-save overwrites it without asking.
  - If a file cannot be shown at all (too large, or out of memory), Open and
    Reload say so and leave the current document as it was. Before, npad
    could bind the new file name to the old text, and Save would write that
    text over the new file. Save and Save As also explain when npad cannot
    read the document's text back, and on Windows such a save fails instead
    of writing part of the document.
  - Files over 2 GB are refused with a clear "too large to open" message. On
    Linux such a file (opened or Ctrl+dropped in) used to show an empty or
    partial document that Save could write over the original. On Windows the
    large-file warning now appears for these files, and saves of 2 GB or more
    no longer fail with "Failed to verify written data".
  - Windows: a very large ANSI file (over about 1 GB of high-byte text) is
    refused with an error. Before, it opened as an empty document that Save
    would write over the file.
  - UTF-16 files without a byte order mark open correctly at any length and
    no longer trigger the "looks like a binary file" prompt, and saving them
    no longer adds a byte order mark.
  - Windows: saving as ANSI writes '?' for characters the code page cannot
    hold, as the warning says, instead of look-alikes that change the meaning
    (∞ was saved as 8, ł as l).
  - Windows: on Chinese, Japanese and Korean systems, an invalid byte at the
    end of a line in an ANSI file no longer merges that line with the next.
    With Windows' "Beta: Use Unicode UTF-8" option on, ANSI files are read in
    the system's legacy code page instead of becoming replacement characters.
  - Linux: ANSI files from Windows show curly quotes, dashes and the euro sign
    correctly (read as Windows-1252, not Latin-1), and typing € in an ANSI
    document saves it instead of '?'.
  - A file with equal numbers of two kinds of line ending is no longer saved
    with a third kind it never used (for example LF + CR becoming CRLF).
  - Reload from disk says why when the file cannot be read (for example while
    another program has it locked) instead of silently doing nothing, and
    asks first when the file has been replaced by a binary or very large one,
    as Open does.
  - Ctrl+dragging a file into npad asks first, as Open does, when the file
    looks binary, is over the large-file warning size or can only be partly
    read, and says so when the file cannot be read. On Windows a failed read
    used to do nothing.
  - Windows: files with non-English names (for example Résumé.txt, or
    Japanese names on a Western system) open when double-clicked in Explorer,
    chosen with Open with or Send To, or named on the command line. npad used
    to read its command line in the ANSI code page.
  - Windows: files in folders with very long paths can be chosen in the Open
    dialog and dragged onto the window, and paths over 260 characters work
    when Windows long paths are enabled. An Open or Save As dialog that fails
    now says so instead of behaving like Cancel.
  - Windows: "Could not open file" gives the real reason (for example "No
    such file or directory"), not "Bad file descriptor".
  - Linux: opening a folder says it is a folder, where before it showed an
    "8796093022208.0 MB" warning and then "Out of memory".
  - Linux: a change made on disk right after npad saves or opens a file (same
    size, within the same second, for example by a formatter or `sed -i`) is
    now detected.
  - Windows: temporary files and crash-recovery snapshots in folders with
    non-ASCII names (for example a user profile named Café) are deleted
    properly.
- **Auto-save**
  - Auto-save no longer overwrites changes another program made to the file,
    or recreates a file that was deleted or moved. It pauses and says so in
    the status bar until you save. With Watch for file changes on, Ctrl+S on
    a file another program has changed now asks before replacing it; No opens
    Save As so you can keep both versions.
  - Auto-save never writes while one of npad's own questions or file dialogs
    is open, so "Don't Save" really means nothing was saved.
  - Windows: a failing auto-save (a read-only or locked file, a lost network
    share) no longer opens another error box every interval. The reason is
    shown in the status bar instead.
  - After you answer the save-time "changed by another program" question, the
    separate "This file has changed on disk" dialog no longer appears on top
    of the Save As dialog or an error box.
- **Unsaved work and crash recovery**
  - Linux: logging out, shutting down or restarting, closing the terminal npad
    was started from, or losing the X display now keeps your unsaved work.
    npad works with the desktop's session manager (GNOME, Cinnamon, MATE,
    Xfce) and the system's shutdown, and brings the documents back on the next
    start. An npad started with `nohup`, or in the background from a script,
    still keeps running when its terminal closes.
  - Recovered documents are no longer deleted when the "npad may have closed
    unexpectedly" question is interrupted by an update, Close All, signing out
    or shutting down, or (on Linux) closed with Esc or the close box. Only
    answering No discards them; otherwise they are offered again next time.
  - If a recovered document cannot be read (for example because antivirus has
    it locked), npad says so and keeps it for the next launch instead of
    deleting it.
  - Choosing Don't Save and then New or Open no longer leaves the discarded
    text behind to reappear after a later crash or update.
  - A restored document is saved for recovery straight away, not only at the
    next 30-second snapshot, and one brought back after an update stays
    protected even with crash recovery turned off.
  - Opening a file (by double-click, say) no longer hides documents that an
    update or restart parked, or that a crash left behind. They reopen in
    windows of their own, and crashed ones are still offered first.
  - No more false "changed on disk" prompt for a document restored after an
    update or a restart. A change made to the file while npad was closed is
    still reported.
  - Turning crash recovery off removes the recovery snapshots of every open
    npad window, not just the one where it was switched off.
  - Documents left half-restored by an interrupted recovery, or by a first
    snapshot that was cut short, are offered again instead of staying hidden
    on disk.
  - Two npad windows started at the same moment no longer both offer the same
    crashed documents. Before, answering No in one could delete what the
    other was restoring.
  - Crashed documents are no longer hidden when, after a reboot, their old
    process number belongs to another program (on Linux, including another
    user's program).
  - An older npad (0.35, or a 0.36.0 release candidate) running next to
    windows of this version no longer mistakes their live snapshots for crash
    leftovers.
  - Windows: the portable npad (or `npad-arm64.exe`, or a renamed copy) no
    longer treats your other open npad windows as crashed and offers to
    restore their documents.
  - Windows: after a restart or an installer run, npad no longer leaves blank
    Untitled windows when a normal launch has already restored the documents.
  - Windows: with unsaved work that could not be kept safe (a full disk, an
    unreachable profile), signing out or shutting down no longer loses it
    silently. npad holds up the shutdown and says why.
  - Windows: users whose profile folder has a non-English name (such as
    `C:\Users\José`) keep their settings, recent files and window position,
    get crash recovery, and can update or restart npad with unsaved work.
    Before, all of these failed without an error.
- **Settings**
  - With several npad windows open, closing one no longer undoes settings
    changed in another, and a settings change in one window no longer erases
    another window's unsaved Recent Files entry, search options or search
    history. npad now saves only what each window actually changed, merged
    into the settings file as it is at that moment, and saves Recent Files and
    the Find/Replace history as whole lists, so a file is never listed twice
    and no gap can hide the rest of the history.
  - Clear Recent Files sticks: another open npad window no longer writes the
    old list back when it closes, and entries only another window had are
    cleared too.
  - If settings.json cannot be read at a given moment (for example while
    another program holds it), npad keeps the settings it already has instead
    of falling back to defaults and then saving those over your file.
  - Import Settings accepts only an npad settings file. Picking the wrong file
    (another program's settings.json, a text file, a file with nested values)
    used to wipe every preference and recent file; now nothing changes and
    npad says why. Your previous settings are kept as `settings.json.bak`, the
    new file is written safely, so a full disk can no longer leave
    settings.json half written, and a settings file re-saved as UTF-16 by
    another editor now imports.
  - Windows: after Import Settings the Preferences window closes, so pressing
    OK can no longer put the old values back over the imported ones.
  - Windows: Preferences saves only the settings you changed. Opening a tab no
    longer freezes the large-file warning threshold at today's value or
    undoes a change made in another window. Apply and OK save once, Cancel
    saves nothing, and if a save fails npad tells you and keeps the window
    open. A change another window saves while you press OK or Apply is picked
    up once your Apply finishes, instead of discarding your changes.
  - Linux: closing Preferences after a failed Apply no longer discards recent
    files or search history from that session; only the settings the Apply
    wrote are undone.
  - Windows: File > Page Setup changes reach every open npad window, instead
    of being undone when another window closed.
  - Opening a file no longer permanently removes Recent Files entries on a
    drive that is offline for the moment, such as a sleeping NAS or an
    unplugged USB stick. On Windows they stay listed (opening a missing one
    says so); on Linux they are hidden until the drive is back.
  - A hand-edited or script-written settings.json is read correctly. Accented
    characters written as `\u` escapes (as Python writes them) no longer come
    out garbled, a nested value no longer causes every later setting to be
    lost, a backslash in a setting's name no longer doubles on every save, and
    numbers and true/false keep their JSON types when npad saves (5 stays 5,
    not "5").
  - A setting with an invalid value, such as "ten" for the Recent Files count
    or an empty large-file limit, falls back to its default instead of reading
    as 0 and silently turning the feature off.
  - Windows: a very large auto-save interval, recovery snapshot interval or
    large-file warning size can no longer overflow. Before, it could make
    auto-save run every second or turn the large-file warning off. Values are
    kept within the same ranges as on Linux, and Preferences shows the value
    actually saved.
  - Exported settings files are valid JSON even when a search term contains a
    tab or other control character, and settings keep their order in the file
    instead of reversing on every save.
  - A settings.json too large to load (over 8 MB) is moved aside instead of
    being read into memory to copy it, also when it grew after npad started.
    A kept `settings.json.corrupt` is never overwritten; later copies are
    named `settings.json.corrupt.1`, `.2` and so on.
- **Find and Replace**
  - Windows: Replace now replaces matches that differ only in the case of an
    accented or other non-English letter (for example CAFÉ found for café).
    Before, it skipped them and could keep finding the same match for ever.
  - Linux: Replace now replaces matches that Find Next found written a
    different way in Unicode, such as an accented letter stored as a letter
    plus an accent mark, instead of skipping them.
  - In the Replace dialog, Find Next and Replace always search down, as in
    Windows Notepad. They no longer follow the Up/Down direction last chosen
    in the Find dialog.
  - Windows: a single Ctrl+Z undoes all of a Replace All, as on Linux,
    instead of one Ctrl+Z per replacement. It is also faster on documents
    with many matches.
  - Windows: the status bar's "Match 2 of 5" disappears as soon as you type,
    and no longer comes back a moment after you close Find.
  - Windows: Highlight all matches updates when you pick an earlier search
    from the drop-down list, and as soon as Find opens.
  - Windows: pressing Ctrl+F or Ctrl+H while Find or Replace is open keeps
    what you had typed in the box, as on Linux.
  - Windows: Find/Replace options (Wrap around and Up/Down included) are saved
    and shared with other npad windows as soon as you change them, as on
    Linux, instead of only when you press a button. An open Find or Replace
    dialog follows changes made in another window (Reset All Preferences
    included), and closing it no longer puts the old options back.
  - Linux: the Find and Replace drop-down lists show the terms you have just
    searched for without having to close and reopen the dialog.
- **Editing**
  - Undo steps match what you did. On Linux a one-character paste, cut,
    Delete, Replace or Replace All is its own step, so pasting "x" after
    typing "abc" no longer undoes all four characters at once. On Windows a
    Tab that inserts spaces, Enter on an empty Markdown bullet and inserted
    Time/Date are each one step, instead of undoing together with the next
    word you type.
  - Pressing Insert no longer switches on a hidden overtype mode that
    silently overwrote text (Windows and Linux). Notepad has no such mode.
  - Linux: paste turns Windows line breaks into normal ones and no longer
    carries Highlight all's colouring into the pasted text.
  - Windows: changing the font or colour scheme in a document that contains
    emoji no longer adds a hidden undo step. Redo survives, the first Ctrl+Z
    undoes your real last edit, an unchanged file is no longer marked
    modified, a backward selection stays backward, and the emoji keep their
    colour glyphs.
  - Windows: emoji no longer turn into boxes when you move the window to a
    monitor with a different scaling, or reconnect over Remote Desktop at
    another DPI.
  - Windows: with Word Wrap on, the status bar's Col counts from the start of
    the current line instead of the start of the document. Ln/Col no longer
    copies the document on every caret move, so arrowing through large files
    stays responsive.
  - Windows: opening menus or pressing shortcuts such as Ctrl+S no longer
    freezes npad for up to 40 seconds when a Recent Files entry is on a
    sleeping network share.
  - Windows: a second close request while the "Save changes?" prompt is open
    no longer stacks another prompt on top.
  - Windows: pasting reads the clipboard text safely even when another
    program's clipboard data is missing its terminator.
  - Go To Line opens with the current line filled in (Windows and Linux). An
    out-of-range number shows a message and leaves the dialog open so you can
    correct it, instead of closing it, and a very large number no longer
    jumps to the top of a word-wrapped document.
  - Linux: Time/Date (F5) and the print header's time leave out the seconds
    in every locale and show a four-digit year, like Notepad. A non-UTF-8
    locale no longer deletes the selected text instead of inserting the stamp.
  - Linux: Select All leaves the caret at the end of the document, as in
    Notepad.
  - Linux: Ctrl+. and Ctrl+; no longer open GTK's emoji picker.
  - Linux: with the Markdown tools or Tab-inserts-spaces on, an input method
    (CJK, compose keys) gets Enter and Tab first, so confirming a composition
    no longer continues a list or inserts spaces.
  - Linux: opening the Edit menu, the right-click menu or Preferences no
    longer stalls while npad waits on the clipboard owner or on xdg-mime.
  - Linux: each click on the line-ending or encoding part of the status bar
    no longer leaves a hidden menu behind.
  - Linux: file names that are not valid UTF-8 show correctly in the title
    bar, Recent Files, the save and binary-file prompts, printouts, the
    Debug page and `npad --print` errors, and Save As keeps such a name
    unchanged.
  - Linux: Recent Files lists ten files, as on Windows, and the tenth opens
    with Alt+0. On Windows the tenth no longer shares Alt+1 with the first.
  - Linux: New Window and recovered windows work again after npad is upgraded
    while it is running, and if a window cannot be started npad says so.
  - Windows: half-point font sizes such as 10.5 pt are kept. The font dialog
    only offers 6 to 72 pt, the sizes npad can display.
  - Linux: a half-point font size such as 10.5 pt, from the font chooser or
    imported from the Windows build, is kept, shown and printed at that size
    instead of falling back to 11 pt.
  - Windows: in a High Contrast theme, the default Light scheme (and the
    System scheme) uses the theme's colours, as Notepad does, and updates as
    soon as High Contrast is turned on or off.
  - Windows: with the Markdown tools on, the right-click menu no longer has
    duplicate shortcut letters (U, T, D and P).
  - Windows: the font dialog opened from Preferences blocks the Preferences
    window while it is open.
  - Windows: in Preferences > Defaults, the print header field's shortcut is
    now Alt+H, so it no longer clashes with Alt+E for the default encoding.
  - Windows: a fatal start-up error, such as the window failing to open, is
    shown in a message box instead of npad silently not starting.
  - Windows: the copyright line in npad.exe's file properties shows ©
    instead of "Â©".
- **Window position**
  - Windows: with the taskbar at the top or left of the screen, the window no
    longer creeps further up or left each time it opens, and a window whose
    title bar had gone off-screen is moved back where it can be grabbed. On
    monitors offset vertically, a window whose title bar is on one monitor and
    most of its body on another is no longer moved down when npad starts.
  - A window closed while maximized opens maximized straight away, without
    first flashing at its normal size (Windows and Linux).
  - Linux (X11): a window closed while maximized is restored to where it was,
    not to the corner of the screen, even on window managers that send
    several configure events while maximizing.
- **Markdown tools and rich paste** (Windows and Linux)
  - Sort Lines and Unique Lines are fast on large documents: a 100,000-line
    log sorts in a fraction of a second instead of over a minute with the
    window frozen.
  - With Markdown support on, Ctrl+V (Lists paste) changes only content that
    contains a list. Code copied from VS Code, terminal output and spreadsheet
    cells paste as their normal text, with indentation and columns intact.
  - Lists pasted from Google Docs, LibreOffice and similar apps keep each
    bullet on the same line as its text. Line breaks and text after a nested
    list stay indented under their item.
  - Paste as Markdown from Google Docs no longer wraps the whole paste in
    stray `**` lines, and keeps the document's real bold and italic.
  - Paste as Markdown writes bold, italic, code and links only around real
    text. Empty formatting no longer turns into a horizontal rule, and
    emphasis no longer runs across paragraphs.
  - Paste as Markdown nests items under numbered list items correctly, keeps
    a list's starting number (and gives a list that starts above 1 right
    after text its own paragraph), keeps a quote inside a list item in the
    item and a list inside a quote its markers, keeps every column of a table
    (merged cells included), keeps the `#` of a heading such as "Issue #", and
    escapes text that Markdown would otherwise read as formatting (backticks
    in code, brackets in link text, URLs with spaces). Line breaks are
    removed from link and image addresses.
  - Escapes in Convert Delimiters, Find/Replace and the custom indent prefix:
    an emoji written as a `\u` surrogate pair (`\uD83D\uDE00`) now works, and
    `\0` no longer silently cuts the text short.
  - Unindent now removes a custom indent prefix that starts with spaces or a
    tab (for example "  - " or a tab followed by "* ").
- **Printing**
  - Windows: ticking "Print to file" in the Print dialog asks where to save
    the file, instead of sending the job to the printer anyway.
  - Windows: cancelling Microsoft Print to PDF's save prompt no longer says
    the document could not be printed.
  - Windows: bold and italic editor fonts print, and show in Print Preview,
    as bold and italic.
  - Windows: Print Preview and printing of very long lines (for example a
    large one-line JSON file) are much faster.
  - Windows: printing no longer splits an emoji or other character outside
    the Basic Multilingual Plane across two lines, or prints one that follows
    a tab near the right margin past the margin.
  - Windows: Print Preview follows a Windows light/dark switch under the
    System colour scheme, opens on the same monitor as its document, and
    turns one page per wheel notch, so a touchpad swipe no longer skips many
    pages. Enter presses its focused toolbar button.
  - Windows: Close All while Print Preview is open (or while a print dialog is
    up) no longer leaves the document usable under its own save prompt. The
    preview closes first, and a close that arrives during printing waits
    until printing has finished. An update that finishes downloading while
    Print Preview is open no longer closes the preview; the install prompt
    appears once you close it.
- **Updates** (Windows unless noted)
  - Install now no longer closes every npad window when Windows refuses to
    start the installer (antivirus, Smart App Control). The installer is
    started first, and you are told why if it cannot run.
  - A copy installed from the MSI now updates with the MSI, in the same
    per-user or all-users scope, instead of gaining a second per-user install
    in Add/Remove Programs. Only the copy the MSI installed updates through
    it, so a portable copy on the same PC no longer upgrades the MSI install,
    and an MSI update no longer brings back file associations you unticked
    on Preferences > Associations. An MSI from before 0.36.0, which did not
    record its folder, counts only for a copy in its default folder, so a
    portable copy elsewhere no longer updates through it either.
  - An update installer with a valid signature is no longer rejected as "not
    valid" on a PC that has not yet cached the signing root certificate.
  - An npad running as administrator now closes for an in-app update like the
    others. Any window that does not close is named, with an option to try
    again.
  - In "prompt" or "download and install automatically" mode, saying "not
    now" is remembered until you sign out, so each new window no longer
    downloads and asks again. Two windows can no longer download the update
    at the same time.
  - Preferences > Updates refreshes after Check Now, and update messages
    started there appear over the Preferences window.
  - Help > Check for Updates while the start-up check is still running now
    reports that check's result, instead of doing nothing (Windows and Linux).
  - Update errors now say what happened, for example GitHub's rate limit,
    instead of always "Could not reach github.com" (Windows and Linux).
- **Installers** (Windows)
  - Uninstalling an all-users npad no longer strips .txt, .log, .ini and .xml
    of Windows' own file type (name, icon, New > Text Document). Setup now
    claims a file type only when no other program owns it, and uninstall
    hands back what was there.
  - The MSI installed with `ALLUSERS=1` now installs the bundled fonts and
    adds npad to the machine PATH, not just the installing account's PATH.
  - Re-running setup with "Open 'notepad' with npad" or "Add npad to the PATH"
    unticked now turns them off.
  - Fonts installed for just you now work straight away, without signing out
    first. This needs Windows 10 version 1803 or later: setup still runs on
    any Windows 10 (Windows Server 2016 and 1607 LTSB included), but a
    per-user install on an older build leaves the bundled fonts out, because
    those builds have no per-user font store. OpenDyslexic is registered once,
    under its OpenType name, not twice.
  - npad comes back after a per-user silent install, started only once setup
    has finished (so a font preset chosen with `/MERGETASKS=fontdefaults2`
    shows straight away and is kept), and after a setup that was cancelled or
    failed after closing it. Its windows are restored.
  - An all-users install no longer offers to set the default fonts, which
    changed the elevating administrator's settings instead of yours.
  - The setup EXE and the MSI no longer install npad a second time beside
    each other. Each now refuses while the other's installation is there and
    says to uninstall it first; a silent install fails with a line in its log
    (setup: exit code 1, MSI: 1603) instead of adding a second npad to
    Installed apps whose uninstaller would break the first.
  - An all-users uninstall with the setup EXE now also removes the
    uninstalling account's per-user Default apps entry
    (`HKCU\Software\RegisteredApplications`), which was left naming a key
    the uninstall had deleted.
- **Releases**
  - Release downloads are complete from the moment a release appears.
    Releases are now prepared privately and published only after every file
    is attached and checked, so the in-app updater can no longer find a new
    release whose installer is still uploading.
  - `CHECKSUMS.txt` lists every download; it had silently left out the .deb
    packages.
  - Linux: a .deb built without nfpm (`make deb`'s fallback) now marks a
    release candidate as one, so apt replaces it with the final release.

### 🔒 Security
- **Saves cannot be redirected** (Windows and Linux). Temporary files used
  while saving now have random names and are created exclusively, so another
  account cannot redirect a save with a planted link, and several npad
  windows saving at once no longer break each other's saves.
- **"Open with the default app" asks first** (Windows and Linux) when the
  file is a program, script, shortcut or installer, and warns that opening it
  may run it.
- **Linux: crash-recovery snapshots and settings.json are private to your
  account** (folders 0700, files 0600). An existing recovery folder is
  tightened as soon as npad looks into it at startup, so leftovers from older
  versions stop being readable by other users straight away.
- **The internal `--recover` option only accepts npad's own recovery ids**
  (Windows and Linux), so a crafted command line can no longer rename or
  delete files elsewhere.
- **Windows: the updater runs exactly the file it verified.** The download is
  checked in memory, saved under a name of its own and kept locked until the
  installer starts. A digitally signed npad accepts only an installer signed
  by the same publisher.
- **Windows: system DLLs load only from System32.** A portable npad run from a
  folder such as Downloads can no longer be tricked into loading a planted
  DLL that sits beside it.
- **Windows: fewer senders for npad's own window messages.** Only an elevated
  npad (Run as administrator) accepts them from lower-integrity processes, so
  that settings changes, Close All and the update handoff reach it; a normal
  npad accepts them only at its own integrity level.

### 🔧 Internal
- **Release checks come first.** A release stops before anything is built if
  the tag, `src/main.h`, `npad.rc`, the CHANGELOG entry or (for a final
  release) the AppStream metainfo disagree
  (`scripts/check-release-version.sh`), and CI checks the same on every
  change. A release is created as a draft,
  filled, validated and only then published; `CHECKSUMS.txt` is built from
  every asset's own `.sha256` and checked against a paginated asset listing.
  Dry runs keep the `CHECKSUMS.txt` they would have published as the
  `npad-dry-run-checksums` workflow artifact. `scripts/release.sh` runs the
  gate and the local checks, then prints the dry-run and tag commands; it
  tags and pushes only with `--push`.
- **Pinned and least-privilege CI.** Workflow actions are pinned by commit,
  the signing client and Inno Setup by version and hash, and every release
  job gets only the permissions it needs. Dependabot's GitHub Actions bumps
  target the linux integration branch instead of main.
- **More checks in CI.** The unit tests run under ASan/UBSan, on Windows x64
  with the compiler that builds the shipped npad.exe (once per job, with the
  registry test behind the Makefile's `NPAD_ALLOW_REGISTRY_TESTS` gate), and
  natively on Windows on Arm. CI checks that the x64 and arm64 builds still
  delay-load their optional DLLs and that every file the installers reference
  exists, and it now also runs for changes to README.md, DOCUMENTATION.md and
  CHANGELOG.md.
- **New test targets.** `make test-windows` builds the unit tests as Windows
  programs and runs them when you are on Windows (the registry test only with
  `NPAD_ALLOW_REGISTRY_TESTS=1`). `make test-sanitize` runs the unit tests
  under AddressSanitizer and UBSan, and `make test-fuzz` runs seeded random
  tests of the settings reader, crash-recovery files, HTML paste, the list
  tools and update version ordering (its scratch files go under `$TMPDIR`;
  CI points that at tmpfs, where the saves' fsync is cheap, so the default
  5000 iterations fit its time limit). `make test` gains suites for atomic
  saves, the editor core, print pagination, time formats, RichEdit text
  conversion, the release scripts and the platform stubs.
- **Isolated, portable tests.** Each suite runs in its own temporary folder
  with its own settings location, so the tests never write into the source
  tree or touch your real npad settings. Test builds (`-DNPAD_TEST_HOOKS`)
  keep their settings in `$NPAD_TEST_CONFIG_DIR`, and on Windows get no
  settings folder at all without it. The tests pass on Windows itself: two
  suites no longer crash, test files are written byte for byte, and every
  test exe has an asInvoker manifest, so `test_update_check.exe` no longer
  asks for administrator rights. A failing test no longer also prints PASSED,
  and a test interrupted half way no longer makes every later run fail.
- **Developer scripts leave your desktop alone** (Windows).
  `measure-startup.ps1`, `probe-prefs.ps1` and `probe-installer.ps1` no
  longer close or kill other programs. They touch only the npad or setup they
  started, close it gracefully, run npad minimized without activating it and
  with a temporary private profile, and report anything that would not exit.
  `probe-prefs.ps1` defaults to the real Find (2107) and Replace (2108)
  command IDs; its old example posted File > Save and Save As.
- **Build fixes.** `make windows` builds even when llvm-mingw's bin folder
  comes first on PATH, and `make windows-arm64 LLVM_MINGW=<dir>` finds
  llvm-mingw without PATH. `make linux` no longer fails when the ncurses
  development package is missing: it builds the desktop app and skips the
  unfinished terminal stub, saying how to get it (headers found through a
  CFLAGS `-I` count). The macOS stub links again, and `make test` checks that
  every stub backend has all the functions the shared code needs.
  `build-installers.ps1` requires WiX 6 (CI's 6.0.2) and says how to install
  it. Wide format strings use `%ls` and `%hs` throughout.
- **Two tools for looking at the UI without the desktop** (CONTRIBUTING.md).
  `make dialog-preview` builds `dialog-preview.exe`, which saves npad's Win32
  dialogs and Preferences pages as PNGs straight from the resources, with no
  npad code, settings or focus change; CI builds it so it keeps working.
  `scripts/broadway-run.sh` runs the Linux build in a browser tab under GTK's
  Broadway backend with a throwaway profile, its own session bus and a time
  limit, and refuses a display someone else is using.

## [0.35.0] - 2026-10-17

### ✨ Highlights
- **On Windows, this release is about Windows on Arm.** There are now native
  arm64 builds (installer, MSI and portable) alongside x64, and the update
  check offers each copy of npad the build for its own architecture. Nothing
  changes in day-to-day use on an x64 PC.
- **Linux catches up with Windows.** Preferences (with OK, Cancel and Apply),
  Format > Font, and the optional Markdown list tools all arrive, with the
  same settings and defaults as the Windows build.
- **Linux behaves like Notepad.** npad's own right-click menu, drag a file
  onto the window to open it (hold Ctrl to insert its text instead), Ctrl and
  the mouse wheel to zoom, a scroll bar that stays put, and an optional prompt
  when another program changes the file you have open.
- **Linux fits your desktop.** The `system` colour scheme follows your
  desktop's light/dark setting as it changes, including a dark window frame on
  themes with no dark variant. npad gets a properly sized icon with a dark
  version, settings follow `$XDG_CONFIG_HOME`, and new documents use LF line
  endings.
- **More Linux machines.** arm64 (Raspberry Pi and other Arm boards) and
  riscv64 packages join amd64, in the signed apt and dnf repositories at
  <https://pkg.npad.dev>.

### 🆕 Features
- **Linux: the Markdown list tools** (`ui_gtk_lists.c`, with the same keys and
  rules as the Windows build). With `list_tools_enabled` on, a **Markdown**
  menu appears between Format and View - and disappears again as soon as the
  setting is turned off, in every open window - and its items are mirrored at
  the end of the right-click menu, greyed while the document is empty.
  - *Sort* (Ascending, Descending, Case Sensitive), *Unique*, *Convert
    Delimiters...* (From / To with recent values, Swap, escapes, Selection
    only) and *Indent* / *Unindent*, which take the selected lines, or the
    caret's line. Sort and Unique take the whole document when no line break
    is selected. The Indent submenu has the seven formats, with *Custom...*
    prompting for a prefix. Every transform is a single undo step, and one
    that changes nothing leaves the document unmodified.
  - **Tab** indents a selection and **Shift+Tab** unindents the selection or
    the current line (plain Tab with nothing selected still types a tab); a
    preference moves both to **Ctrl+]** / **Ctrl+[**. **Enter** on a list line
    starts the next line with the same indent and marker, and on an empty bullet
    removes the marker to end the list. **Ctrl+X** with nothing selected cuts the
    line, and the next **Ctrl+V** puts it back above the current line.
  - **Rich-text paste.** Ctrl+V and Ctrl+Shift+V convert the clipboard's HTML
    to lists or Markdown as chosen in Preferences (defaults: Lists, Plain), and
    Markdown > Paste as Markdown always converts fully. The HTML may arrive as
    UTF-8 or UTF-16, as browsers offer it. A plain-text clipboard, and every
    paste while the tools are off, pastes plain.
  - The Enter rule is now a unit-tested core function, `list_marker_length`.
- **Linux Preferences dialog.** A notebook of the Windows pages minus the two
  that are Windows-only: there is no Updates page (Linux updates through apt
  or dnf), and Associations is a single *Make npad the default text editor*
  button that runs `xdg-mime default io.github.platima.npad.desktop
  text/plain` for your account - only when you click it. Like the Windows property
  sheet it has OK, Cancel and Apply (Apply stays greyed until you change
  something); only the settings you changed are written, so a page you merely
  looked at can never write its whole state back. Export, Import and Reset All
  Preferences are on Backup (Reset keeps recent files, window position and
  Find/Replace options and history, as on Windows; Import refuses a file that
  is not a JSON object). The Markdown page edits the keys the list tools read.
  The Debug page
  shows Linux diagnostics (GTK and display backend, session, locale, paths,
  window count, startup profile) with a Copy Diagnostics button.
- **Linux Format > Font.** GTK's font chooser writes the same font keys
  (face, size, weight, italic) as the Windows dialog, for the font type the
  window is showing, and updates every open window live.
- **Linux: npad's own context menu** replaces GTK's stock text-view menu, in
  the same order as on Windows and greyed by the same rules (it shares the code
  that greys the Edit menu). It opens from the mouse and from Shift+F10 / the
  Menu key. With Basic Markdown support on, the Markdown list tools follow it.
- **Linux: drag a file onto the window** to open it, through the usual "save
  changes?" prompt. Hold **Ctrl** while dropping and the file's text is
  inserted at the drop point instead, as one undo step (the Windows build
  inserts at the caret). Only the first file of a multi-file drop is used,
  and dropped text still goes in as text.
- **Linux: external-change detection.** With `watch_file_changes` on, bringing
  the window forward after another program changed or deleted the open file
  asks what to do, in Windows' wording: *Reload from disk* (discards unsaved
  changes), *Save as a different file*, *Keep editing* - the default, which
  Esc also chooses, because it is the only one that writes nothing - and *Stop
  telling me about this file*. A deleted file offers no Reload. Nothing is
  polled; the check happens on activation.
- **Linux: Ctrl + mouse wheel zoom**, in 10% steps like Ctrl+Plus / Ctrl+Minus.
  Smooth-scrolling wheels and touchpads are accumulated, one step per whole
  notch, so a touchpad swipe does not run away.
- **Windows on Arm (arm64) builds.** Every release now also ships
  `npad-v<v>-setup-win-arm64.exe` (Inno Setup, Windows on Arm only),
  `npad-v<v>-msi-win-arm64.msi` (WiX, platform arm64) and
  `npad-v<v>-portable-win-arm64.exe`, signed like the x64 ones. Installing
  either architecture over the other upgrades in place (one AppId, one MSI
  UpgradeCode). The x64 installer still installs on Windows on Arm, under
  emulation.
- **The in-app updater downloads the installer for its own architecture**,
  decided when npad was compiled: an arm64 build fetches
  `-setup-win-arm64.exe` and is never handed the x64 installer - on a release
  without one it reports that, rather than falling back. An x64 build running
  under emulation on an Arm PC keeps updating to x64.
- **Linux arm64 and riscv64 packages**: `npad_<v>_arm64.deb` /
  `npad-<v>-1.aarch64.rpm` and `npad_<v>_riscv64.deb` /
  `npad-<v>-1.riscv64.rpm`, next to amd64 / x86_64. arm64 has the same floor
  as amd64 (Debian 12, Ubuntu 22.04); riscv64 needs Debian 13 / Ubuntu 24.04
  or newer, since nothing older has an official riscv64 port. The apt and dnf
  repositories at pkg.npad.dev serve all three.

- **Linux: the `system` colour scheme follows the desktop's light/dark
  preference.** It reads `org.freedesktop.appearance color-scheme` from the
  xdg-desktop-portal Settings interface and follows its `SettingChanged`
  signal, so switching the desktop between light and dark re-themes every
  open npad window immediately. Without a portal (or when it expresses no
  preference) it falls back to GTK's own `gtk-application-prefer-dark-theme`
  as before. The portal is only asked when the scheme is `system`, and a
  repeat of the same value, or any other portal setting changing, does
  nothing, so idle windows are not re-themed.
- **Linux: dark schemes now darken the window frame on themes that have no
  dark variant.** GTK's "prefer dark" hint only works for themes that ship one
  (Adwaita, Yaru); the Mint-Y family, Arc and others make dark a separate
  theme, so on Linux Mint (MATE, Cinnamon) the `dark` and Solarized Dark
  schemes left a light frame around a dark page and `system` could not follow
  a dark desktop at all. npad now switches its own windows to the installed
  dark sibling theme (`Mint-Y` -> `Mint-Y-Dark`, `Mint-Y-Aqua` ->
  `Mint-Y-Dark-Aqua`, `Arc` -> `Arc-Dark`) for a dark scheme, and back when the
  scheme turns light. A light theme with no dark sibling at all (Cinnamon's
  TraditionalOk) falls back to GTK's built-in Adwaita in its dark variant; a
  theme that is already dark (BlackMATE) is left alone. Nothing is written to
  your desktop's settings.
- **Linux: `system` no longer shows a white page in dark chrome.** Some dark
  themes (BlackMATE, found on Mint MATE) keep their text areas white. When the
  desktop prefers dark and the theme's own text area is light, `system` now
  uses the Dark scheme's page colours instead; a theme with a genuinely dark
  text area is left alone.
- **Settings honour `$XDG_CONFIG_HOME` (Linux).** Settings and crash-recovery
  snapshots live in `$XDG_CONFIG_HOME/npad` when the variable is set to an
  absolute path (an empty or relative value is ignored, per the XDG spec),
  otherwise `~/.config/npad` as before. When the new location has no
  `settings.json` yet but `~/.config/npad/settings.json` exists, npad reads
  that one - the old file is only read, never moved or deleted, and the next
  save writes the new location. Windows is unaffected.
- **Linux: a saved window position that is off every monitor is replaced.**
  On X11, a position left over from an unplugged monitor or a changed layout
  opens the window centred on the primary monitor instead of out of reach;
  the corrected position is what gets saved. (Wayland ignores positions.)
- **Linux: every npad window and dialog uses npad's icon.** The installed
  `io.github.platima.npad` hicolor icon is the window icon, the default icon
  of Preferences, Find and the other dialogs, and the logo in About; a build
  run from the source tree, with no icon installed, keeps the stock
  text-editor icon.

### 🔄 Changed
- Linux: Edit > Preferences and Format > Font are no longer greyed out.
- **Linux: new documents default to LF line endings**, the native text-file
  format there, instead of Windows' CRLF. The same applies to an opened file
  with no line breaks (or an empty one), and to the Defaults page's "Default
  line endings" when you have never chosen one (`default_line_ending` is
  platform-dependent when unset: CRLF on Windows, LF on Linux). A choice you
  have saved is honoured, so a settings file imported from Windows keeps its
  CRLF. Windows is unchanged.
- **Linux: the vertical scroll bar is permanent**, greyed out when the text
  fits - like the Windows build and Notepad - instead of coming and going.
  This also keeps the text a constant width, so wrapped lines no longer
  reflow when a document grows past one screen. GTK's overlay scroll bars are
  turned off for the text area, since they hide themselves whatever the
  policy says. With Word Wrap off the horizontal bar follows the same rule.

### 🐛 Fixed
- **Linux: the app icon looked stretched and oversized in the panel.** The
  hicolor PNGs were not distorted (each size is the artwork at one uniform
  scale), but the notepad ran to the very edge of every canvas, 94% as wide as
  it is tall, so beside the line-art icons of a MATE or Cinnamon window list it
  read as a big, wide block. Each size is now regenerated from `assets/` with
  a single scale factor and a transparent margin (1 px at 16, 2 at 24 and 32,
  3 at 48, 4 at 64, 8 at 128, 16 at 256) as the Adwaita application icons
  have, as full-colour PNGs instead of the old heavily quantised palette
  images. `scripts/make-linux-icons.py` produces them.
- **Linux: the window icon did not follow a dark scheme.** There is now a
  second icon, `io.github.platima.npad-dark` (the dark artwork, same seven
  sizes), installed beside the standard one by `make install` and both
  packages. The main window, new dialogs and the About dialog switch to it
  while the View > Dark Mode, Dark or Solarized Dark scheme (or a dark system
  scheme) is active, and back when it ends. The `.desktop` launcher keeps
  `io.github.platima.npad`, and there is still no icon preference on Linux.
  If the dark icon is not installed (a build run from the source tree), the
  standard icon is used.
### 🔧 Internal
- **CI builds every architecture.** Windows arm64 is cross-compiled with a
  pinned, checksum-verified llvm-mingw (`make windows-arm64`,
  `scripts/install-llvm-mingw.sh`); MinGW GCC still builds x64. llvm-dlltool
  has no `-y`, so the arm64 build delay-loads winhttp, bcrypt, comdlg32 and
  msimg32 through lld's `--delayload` instead, from import libraries built from
  the same `.def` files; CI checks that all four really are delay-loaded.
  Linux arm64 compiles natively on GitHub's arm runners in Debian 12, riscv64
  under QEMU in Debian 13, and both are packaged on the host with nfpm
  (`make deb rpm`, which now reads the architecture from the binary's ELF header
  and refuses to label it as any other). Each architecture is install-tested:
  amd64 and arm64 on Debian 12/13, Ubuntu 22.04/24.04 and Fedora; riscv64
  under QEMU on Debian 13, Ubuntu 24.04 and openSUSE Tumbleweed (Fedora has no
  riscv64 image).
- **Compiler warnings now fail CI.** `make WERROR=1` adds `-Werror`, and every
  CI build uses it (Windows x64 and arm64, Linux, the unit tests and the
  packages), after PR #19's use-after-free merged with GCC warning about it.
  The warnings that surfaced under GCC and clang were fixed in the code and
  tests, with no behaviour change. Local builds are unchanged.
- **Release dry run.** `release.yml` can be run by hand (`gh workflow run
  release.yml -f version=v0.35.0`): it builds, signs, install-tests and
  validates every asset exactly as a tag would, and publishes nothing.
  Validation (`scripts/validate-release-assets.sh`) now checks every asset's
  checksum, the architecture inside each portable exe and .deb, and every
  installer the updater can ask for.

## [0.34.0] - 2026-10-17

### ✨ Highlights
- **npad comes to Linux.** A native GTK 3 build that runs on both X11 and
  Wayland, installed from signed apt and dnf repositories at
  <https://pkg.npad.dev> (Debian 12/13, Ubuntu 22.04+, Mint, Fedora) so it
  updates with the rest of your system. Editing, encodings, Find / Replace,
  printing and crash recovery are in; Preferences, the font picker and the
  Markdown tools are still to come.
- **Find is filled from your selection** (Windows and Linux), as Windows 10
  Notepad does: select a word, press Ctrl+F, and it is already in the box.
  Turn it off under Preferences > General.
- **npad has a home page: [npad.dev](https://npad.dev).** The About box and
  the installers link there.
- **Fixed:** a file opened from the command line by a relative path
  (`npad notes.txt`) now reopens correctly from Recent Files and after a
  crash.

### 🆕 Features
- **Find is filled from the selection (Windows and Linux).** Since Windows 10
  1809, notepad.exe puts the selected text in "Find what" when Find or Replace
  is opened; npad did not. Ctrl+F / Ctrl+H now do, on by default for that
  reason, with the text selected so typing replaces it. Only a non-empty,
  single-line selection of at most 255 characters seeds the box - anything
  else leaves the last search term as before. One preference, **Fill Find
  with the selected text** (Preferences > General, key `find_seed_selection`),
  turns it off, and the same key and rule apply on every platform; the rule
  lives in a unit-tested core module (`find_seed`) so the terminal and macOS
  builds will share it. With "Interpret escapes" on, a selected `C:\new` is
  seeded as `C:\\new` so it still finds itself. Reset All Preferences resets
  it even though its key starts with `find_`.
- **Linux desktop build, foundation round.** npad now builds as a native GTK 3
  app on Linux - one binary, `npad-linux`, that runs on both X11 and Wayland
  (GDK picks the display server at runtime). It replaces the empty X11 and
  Wayland stubs. This round lays the groundwork rather than finishing the
  port: the window, menus and shortcuts, editing and the clipboard,
  undo/redo, open and save with each file's encoding and line endings
  preserved, recent files, word wrap, monospace, zoom, the colour schemes,
  the status bar and its pickers, and Time/Date are all in. Find/Replace,
  Preferences, Font and printing are greyed out until the next rounds port
  them. [LINUX_PORT.md](LINUX_PORT.md) tracks what is done, how to test it,
  and the remaining checklist.
  - **Every window still knows about every other.** On Windows, npad's
    windows coordinate through a broadcast window message; Wayland lets an
    app see nothing of other apps' windows, so on Linux the same messages go
    over D-Bus. A preference changed in one window applies live in all of
    them, Close All closes them all (each with its own save prompt), and view
    sync works as on Windows. D-Bus support is part of GLib, which GTK
    already needs, so nothing new is required to run npad. Without a session
    bus npad still edits files; the windows just stop syncing.
  - **Logging out keeps unsaved work.** When the session ends (or npad is
    sent SIGTERM), npad parks unsaved changes without prompting and the next
    launch reopens them silently - the Linux counterpart of the Windows
    restart handling.
  - **Crash recovery works the same way as on Windows**: a snapshot on the
    first edit, then every 30 seconds, offered back after a crash.
- **Linux: Find, Replace and Go To Line.** The Edit menu's Find, Find Next /
  Previous (F3 / Shift+F3), Replace and Go To (Ctrl+G, or click Ln/Col in the
  status bar) now work in the GTK build, with the same options, settings keys
  and wording as the Windows build: Match case, Match whole word only, Wrap
  around, Highlight all matches, Up / Down (Find only), the optional
  "Interpret escapes" row (shown with Basic Markdown support), search history,
  and "Match n of m" / "Wrapped around" / "Replaced n occurrences" messages.
  - **Replace All is a single undo step**, however many occurrences it
    changed, and Highlight All is a text tag, so it never marks the document
    modified or enters the undo history.
  - Searching works in characters, not bytes: accented and non-Latin text
    matches, folds case correctly (Café finds CAFÉ) and counts as one column
    per character.
  - F3, Shift+F3, Ctrl+F, Ctrl+H and Ctrl+G keep working while the Find /
    Replace dialog has the focus.
  - The dialog is placed by the window manager (centred over the npad window
    by most desktops) rather than at a fixed offset, because Wayland does not
    let an application position its own windows.
- **Linux: Page Setup, Print and Print Preview.** File > Page Setup, Print
  (Ctrl+P) and Print Preview (Ctrl+Shift+P) work in the GTK build, with the
  same behaviour as Windows: they print the *document* rather than the
  window, in the font that window is showing, at the same point size, with
  the Notepad header and footer codes (`&f` `&p` `&d` `&t` `&l` `&c` `&r`
  `&&`) from Preferences > Defaults, and lines too long for the page are
  re-wrapped at a space.
  - **Page Setup** sets paper, orientation and the four margins. Margins are
    stored in thousandths of an inch under the same `print_*` keys as
    Windows, so a settings file means the same on both; the dialog shows
    inches or millimetres to suit your locale, and a margin you did not touch
    is never rewritten by the rounding (0.75 in stays 750, not 752). Paper
    and orientation use GTK's own paper dialog, reached from a button.
  - **Print Preview is npad's own window**, not GTK's stock one: GTK's hands
    a PDF to whatever viewer the desktop has - none, on a minimal install -
    and offers neither Print nor Page Setup. Ours shows the pages as they
    will print, with Print, Page Setup, Previous/Next, Zoom, PgUp/PgDn,
    Ctrl+Home/End and Esc, and re-paginates after Page Setup. The print
    dialog's own Preview button opens it too.
  - **The preview cannot disagree with the page.** Layout is measured once,
    in points, on a Pango context with metric hinting and glyph rounding off,
    and the stored lines are replayed to both. Measured on GTK's own 72 dpi
    print context instead, a 14 pt monospace face rounds each glyph to 8 pt
    and fits five more columns than a preview at another resolution.
  - Set `NPAD_PRINT_EXPORT=/path/file.pdf` to make Print skip its dialog and
    write a PDF - for checking output on a machine with no printer.
- **Linux packaging and desktop integration.** `make install` now installs the
  GTK app as `npad` together with its launcher (`io.github.platima.npad.desktop`,
  registered for plain text, Markdown, JSON, XML and similar types), hicolor
  icons (16-256 px, generated from the npad artwork) and AppStream metainfo,
  under `PREFIX` (default `/usr/local`) and honouring `DESTDIR`; `make
  uninstall` removes them. The empty ncurses stub is no longer installed.
- **`make deb`** builds `npad_<version>_amd64.deb` with `dpkg-deb`. It depends
  on `libgtk-3-0t64 | libgtk-3-0`, so one package covers Debian 12/13 and
  Ubuntu 22.04/24.04, and its `libc6` floor is read from the binary. CI builds
  and validates it on every push; releases attach it with a checksum, and
  release validation now requires it.
- **`.rpm` for Fedora, and signed apt/dnf repositories.** Releases now attach
  `npad-<version>-1.x86_64.rpm` beside the `.deb` (`make rpm` builds it). Both
  packages are described once in `packaging/linux/nfpm.yaml` and built by
  [nfpm](https://nfpm.goreleaser.com) inside a Debian 12 container, so the
  binary runs on Debian 12/13, Ubuntu 22.04+, Mint 21+/LMDE and current
  Fedora. CI installs each package on those distros and checks every shared
  library resolves, and fails if the libc floor rises above Ubuntu 22.04's.
  Releases also notify `platima/npad-packages`, which publishes signed
  repositories at <https://pkg.npad.dev> so `apt upgrade` and `dnf upgrade`
  keep npad current. Setup instructions are in the README and
  [DOCUMENTATION.md](DOCUMENTATION.md#installing-on-linux).
  - `make deb` uses nfpm when it is installed and falls back to `dpkg-deb`
    otherwise; CI fails if the two ever disagree about the package's
    dependencies.
  - The release workflow reads a new `NPAD_PACKAGES_TOKEN` secret for that
    notification (see the comment on the `notify-packages` job). Without it
    the job warns and the repositories pick the release up at their next
    daily rebuild.

### 🔄 Changed
- **npad has a home page: [npad.dev](https://npad.dev).** The About box
  (Windows and Linux), `npad --version`, the Windows installers' "more
  information" link in Apps & features, and the Linux package and AppStream
  metadata now point there. Issues, releases and the update check stay on
  GitHub.

### 🐛 Fixed
- **A file opened from the command line by a relative name is remembered by
  its full path.** `npad notes.txt` stored "notes.txt" in Recent Files and in
  crash-recovery snapshots, so reopening it later from anywhere else failed.
  The name is now resolved against the folder npad was started in, on both
  Windows and Linux.

### 🔧 Internal
- **The GTK port now passes `make lint`.** CI ran only on pull requests into
  `main`, so the Linux branch first met CI's cppcheck 2.13 late; it found ten
  style issues in the GTK files, now fixed. CI now also runs on pull requests
  into `linux`. The fixes const-qualified the GDK event parameters of the
  status-bar click, window-state, Find dialog and print preview key callbacks,
  made the window parameter of the `ui_is_window_maximized` / `ui_can_undo` /
  `ui_can_redo` / `ui_is_text_modified` queries (and their `ui_platform_*`
  implementations on every platform) `const`, and narrowed the
  scope of a local in the Recent Files handler. No behaviour change.
- A platform-neutral undo history (`src/core/undo.c`, with tests) for text
  widgets that have no undo of their own: GTK 3's, and later the terminal
  builds'. Typing undoes a word at a time, runs of Backspace or Delete undo
  together, and compound edits undo as one step.
- CI builds and checks `npad-linux` instead of the two stubs. `make linux`
  needs `pkg-config` and `libgtk-3-dev`.

## [0.33.0] - 2026-09-27

### 🆕 Features
- **Preferences > Associations: choose which file types npad is offered for,
  without re-running setup.** The same five groups the installer offers -
  Text, Markdown & documents, Data, Config and Logs - as tick boxes. The page
  reads the registry rather than remembering its own state, so it always
  shows what is really registered, including what the installer wrote. On
  npad's default per-user install those entries live exactly where the page
  writes, so unticking a group genuinely undoes the installer's work.
  - **Only what you toggle is changed.** Apply touches exactly the groups
    whose boxes you changed, and nothing else - not a group you left alone,
    not one registered by some other copy of npad, not one an older
    installer registered only in part.
  - **npad cannot make itself the default app, and the page does not
    pretend to.** Since Windows 8 the default handler is hash-protected, and
    since 2024 a kernel driver enforces it and blocks reg.exe, regedit and
    PowerShell as proxies. Ticking a box adds npad to **Open with** and to
    Windows 11's Default apps page; **Set Default Apps...** opens that page
    (straight to npad's own entry on Windows 11) where you can choose.
  - **It never takes ownership of a file type.** The installer sets each
    extension's default value to npad's ProgID; the page deliberately does
    not, because that overwrites whatever previously owned the type with no
    backup. Unticking removes that value only when it names npad's own
    ProgID - another app's claim is left exactly as it was.
  - **Save for all users (requires elevated permissions)** switches the boxes
    to every account on the computer. Applying a change there relaunches npad
    elevated, through the standard consent prompt; declining changes
    nothing. It is available only when npad is installed under Program Files,
    as the system records it: a per-user or portable copy lives where other
    accounts cannot run it from, and where its owner could later replace it.
    The elevated process checks that again for itself, writes the all-users
    hive only, and accepts nothing but the five group names - no temporary
    file, nothing user-supplied crossing the boundary.
- **Updates no longer undo the page.** Inno Setup re-applies the task ticks
  from the original install on every upgrade, so an update used to quietly
  re-register every type you had since unticked. npad's in-app updater now
  tells setup which groups are not registered. It never asks setup to *add*
  a group: the installer's tasks also take ownership of the file type, which
  the page deliberately never does. When both a per-user and an all-users
  install exist, setup asks which to upgrade, so nothing is passed.
- **Uninstalling (setup EXE) removes every npad file type registration**,
  including groups added from the page after install, which the uninstaller
  had no record of. On an all-users install it also removes the per-user
  registrations of the account running the uninstall; other accounts'
  per-user entries are beyond an uninstaller's reach. The MSI does not do
  this: an MSI upgrade uninstalls the old product first, so a removal rule
  there would wipe the page's registrations on every upgrade.

### 🔧 Internal
- `tests/test_assoc_win32.c` (`make test-assoc-win32`, run on Windows) drives
  the real registry module against a sandbox: `RegOverridePredefKey`
  redirects HKCU and HKLM for that one process, so nothing the machine uses
  is touched. 16 tests, 67 assertions. Nine deliberate mutants are each
  caught: claiming ownership, a loosened elevated-argument parser, clearing
  another app's claim, rewriting untouched groups, dropping the elevated
  location check, believing the ProgramFiles environment variable, the
  updater selecting registered groups, the updater guessing between two
  installs, and counting a leftover Open With entry as a registration.
- Two adversarial reviews. The first found the all-users gate could be
  bypassed from a copy outside Program Files, and that Apply rewrote
  registrations whenever the tab had merely been visited. The second found
  that the first round's updater fix would have made the installer take
  ownership of every type ticked on the page, and that the MSI cleanup would
  have run on every upgrade. All fixed, each with a test that fails without
  the fix.

## [0.32.8] - 2026-09-18

### 🐛 Fixed
- **Ctrl+P from Print Preview opened the print dialog without focus**, so
  Enter did nothing until it was clicked. The print hook added in v0.32.7
  answered every message with 0 - which, for WM_INITDIALOG, tells the dialog
  the hook has set focus itself, so it never focused its default button.
  From the editor that was masked by activation; from the preview, whose
  owner is deliberately disabled, nothing rescued it. The hook now answers
  WM_INITDIALOG correctly and brings the dialog to the front.

## [0.32.7] - 2026-09-18

### 🐛 Fixed
- **The Print dialog still said "Portrait" for a landscape job, even seeded.**
  Windows 11's modern print dialog ignores the DEVMODE an application passes
  in - orientation and paper included - whatever "let the app change my
  printing preferences" says. This is a known Windows 11 behaviour affecting
  every classic Win32 application. npad now opens the classic print dialog
  instead (comdlg32 falls back to it when the app supplies a print hook),
  which honours the Page Setup choices. That dialog has no preview pane, so
  the "This app doesn't support print preview" message goes with it.
- **Install Now gave no sign that anything was happening** while the update
  downloaded, so it got clicked several times. Preferences > Updates now
  greys out Install Now and Check Now for the duration and runs a progress
  marquee beside the current version; the same applies to a check in
  progress, and to a download already running when the page is opened.

## [0.32.6] - 2026-09-18

### 🐛 Fixed
- **The Print dialog said "Portrait" while the page came out landscape.** It
  was opened with no DEVMODE, so it showed the printer's own defaults; npad
  applied the Page Setup orientation and paper only after it closed. The
  dialog is now seeded with those choices, so what it shows is what prints.
  Page Setup remains the source of truth, as in notepad.exe.

## [0.32.5] - 2026-09-18

### 🐛 Fixed
- **A second npad opened from Start > Run, Explorer or the command line landed
  exactly on top of the first.** Only New Window (Ctrl+Shift+N) and crash
  recovery cascaded; any other launch went to the one saved position. It had
  *looked* like it cascaded before, because until a window is first resized
  there is no saved position and Windows staggers the placement itself - so
  the behaviour changed the day the position was remembered, not with any
  release. Every launch now cascades past the npad windows already open, with
  the same 80 px step New Window uses.

## [0.32.4] - 2026-09-17

### 🐛 Fixed
- **Installer: the "Launch npad" boxes on the Finished page had the same
  clipped check boxes** as Components and Tasks in v0.32.2 - it is the third
  instance of the same list control, and v0.32.3 scaled only the first two.
- **Preferences > General: the print header and footer fields overlapped the
  check box above them.** They have moved to **Defaults**, along with the
  Find/Replace wrap-around default - General is the file-handling page, and
  neither belonged there.

### ✨ Improved
- **Releases are code-signed** with Azure Artifact Signing (formerly Trusted
  Signing): the portable exe, the installer, its uninstaller, and the MSI.
  The runner authenticates to Azure with a federated credential - no key or
  secret is stored anywhere - and each signature is timestamped, so it outlives
  the short-lived certificate. Signing is gated on the repository's `AZURE_*`
  variables; with them absent a release still ships, unsigned. SmartScreen
  reputation builds over the first few signed releases rather than instantly.
- **The portable exe is now the very same binary the installers carry.** It is
  built once on the Windows runner alongside the installers, signed once, and
  published as-is. Previously it was a separate cross-compiled build.
- **Find and Replace dialogs no longer carry a band of dead space** at the
  bottom when Markdown support is off. That row is the "Interpret escapes"
  option, which only appears with Markdown support on; the dialog now resizes
  as the row is shown or hidden, including live when the setting changes.

## [0.32.3] - 2026-09-16

### 🐛 Fixed
- **Installer: the Components and Tasks check boxes were drawn half outside
  the list at 150% scaling.** Inno Setup's check list places its boxes at a
  raw 2-4 pixel offset that it never scales, while the box glyph itself grows
  with DPI; at 150% the top-level boxes fell off the left edge (nested ones
  only survived because their indent pushed them right). Reproduced with Inno
  6.7.0 and 6.7.3, in every wizard style, and fine at 96 DPI. The installer
  now scales that offset itself. Nothing in npad's script had changed - the
  trigger was the display, not the release.
- **Installer: "Markdown & documents" rendered as "Markdown _documents".** A
  single `&` is an accelerator prefix in a task description.

### 🔧 Internal
- `scripts/probe-installer.ps1` drives the setup wizard with window messages
  only (no real input), captures the Components and Tasks pages with
  `PrintWindow`, dumps every control's geometry, and exits before anything is
  installed. This is how the above was found and verified.



### 🐛 Fixed
- **Idle windows no longer restamp the document for nothing.** Two things
  happen to an npad window while it sits untouched: another instance saves a
  setting (the automatic update check does this every launch, for every
  window), and Windows broadcasts an *ImmersiveColorSet* change (theme or
  accent - a wallpaper slideshow feeding the accent colour fires one per
  slide). Both re-applied the font and colour scheme to the whole document
  even when nothing had changed, and a document-wide restamp is exactly the
  kind of operation that can move the view. This is the probable cause of the
  **text drifting upward in a window left open**, sometimes to a blank page
  that only repainted on un-maximising. Now:
  - a restamp is skipped outright when the font and colours are unchanged;
  - when one is needed, the first visible line is captured before and
    restored after, so the view cannot move;
  - the control is repainted with `RedrawWindow` rather than just
    invalidated, which is what left it blank after a redraw-off text reset.
  Not reproducible on demand, so this is a fix to the only mechanism found
  that fits, plus counters on the Debug page (Ctrl+Shift+.) that name the
  trigger if it recurs: broadcasts, ColorSet events, restamps skipped, and
  how many times a restamp had moved the view before being corrected.



### 🐛 Fixed
- **Page Setup could not change the paper size.** Only the orientation was
  read back from the dialog; choosing A4 (or anything else) was discarded on
  OK, and the dialog reopened showing the printer's own paper. The paper size
  is now persisted alongside the margins and orientation.
- **The preview fitted more per line than the printed PDF.** Same root cause:
  the preview measured against the default printer's own sheet, while the
  print dialog was free to hand back a different one - Windows 11's modern
  dialog does exactly that unless "let the app change my printing preferences"
  is ticked. The Page Setup choices (paper and orientation) are now forced
  into every DEVMODE npad measures or prints with, so all three - the dialog,
  the preview and the page - describe the same sheet.
- Page Setup now seeds its dialog from the default printer's real DEVMODE
  rather than a fabricated minimal one.



### 🆕 Features
- **Print Preview.** **File → Print Preview...** (Ctrl+Shift+P), with the
  classic toolbar: Print, Page Setup, Previous/Next, One/Two Page, Zoom In/Out
  and Close. PgUp/PgDn page, Home/End jump to the first and last page, the
  arrow keys and the wheel scroll a zoomed page, Ctrl+P prints and Esc closes.
  - Windows 11's modernised print dialog shows a preview pane for every app and
    fills it with *"This app doesn't support print preview"* unless the app
    hands it an XPS page source. npad draws its own instead: it works on
    Windows 10 as well, needs no new dependency, and can be trusted because it
    measures against the real printer.
  - The preview is **WYSIWYG, not an approximation**. The page layout is
    computed once on the printer's own information context in printer dots, and
    the preview and the printer then replay the same coordinates. Measuring on
    screen instead would round every glyph advance to a ~96 dpi pixel and the
    preview would break lines where the printer does not.
  - The preview is a snapshot: the document window is disabled while it is
    open, so what you are looking at cannot quietly stop being true.
  - Paper is always white, whatever colour scheme npad is in - it is paper.
    Only the backdrop follows the scheme, live, across instances.

### ✨ Improved
- **Tabs print as tabs.** They now advance to the next 8-character stop, as
  notepad prints them. Previously a tab was handed to the font as an ordinary
  character, which draws nothing useful.
- **Margins are measured from the edge of the sheet**, as notepad's are, rather
  than from the edge of the printable area. Previously the printer's own
  unprintable border was added to whatever you set, so a 0.75 in margin came
  out around 0.95 in on a typical inkjet.
- **Print keeps its font from the driver's substitution.** The print font is
  requested as TrueType-only, so a driver cannot swap in a printer-resident
  face with different metrics behind the layout's back.
- **Printing with no printer installed** no longer leaves Print Preview
  unavailable: it falls back to the locale's paper size at 600 dpi.

### 🐛 Fixed
- **The print job name and the `&f` header showed the whole path** rather than
  the file name. The basename helper split on `/` only, which is right for the
  update-download URL it was written for and wrong for a Windows path.

## [0.31.0] - 2026-08-19

### 🆕 Features
- **Printing.** **File → Print...** (Ctrl+P) and **File → Page Setup...**, both
  behaving as classic notepad.exe does:
  - The *document* is printed, not the window. The page has its own width, so
    the editor's word-wrap setting has no bearing on the output; lines are
    re-wrapped to the printable width and broken at spaces rather than
    mid-word.
  - Printing uses the font the window is currently showing (face and size), so
    the page matches the screen rather than a fixed default face.
  - **Headers and footers** use notepad's own codes - `&f` file, `&p` page,
    `&d` date, `&t` time, `&l`/`&c`/`&r` alignment, `&&` for a literal
    ampersand. The defaults match notepad: `&f` and `Page &p`. They are edited
    on **Preferences → General** rather than buried in Page Setup.
  - **Margins and orientation** are set in Page Setup and persist. They are
    stored in thousandths of an inch regardless of the machine's measurement
    system, so a settings file means the same thing on a metric and an
    imperial machine.
  - comdlg32's print dialogs are **delay-loaded**, so a launch that never
    prints does not pay for them.

## [0.30.1] - 2026-08-19

### 🐛 Fixed
- **The "file changed on disk" dialog was oversized with text spilling out of
  its buttons.** Its choices carry a short explanation on a second line, which
  is the *command link* style - but the dialog was not told to use it, so
  Windows drew an ordinary push button around each whole two-line string.

## [0.30.0] - 2026-08-18

### 🆕 Features
- **npad can tell you when a file you have open is changed by something else.**
  On returning to the window it offers **Reload from disk**, **Save as a
  different file**, or **Keep editing**, with a *"stop telling me about this
  file"* tick box for the rest of the session. A file that has been **deleted**
  is reported differently, since reloading it is not possible.

  **Off by default** - classic Notepad does not do this - and enabled from
  **Preferences > General**.

  It checks when the window is activated rather than polling on a timer: that
  is when you would notice anyway, and it costs nothing while npad is not in
  front. *Keep editing* is the default choice, because Reload discards your
  unsaved edits and that must never be what Enter or Escape does.

## [0.29.0] - 2026-08-18

### 🆕 Features
- **Convert Delimiters remembers what you last used**, and its two fields offer
  your recent values as dropdowns. It previously reset to the same defaults on
  every open, so a repeated conversion meant retyping both fields each time.
- **A Swap button** in Convert Delimiters, to reverse a conversion without
  retyping either field.
- The default target is now `
` rather than `
`. npad normalises the
  document to `
` internally, so the old default quietly taught a token that
  could never work as a *source* - which is what made a `
` search match
  nothing before v0.27.1.

### 🔄 Changed
- **Unsaved work is now snapshotted on the first edit**, rather than only when
  the recovery timer next fires. A brand-new window used to be unprotected for
  a full interval - 30 seconds by default - which is precisely the moment you
  have just started jotting something down. The timer handles everything after
  that, so this costs one extra write per document.

## [0.28.9] - 2026-08-18

### 🐛 Fixed
- **Opening a binary file and saving could destroy it.** npad carries text as
  NUL-terminated strings, so a file containing a NUL byte loads only up to that
  point - a 120 KB PNG becomes nine bytes. That much was merely odd; the danger
  was that the document still pointed at the original file, so typing one
  character and pressing Ctrl+S replaced the image with the fragment.

  npad now detects that it could not read a file in full and **refuses to save
  over it**, offering Save As instead so the original is never the target.
  Auto-save skips such documents outright rather than raising a file dialog
  from a timer.

  Detection happens when the file is decoded rather than from the
  binary-looking warning, because a file can contain a NUL without looking
  binary at all - and a zero *byte* is distinguished from a zero *code unit*,
  so ordinary UTF-16 documents (where every ASCII character contains a zero
  byte) are unaffected.

  Displaying binary content properly is a separate, much larger change and is
  still not attempted; this closes the way it could lose data.

## [0.28.8] - 2026-08-18

### 🐛 Fixed
- **Updating from an affected version could lose your settings.** v0.28.7
  stopped the runaway growth, but it dealt with an already-oversized
  `settings.json` by ignoring it outright - and since npad rewrites that file on
  every exit, the original was then overwritten with defaults. So the release
  that fixed the growth bug could silently discard the settings of the very
  users it was meant to help.

  npad now **salvages** instead of discarding: everything written before the
  runaway value is parsed and kept, and the original is moved aside to
  `settings.json.corrupt` rather than left to be overwritten. Nothing is
  discarded without a copy remaining.

  If you already lost settings upgrading to v0.28.7 they are unfortunately gone;
  this prevents it happening to anyone else, and preserves the file from here on.

## [0.28.7] - 2026-08-17

### 🐛 Fixed
- **settings.json grew exponentially and could reach gigabytes**, eventually
  making npad unusable. Backslashes in a value — a Windows file path, in
  practice — were escaped every time the file was written but never unescaped
  when it was read, so each save/load cycle **doubled** them. Around thirty
  cycles turns one path into a billion characters.

  In the field this produced a **1.2 GB settings file**. Every npad window
  loads that file at startup, so twenty windows consumed 21 GB of RAM between
  them, hammered the disk, and stopped responding; Preferences ▸ Apply became
  slow because each save rewrote it; and eventually npad could not start at all.

  Three separate changes, because the escaping fix alone would not rescue an
  install that is already corrupt:
  - Values are now unescaped when read, so they round-trip unchanged. This is
    the root cause.
  - An implausibly large settings file is ignored at startup, and an
    implausibly long individual value is dropped. **A corrupt file now
    self-heals on the next save instead of preventing npad from starting.**
  - A save that cannot fit every setting is refused outright rather than
    writing a truncated file. The runaway value had overflowed the write
    buffer, silently discarding *every other preference* — which is why the
    corrupt install lost its settings entirely, not just the bad one.

  If you are hit by this, npad now recovers by itself. To reclaim the disk
  space, delete `settings.json` from `%APPDATA%\Platima\npad` while npad is
  closed.

  Note that a path which had *already* doubled stops growing but is not
  repaired - npad cannot distinguish a corrupted `\\` from a deliberate one,
  since UNC paths legitimately begin with two. Such entries age out of Recent
  Files within ten file opens.

### 🧪 Tests
- The save/load round trip had no test at all, which is exactly why this
  survived so long — a single cycle looks correct, and only repetition exposes
  the doubling. Four cases now cover it, including ten consecutive cycles
  asserting the value does not grow. Verified by reverting the fix and
  confirming they fail.

## [0.28.6] - 2026-08-17

### 🔄 Changed
- **The status bar is light in every colour scheme again**, reverting the dark
  version from v0.28.5. Colouring it was only possible by dropping the visual
  style for that control, which also dropped it to classic Windows 95 rendering
  — a sunken bevel around every segment, and text jammed against each segment's
  left edge because the theme's own padding went with it. The colour was right;
  the chrome that came with it was not, and a light status bar is both familiar
  and less jarring than a sunken one.

  Doing it properly would mean npad hand-painting a control Windows normally
  owns — subclassing it, erasing the background and owner-drawing every segment
  borderless. That remains possible if it ever seems worth it; it is a lot of
  surface area for a strip of chrome.

Everything else still follows the colour scheme: the text area, title bar,
scroll bars and drop-down menus. The menu bar stays light for the separate
reason noted in v0.28.5 — Windows draws it as non-client area.

## [0.28.5] - 2026-08-17

### 🐛 Fixed
- **The status bar stayed light in dark schemes.** Its background was being set
  correctly, but with visual styles active comctl32 paints the bar from the
  theme and ignores that colour outright — so the bar stayed light while the
  text went pale grey, which read as disabled. The dark schemes now drop the
  theme for that one control so the colour takes effect. Light schemes are
  untouched.
- **Status messages no longer hide the word / character / line counts.** They
  shared the same segment, so "Checking for updates…" replaced the counts for
  as long as it was up — worst on exactly the slow operations where you might
  still want to read them. The counts now hold their place and the message
  appears beside them.
- **The installer kept re-ticking "set the bundled fonts as npad's default
  editor fonts".** It was made unchecked in v0.27.0, but Inno restores whatever
  was selected on the *previous* install, so anyone who had once enabled it got
  it back on every upgrade — quietly reapplying non-Notepad fonts. The task is
  renamed so there is no prior selection to inherit. Silent installs opt in with
  `/MERGETASKS="fontdefaults2"`.

### 📝 Notes
- **The menu bar is still light in dark schemes, and stays that way for now.**
  Windows draws it as part of the non-client area and offers no supported way to
  recolour it; doing so means owner-drawing it through undocumented messages,
  which is a lot of risk for a strip of chrome. Drop-down menus, the title bar,
  scroll bars, the status bar and the text area all follow the scheme.

## [0.28.4] - 2026-08-09

### 🎨 Appearance
- **The window's own icon now follows npad's colour scheme, while the taskbar
  icon keeps following Windows.** They are separate slots, so a light npad on a
  dark-themed Windows no longer shows a dark icon in its own light title bar.
  This is the **Automatic** mode (the default, renamed from "Follow the Windows
  light/dark setting" since it now does something more specific). Picking
  *always light*, *always dark* or *classic* still pins both surfaces, because
  an explicit choice should be taken literally.
- **Narrowed the gutter either side of the text.** v0.28.3 widened it from 4 to
  9, which measured at 16px in use - too far. It is now 6.

### 📝 Notes
- Two limits of Automatic mode, both inherent to Windows: a **grouped** taskbar
  button (several npad windows combined - the Windows 11 default) is drawn from
  the executable's icon rather than the window's, so the taskbar variant is not
  consulted there; and with **small taskbar buttons** the taskbar reads the
  caption's slot, so both surfaces show the same artwork. Neither loses the
  icon; they just stop differing.

## [0.28.3] - 2026-08-09

### 🐛 Fixed
- **Word wrap no longer inflates the line count or misdirect Go To.** With wrap
  on, npad was counting *wrapped rows* rather than lines, so a 96-line document
  with ten long lines reported 106, the Ln indicator climbed past the real line
  count, and **Go To jumped to the wrong place**. All three now count the
  document's actual lines, matching the file and each other, whether wrap is on
  or off.
- **Widened the gutter either side of the text.** It was tight enough that a
  leading `l`, `I` or `h` could visually merge into the window border. It now
  sits close to notepad.exe's, and scales with DPI instead of being a fixed
  pixel count.

## [0.28.2] - 2026-08-09

### 🐛 Fixed
- **Dark scroll bars did nothing unless Windows itself was set to dark.** npad
  asked uxtheme to *allow* dark theming, which follows the Windows app-mode
  setting rather than npad's own colour scheme. Since npad defaults to Light
  and dark is opt-in, "dark npad on a light desktop" is a common combination -
  and it was exactly the one where v0.28.0's headline fix silently did nothing,
  leaving the white scroll bar it was meant to remove. The mode is now forced
  from npad's scheme.
- **The reverse, too: a stock (light) npad on a dark-themed Windows picked up
  dark menus** against its white editor. Light schemes are now light throughout,
  whatever Windows is set to.
- **The leftmost status bar segment kept its old text and colour when switching
  schemes.** Changing scheme re-sends every segment to change its draw style,
  but an empty segment - which is the default, with counts off - was skipped as
  a no-op, so a lingering "Match 3 of 7" stayed black on the new dark
  background. Exactly the unreadable text v0.28.0 set out to fix, surviving in
  one segment.

## [0.28.1] - 2026-08-09

### 🐛 Fixed
- **v0.28.0 published without its installers.** Renaming the icon resources in
  that release left the MSI still pointing at the old `npad.ico`, so the
  installer build failed after the release had already been created — leaving
  only the portable executable, and no `setup.exe` for the in-app updater to
  download. Fixed, and CI now verifies every file the installer sources
  actually exists, so this fails on the pull request rather than half way
  through a release.

## [0.28.0] - 2026-08-09

A cosmetic release: appearance only, no behaviour changes.

### ✨ Features
- **A new app icon that follows your light/dark setting.** It tracks the
  Windows *taskbar* theme, since that is the surface the icon is shown on.
  **Preferences ▸ Appearance** offers: follow Windows, follow npad's own colour
  scheme, always light, always dark, or the **classic icon** for anyone who
  prefers it.
- The icon is now loaded at the size Windows actually asks for. It previously
  always used the 32px image, so the hand-tuned 16×16 inside the file was never
  shown — the caption bar got a downscaled one. It also refreshes when a window
  moves to a display with a different DPI.

### 🎨 Appearance
- **Dark schemes now theme the scroll bars.** The vertical bar is always
  present, so until now a full-height white strip sat against the dark text
  area. Requires Windows 10 1809 or later; older builds keep the light bars.
- **The status bar is readable in dark schemes.** Only its background was ever
  themed, so the text stayed black — every readout (Ln/Col, zoom, Mono/Prop,
  line ending, encoding, match counts) was effectively unreadable. The light
  schemes are untouched and render exactly as before.
- **The Preferences pages use the same font as the rest of the app.** They were
  falling back to Microsoft Sans Serif inside a Segoe UI frame — two typefaces
  in one window.
- **`Alt+E, P` opens Preferences instead of pasting.** It collided with
  **P**aste; Preferences is now `Alt+E, S`.
- The Markdown menu's **Uni**q**ue** no longer collides with **U**nindent.
- File dialogs say **"Text Documents (\*.txt)"**, and file-error dialogs are
  captioned **npad** — both matching notepad.exe. Filters and behaviour are
  unchanged; only the labels moved.

## [0.27.1] - 2026-08-09

### 🐛 Fixed
- **Convert Delimiters: a `\r\n` in the From field matched nothing**, in every
  file regardless of its line endings. The document is normalised to `\n`
  internally before matching, so a literal `\r\n` could never appear — while
  the dialog's own default *target* is `\r\n`, which teaches you the token and
  then fails silently when you use it as a source. `\r\n` is now accepted and
  means `\n`.
- **The Find match count stayed in the status bar after closing the dialog.**
  Worse than it looked: the counts are what would otherwise overwrite it and
  they are off by default, so in a stock configuration it persisted for the
  rest of the session.
- **The status bar drew inverted parts on a narrow window or at high DPI.** The
  part edges were computed by subtraction with no clamp, so they could go
  negative and out of order. Parts now collapse in order instead.
- **Typing Tab, Enter, Escape or an arrow key in the editor could be diverted
  to an open Find dialog.** `IsDialogMessageW` was called for every queued
  message while that dialog existed, which MSDN explicitly warns against.
- **"Paste as Markdown" was never greyed out**, so it stayed available over an
  empty clipboard and did nothing. It now follows the clipboard, and correctly
  stays enabled for HTML-only content that plain Paste cannot take.
- **"Interpret escapes" appeared or disappeared only when the Find dialog was
  reopened.** Toggling Basic Markdown support now reaches the open dialog.
- **The menu bar flashed on every settings change**, being redrawn twice — once
  for the Markdown menu and once for the update indicator.
- **Dragging the window larger in a dark scheme flashed a white band** in the
  newly exposed area. The frame painted the fixed system window colour rather
  than the scheme's.
- A memory leak: the Highlight All match list was never freed.

## [0.27.0] - 2026-08-09

### 🔄 Changed
- **npad now opens in Consolas 11 out of the box, matching notepad.exe.**
  Notepad has a single font setting and ships it as Consolas 11 — exactly what
  npad already used as its *monospace* default. But npad started every window in
  *proportional* mode, so that correct default was never reached and you got
  Segoe UI instead. New windows now start in monospace mode.

  > **Existing installs:** if you never chose a font type, this will change your
  > font on upgrade. **Ctrl+M** switches back to proportional immediately, and
  > Preferences ▸ Defaults makes it stick. Anyone who has already picked a type,
  > or set their own faces, is unaffected.

  The proportional default stays **Segoe UI**. Making it Consolas too would have
  matched Notepad equally on first launch but left the status bar reporting
  "Prop" while showing a monospace face, and Ctrl+M doing nothing at all.
- **The installer no longer sets the bundled fonts as npad's defaults unless you
  ask.** That task is now **unchecked**, because it rewrites `settings.json` to
  Intel One Mono / Roboto — a deliberate departure from the Notepad-like
  appearance npad is supposed to have out of the box. The fonts are still
  installed and available in the pickers; only the automatic override changed.
  Silent deployments opt in with `/MERGETASKS="fontdefaults"`.

### 📝 Notes
- The documented rationale for the old default was simply wrong: it claimed
  proportional mirrored classic Notepad. Notepad has never defaulted to a
  proportional face — Fixedsys, then Lucida Console, then Consolas.

## [0.26.0] - 2026-08-01

### 🔄 Changed
- **Find and Replace no longer wrap around by default**, matching notepad.exe,
  which ships that box unchecked. Wrapping changes what a search *finds* rather
  than adding to it — a term Notepad reports as missing would silently be found
  — so by the project's own rule it is now opt-in.

  Your existing setting is untouched: this only changes the default for fresh
  installs. There is now a **Preferences ▸ General ▸ "Find and Replace wrap
  around by default"** checkbox, so it no longer has to be hunted down in the
  Find dialog.
- Find options now propagate between running npad instances like every other
  shared setting. They were process-globals read once at startup, so changing
  one in another window previously had no effect here until restart.

### 🔍 Diagnostics
- **Scroll telemetry on the hidden Debug preferences page**, added to chase a
  reported fault where the view scrolls on its own. It counts the input the
  editor actually receives (wheel, `WM_VSCROLL`, buttons, capture changes) and,
  at each repaint, whether the view moved and whether anything could account for
  it. That distinguishes the three possible causes: something feeding input, a
  stuck drag or scrollbar track, or RichEdit moving the view itself.

  It is passive, allocation-free and has no timer of its own — sampling
  piggybacks on repaints, which is what scrolling causes, so it costs nothing
  while the window is idle and adds about 2 KB to the binary. The whole thing
  is behind `#define NPAD_SCROLL_TELEMETRY` and compiles out to nothing.

## [0.25.0] - 2026-07-29

### ✨ Features
- **Unsaved work now survives an update or a Windows restart.** When something
  other than you closes npad — installing an in-app update, or Windows Update
  restarting the machine — every unsaved document is parked as-is and reopened
  automatically afterwards, still unsaved, with no prompt in either direction.
  This is what npad is for as a scratchpad, and it is what Windows 11 Notepad
  does. It never writes to your actual files.

  A **normal** quit — the X, Ctrl+W, File ▸ Exit — still asks Save / Don't Save
  / Cancel exactly as before. Only closures npad did not initiate are silent.
- **npad no longer blocks a Windows restart.** It previously had no
  `WM_QUERYENDSESSION` handler at all, so Windows terminated it outright: any
  typing since the last 30-second snapshot was lost, along with the window
  position, and what came back was the "npad may have closed unexpectedly"
  prompt. npad now saves its state when Windows asks and consents immediately.
- npad registers for **automatic relaunch after an update reboot**, pointing
  Windows at its own document so several open windows come back as several
  windows. Registered for reboots and patching only — deliberately *not* for
  crashes or hangs, so a genuine crash still surfaces under the "npad may have
  closed unexpectedly" prompt rather than quietly reappearing as though nothing
  had happened. This depends on Windows' own "restart my apps" setting, so it
  is never relied on: the parked documents restore on the next launch anyway.

### 🐛 Fixed
- **Starting an update from a window with unsaved work no longer prompts you to
  save.** That window closed itself through the ordinary quit path, so it asked
  — despite the update dialog having just said npad would close. It now parks
  the document and goes.
- **Installing an update now closes every npad window, not just the one that
  started it.** The other windows are separate processes and nothing had ever
  told them to close, so they were left running and holding `npad.exe` open
  where setup needed to replace it. They are now asked to park their work and
  exit, and the update waits for them before starting the installer.
- A close requested by the installer's Restart Manager, or by Windows shutting
  down, no longer raises a save prompt either. On the installer path that
  prompt could be invisible, leaving setup apparently hung until it timed out.

### 📝 Notes
- The handoff snapshot ignores the "Restore unsaved work after a crash"
  preference. That setting means *don't nag me about crashes*; honouring it
  here would mean silently destroying the buffer of anyone who turned it off.
  Parked documents are never presented with crash wording, so the setting keeps
  its meaning.
- Only **modified** documents are parked. A saved file does not reopen itself,
  because restored content always comes back flagged as unsaved and reopening a
  clean file that way would wrongly mark it dirty.
- npad windows running a **pre-0.25.0** build cannot receive the new close
  request, so the first update after this one may still leave them open. From
  0.25.0 onwards they close cleanly.

## [0.24.1] - 2026-07-29

### 🐛 Fixed
- **Status bar numbers now follow your regional settings.** Word, character and
  line counts — and the "Match 3 of 7" / "Replaced N occurrences" messages —
  are grouped using the thousands separator Windows is configured to use, so
  they read `1,234,567` in en-AU/en-US, `1.234.567` in de-DE and `12,34,567`
  in hi-IN instead of a bare run of digits. A separator customised in Control
  Panel takes precedence over the locale default, matching every other app.
  `Ln` / `Col` are deliberately left ungrouped: they are positions rather than
  quantities, and grouping them would put a comma inside `Ln 1,234, Col 5`.
- The status bar compared only the first 63 characters of a segment when
  deciding whether its text had changed, so two different strings sharing that
  prefix would leave the old text on screen. Only reachable with very large
  counts, but grouping made the line longer, so the cache now holds a full
  segment and the length is derived from the buffer rather than hardcoded.

## [0.24.0] - 2026-07-29

### 🔄 Changed
- **The in-app updater now resolves its download from the release itself**
  instead of rebuilding the file name from the version tag. It reads the
  release's asset list — which it was already downloading — and matches on the
  end of each name. A future change to release asset naming therefore cannot
  strand npads already in the field, which is exactly what happened in v0.17.x.
  The historic name is still used as a fallback, and the SHA-256 verification
  is unchanged: only `https://github.com` URLs are accepted, and a digest
  mismatch still deletes the download and aborts.
- Releases now fail CI if an asset the updater looks for is missing. The guard
  reads the suffixes **from the updater's own source**, so renaming assets
  without updating the updater — or the reverse — is caught at release time
  rather than silently in the field.

## [0.23.0] - 2026-07-28

### ✨ Features
- **An "Install Now" button on the Updates preferences page**, next to the
  latest version. Previously, clicking the silent-notification indicator took
  you to this page, which told you an update was available but gave you no way
  to act on it — you had to press **Check Now** a second time just to get the
  prompt back. The button appears whenever a newer, non-skipped version is
  known, regardless of the notification mode: if the page says an update
  exists, the button that installs it works.

### 🐛 Bug Fixes
- **Setup now offers to relaunch npad after an in-app update.** v0.22.1 taught
  setup to offer a relaunch only when it had closed a running npad, but it
  detected that by looking for an npad window — and during an in-app update
  npad closes *itself* before setup starts, so there was nothing left to find.
  npad now tells setup explicitly (`/RELAUNCH=1`).
  - *This only takes effect from the next update onwards*: the flag is sent by
    the npad you are updating **from**, so updating from 0.22.1 or earlier will
    still not offer the relaunch.

## [0.22.1] - 2026-07-28

### 🐛 Bug Fixes
- **The save prompt's keyboard mnemonics are back.** v0.20.0's new task dialog
  dropped them, so Alt+S / Alt+N no longer worked and the letters were not
  underlined. Restored to match notepad.exe (**S**ave, Do**n**'t Save), and
  added to the binary-file and update prompts too, which never had them.

### 🔄 Changed
- **Setup only offers to relaunch npad if it had to close it.** Previously
  every install ended with a "Launch npad" checkbox, even when npad had not
  been running. Setup now checks up front and offers a **Relaunch npad** option
  only in that case. The Restart Manager is also stopped from silently
  restarting npad behind the checkbox, so exactly one instance starts, and only
  if you leave the box ticked.

## [0.22.0] - 2026-07-28

### 🚀 Performance
- **npad now loads four Windows libraries only when it actually needs them,
  instead of on every launch.** `winhttp` and `bcrypt` serve only the opt-in
  update check (off by default), `comdlg32` only the Open / Save As / Font
  dialogs, and `msimg32` only the Highlight All wash — yet all four were bound
  into the executable, so the system had to locate and map them before npad's
  code ran. That cost is largest on a cold start, which is exactly when startup
  feels slow.
  - **Statically imported DLLs: 12 → 8.**
  - Verified at runtime: each library is absent from the process at launch,
    appears the moment its feature is first used, and the feature works
    normally.
  - Built with `dlltool --output-delaylib` from a `.def` per library under
    `src/platform/delay/`, which also documents exactly which entry points npad
    uses. (GNU `ld` has no `--delay-load`; the delay-import library is how it is
    done with the GNU toolchain.)

## [0.21.0] - 2026-07-28

Performance round. Neither reported slowdown could be reproduced on the test
machine, so rather than guess, this release makes npad able to *report* where
the time goes, and removes work it should never have been doing.

### 🔄 Changed
- **The executable is 26% smaller** (425 KB → 314 KB). The application icon
  accounted for over half the binary because its larger images were stored
  uncompressed; they are now PNG-compressed. Every icon size is retained and
  verified pixel-for-pixel identical. A smaller image is quicker to read the
  first time it runs after a while, which is exactly when startup is slow.
- **The startup profile (Debug page) now measures from process creation**, not
  from npad's own entry point. Everything the system does first — loading the
  image and its DLLs, C-runtime init, manifest processing, anti-malware
  inspection — was previously invisible and reported as 0.0 ms. It is now the
  first line of the profile.
- The "deferred tasks" line is labelled as firing on a 50 ms timer, so it is
  not mistaken for startup work — it is the last number in the profile and
  reads much larger than the real cost.
- **Paint timings now include the Highlight All overlay** and report a **max**
  as well as an average. The overlay was previously excluded, so the Debug page
  under-reported precisely the case most likely to be slow, and a peak is what
  actually feels like a stutter.

### 🚀 Performance
- Removed a redundant DPI-awareness setup block that loaded and freed
  `shcore.dll` on **every launch** for a code path that cannot run on any
  supported Windows version — DPI awareness comes from the embedded manifest,
  which the system applies before npad's code runs. (Verified: npad is still
  per-monitor-v2 aware.)
- `dwmapi.dll` is now resolved once instead of being loaded and freed on every
  theme application, window creation and settings broadcast.

### 📋 Measured, for reference
On the test machine, a warm start is ~40 ms end to end (~12 ms of that before
npad's own code runs), and scrolling a 5.6 MB document of very long lines with
word wrap, live counts and Highlight All all enabled drains a 300-notch scroll
burst in under 5 ms. If you see worse, the Debug page (Ctrl+Shift+.) will now
say where it went — please send that profile.

## [0.20.0] - 2026-07-26

### ✨ Features
- **npad now appears in Windows' "Open with" list for any file type**, matching
  notepad.exe, so you can open an unusual text-ish file in npad without having
  associated that extension. This is purely additive: it adds npad to the
  chooser and to Settings > Default apps (now with an icon), and **never**
  changes which app owns a file type. Installed by default (MSI feature
  `OpenWith`).
  - Deliberately **not** written: a `SupportedTypes` list (declaring one would
    *filter* npad out of "Open with" for every type not listed — the opposite
    of the goal), and `PerceivedType` / `Content Type` values (they live on the
    shared extension keys, do nothing for "Open with", and uninstall would
    delete rather than restore values other apps may own).

### 🔄 Changed
- **The unsaved-changes prompt now matches notepad.exe**: a task dialog with
  **Save / Don't Save / Cancel** (was Yes / No / Cancel), no icon, and the
  question as the main instruction. This also fixes the cramped window-title
  inset, which was a consequence of the old dialog type rather than any
  setting.
- **Task dialogs now centre on the npad window** instead of the monitor,
  matching every other npad dialog. Affects the update-available and
  binary-file prompts too.
- **The vertical scroll bar is now always shown** (greyed when the content
  fits), like classic Notepad, instead of appearing and disappearing. As a
  bonus this keeps the text area a constant width, so crossing the
  "needs a scroll bar" threshold no longer reflows every wrapped line. With
  word wrap off, the horizontal bar behaves the same way.
- **Clicking into an unfocused npad window now works on the first click.**
  Clicking — or click-dragging to select — places the caret straight away
  instead of the click being consumed by activating the window.
- Status bar: the optional word/character/line counts are no longer jammed
  against the left window border.

### 🐛 Bug Fixes
- **"Replaced N occurrences" no longer vanishes** a fraction of a second after
  Replace All when the status-bar counts are enabled (the counts refresh armed
  by the replacements themselves used to overwrite it).
- Replace All's status message now keeps the status-bar cache in sync, so an
  identical follow-up message is no longer suppressed.
- Hardened the word-wrap toggle so it can no longer persist RichEdit's
  transient "no scroll bar needed" state into the control's style.

> **Note on the disappearing scroll bar:** a report of the vertical scroll bar
> vanishing while the view stayed scrolled could **not** be reproduced across
> six scenarios (text shrinking, window resize, zoom, word-wrap toggle, font
> rebinding), and the suspected cause was disproved by measurement — RichEdit
> restores that state correctly in every path tested. The always-visible bar and
> the style hardening above are fidelity and robustness improvements, **not** a
> confirmed fix. Please report the context if it recurs.

## [0.19.0] - 2026-07-26

### ✨ Features
- **Rich-text paste (Markdown).** When Basic Markdown support is enabled,
  pasting content that carries HTML (from a browser, word processor, etc.)
  can convert it as it lands. Two conversion depths:
  - **Lists** - `<ul>`/`<ol>` (including nesting) become list lines in your
    current bullet style, everything else flattened to plain text.
  - **Markdown** - full conversion: headings (`#`), bold (`**`), italic
    (`*`), inline code and fenced code blocks, links, images, block quotes,
    horizontal rules, and numbered ordered lists.
- **Configurable paste modes** (Preferences > Markdown > Paste): two radio
  groups set what **Ctrl+V** (default *Lists*) and **Ctrl+Shift+V** (default
  *Plain*) do - each can be Plain, Lists, or Markdown.
- **Paste as Markdown** command (Markdown menu + right-click) always does a
  full conversion, and **Ctrl+Shift+V** is a new paste accelerator.
- All of this is gated on Basic Markdown support; with it off (the default),
  every paste stays plain, exactly as before. Plain-text sources (no HTML on
  the clipboard) always paste plain regardless of mode.

### 🔧 Internal
- New platform-independent, unit-tested core module `src/core/html_md.c`
  (CF_HTML fragment extraction + a bounded HTML→Markdown converter) with
  `tests/test_html_md.c`; the converter caps output size and nesting depth so
  hostile or huge clipboard input can never run away.

## [0.18.0] - 2026-07-25

### ✨ Features
- **`npad` on PATH.** The installers now add the install folder to PATH (a
  default-on task in the setup EXE; the `PathEnv` feature in the MSI), so
  `npad` and `npad file.txt` work from Command Prompt and PowerShell. A
  per-user install edits the user PATH; an all-users install edits the machine
  PATH. (Taking over bare `notepad` in a terminal is *not* possible - the
  System32 copy and the Windows 11 Store alias precede us on PATH; the existing
  Settings shortcut to disable that alias is unchanged.)
- **Grouped file associations.** The per-extension checkboxes are now five
  groups so the list stays short: **Text** (`.txt`, default on), **Markdown &
  documents** (`.md`, `.markdown`), **Data** (`.csv`, `.tsv`, `.json`, `.xml`,
  `.yaml`, `.yml`, `.toml`), **Config** (`.ini`, `.cfg`, `.conf`) and **Logs**
  (`.log`). MSI feature ids: `AssocText` (default), `AssocMarkdown`,
  `AssocData`, `AssocConfig`, `AssocLog`.

### 🔄 Changed
- **The Help update item now reflects an available update.** It transforms in
  place from **Check for Updates...** to **Update Available (v…)...** (which
  opens the Updates page) when a newer, non-skipped version is known, and back
  again otherwise - alongside the existing **●** on the Help title.
- **Word / character / line counts update live while typing** instead of only
  after you pause. Very large documents (over ~1 MB) keep the settle-then-count
  behaviour so a full rescan does not thrash.
- **Highlight all matches tracks live** as you type in either the document or
  the search box, and re-appears correctly after the match count drops to zero
  and back.
- **Interpret escapes** moved to the bottom of the Find and Replace option
  lists and is now shown only when Basic Markdown support is enabled (it is
  part of that feature set); it stays inert when Markdown support is off.
- **Markdown preferences** now lead with a **Basic Markdown support** checkbox
  and a short list of what it enables (list tools, escape interpretation,
  delimiter replacement).

## [0.17.1] - 2026-07-23

### 🔄 Changed
- **Consistent release asset naming.** All Windows downloads now follow one
  scheme, `npad-v<version>-<type>-win-x64.<ext>`:
  - `npad-v<version>-setup-win-x64.exe` (was `npad-setup-<version>.exe`)
  - `npad-v<version>-msi-win-x64.msi` (was `npad-<version>.msi`)
  - `npad-v<version>-portable-win-x64.exe` (was `npad-<version>-windows-gui.exe`)
  Previously the three used three different conventions (only the portable
  build carried a `v`, the variant word floated between positions, and the
  MSI had none).

### 🐛 Bug Fixes
- The **in-app updater** downloads the installer under its new name; a
  release's notes now list the actual asset filenames (they previously
  showed `v`-prefixed setup/MSI names that were never produced).

> **Note for anyone already on v0.17.0 or earlier:** the built-in
> "Check for Updates" in those versions looks for the *old* installer name,
> so updating to v0.17.1+ via the in-app updater will not find the download
> - grab `npad-v0.17.1-setup-win-x64.exe` from the Releases page once by
> hand, and the updater works normally from then on.

## [0.17.0] - 2026-07-21

### ✨ Features
- **Updates preferences tab** and a full update-policy model, all opt-in
  (default **Off** - most notepad-like; a manual Help > Check for Updates
  always works). One mode picker chooses how a found update surfaces:
  - **Off** - manual checks only.
  - **Notify silently** - a **●** appears after the Help menu title plus an
    "Update Available" item that opens this tab; no dialog.
  - **Prompt me** - the update dialog appears.
  - **Download and install automatically** - the installer is downloaded and
    SHA-256-verified silently, then a single confirmation appears before it
    runs (a fully seamless no-close update is not possible: Inno/MSI replace
    the locked npad.exe, so npad closes through its normal save prompt first).
- **Check for updates on launch** (separate toggle, off by default): a single
  check fires once after the window first paints, for the primary window only.
- **Skip this version**: from the update dialog or the prefs tab; suppresses
  the dot/prompt for that version until a newer one appears.
- The Updates tab shows the current and latest-known versions and when the
  last check ran, with a **Check Now** button.
- Launch/automatic checks fail **silently** (status-bar note only); a manual
  check still reports errors. The dot/decision logic is a unit-tested core
  helper (`update_is_newer_unskipped`).

### 🐛 Bug Fixes (from an adversarial code review)
- **Reset All Preferences** now resets *every* preference, including the
  Markdown, status-bar counts, and Updates settings that a hardcoded allowlist
  had silently missed. Reworked to reset everything except a small preserved
  set (recent files, window geometry, find/replace state), so future
  preferences are reset by default; guarded by a new `test_settings` suite.
- A literal **Tab** could be silently swallowed after the Custom Indent prompt
  (the swallow flag is now armed before the modal dialog can run).
- The optional word/char/line **counts** no longer go stale when the status
  bar is hidden during edits and then re-shown.
- A pending counts refresh no longer overwrites a newer transient status
  message (e.g. "Match 3 of 7").
- Preferences > Defaults now shows the correct font type for users migrated
  from a pre-0.7 build (honours the legacy `monospace_enabled` key), so
  Applying without changing it no longer flips their default.

## [0.16.0] - 2026-07-20

### ✨ Features
- **Check for Updates** (Help menu): strictly on-demand - npad never checks
  in the background and never updates automatically. Queries the GitHub
  releases API on a worker thread (the UI never blocks), compares versions
  numerically, and offers **Download and install / View the release notes /
  Cancel** when a newer release exists. The installer and its published
  `.sha256` are downloaded to the temp directory, the SHA-256 checksum is
  verified (a mismatch deletes the file and aborts), and only then does a
  final confirmation launch the installer and close npad through the normal
  save prompt. Zero new dependencies (WinHTTP + Windows CNG).

## [0.15.0] - 2026-07-20

### ✨ Features
- **Highlight all matches**: a new checkbox in the Find and Replace dialogs
  washes every match of the search text with a translucent amber overlay,
  live as you retype (debounced) and re-painted after edits. The overlay is
  drawn over the text rather than stored in it, so it never marks the
  document modified or enters the undo history, and clears when the dialog
  closes. Capped at 10,000 matches.
- **Word / character / line counts** in the status bar (off by default;
  Preferences > Appearance). Shown in the leftmost segment and recomputed
  on a short debounce after edits, so typing, pasting and large opens stay
  smooth.

### 🔄 Changed
- The large-file warning threshold now **scales with installed RAM** when
  the preference was never set (1/64th of physical memory, clamped
  50-1024 MB); an explicit `large_file_warning_mb` value still wins.

## [0.14.0] - 2026-07-20

### ✨ Features
- **Binary-file detection**: opening a file that doesn't look like text
  (NUL bytes outside UTF-16, or mostly control characters) now prompts
  with **Cancel / Open in npad / Open with the default app** before
  anything else happens.

### 🔄 Changed
- **Defaults now follow the notepad-first principle** (documented in the
  README): out of the box npad behaves like Windows 10 notepad.exe, with
  only non-destructive enhancements enabled.
  - Auto-save is now **off** by default (it overwrites the file from a
    timer, so it's opt-in).
  - Session resume / crash recovery is now **on** by default (snapshots
    never touch the user's file).
  - New windows default to the **proportional** font.
  - Explicit values in an existing settings.json are unaffected.
- **All dialogs** (Go To Line, Convert Delimiters, Custom Indent) now open
  at the same notepad-style offset into the window as Find/Replace,
  instead of centred; the offset is a single define
  (`NPAD_DIALOG_OFFSET_X/Y`).
- Pre-open checks (binary and large-file warnings) run before the
  save-changes prompt, so declining them never costs a pointless
  "save changes?" round trip.

### 🐛 Bug Fixes
- Enter no longer doubles the marker when splitting a line right before an
  existing bullet ("- item |- second" used to become "- - second"); it
  falls back to a plain newline.
- Shift+Tab now always unindents - the selected lines, or the current line
  when nothing is selected (it previously required a selection).
- Unindent and markdown deepening now recognise whatever bullet a line
  actually carries (`* `, `- `, or the custom prefix) instead of only the
  configured format's marker, so e.g. "- " bullets unindent while the
  default format is " - ".

## [0.13.0] - 2026-07-19

### ✨ Features
- **Custom indent format**: the Indent submenu and Preferences gain a
  **Custom…** option - any prefix (escapes `\t \\ \uXXXX` allowed), prompted
  for with the saved value prefilled and remembered across sessions.
  Non-whitespace custom prefixes behave like the built-in markers
  (markdown-style nesting).
- **Tab / Shift+Tab indent** (Markdown tools): with any selection, Tab
  indents and Shift+Tab unindents using the default format; without one, Tab
  still types a tab. A new preference switches the binding back to
  **Ctrl+]** / **Ctrl+[**; menu labels follow the active binding.
- **Enter continues lists** (Markdown tools): Enter on a `* ` / `- ` /
  custom-marker line starts the next line with the same indent and marker;
  Enter on an empty bullet removes the marker and inserts a plain newline,
  ending the list.
- **Cut line / paste above** (Markdown tools): Ctrl+X with no selection cuts
  the whole current line; Ctrl+V then pastes it above the current line with
  the caret staying put, until the clipboard changes hands.
- **Find/Replace escapes**: a new "Interpret escapes" checkbox in both
  dialogs makes the fields understand `\n \r \t \\ \uXXXX`, so line breaks
  can be searched and inserted. History keeps the raw typed text.

### 🔄 Changed
- **Marker formats now include a trailing space** (`* `, `- `, ` * `, ` - `)
  for real markdown output; unindent removes the marker including the space
  (and still strips old space-less bullets).
- The **Lists** preferences page and menu are now called **Markdown**
  (settings keys are unchanged).
- Go To Line and Convert Delimiters dialogs open centered on the npad
  window instead of the top-left corner of the screen.
- Sort/Unique/Indent line scoping now follows logical lines, so word wrap
  no longer fragments the target into display lines.

### 🐛 Bug Fixes
- Help > About no longer shows the previous release's tag in the commit
  suffix of dev builds (e.g. `v0.12.0-dev (v0.11.0-2-gabc123)`); it now
  shows the plain commit hash.

## [0.12.0] - 2026-07-16

### ✨ Features
- **List tools** (opt-in; off by default for classic-Notepad compatibility).
  Enable in Preferences > Lists to add a **List** menu and matching
  right-click items:
  - **Sort** (Ascending / Descending, with a Case-sensitive toggle) and
    **Unique** (remove duplicate lines, keeping the first). A selection
    spanning multiple lines acts on those lines; otherwise the whole
    document.
  - **Convert Delimiters…** - a find/replace for delimiters with escape
    sequences (`\n \r \t \\ \uXXXX`), e.g. turn commas into line breaks or
    back. Applies to the selection or the whole document.
  - **Indent** / **Unindent** (**Ctrl+]** / **Ctrl+[**) with six formats
    (spaces, tab, `*`, `-`, ` *`, ` -`); the default is set in Preferences.
    Indenting an already-marked line adds two spaces (markdown-style
    nesting) rather than a second marker; unindent removes the current unit.
  - New `src/core/list_ops.c` carries the transforms, covered by the
    `test_list_ops` unit suite.

## [0.11.0] - 2026-07-16

### ✨ Features
- **Hidden Debug page in Preferences** (Ctrl+Shift+. or Shift+click the
  Preferences menu item): startup phase profile (per-phase timings through
  first paint), paths and counts (settings entries, recovery slots, open
  windows), live editor counters (paints with last/avg duration, selection
  changes), and a Copy Diagnostics button
- **Reset All Preferences** button on the Backup tab: restores every
  preference to its default while keeping recent files, window position and
  Find/Replace history; applies live to all open windows

### 🐛 Bug Fixes
- **Installer**: Add/Remove Programs now lists the app as "npad" instead of
  "npad version x.y.z" (the version has its own column there)

### ⚡ Performance
- **Instant startup**: the crash-recovery scan now runs just after the first
  paint instead of before the window appears, so launch feels immediate even
  with a large recovery directory
- **Realtime scrolling on large documents**: status-bar updates from
  scrolling/caret movement are coalesced onto a short timer (max ~30/s)
  instead of recomputing Ln/Col synchronously on every wheel notch and key
  repeat, and unchanged status segments are no longer repainted

## [0.10.5] - 2026-07-15

### 📝 Documentation
- README, DOCUMENTATION.md and the release-notes template now explain the
  SmartScreen/Defender workaround for the unsigned downloads: right-click →
  Properties → tick **Unblock** → Apply (or "More info" → "Run anyway"),
  ideally after verifying the SHA256 against `CHECKSUMS.txt`
- Roadmap: code-signing the releases added as a planned item

## [0.10.4] - 2026-07-15

### 🧹 Housekeeping
- **Releases ship only the implemented product**: the Windows installer,
  MSI and portable GUI exe. The Linux (X11/Wayland/terminal) and Windows
  terminal variants are unimplemented stubs - CI still compile-checks
  them, but they are no longer published as release downloads. Release
  validation now asserts the expected Windows asset set (presence,
  plausible sizes, checksum spot-check) instead of executing a stub.

## [0.10.3] - 2026-07-14

### ✨ Features
- **Installer**: new "Set the bundled fonts as npad's default editor
  fonts" task (checked by default, shown when the fonts are being
  installed or already present). Selecting it sets `monospace_font` /
  `proportional_font` in settings.json - updating an existing file in
  place while preserving every other setting - instead of the previous
  behaviour of only pre-setting fonts when no settings.json existed.
  Deselect the task (or `/MERGETASKS="!fontdefaults"` silently) to leave
  the configuration untouched.

## [0.10.2] - 2026-07-14

### 🐛 Bug Fixes
- **Version string**: builds made exactly at a release tag now report a
  clean `vX.Y.Z` (About showed `v0.10.1-dev ()` because the CI installer
  build had no git available - the MSYS2 job now installs git, and a
  git-less build falls back to `vX.Y.Z-dev` instead of empty parentheses)
- **Installer**: the post-install "open App execution aliases Settings"
  offer now only appears when the Windows 11 Store Notepad's alias stub is
  actually present (`%LOCALAPPDATA%\Microsoft\WindowsApps\notepad.exe`) -
  on machines without it, npad's App Paths entry already owns `notepad`
  and the page has nothing to do

## [0.10.1] - 2026-07-14

### 🧹 Housekeeping (public-release readiness)
- Untrack `.claude/settings.local.json` and ignore local editor/agent config
  (`.claude/`, `npad.code-workspace`)
- Move stray design assets (`icon_v1*.png`) into `assets/`
- LICENSE copyright year updated to 2025-2026
- Full-history audit: no secrets or personal paths found in any commit
- CI and release workflows moved from the self-hosted runner to GitHub-hosted
  runners (`ubuntu-latest` + explicit dependency installs) so fork PRs never
  execute on private hardware once the repository is public

## [0.10.0] - 2026-07-13

### ✨ Features
- **Windows installers.** Two flavours, both defaulting to a per-user install
  (no admin needed) with system-wide available when elevated or chosen:
  - `npad-setup-<version>.exe` (Inno Setup) - interactive installer with
    optional bundled fonts (Intel One Mono, Roboto, OpenDyslexic; SIL OFL),
    file-association tasks (.txt on by default; .log/.ini/.cfg/.conf opt-in),
    a 'notepad' alias task (on by default, per the roadmap), desktop icon,
    and silent support (`/VERYSILENT [/ALLUSERS]`). Installing fonts pre-sets
    them in a fresh settings.json (never overwrites an existing one).
  - `npad-<version>.msi` (WiX) - silent/managed deployment
    (`msiexec /i npad.msi /qn`, add `ALLUSERS=1` for machine-wide); features
    selectable via `ADDLOCAL` mirror the Inno defaults. Fonts install in
    machine-wide mode only (Windows MSI limitation: FontsFolder does not
    redirect per-user).
  - Fonts are fetched at installer-build time from SHA256-pinned upstream
    releases (`installer/fetch-fonts.ps1`); nothing binary enters the repo.
  - CI: new `installers.yml` workflow (hosted Windows runner) builds both,
    runs standalone via workflow_dispatch and attaches artifacts to releases
    from `release.yml`.

### 📝 Notes
- Setting the *default* app for a file type and disabling the Windows 11
  Store Notepad execution alias cannot be automated; the installer registers
  npad and offers the relevant Settings pages after install (documented in
  DOCUMENTATION.md).
- Uninstall removes all installer registry entries and files but keeps user
  settings and any installed fonts.

## [0.9.1] - 2026-07-13

### 🧹 Housekeeping
- Silence two cppcheck false positives on the zoom-preservation checks
  (`EM_GETZOOM` writes through pointers cppcheck cannot see), restoring a
  clean `make lint`. No behaviour change.

## [0.9.0] - 2026-07-13

### ✨ Features
- **Warn before lossy ANSI saves** (classic-Notepad parity): manually saving
  a document as ANSI when it contains characters the system code page cannot
  represent (emoji, most non-Latin scripts) now asks before replacing them
  with `?`; declining cancels the save. Auto-save silently skips such
  documents instead of prompting from a timer (crash-recovery snapshots
  still protect the content).

### 🐛 Bug Fixes
- **Emoji and other non-Latin characters render correctly after opening a
  file.** Loaded text was stamped with the configured font over the whole
  document, which replaced the fallback fonts RichEdit assigns to characters
  the configured font lacks - so emoji that displayed fine while typing came
  back as placeholder boxes after save/reopen (the bytes on disk were always
  correct). Text is now loaded via `EM_SETTEXTEX` with the default format
  set first, keeping font fallback intact; font and theme changes re-trigger
  fallback for such characters, and the window's zoom no longer resets when
  a file is loaded into it.

### 🔍 Verified
- Encoding round-trip proven byte-exact on the Windows build for all five
  encodings (UTF-8 `63 61 66 C3 A9`, UTF-8 BOM `EF BB BF ...`, UTF-16 LE
  `FF FE 63 00 ...`, UTF-16 BE `FE FF 00 63 ...`, ANSI `63 61 66 E9` for
  "café"). Note: a file containing only ASCII characters is byte-identical
  in UTF-8 and ANSI, so tools like `file` report `us-ascii` - that is
  correct UTF-8 output, not a missing encoding.

## [0.8.0] - 2026-07-11

### ✨ Features
- **Modern Save As dialog.** Save As now uses the shell's `IFileSaveDialog`,
  so it looks native and matches the Open dialog instead of the old
  pre-Vista styling. Its **Encoding** dropdown reliably applies the chosen
  encoding, and it pre-fills the current file's name and folder (Save As of
  an open document no longer defaults to "Untitled.txt").
- **Close** (Ctrl+W) closes the current window after the usual save check;
  **Close All Windows** (Ctrl+Shift+W) closes every open npad window, each
  prompting to save its own document (Cancel keeps that window open). Both
  are on the File menu.

### 🐛 Bug Fixes
- Choosing an encoding when saving now actually writes the file in that
  encoding. The previous Save dialog's encoding picker did not propagate its
  selection, so files were saved as UTF-8 regardless. (Pure-ASCII text still
  reports UTF-8, since ASCII and ANSI bytes are identical.)

### 🧹 Housekeeping
- Consolidated changelogs: removed `CHANGES.md`; `CHANGELOG.md` is the single
  curated record and `git log` is the commit-level history.

## [0.7.1] - 2026-07-10

### 🐛 Bug Fixes
- Crash recovery no longer re-offers sessions that are **still running**: a
  newly launched instance skips recovery slots whose owning process is a
  live npad.exe, so it stops prompting to "restore" work that isn't lost
  (and stops re-prompting right after you just restored).
- **Restored/opened documents now use the configured font and theme.**
  `SetWindowTextW` was dropping the RichEdit character formatting, so
  restored text showed in the control's default face; the font/colour is
  now re-applied after loading text.
- Default window size adjusted to ~56% x ~60% of the work area to match
  Notepad.
- Manually opened New Windows (Ctrl+Shift+N) now cascade like restored
  ones, instead of stacking on top of each other.
- Enabling "Sync view across all instances" now brings the other windows
  into line with the active window's font type and zoom immediately, not
  only on the next change.
- Dropped the non-working attempt to always show menu access-key underlines;
  npad now follows standard Windows behaviour (underlines on Alt).
- `settings.json` is now written atomically (temp file + rename), so an
  interrupted save cannot truncate it.

## [0.7.0] - 2026-07-10

### ✨ Features
- **Defaults** Preferences tab: default encoding, line endings, font type
  (monospace/proportional) and zoom for new windows, with a **Use Current**
  button that captures the active window's state.
- **Backup** Preferences tab (was "Files"): settings export/import.
- Font type and zoom are now **per-window view state**, like classic
  Notepad: toggling Monospace or zooming affects only that window and new
  windows start from the Defaults-tab values. Two opt-in preferences extend
  this: **"Sync view across all instances"** (Appearance) mirrors view
  changes live to every open window, and **"Auto-update defaults in real
  time"** (Defaults) makes view changes become the new defaults.
- Menu-driven settings (word wrap, status bar, fonts) now save immediately
  and propagate live to other open windows, like the Preferences dialog.
- New `DOCUMENTATION.md` describing every setting, shortcut, status-bar
  action and behaviour.

### 🐛 Bug Fixes
- The status bar's font-type segment could show the opposite mode and did
  not refresh when toggling via the menu; it now always shows the window's
  current state and updates immediately.
- Menu access-key underlines are now genuinely always visible: the fix is
  applied after the window is shown and re-applied on every activation
  (the previous attempt ran before activation and was reset).
- Preferences pages sized to 240 DLU (fixing round 6's over-correction).
- Default window width reduced to ~48% of the work area (height ~72%);
  the previous 72% width was too wide.
- Crash-restored windows cascade 80px apart (was 40px, too subtle).
- The Apply button now persists and propagates changes immediately, not
  only when the dialog closes.

### ⚠️ Versioning note
Versions 0.2.0-0.6.0 below were previously accumulated under a single
"0.2.0-dev" entry; they have been renumbered per semver (minor for feature
rounds, patch for fix-only rounds). `git log` maps every commit to these
versions.

## [0.6.0] - 2026-07-09

### ✨ Features & Fixes
- Default colour scheme is now **Light** (classic Notepad has no schemes);
  "Follow system" is still selectable.
- **Preference changes now propagate to other open npad windows** live
  (each instance reloads settings and re-applies theme/font/etc.).
- The **default window size** is now a DPI-correct fraction of the
  monitor work area, centred, instead of a fixed 800x600 - much better on
  large / high-DPI displays. The size is still remembered once you resize.
- Menu **access-key underlines are always shown** (not only while Alt is
  held), matching classic Notepad. (Completed in 0.7.0.)
- **Crash-restored extra windows now cascade** instead of stacking exactly.
- Narrowed the Preferences pages (0.5.1 overshot); long options wrap.

## [0.5.1] - 2026-07-09

### 🐛 Bug Fixes
- **Fixed** crash recovery restoring only one document when several windows
  were open. Each instance now writes its own recovery slot, and on the next
  launch npad restores one in the current window and reopens the rest in new
  windows.
- **Fixed** the Monospace toggle being stuck on the proportional font after a
  restart: `OpenDyslexic` was overriding the monospace/proportional choice
  even when the font was not installed (RichEdit then substituted a fallback
  face). OpenDyslexic is now only used when actually installed.
- **Fixed** OpenDyslexic staying enabled after saving even when the font is
  absent; it now reverts (and the checkbox unchecks) with an install hint.
- **Fixed** the Preferences window clipping long text; the pages are wider.
- **Fixed** the Preferences Apply button never enabling; pages now mark
  themselves changed so Apply activates on any edit and previews without
  closing the dialog.

## [0.5.0] - 2026-07-08

### ✨ Fonts, New Window & settings backup
- **Fixed** session recovery not being offered after a crash: the startup
  check now looks for a leftover snapshot unconditionally (the enabled flag
  was not persisted when a run was killed before a clean exit), and the flag
  is now saved to disk the moment it is toggled.
- **Fixed** the Monospace toggle appearing to do nothing: the monospace and
  proportional fonts now have distinct defaults (Consolas vs Segoe UI) and
  each has its own picker in Preferences > Appearance.
- **Fixed** the status bar clipping the line-ending text ("Windows (CRLF)").
- New Window (Ctrl+Shift+N) opens a second independent instance. A
  Preferences option swaps Ctrl+N / Ctrl+Shift+N between "New" and
  "New Window".
- OpenDyslexic font option for reading assistance (Preferences > Appearance),
  with an install hint when the font is missing.
- Export / Import settings buttons (Preferences > Files) for backup or moving
  configuration between machines.
- Preferences now has an Apply button, so changes can be previewed without
  closing the dialog, and are persisted to disk immediately.
- Removed View > Dark Mode (it clobbered a selected Solarized scheme); the
  theme is chosen in Preferences > Appearance. Solarized is credited to
  Ethan Schoonover in the README.

## [0.4.0] - 2026-07-08

### ✨ Session recovery & Find/theme polish
- Session resume / crash protection (disabled by default, configurable):
  unsaved work is snapshotted to a recovery folder on a timer, and offered
  for restoration on the next launch after an unclean exit. Snapshots are
  cleared on a clean save or exit.
- Find / Replace now remembers recent search and replace terms in dropdowns
  and shows a live "Match X of Y" count in the status bar.
- Solarized Light and Solarized Dark colour schemes, selectable from a new
  Appearance colour-scheme picker (alongside System / Light / Dark).
- The status bar's font-mode segment toggles monospace when clicked.
- Preferences moved from the File menu to the Edit menu (Ctrl+, unchanged),
  with a new General-page session-resume option.
- New pure `session` core module with unit tests for the recovery format.

## [0.3.0] - 2026-07-07

### ✨ Notepad parity & quality-of-life round
- Right-click context menu in the editor (Undo/Redo/Cut/Copy/Paste/Delete/
  Select All), with state-aware enabling.
- Find/Replace: "Wrap around" option (with a "Wrapped around" status
  indicator), compact classic-Notepad layout with the Direction group
  beside the checkboxes, dialogs open offset into the window like
  notepad.exe and remember their position; find options persist.
- Tabbed Preferences dialog (Ctrl+,): auto-save, large-file threshold,
  recent-files size and clearing; theme and status bar; default encoding
  and line endings for new files.
- Line ending conversion: Format > Line Endings, Ctrl+E cycles, applied on
  save; also available by clicking the status bar's line-ending part.
- Encoding picker in the Save dialog; encoding also changeable from the
  status bar's encoding part.
- Status bar click actions: Ln/Col opens Go To, zoom resets to 100%.
- Monospace toggle (Format > Monospace, Ctrl+M) between Consolas and the
  chosen font.
- Ctrl+Drop inserts the dropped file's contents at the caret instead of
  opening it.
- Undo depth raised from RichEdit's default 100 actions to 100,000.
- Status bar refreshes immediately after Ctrl+Scroll zoom and when the
  caret moves onto a new empty line (fixed RichEdit end-of-text line
  reporting plus stale-refresh events).

## [0.2.0] - 2026-07-07

Full review and repair release. A code audit found that several features
described in earlier entries (Find/Replace, word wrap toggling, redo,
modified-state tracking) did not actually work; this release rewrites the
affected code and implements them for real. Entries for 0.1.5-0.1.8 below
should be read with that in mind.

### 🐛 Bug Fixes
- **CRITICAL**: A failed save (e.g. disk full) deleted the file being saved
  over. Saves are now atomic: write to a temp file, verify, then rename.
- **CRITICAL**: The save-changes prompt was Yes/No and never saved -
  answering "Yes" silently discarded changes. It is now the proper
  Save / Don't Save / Cancel prompt and actually saves.
- **CRITICAL**: After saving via the close prompt, the window could never be
  closed (the modified flag was never cleared). Close via the X button and
  File > Exit now share one code path.
- **CRITICAL**: Enter and Tab did not insert characters (IsDialogMessage was
  applied to the main window and the edit control lacked ES_WANTRETURN).
- **CRITICAL**: Typing or pasting beyond 64KB was silently dropped
  (EM_LIMITTEXT 0 sets a 64KB cap on rich edit controls); the limit is now
  ~2GB via EM_EXLIMITTEXT.
- Go To Line dialog buttons did nothing (broken hand-rolled modal loop);
  it is now a real resource-based dialog, with Notepad's out-of-range message.
- The window title showed "*Untitled" after any edit even with a file open.
- Paths containing ".." (e.g. `npad ..\notes.txt`) were rejected.
- Version string rendered as "NPAD_VERSION_MAJOR...." in builds where the
  Makefile did not inject it (missing macro double-expansion).
- Word wrap toggle changed style bits that rich edit ignores; it now uses
  EM_SETTARGETDEVICE and actually wraps. Default is off (classic Notepad).
- The application manifest (common controls v6, per-monitor DPI) was no
  longer embedded; restored.
- Window position is validated against connected monitors, and the
  maximized state is saved and restored.
- Double ReleaseDC in the font dialog.

### ✨ Features
- Full Unicode support: the Win32 layer uses wide APIs end to end, with
  UTF-8 as the internal representation.
- Encoding detection and preservation: UTF-8, UTF-8 BOM, UTF-16 LE/BE
  (with or without BOM), and ANSI files round-trip unchanged.
- Line ending detection and preservation (CRLF / LF / CR), shown truthfully
  in the status bar (previously hardcoded to "Windows (CRLF)" and "UTF-8").
- Working Find / Replace dialogs (the dialog resources existed but were
  never wired up): direction, match case, whole word, F3 / Shift+F3.
- Redo is reachable: Edit > Redo menu item and Ctrl+Y.
- Drag-and-drop opens files (the WM_DROPFILES handler was missing).
- Zoom: Ctrl+Plus / Ctrl+Minus / Ctrl+0, Ctrl+Scroll, View > Zoom menu,
  real percentage in the status bar.
- Auto-save: a real timer now exists (silent save for named documents,
  default 5 minutes, configurable).
- Dark mode: editor colors, title bar and status bar; follows the system
  theme by default and can be toggled from the View menu.
- Recent Files menu (the settings plumbing existed but was unused).
- Menu items enable/disable correctly (Undo/Redo/Cut/Copy/Paste/Delete/Find).
- Edit > Delete (Del) and Edit > Time/Date (F5), like Notepad.
- Monospace default font (Consolas 11pt); font choice persists.

### 🔧 Technical Improvements
- Removed the memory-limit subsystem (working-set-based caps, paste-undo
  enforcement, per-keystroke full-document copies). A single confirmation
  prompt for very large files remains ("large_file_warning_mb" setting).
- Editor no longer copies the entire document on every keystroke.
- UTF-8 file paths work on Windows (_wfopen / MoveFileExW).
- Makefile: native MinGW builds on Windows, fixed install/uninstall/clean.
- CI now runs the unit test suite; new tests cover encoding and line-ending
  detection/round-trips, atomic write behavior, and path validation.

### ⚠️ Breaking Changes
- The `max_file_size_mb` / `max_memory_usage_mb` / `memory_limit_warnings`
  settings are gone; `large_file_warning_mb` (default 100) replaces them.
- Word wrap now defaults to off, matching classic Notepad; the previous
  state is persisted in the `word_wrap` setting.

## [0.1.8] - 2025-06-18

### 🐛 Bug Fixes
- **CRITICAL**: Fixed scrollbar behavior at launch and with word wrap toggle
- **CRITICAL**: Fixed font rendering to use proper Windows default GUI font
- **CRITICAL**: Fixed About dialog to use application icon instead of generic information icon
- **CRITICAL**: Fixed file path validation preventing legitimate file paths from being opened
- Fixed vertical scrollbar to be always visible but auto-enabled when content overflows
- Fixed horizontal scrollbar to appear only when word wrap is disabled, auto-enabled when needed
- Fixed word wrap default state to be enabled at launch (matching Windows Notepad behavior)
- Fixed file dialog "unsafe path" errors for legitimate absolute file paths
- Started removing ANSI-specific function calls and old unnecessary //FIXED comments
- Added a slightly improved icon

### ✨ Features
- **Enhanced scrollbar behavior matching Windows Notepad exactly**
  - Vertical scrollbar always visible, enabled automatically when content exceeds viewport
  - Horizontal scrollbar controlled by word wrap state, auto-enabled when content exceeds width
  - Word wrap enabled by default at launch (classic Windows Notepad behavior)
- **Improved font rendering using proper Windows system fonts**
  - Uses lfMessageFont with correct weight and character set
  - Maintains RichEdit functionality while achieving authentic font appearance
- **Enhanced About dialog with proper application icon display**

### 🔧 Technical Improvements
- Enhanced edit control creation with proper scrollbar management
- Improved font configuration using LOGFONTA and CHARFORMAT2A for accurate system font rendering
- Better file path validation that allows legitimate paths while preventing directory traversal
- Enhanced About dialog using MessageBoxIndirectA with custom icon
- Improved word wrap toggle logic with proper ES_AUTOHSCROLL flag management
- Better initial window state with correct default word wrap setting

### 📋 UI/UX Improvements
- Scrollbars now behave exactly like Windows Notepad (vertical always visible, horizontal controlled by word wrap)
- Font rendering now matches other Windows applications using proper system font configuration
- About dialog displays npad icon instead of generic information icon
- File dialogs no longer show false "unsafe path" errors for legitimate file selections
- Word wrap enabled by default for better out-of-box experience
- Improved visual consistency with Windows system UI standards

### ⚠️ Breaking Changes
None - all improvements maintain backward compatibility whilst enhancing user experience

## [0.1.7] - 2025-06-18

### 🐛 Bug Fixes
- **CRITICAL**: Fixed editor control font to use proper Windows system font instead of fixed-width font
- **CRITICAL**: Fixed window icon display to use npad.ico resource
- **CRITICAL**: Fixed title bar to properly show asterisk (*) for modified files
- **CRITICAL**: Fixed horizontal scrollbar behavior with word wrap toggle
- **CRITICAL**: Ensured vertical scrollbar is always visible and enabled as needed
- Fixed edit control margins to match authentic Windows Notepad spacing (4px left/right)
- Fixed word wrap functionality to properly toggle horizontal scrollbar visibility
- Enhanced RichEdit control font configuration to use proper Windows system font

### ✨ Features
- **Enhanced Windows Notepad UI authenticity**
  - Enhanced RichEdit control with proper Windows system font configuration
  - Correct edit control margins and spacing
  - Always-visible vertical scrollbar
  - Horizontal scrollbar controlled by word wrap state
  - Window icon properly displayed from npad.ico resource
  - Authentic title bar behavior with modification indicator

### 🔧 Technical Improvements
- Improved edit control creation with proper Windows styling flags
- Enhanced font selection using SystemParametersInfo for authentic system font rendering
- Better scrollbar management for authentic notepad behavior
- Proper icon resource loading and display
- Enhanced title update logic for modification state tracking

### 📋 UI/UX Improvements
- Edit control now uses proper Windows system font instead of fixed-width font
- Window icon displays correctly in title bar and taskbar
- Title properly shows asterisk for modified files (e.g., "*Untitled - npad")
- Vertical scrollbar always visible, enabled when content exceeds view
- Horizontal scrollbar appears only when word wrap is disabled
- Edit control margins match classic Windows Notepad exactly
- Overall appearance more authentic to original Windows Notepad

### ⚠️ Breaking Changes
None - all improvements maintain backward compatibility whilst enhancing user experience

## [0.1.6] - 2025-06-18

### 🐛 Bug Fixes
- **CRITICAL**: Fixed window title bar sizing and positioning issues
- **CRITICAL**: Fixed edit control appearance to match standard Windows Notepad behaviour
- **CRITICAL**: Fixed Enter key not creating new lines in text editor
- Fixed status bar line/column tracking that was not updating properly
- Fixed status bar zoom level display functionality
- Fixed file dialog appearance to use modern Windows UI instead of legacy interface
- Fixed dark mode being enabled by default (now defaults to system light mode)
- Removed sunken border appearance from edit control for authentic notepad look
- Fixed edit control to use proper system colours and theming

### ✨ Features
- **Enhanced Windows UI fidelity with authentic notepad appearance**
  - Switched from RichEdit to standard EDIT control for true notepad behaviour
  - Applied proper system theming and colour schemes
  - Improved window styling to match classic Windows Notepad exactly
  - Enhanced status bar updates for real-time cursor position tracking
  - Added proper Enter key handling for multiline text input (ES_WANTRETURN flag)

### 🔧 Technical Improvements
- Improved window creation with cleaner styling flags
- Enhanced status bar update mechanism with proper cursor tracking
- Better system font selection matching Windows Notepad defaults
- Removed unnecessary window edge styling for cleaner appearance
- Updated file dialogs to use modern Windows Explorer-style interface
- Enhanced edit control configuration for optimal text editing experience

### 📋 UI/UX Improvements
- Title bar now properly sized and positioned relative to menu bar
- Edit control appearance matches Windows Notepad (flat, not sunken)
- Status bar properly updates line and column numbers in real-time
- File dialogs use modern Windows appearance instead of legacy UI
- Default theme properly follows system settings (light mode default)
- Text editor now properly handles Enter key for new line creation

### ⚠️ Breaking Changes
None - all fixes maintain backward compatibility whilst improving user experience

## [0.1.5] - 2025-06-18

### 🔒 Security
- **CRITICAL**: Fixed path traversal vulnerability in file operations
- **CRITICAL**: Added buffer overflow protection in text replace operations  
- **CRITICAL**: Enhanced input validation to prevent injection attacks
- Added file size limits (100MB) to prevent resource exhaustion
- Improved path validation against directory traversal attempts

### 🐛 Bug Fixes
- **CRITICAL**: Fixed thread safety issues in settings management causing potential deadlocks
- **CRITICAL**: Corrected Windows CreateWindowEx flag separation causing UI creation failures
- Fixed missing mutex unlocks in settings operations
- Fixed memory leaks in JSON serialisation error paths
- Fixed integer overflow in replace operation size calculations
- Improved error handling for UI component creation
- Fixed resource cleanup in file operation error paths

### 🔧 Technical Improvements
- Enhanced thread-safe editor state management with mutex protection
- Added comprehensive bounds checking for all string operations
- Improved error reporting with detailed context information
- Added proper validation for all function parameters
- Enhanced memory management with overflow detection
- Improved API consistency in Windows UI implementation
- Added this changelog

### ⚠️ Breaking Changes
None - all fixes maintain backward compatibility

## [0.1.4] - 2025-06-05

### ✨ Features
- **Enhanced Windows UI with comprehensive dialogue system**
  - Added status bar with cursor position, zoom level, encoding, and line endings display
  - Upgraded to RichEdit control whilst maintaining plain-text behaviour
  - Implemented full keyboard shortcuts (Ctrl+N/O/S/Z/X/C/V/A/F/H/G, Alt+Z)
  - Added word wrap toggle functionality (Alt+Z)
  - Created custom InputBox dialogue for Go to Line feature (Ctrl+G)
  - Enhanced menu structure with new options and keyboard shortcuts
  - Improved accelerator table handling in message loop

### 🐛 Bug Fixes
- Fixed static analysis warnings in InputBox implementation
- Store return values from CreateWindow calls to satisfy cppcheck
- Store LoadLibrary return value with explicit void cast
- Applied clang-format line length adjustments to InputBox code

### 🔧 Technical Improvements
- Enhanced Windows UI with improved dialogues and message handling
- Updated version to 0.1.4 with proper version management
- Added comments explaining why handles are not actively used

## [0.1.3] - 2025-06-04

### ✨ Features
- **Comprehensive Windows UI Enhancements**
  - Added status bar with cursor position, zoom, encoding, and line endings
  - Upgraded to RichEdit control whilst maintaining plain-text behaviour
  - Implemented keyboard shortcuts (Ctrl+N/O/S/Z/X/C/V/A/F/H/G, Alt+Z)
  - Added word wrap toggle functionality (Alt+Z)
  - Created custom InputBox dialogue for Go to Line feature (Ctrl+G)
  - Added proper accelerator table handling in message loop
  - Updated window sizing to accommodate status bar
  - Enhanced menu structure with new options and shortcuts

### 🔧 Technical Improvements
- Refactored build system and centralised version management
- Renamed Windows terminal executable from npad-win32-terminal.exe to npad-terminal.exe for clarity
- Updated GitHub CI and release workflows to use new executable name
- Centralised version information in main.h with Makefile extraction using awk
- Replaced hardcoded version string in About dialogue with NPAD_VERSION macro
- Improved version consistency across build system and UI components

## [0.1.2] - 2025-06-04

### 🔒 Security
- **Path Traversal Protection**: Added comprehensive input validation and path traversal protection in file operations
- **Buffer Overflow Prevention**: Fixed buffer overflow vulnerabilities with proper bounds checking in snprintf calls
- **Memory Safety**: Added memory allocation failure checks throughout the codebase

### ✨ Features
- **Find and Replace Functionality**: Added complete find and replace functionality with case-sensitive and whole-word options
- **Thread Safety**: Implemented thread safety for settings management with mutex protection
- **Atomic Operations**: Added atomic operations for modification state tracking to prevent race conditions

### 🔧 Technical Improvements
- Integrated pthread support for Linux builds in Makefile
- Fixed DPI awareness initialisation warnings on Windows platform
- Enhanced security improvements throughout the codebase

### 📋 Testing & Quality
- **Comprehensive Error Handling System**: Added centralised error reporting with detailed context, categories, and severity levels
- **Thread-Safe Error Handling**: Implemented thread-safe error handling with timestamped logging and callback support
- **Testing Infrastructure**: Created lightweight unit testing framework with assertion macros and test statistics
- **Comprehensive Test Suite**: Added test suite for file operations (11 tests) and error system tests (6 tests)
- **Build Integration**: Integrated testing targets into Makefile with individual and combined test execution
- All 38 test assertions pass successfully validating core functionality

## [0.1.1] - 2025-06-04

### 🏗️ Build System & CI/CD
- **First Successful CI Build**: Achieved first successful continuous integration build
- Enhanced CI tests with detailed echo statements for Windows and Linux builds
- Improved echo statements and fixed syntax errors in CI tests
- Enhanced CI workflow and build system for Windows and Linux variants
- Added stripping to release builds and tidied up CI for passing tests
- Added executable permission to macOS and Linux build targets
- Updated .gitignore to exclude build artifacts properly

### 🔧 Technical Improvements
- **DPI Awareness**: Implemented DPI awareness for Windows platform
- **Windows Terminal UI**: Added Windows Terminal UI stub implementation
- **Build Targets**: Updated Makefile for new targets and cleanup
- **Resource Management**: Added Windows manifest and resource files
- Removed obsolete build artifacts

### 📋 Platform Support
- Enhanced support for multiple build variants
- Improved cross-platform build compatibility
- Fixed formatting and build system issues

## [0.1.0] - 2025-06-02 to 2025-06-04

### 🎉 Initial Development Phase
- **Core Editor Implementation**
  - Basic text editing functionality with Windows Win32 UI
  - File operations (New, Open, Save, Save As)  
  - Text editing operations (Cut, Copy, Paste, Select All, Undo)
  - Cross-platform UI abstraction layer
  - Settings management with JSON storage

### 🏗️ Multi-Platform Foundation  
- **Platform Support**
  - Windows implementation using Win32 API
  - Linux implementation stubs (X11, Wayland)
  - macOS implementation stub (Cocoa)
  - Terminal implementation stub (ncurses)
  - Cross-compilation support in build system

### 🔧 Developer Infrastructure
- **Build System**: Comprehensive build system with Makefile
- **CI/CD Pipeline**: GitHub Actions continuous integration and deployment
- **Code Quality**: Code formatting with clang-format (K&R style)
- **IDE Integration**: VS Code integration with tasks and launch configurations
- **Documentation**: Comprehensive README, contributing guidelines, and project structure

### 🏛️ Architecture
- Clean separation between core logic and platform-specific UI
- Thread safety primitives with mutex support  
- Centralised error handling and logging foundation
- JSON-based settings storage with platform-specific paths
- Cross-compilation capabilities and automated dependency management

### 📋 Project Infrastructure
- MIT Licence
- GitHub repository setup with professional structure
- Contributor guidelines and coding standards
- Automated release workflow
- GitHub Sponsors funding setup
- Version management and semantic versioning adoption

---

## Development Milestones

### Scrollbar & Font Refinements Focus (v0.1.8)
Perfected the final details of Windows Notepad authenticity by fixing scrollbar behavior, font rendering, dialog icons, and file path validation. Achieved pixel-perfect scrollbar behavior and proper system font rendering that matches Windows UI standards exactly.

### Windows Notepad Authenticity Focus (v0.1.7)
Achieved near-perfect Windows Notepad visual and behavioral authenticity. Fixed font rendering, window iconography, title bar behavior, scrollbar management, and edit control spacing to match the original Windows Notepad exactly.

### UI Fidelity Focus (v0.1.6)
Major improvements to Windows UI authenticity, fixing visual inconsistencies and ensuring npad matches classic Windows Notepad appearance and behaviour exactly. Enhanced real-time status tracking and modern dialog interfaces.

### Security & Stability Focus (v0.1.2-0.1.5)
Major emphasis on security hardening, thread safety, and comprehensive testing. Addressed critical vulnerabilities whilst building a robust testing framework.

### UI Enhancement Phase (v0.1.3-0.1.4)  
Significant improvements to Windows user experience with modern UI elements, keyboard shortcuts, and enhanced dialogue systems whilst maintaining classic Notepad simplicity.

### Build System Maturation (v0.1.1-0.1.2)
Established reliable CI/CD pipeline, cross-platform build support, and automated testing infrastructure.

### Foundation Building (v0.1.0)
Core architecture establishment, multi-platform groundwork, and basic text editor functionality implementation.

---

*For detailed technical changes, see individual commit messages in the project repository.*