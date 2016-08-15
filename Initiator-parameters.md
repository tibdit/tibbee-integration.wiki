# Initiating the tibbing process

A tib is initiated when a user action (eg: clicking a tib button) results in an HTTP GET with specified tib initiator parameters provided to tib.me in a browser window.

This will display the tib confirmation screen to the user (after any account registration or purchase of tibs if the user has no tibs left).

No registration of website or API key etc is required.

The request URL should be of the form:
```
https://tib.me/?TIB=asdf&PAD=asdffa&SUB=ASDFASD&CBK=asdfadsf
```



## Standard parameters

* [[PAD (Payment Address)]]
* [[TIB (Tibbed article URL)]]
* [[SUB (Subreference)]]
* [[CBK (Callback URL)]]









### tib.js

When using the tib.js library, the TIB parameter is defaulted to the current page URL.
