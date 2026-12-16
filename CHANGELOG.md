# Changelog

All notable changes to Ruumble Client (formerly Ruumble Desk), the Mumble client with Ruumble built in. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions follow [Semantic Versioning](https://semver.org/).
Up to 0.33.1 Ruumble Desk was released together with Ruumble; those changes are in the changelog of
[ruumble-server](https://github.com/ruumble-project/ruumble-server/blob/main/CHANGELOG.md).

## [Unreleased]

## [0.42.0] - 2026-12-16

### Changed

- Built with Ruumble 0.43.0 (submodule `server/`, plugin core 0.5.0 unchanged): one sidebar for the board, the task board and Ruumble in a box, a quiet cafeteria, and a notice when a file sent by tube mail has arrived ([what's new in 0.43.0](https://github.com/ruumble-project/ruumble-server/blob/main/docs/whats-new/0.43.0.md))

### Added

- A file received by tube mail says where it was saved: once the download is complete, a notice names the file and its folder, with **Open folder** (on Linux the file manager shows the file selected); a download that breaks off says so. The desk tells the page through the new signal `downloaded` and the method `openFolder`, which opens only folders of downloads of the same run (ruumble-server#38)

## [0.41.2] - 2026-11-09

### Fixed

- The tray icon says "Ruumble Client" as its tooltip instead of "Mumble", and its menu (like Mumble's menu) ends with "Quit Ruumble Client" (German "Ruumble Client beenden")

## [0.41.1] - 2026-11-09

### Fixed

- After the certificate changed (for example by taking over Mumble's settings after the first start), the Ruumble view
  said "Mumble is not connected" although the client was connected: the pairing was remembered per service only, so
  no new pairing link came and the view stayed paired with the old certificate. Ruumble Client now remembers it per
  service and certificate (`ruumble.json`); entries of older versions lead to one new pairing per service

## [0.41.0] - 2026-11-08

### Changed

- Built with Ruumble 0.41.0 (submodule `server/`, plugin core 0.5.0 unchanged): who is listening in shows as a guest in the room, a paint bucket for the room setup, listening in resumes after a visit, listeners on Mumble 1.5 servers from what Ruumble Client reports ([what's new in 0.41.0](https://github.com/ruumble-project/ruumble-server/blob/main/docs/whats-new/0.41.0.md))

## [0.40.0] - 2026-11-07

### Added

- **Listening in:** the `desk` object lets the Ruumble web UI listen in on other rooms (`startListening`,
  `stopListening`, `setListeningVolume` sent to the server like Mumble's own slider, the `listening` list with volumes),
  passes on refusals of the server (permission, listener limits) and switches Mumble's listener attenuation
  (`listenQuieter`), which Ruumble Client turns on once, the first time a page listens in. The rules (own floor only, ...) are the web UI's; it uses them
  from ruumble-server's next release on (ruumble-server#19)
- **How you transmit:** the `desk` object tells the Ruumble web UI the transmit mode, whether you are transmitting and
  the mic level, takes presses and a latch from the page (let go by the client itself when the page reloads, crashes or
  the mode changes) and sets the push-to-talk key as Mumble's own shortcut, captured through Mumble's shortcut engine
  or by the page (`client/TransmitControl`, `client/PttKeys.h`). The web UI shows it from ruumble-server's next release
  on: a mode tab next to the microphone, the microphone as talk button. On X11 the key works in every window, on
  Wayland only while the client has the focus (follow-up #18) (#9)
- **Push-to-talk cues:** two short tones (`client/sounds/ptt-on.wav`, `ptt-off.wav`, made by `tools/make-cues.py`) replace
  Mumble's default click sounds; cues the user chose in Mumble stay (#9)
- **Ruumble's own tray icons:** one sign per state instead of Mumble's icons (still, talking, whisper, shout, muted by
  yourself, by the server, suppressed, push to mute, deafened by yourself or the server, new message), in the style of
  Ruumble's signs with a Lucide glyph each; the window icon is Ruumble's too (it was Mumble's in the window list).
  Mumble is not changed: `client/TrayIcons.h` replaces the main window's icons at start, `tools/make-tray-icons.py`
  writes `client/tray/`

### Changed

- Built with Ruumble 0.40.0 (submodule `server/`, plugin core 0.5.0 unchanged): listening in on a room of your floor
  through its door, the transmit menu at the microphone, room descriptions always in Markdown ([what's new in
  0.40.0](https://github.com/ruumble-project/ruumble-server/blob/main/docs/whats-new/0.40.0.md))

### Fixed

- **The tray showed a blue information icon instead of the state:** Mumble pops up a desktop notification for events
  whenever its log is not visible, and in Ruumble Client it never is, so every mute, room change or listening put the
  tray icon into "needs attention" with the information icon. Once, these notifications go off for everything the
  building shows anyway; text messages, warnings, errors and being kicked keep them (`quietBalloons` in
  `client/TrayIcons.h`)
- Asking Mumble's X11 shortcut engine for a key name without a display connection (Wayland without XWayland, headless)
  crashed the client; Ruumble Client only asks it on X11 (#9)
- Letting go of the microphone's latch also ends Mumble's own double push ("press twice quickly"), so the microphone
  no longer stays open (#9)
- The Nix package builds again: the client version is a binding of its own for the CMake flags (#17)

## [0.39.0] - 2026-11-06

### Added

- `desk.clientVersion`: Ruumble Client's own version (`VERSION`; Nix passes it to CMake), so the web UI can say that a newer client is out (ruumble-server#18). `desk.version` stays Mumble's (#17)
- The AppImage updates itself: it carries its update information (the latest release's `.zsync`), and every release has the `.zsync` next to the AppImage, so Gear Lever or AppImageUpdate fetch only what changed. The README says how to update each package (#17)

### Changed

- Built with Ruumble 0.39.0 (submodule `server/`, plugin core 0.5.0 unchanged): Ruumble says when a newer Ruumble Client is out ([what's new in 0.39.0](https://github.com/ruumble-project/ruumble-server/blob/main/docs/whats-new/0.39.0.md))

## [0.38.0] - 2026-11-06

### Added

- `desk` for the rooms in the floor care: `createChannel(parentId, name)` (a permanent room, as Mumble's own "Add"), `removeChannel(channelId)`, and `position` in `updateChannel`, so the web UI can add, delete and order rooms; Mumble checks the permissions (#12)
- `desk` for Ruumble's edit dialog (ruumble-server#15): `channelProperties(channelId)` (name, maximum users, the description's hash) and `updateChannel(channelId, { name?, description?, maxUsers? })`, which sends one ChannelState and stores the description as given, Markdown as plain text instead of the HTML of Mumble's dialog

### Changed

- Built with Ruumble 0.38.0 (submodule `server/`, plugin core 0.5.0 unchanged): the room menu, room setup, the rooms in the floor care, "What's new" in the user menu ([what's new in 0.38.0](https://github.com/ruumble-project/ruumble-server/blob/main/docs/whats-new/0.38.0.md))

### Fixed

- Right click on a room no longer offers "Add...", and a floor with rooms no longer offers "Move to floor": both made a third channel level, which locks the whole floor in the building (#16)

## [0.37.0] - 2026-11-06

### Added

- Taking over an installed Mumble: at start Ruumble Client offers to take over an official Mumble's setup (1.5 or newer, native, Flatpak or Snap), so that every server works as it does in Mumble: certificate, favourites, accepted server certificates, access tokens, per-server shortcuts, nicknames, friends and volumes, and the settings for audio, shortcuts and network. Mumble always wins, servers only Ruumble Client knows stay, and a backup is kept. "Take over" and "Do not ask again" are remembered; the README says how to be asked again (#15)

### Changed

- Ruumble Client no longer takes over Mumble's audio settings and shortcuts silently on its first start; the new question includes them (#15)

## [0.36.0] - 2026-11-05

### Added

- Ruumble City Map: Mumble's connection dialog in the building look, in German and English. An address list with building name, address, connection (signal bars, milliseconds as tooltip) and visitors; note, edit and remove addresses (the same list as Mumble's favourites); "On your next visit": enter no building, the last visited one or the headquarters automatically at start. Entering automatically gives up after 15 s and shows the reason on the City Map instead of a Mumble dialog; Mumble's own server list stays in the Mumble menu (F10)

### Changed

- Built with Ruumble 0.35.0 (submodule `server/`, plugin core 0.5.0 unchanged)

### Fixed

- Entering a building whose address has an SRV record (`_mumble._tcp`) no longer waits 10 s when one of its servers is down: the servers are tried by their SRV priority, and an address that cannot be reached from here (e.g. IPv6 without an IPv6 route) is skipped right away instead of ending the attempt. A Mumble fix kept in `patches/upstream` until Mumble has it

### Removed

- Windows: the team dropped Windows support, and the Windows build is gone from the release workflow; no release ever had a Windows zip (0.35.0's Windows build failed, 0.35.1 was never published). Ruumble Client is for Linux (packages, AppImage, NixOS)

## [0.35.0] - 2026-11-05

### Added

- Fedora: an `.rpm` for the current Fedora in every release (built with Mumble's upstream fix for OpenSSL 4, kept in `patches/upstream` until a Mumble release has it)
- Windows: the release workflow builds Ruumble Client for Windows 10/11 x64 as a zip (`ruumble-client.exe` with Qt WebEngine, not signed yet); a release whose Windows build fails comes without it and says so
- NixOS: a Nix flake, `nix run github:ruumble-project/ruumble-client`, with a NixOS module (`programs.ruumble-client.enable`) and an overlay; built from source against Qt 6 from nixpkgs

## [0.34.0] - 2026-11-05

### Added

- Native packages in every release next to the AppImage: `.deb` for Debian 12 and for Ubuntu 24.04 / Linux Mint 22, and an Arch Linux package; all three replace an installed `ruumble-desk`

### Changed

- Built with Ruumble 0.34.0 (submodule `server/`, plugin core 0.5.0)
- Ruumble Desk has its own repository, `ruumble-project/ruumble-client`, its own version and its own releases; Ruumble (service, web UI, plugin core) is pinned as the git submodule `server/` (ADR-0025 in ruumble-server)
- Ruumble Desk is now called Ruumble Client: window title, start menu entry, command `ruumble-client`, AppImage `Ruumble_Client-<version>-x86_64.AppImage`, Debian package `ruumble-client` (replaces `ruumble-desk`). On its first start it takes over the settings and data of Ruumble Desk once (certificate, servers, pairing, the view's login), file by file without overwriting; marker `ruumble-desk-taken-over`
