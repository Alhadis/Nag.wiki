## Option Reference

### cookieName
**Type:** String<br/>
**Default:** `"nag-dismissed"` (See below)

Name of the cookie that indicates if the user's closed this nag before.

If omitted, the element's ID will be used, prepended with `"shown‑"`. If the element lacks an ID attribute, a last resort value of `"nag‑dismissed"` will be used instead.

Note that Nag instances should *always* be supplied a unique, explicit cookie name for predictable behaviour.

### eventName
**Type:** String<br/>
**Default:** `"scroll"`

DOM event that triggers the nag.

### eventTarget
**Type:** [EventTarget](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget) <br/>
**Default:** `window`

DOM object listening for the nag-triggering event.

### onHide
**Type:** Function<br/>
**Default:** `function(){}` (No-op)

Run when Nag's dismissed.

### onShow
**Type:** Function<br/>
**Default:** `function(){}` (No-op)

Run when Nag's displayed.

### showAfter
**Type:** Number<br/>
**Default:** `4000`

Milliseconds to wait before nagging user automatically. Defaults to `4000` if undefined; any other falsy values will disable this behaviour.

### showClass
**Type:** String<br/>
**Default:** `"show"`

CSS class for displaying the target element. It's assumed that the element is hidden by default, and will be rendered visible to the user if this class is added to it.

### verbose
**Type:** Boolean<br/>
**Default:** `undefined`

**(Unminified code only)**<br/>
Sends debugging messages to the console during the Nag's lifespan.