# YTPA Changelog

## 20261201-0

* [#90](https://github.com/RobertWesner/YouTube-Play-All/issues/90) Fix mouse flickering and empty search string being appended.


## 20261111-2

* Fix shorts by-oldest lookup failing due to UI mismatch.


## 20261111-1

* Solve timing problems from stale getPlayer() results in standalone extension.


## 20261111-0

* Finally, implement a stable reverse-playlist watching system. Allows for playing by oldest.


## Infrastructure 2026-08-09

* Update testing dependencies and temporarily disable a minor failing test caused by YouTube bot detection.


## 20260523-0

Updates to keep up with YouTube's recent changes.

* [#80](https://github.com/RobertWesner/YouTube-Play-All/issues/80) Use new `--yt-sys` CSS variables with fallback to old `--yt-spec`.
* [#81](https://github.com/RobertWesner/YouTube-Play-All/issues/81) Improved detection of currently selected button, working around YouTube constantly unselecting it and erasing modifications.
* [#82](https://github.com/RobertWesner/YouTube-Play-All/issues/82) Update mobile mode to support new UI.
* Miscellaneous improvements to stability and performance.
* Reduce network spam caused by YouTube's bad mobile code.


## 20260508-0

Small stability fixes.

* [#76](https://github.com/RobertWesner/YouTube-Play-All/issues/76) Harden selectors for desktop button parent.
* [#77](https://github.com/RobertWesner/YouTube-Play-All/issues/77) Add more reliable regular expressions for gathering channelId.


## 20260322-0

Slight stability improvements.

* Added an interval even on desktop environments to counteract unreliable navigation events and race conditions.


## 20260315-0

Simple bugfix release.

* Fix random play popover theming.
* [#73](https://github.com/RobertWesner/YouTube-Play-All/issues/73) Fix issues with random play logic introduced by refactors in version 20251115-0.
* Fix mobile button theming.
* Increase pageWaitForSelector timeout in testing harness (Step.purs).


## Infrastructure 2026-03-02

* [#69](https://github.com/RobertWesner/YouTube-Play-All/issues/69) Add debugging information for failed tests.


## 20260225-0

Hotfix release to address issues with Chromium browsers.

* Quick bypass for trusted types on Chrome since the relevant inputs are safe. Should be reworked.


## 20260223-0

* Implemented `Component.ofGroup()` to group individual components together.
* [#52](https://github.com/RobertWesner/YouTube-Play-All/issues/52) Implemented "UU" playlist and "view playlist" settings.


## 20260222-0

A lot of housekeeping, many internal refactors.
Implemented new UI and settings capabilities.

* Refactored [script.user.js](./script.user.js) to have a custom-made single-file module system.
* Moved most of the boilerplate definitions into individual modules.
* Added way too many FP patterns.
* Created an extensible DSL for declaratively rendering the settings-dialog.
* Extended `$builder` and removed `$populate` entirely.
* Added button theming, spacer, and settings dialog.


## 20260220-0

Strong progress towards improvements for future testing.
Additional fixes for the new UI for channels with members-only content.

* Made testing harness more modular.
* Refactored initial testing to `Run.Test.All` module.
* Added `Run.Playground.Ui.V20260219` module to testing harness.
* [#56](https://github.com/RobertWesner/YouTube-Play-All/issues/56) Added compatibility to the new members-only UI.


## 20260208-0

More stability and cleaner code. A maintenance release without feature changes.
Added automated validation of userscript with [eslint](https://github.com/eslint/eslint) and [semgrep](https://github.com/semgrep/semgrep).

* Applied eslint recommendations.
* Improved reliability of automated testing.
* Added more steps to manual testing script (`test.user.js`).
* Ensure playlist emulation only runs when a playlist is part of the URL.
* Ensure every error within the script is handled properly.
* Remove the need for trusted type bypass by using `$builder()` amd `$populate()` (formerly `safeBuildDynamicHtml`) for all dynamic HTML.
* Increase mobile reliability for switching between Latest and Popular.
* [#51](https://github.com/RobertWesner/YouTube-Play-All/issues/51) [#53](https://github.com/RobertWesner/YouTube-Play-All/issues/53) Improved the regular expression for extracting channelId.
* Compatibility with partially released new YouTube UI elements.

`eslint` and `semgrep` are used to check for risky/insecure code inside the userscript.
This is a measure to build reliability and trust by making it easier to audit the code.


## 20251115-1

Slight improvements to stability in edge cases.
Strong work towards automatic testing. Commands are used to trigger tests.

* Attributes that are not HtmlElement properties are set from safeBuildDynamicHtml.
* Ensure all links in playlist during random play lead to random play.
* Minor UI improvements for random play.
* Made fetching of channelId more reliable when starting at a channel page and navigating to another.

There are now automated testing tools for YTPA, written in [purescript](https://www.purescript.org/) and running [puppeteer](https://pptr.dev/).


## 20251115-0

Improved compatibility for the browser extension wrapper
by replacing `insertAdjacentHTML` with `safeBuildDynamicHtml`.
Also added some reliability improvements when switching between pages.

* Implemented safeBuildDynamicHtml().
* Fixed random-play querySelector issue.
* Removed the redundant badge that was visible on random play.
* Improved reliability when starting in homepage and client-side-navigating to the channel videos.

Deep testing of all features with the modern UI.

Verified working features:

* Basic playlist link generation
* Random play
  * Clicking within playlist preserving random play
  * Clicking "Next" button preserving random play
* Playlist emulation


## 20251114-0

Fixed a small but old bug that lead to failed channelId extraction on a small set of channels.

* [#9](https://github.com/RobertWesner/YouTube-Play-All/issues/9) Improved reliability of channelId extraction.


## 20251113-0

Minor bugfixes and stylistic improvements.
Added support for `#below` (previously used `#secondary`).

* [#42](https://github.com/RobertWesner/YouTube-Play-All/issues/42) Made button sizes more consistent. 
* [#43](https://github.com/RobertWesner/YouTube-Play-All/issues/43) Fixed incorrect and duplicated buttons when chip bar is missing.
* [#41](https://github.com/RobertWesner/YouTube-Play-All/issues/41) Added random play compatibility for new /watch layout. 


## Previous versions

Before maintaining the changelog, the extension started with following features:

* Play All
  * Videos
  * Shorts
  * Streams
* Play Random
  * Prefer newest
  * Prefer oldest
