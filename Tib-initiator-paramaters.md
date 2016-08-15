# Initiator parameters

## Background

A tib is initiated when a user action (eg: clicking a tib button) results from an HTTP GET with specified tib initiator parameters provided to tib.me in a browser window.

This will display the tib confirmation screen to the user (after any account registration or purchase of tibs if the user has no tibs left).

No registration of website or API key etc is required.

The main tib parameters are:

## PAD (Payment Address)

This is the destination to which the value of the tib value will be sent.

Currently, only bitcoin addresses are supported.

If the PAD is a testnet bitcoin address, then tib.me will open in demo mode.  In demo mode, tibs have no real value, and can be purchased with 'magic' rather than more traditional means.



## TIB (Tibbed Article)

 a url to the content or service being tibbed
 this controls the social snippet (image,title,description) shown to the user, and should represent what they are tibbing.  Normally, it will be the url of the page that the tib button is on.

The protocol part of the URL (http/https) should normally be left out.   

The parameter must be URL-encoded if it contains a querystring, otherwise URL-encoding is optional.

### tib.js

When using the tib.js library, the TIB parameter is defaulted to the current page URL.
