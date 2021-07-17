# Changelog

## Changes
* Switch from combination of Public Sans, Bitter, and Roboto Mono to Source Sans Pro, Source Serif Pro, and Source Code Pro for default fonts.

### Components
* PageLayout
  * Article mode for PageLayout via the `isArticleView` prop. This uses the primary background color rather than secondary color for the background.
* Card
  * No-style (no background + no shadow) mode for Card via the `noStyle` prop. This complements the `isArticleView` mode for PageLayout, thus allowing the Card component to function as a section.
* AppContainer
  * New Style Override property for monospaced fonts.

### Build process
* Introduced new `build.sh` and `build-style-map.sh` scripts to automatically update the style override properties on build time. `build-style-map.sh` could be triggered during development to make use of changes to CSS variable names.

# Known issues
* Textured PageHeader does not render properly in Safari. ([issue](https://github.com/csiew/brioche/issues/1))
* Project may not build correctly in Windows. ([issue](https://github.com/csiew/brioche/issues/2))
