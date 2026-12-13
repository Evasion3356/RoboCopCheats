# Changelog

All notable user-facing changes to RoboCop Cheats are recorded here. Format
loosely follows [Keep a Changelog](https://keepachangelog.com/). The release
workflow takes each version's notes from its `## [X.Y]` section.

## [Unreleased]

## [1.3] - 2026-12-13

### Added
- Waypoints for "Downtown secret found" (Storage Area) and "All Courthouse
  hostages saved" (the courthouse entrance, or the main courtroom once inside).
- Waypoints for all four chapter 3 (Downtown) lines: Arcade Owner connections
  and the warning note for Maurice (the arcade / tenement door outside, the
  clue itself once inside), the graffiti artist and the grocery store.
- Waypoints for "Briggs' Squad Car investigated" and "Intoxicated Hostage
  saved" (Steel Mill; the Tunnels door outside, the hostage once inside).
- Setting the Courthouse hostages waypoint before its side quest starts (Be
  Kind Rewind, at "Find Pickles") or after it's over now says why instead.

### Changed
- Shorter waypoint link ("- waypoint") so long lines fit in the pause menu.
- Removed the waypoint for "Samantha's belongings recovered" (it only pointed
  at where you hand the box in, which the quest already marks).

### Fixed
- Giving upgrade boards could fail with "don't know what to pass for
  WorldContextObject".
- Inside the Courthouse, the hotel and the fish shop, the Secrets page now
  shows the right chapter as the current one.

## [1.2] - 2026-11-16

### Added
- Secrets & police work page (pause menu, menu window, console `secrets`): the
  items the end-of-level grade counts, marked found / missing for the current
  save, with the current chapter first. Updates as you play.
- Waypoints for missing secrets: click one to put the game's waypoint marker on
  it (most secrets and some police work; it disappears when you reach it).

## [1.1] - 2026-11-13

### Added
- "RoboCop Cheats" entry in the game's own pause menu, with the same pages as
  the Ctrl+O window. Works with the mouse and with the arrow keys + Enter.
- Skills page in the menu: add skill points (console: `giveskill [amount]`).
- Remove unspent skill points, to stop the reminder once every skill is maxed
  (console: `clearskill`).

## [1.0] - 2026-11-13

### Added
- Clickable "RoboCop Cheats" menu in the UE4SS window (Ctrl+O).
- 17 weapons, delivered fully loaded like a real pickup.
- Ammo for every weapon type, in any amount (including Rifle and LMG ammo).
- Auto-9 chips: choose connections, the value % the game shows, and a look.
- Auto-9 upgrade boards.
- DLC starting weapon (Deluxe edition): start levels with any weapon instead
  of the OCP Combat Shotgun.
- Hotkeys (F7/F8/F9) and console commands as an alternative to the menu.
