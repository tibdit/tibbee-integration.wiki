If an initiator provides a CBK parameter, the tibit window is directed to the provided url, once the user confirms the tib.  A proof-of-tib token is provided in the callback querystring.

There are several options for handling the callback.

## simple client-side only

#### overview

* uses browser javascript in the opener window only
* does not require a specific callback url.

#### steps

Script in the main window

1. polls the tibit window several times per second
1  extracts the token once it is available
1. closes the tibit window once the token is retrieved.
1. persists the tib if required (e.g. in localStorage)
1. performs any needed DOM updates to visually acknowledge or respond to the tib 

#### url

The callback is to the site home page (or any other existing page) at the [same origin](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) as the main window

e.g. `CBK=https://mydomain.example.com/`

## More advanced client-side processing

#### overview

* uses browser javascript only
* requires a special callback page with custom javascript

#### steps

Script in the callback page

1. processes the received token
1. notifies the main window.
 For example using [postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) or [localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) events.  
1. the callback window script may also use AJAX/REST to communicate with your back-end service.
1. closes the current window

Script in the main window

1. receives events from the callback page
1. performs any needed DOM updates to visually acknowledge or respond to the tib 

#### url

Depending on how messages are passed between windows, the callback window may need to have the [same origin](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) as the main window.  For example if localStorage is used to persist the tib and communicate with the main window.

e.g. `CBK=https://mydomain.example.com/tibcbk.html`

## Advanced server-side token processing

#### overview

* uses server-side scripting to process the token
* requires a special callback page

#### steps

The server

1. processes the received token
1. persists the record of the tib in the server data store
1. notifies the main window of the received tib
1. includes javascript that immediatly closes the tibit window in the callback page

The main window

1. receives events from the server
1. performs any needed DOM updates to visually acknowledge the tib

#### url

The url does not need to follow same-origin policy.

 e.g. `CBK=mydomain.example.com/tibcbk.php`




