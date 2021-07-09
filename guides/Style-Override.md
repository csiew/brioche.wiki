Style overriding is possible in a Brioche app or website by either setting the `style` prop or `styleOverride` in the AppContainer component.

# `style` vs `styleOverride`

`style` would expect a typical React-style styling object. Overriding styling this way offers very granular control over a limited set of CSS properties. Component styles may or may not override the properties set in `style`.

`styleOverride` would directly override Brioche's custom CSS variables which are referred to by component styling classes. Setting the CSS variable means that similarly styled components would respect things like a primary or secondary color.

# How to use `styleOverride`
You could do one of three things to pass a `styleOverride` object into AppContainer.

1. Directly define an object in the passed prop.
```js
return (
  <AppContainer styleOverride={{
    "primaryColor": "green",
    "secondaryColor": "limegreen",
    "baseFontFamily": "'Fira Sans', 'Roboto', 'Helvetica', 'Arial', sans-serif"
  }}>
    {..your content goes here}
  </AppContainer>
);
```

2. Define the object separately and pass it into the prop.
```js
const customStyle = {
  "primaryColor": "green",
  "secondaryColor": "limegreen",
  "baseFontFamily": "'Fira Sans', 'Roboto', 'Helvetica', 'Arial', sans-serif"
}

return (
  <AppContainer styleOverride={customStyle}>
    {..your content goes here}
  </AppContainer>
);
```

3. Define the object as a JSON in a separate file and import it into your `App.js`.
```json
{
  "primaryColor": "green",
  "secondaryColor": "limegreen",
  "baseFontFamily": "'Fira Sans', 'Roboto', 'Helvetica', 'Arial', sans-serif"
}
```
```js
import customStyle from "../assets/customStyle.json";

function App() {
  return (
    <AppContainer styleOverride={customStyle}>
      {..your content goes here}
    </AppContainer>
  );
}
```

# Supported `styleOverride` properties
Shown below is the `styleVarMap.json` file used by Brioche to map style property names to their raw CSS variable. You would be using the property names on the left as the keys for your custom attributes.

```json
{
  "primaryColor": "--PRIMARY-COLOR",
  "secondaryColor": "--SECONDARY-COLOR",
  "tertiaryColor": "--TERTIARY-COLOR",
  "fgColor": "--FG-COLOR",
  "fgColorSecondary": "--FG-COLOR-SECONDARY",
  "fgColorTertiary": "--FG-COLOR-TERTIARY",
  "bgColor": "--BG-COLOR",
  "bgColorSecondary": "--BG-COLOR-SECONDARY",
  "borderColor": "--BORDER-COLOR",
  "borderColorHover": "--BORDER-COLOR-HOVER",
  "buttonFgColor": "--BUTTON-FG-COLOR",
  "buttonFgColorDisabled": "--BUTTON-FG-COLOR-DISABLED",
  "buttonBgColor": "--BUTTON-BG-COLOR",
  "buttonBgColorHover": "--BUTTON-BG-COLOR-HOVER",
  "buttonBgColorActive": "--BUTTON-BG-COLOR-ACTIVE",
  "buttonBgColorDisabled": "--BUTTON-BG-COLOR-DISABLED",
  "inputFgColor": "--INPUT-FG-COLOR",
  "inputBgColor": "--INPUT-BG-COLOR",
  "inputBgColorHover": "--INPUT-BG-COLOR-HOVER",
  "inputBgColorActive": "--INPUT-BG-COLOR-ACTIVE",
  "inputBgColorDisabled": "--INPUT-BG-COLOR-DISABLED",
  "navMenuFgColor": "--NAV-MENU-FG-COLOR",
  "navMenuBgColor": "--NAV-MENU-BG-COLOR",
  "navMenuBgColorHover": "--NAV-MENU-BG-COLOR-HOVER",
  "navMenuBgColorActive": "--NAV-MENU-BG-COLOR-ACTIVE",
  "headerFgColor": "--HEADER-FG-COLOR",
  "headerBgColor": "--HEADER-BG-COLOR",
  "footerFgColor": "--FOOTER-FG-COLOR",
  "footerBgColor": "--FOOTER-BG-COLOR",
  "borderRadius": "--BORDER-RADIUS",
  "buttonBorderRadius": "--BUTTON-BORDER-RADIUS",
  "baseFontFamily": "--BASE-FONT-FAMILY",
  "headerFontFamily": "--HEADER-FONT-FAMILY",
  "articleFontFamily": "--ARTICLE-FONT-FAMILY"
}
```
