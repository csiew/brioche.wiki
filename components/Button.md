Buttons could function as triggers for actions or as links.

# Import
```js
import { Button } from 'brioche';
```

# Props
| Name | Type | Description | Example |
|---|---|---|---|
| `className` | `string` | Additional CSS classnames to use for styling. | `"hstack align-center justify-center"` |
| `disabled` | `boolean` | Make button disabled (clicking it will not do anything). | |
| `exact` | `boolean` | Used in conjunction with the `to` prop. This ensures that routed links go to a precise URL. | |
| `href` | `string` | Pass a URL you want the button to navigate the user to. Do not use this together with `to` and `exact`. | `"https://www.youtube.com/"` |
| `iconOnly` | `boolean` | Remove background color and expect to only show an icon (passed via the `label` prop). | |
| `label` | `string`, `object` | You can pass either a `string` for a simple worded label, or you can pass a more complex item like a component or an icon. | `"Hello World"`, `<MdCheck size="1.5rem" />` |
| `onClick` | `callback` | Pass a callback function to be triggered on click. | `() => console.log("helloWorld")` |
| `openInNewTab` | `boolean` | If `true` and the button has the relevant props for it to be a link button, it will open the link in a new tab when clicked. Used in conjunction with `href`. | |
| `primary` | `boolean` | If `true`, use the primary accent color as the button's background color. | |
| `round` | `boolean` | If `true`, set border radius to 100%. | |
| `style` | `object` | Pass a run-of-the-mill React-style styling objects. | `{ fontSize: "24px" }` |
| `to` | `string` | Pass the path to a routed component in your app. | `"/about"` |
| `tooltip` | `string` | Contents of tooltip when hovering over the button. | `"Show all items"` |

# Variants

## Hyperlink buttons

A button can be transformed into a hyperlink button by using the `href` and `openInNewTab` (optional) props.

```js
<Button
  label="ABC News"
  tooltip="Visit ABC News"
  href="https://abc.net.au/news"
  openInNewTab
/>
```

## Router NavLink buttons

A button can be transformed into a React Router NavLink button by using the `to` and `exact` (optional) props.

```js
<Button
  label="Portfolio"
  tooltip="View my portfolio"
  to="/portfolio"
  exact
/>
```

## Rounded icon buttons

Rounded buttons with icons are commonplace throughout UIs. They could be used for buttons that function as a call-to-action, such as to add a new item to a list, or refresh data. To define such a button you should use the `round` and `iconOnly` props.

```js
<Button
  label={<MdRefresh size="1.5rem" />}
  tooltip="Refresh this list"
  onClick={refreshCallback}
  round
  iconOnly
/>
```
