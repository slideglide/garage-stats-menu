# v2.0.4
- Made `StatChangeEvent` public for developers

# v2.0.3
- Added a setting to toggle number abbreviation

# v2.0.2
- Port to Geode v6.0.0-beta.1
- Make the scale parameter in the update functions of the API an `std::optional`
- Potentially fix the positioning of the stats menu for mobile, report if there are any bugs

# v2.0.1
- Potentially fix the stats icons being comically small on mobile 

# v2.0.0
- Rewrite of the entire API! (ABI breaking; if you, as a developer, have a mod that uses the legacy API, you should update it to use the new API)
- Numbers are now abbreviated to prevent stats with large values from overlapping with other elements on the icon kit
- Added adaptive scaling: the stats menu should now reliably scale itself depending on your screen resolution now!
- Previous page and next page arrows now get disabled depending on the page

# v1.3.3
- Changed old GitHub links

# v1.3.2
- Updated to v5.9.0
- Made the API use `geode::Label` instead of `CCLabelBMFont` for labels
- Cleaned up the code
- Fixed a bug where the icon kit rope caused the stats menu to go down, and other improvements for different aspect ratios

# v1.3.1
- Updated to v5.2.0
- Fixed dependency syntax in `mod.json`
- [Fixed stat paging (by NyteLyte)](https://github.com/OmgRod/garage-stats-menu/pull/3)

# v1.3.1-beta.2
- Fix ODR issue (I hope)

# v1.3.1-beta.1
- Add API tag

# v1.3.0
- Update to Geode v5
- Added stat toggle settings ([BetterGarageStats#1](https://github.com/OmgRod/BetterGarageStats/issues/1))

# v1.2.1
- [Bugfix: Move stats up if there are no page buttons (by NyteLyte)](https://github.com/OmgRod/garage-stats-menu/pull/1)

# v1.2.0
- Update to Geode v4.6.1
- Add API tag

# v1.1.0
- Added Capeling back as a developer
- Auto-scale and resize stats menu

# v1.0.4
- Changed mod ID

# v1.0.3
- Ported to iOS
- Bugfix for issue in which the stats menu goes under the corner if too many stats are added

# v1.0.2
- 2.207 support

# v1.0.1
- Fix for other platforms (hopefully)

# v1.0.0
- Initial release
