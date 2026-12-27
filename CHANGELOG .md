# Changelog

## 1.0.16 (2026-12-27)

New

- Added TorrentsDB and Cauldron to the P2P and HTTP addon preset, with P2P enabled.
- Added Cauldron, TorrentsDB and TheRARBG to the Debrid/Usenet addon preset.
- Added an English audio fallback when no original, dual, multi, dubbed or unknown audio exists.
- Added Arabic subtitle flags to the Tamtaro formatter.

Changes

- Ordered the P2P and HTTP addons as STorz, Meteor, Comet, TorrentsDB, Cauldron, HdHub, Sootio, PenguPlay.
- Removed Knaben and The Pirate Bay from the Debrid/Usenet addon preset.
- Turned off addon catalogs for the Debrid/Usenet torrent addons.
- Updated indexer names in the formatters, show Easynews results as EN, and match NZB Atlas under both spellings.
- Updated the fast-search completion checks for the new addon list.

## 1.0.15 (2026-12-27)

Changes

- Updated the override for the synced Tamtaro ESE heading to v2.1.19, so the empty heading is skipped again.

## 1.0.14 (2026-12-27)

Fixes

- Fixed the results-per-resolution setting. The synced Tamtaro list includes its own engine fixed at 3, which ran in addition to the template's engine, so setting 0 or a number above 3 did not work as described. The synced engine and the duplicate library protection rule are now turned off with overrides. This also lowers the synced expression count to 39,387 characters with the current upstream lists.
- Updated the Tamtaro formatter so SeaDex labels no longer appear twice.

## 1.0.13 (2026-12-08)

Fixes

- Fixed the audio-language line in the Arabic formatter. It was nested 6 levels deep, past the formatter limit of 5, so in some cases it showed raw formatter code instead of the language name or flag. A check that was always true is removed, which brings it back to 5 levels without changing what is shown.

## 1.0.12 (2026-12-08)

Changes

- Updated the English and Arabic formatters to the current Formatters versions: the audio language is shown only when it is known, and subtitles show their language.

Fixes

- Removed `stream.aiSub`, which is not valid formatter syntax and caused the template to be rejected.

## 1.0.11 (2026-11-29)

Fixes

- Excluded P2P stream types in Debrid/Usenet mode. When the TorBox health check reported TorBox as down or degraded, the fallback removed TorBox, so TorBox-only setups could show torrent (P2P) results. The fallback now returns only HdHub and PenguPlay results in that case.

## 1.0.10 (2026-11-15)

Changes

- Added overrides to skip seven synced heading and note entries that return no streams. This brings the synced expression count to 49,912 characters with the current upstream lists.

## 1.0.9 (2026-11-15)

Changes

- Shortened Arabic comments and compacted local stream expressions for both Debrid and No Debrid configurations.
- Simplified repeated filter calculations and removed a redundant merge while preserving source priority, thresholds, and stream protection.

## 1.0.8 (2026-11-01)

New

- Added the Arabic & English formatter as "انقليزي معرب", including a Saved entry for quick switching.
- Added Meteor directly below STorz in the Debrid/Usenet addon preset, with a 5000 ms timeout and P2P disabled.

Changes

- Updated the English formatter to fix stray separators, subtitle labels, and empty audio/video icons while keeping the metadata language fallback.
- Replaced the TMDB access-token credential prompt with a TMDB API-key prompt.
- Removed the TVDB credential prompt.
- Included Meteor in the Debrid/Usenet fast-search completion checks.

## 1.0.7 (2026-10-31)

New

- Added an Arabic Digital Release Filter dropdown (Yes/No), enabled by default for movies.
- Included English, Arabic, Tamtaro, and Jellyfin formatters in Saved when importing a formatter, for quick switching without rerunning the template.

Changes

- Updated the TorBox health check to treat degraded service as down.
- Updated the TorBox outage fallback to disable TorBox and remove it from addon service selections, then enable HdHub and PenguPlay.

## 1.0.6 (2026-10-05)

New

- Enabled RemuxDB Integration.

Changes

- Updated the English formatter.
- Fixed the missing separator after the original-language label.
- Simplified unknown subtitles to display SUB (🏳️).
- Updated the Tamtaro formatter to its latest Default preset.

## 1.0.5 (2026-10-03)

New

- Added an optional NZBatlas protection setting for Usenet services other than TorBox. Enabled by default, it preserves the first two NZBatlas results.

Changes

- Reordered P2P and HTTP addons: STorz, PenguPlay, HdHub, Sootio, Meteor, Comet, OpenSubtitles V3+, SubDL, and SubSource.
- Enabled Include AI Translated subtitles and Movie Hash + Auto Adjustment for OpenSubtitles V3+ in the P2P profile.
- Removed TorBox download limits from the P2P profile. Limits now apply only when TorBox is selected.
- Updated the Arabic formatter to show the series name, season, and episode number without the episode title.
- Updated the Arabic formatter to show only the highest audio channel value.
- Updated Arabic quality labels for DVDRip and Remux.
- Updated formatter and addon option labels, Stream Expression comments, and the result count description to clarify that Usenet results have separate limits.

## 1.0.4 (2026-10-02)

Changes

- Changed the template summary.
- Updated the addon description.
- Updated the English and Arabic formatters.

## 1.0.3 (2026-10-02)

Changes

- Removed the 111477 addon from the P2P and HTTP profile and its exit conditions.
- Fixed the default search option so it selects the Default Addon Fetching Strategy instead of Dynamic. The fast option remains Dynamic with a 3.5-second exit condition.
- Updated the English and Arabic formatters.

## 1.0.2 (2026-10-02)

New

- Added the 111477 addon to the P2P and HTTP profile.
- Updated the Arabic formatter to display the addon name as ١١١٤٧٧.

Changes

- Fixed P2P template validation by supplying empty arrays for services and variants when no service is selected.
- Corrected the Addon Fetching Strategy mapping so the five-second option uses the default exit condition.

## 1.0.1 (2026-09-28)

New

- Added Tamtaro and Jellyfin formatter options.

Changes

- Made Quality First the default sorting priority. Resolution First and Subtitles First remain available.
- Updated the template version.

## 1.0.0 (2026-09-28)

- Initial release of the StremioLabAR template.
