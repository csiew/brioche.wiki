# Changelog

## New components
* TextBox
* TextAreaBox
* Table
  * Includes ability to _reduce_ row entries via a `contentReducer` method passed as a prop to a table component.

## Updated components
* Card
  * Built-in support for collapsibility.
* List
  * Scrapped SelectableList component and merged with List.
  * Built-in support for NavLink masking as with TabBar.
* AppContainer
  * Rudimentary support for custom theming by passing an object to the `styleOverride` prop. See [style overriding](https://github.com/csiew/brioche/wiki/Style-Override) for more details.

# Known issues
* Textured PageHeader does not render properly in Safari. ([issue](https://github.com/csiew/brioche/issues/1))
* Project may not build correctly in Windows. ([issue](https://github.com/csiew/brioche/issues/2))
