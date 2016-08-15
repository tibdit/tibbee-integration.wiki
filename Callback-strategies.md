[[Test|PAD (Payment address)#see-also]]

When the initiator includes a CBK parameter, the tibit window is redirected to the provided callback address once the user confirms the tib.  A proof-of-tib token is provided in the callback querystring.

There are three main methods for handling these callbacks.

### simple client-side only implementations

* uses browser javascript in the opener window only
* does not require a specific callback url.

The callback is to the site home page (or any other existing page) at the [same origin](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) as the main window

The main window polls the tibit window to extract the token, and closes the tibit window once the token is retreived.
 
 e.g. `https://mydomain.example.com/`

### More advanced client-side processing of the token

* uses browser javascript only
* requires a callback html page with custom javascript.

 The callback window script processes the received token, and notifies the main window once retrieved, for example using [postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) or [localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) events.  Alternately the callback window script may use AJAX/REST to communicate with your back-end service.

 Depending on how messages are passed, the callback window may need to have the [same origin](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) as the main window

  e.g. `https://mydomain.example.com/tibcbk.html`

### Advanced server-side token processing

 A custom callback page, that processes the token, and updates the main window via your server

 e.g. `mydomain.example.com/tibcbk.php`


1. Using a pre-existing page
 * The CBK parameter is set to the root page at the same origin as the main window.
 * Initiating the tib causes the main window to open the tibit window
 * The main window polls the tibit window several times per second.
 * When the tibit window is redirected to the callback address, the opener window 
  * extracts the tib token, 
  * closes the tibit window,
  * performs any other tasks like updating main window content, setting localStorage, granting access.

2. Using a custom callback page
 * The CBK parameter is set to a page created to handle tib callbacks
 * The main window listens for events (eg localStorage)
 * Initiating the tib causes the main window to open the tibit window
 * When the tibit window is redirected to the callback address, the code at the callback address
  * extracts the tib token, 
  * closes the current window,
  * records the tib in a manner to trigger the main window to update
