# Initiating the tibbing process

A tib is initiated when a user action (eg: clicking a tib button) results from an HTTP GET with specified tib initiator parameters provided to tib.me in a browser window.

This will display the tib confirmation screen to the user (after any account registration or purchase of tibs if the user has no tibs left).

No registration of website or API key etc is required.



# Parameters

## PAD (Payment Address)

This is the destination to which the value of the tib value will be sent.

Currently, only bitcoin addresses are supported.

If the PAD is a testnet bitcoin address, rather than a real bitcoin address, then tib.me will open in [[demo mode|Demo mode]].

See [[demo mode|Demo mode]] to generate a bitcoin address for testing and experimentation.  See [getting a bitcoin address|bitcoin]] for suggestions on bitcoin wallet providers.

Generally, the PAD is required.  The only exceptions are
* If tibs are being assigned for [[payment to a third party|Assignees]],
* If site-wide tib settings have already been [[configured|.tibbable]] for your domain,
* If a [[custom tib.me URL|Custom initiator URLs]] is used.

e.g.
```
PAD=mytibs9YhLYtrVhQkmTdbDS51H54WyrxTx
```


## TIB (Tibbed Article)

This parameter specifies the url for the content or service being tibbed.  It controls the social snippet (image,title,description) shown to the user when tibbing, and should represent the item they are tibbing.  Normally, it will be the url of the page that the tib button is on.

The protocol part of the URL (http/https) should be left out.  The value must be URL-encoded if it contains a querystring, otherwise URL-encoding is optional.

e.g.
```url
TIB=mydomain.example.com/interesting/article/12
TIB=mydomain.example.com%2Finteresting%2Farticle%3Fid%3D12
```

## SUB (Subreference)

This parameter is used with the PAD to provide a count of the tibs for a specific item or button.  It should contain a string composed of URL-Unreserved characters that uniquely identifies your content item.

The URL-Unreserved characters you can use are:
* uppercase and lowercase roman letters (A→Z, a→z)
* the decimal digits (0→9)
* hyphen (-), period (.), underscore (_), and tilde (~).

A SUB must always be specified if users may tib different item on your site. 

e.g.
```
SUB=BLOG-ARTICLE-12
```

## CBK (Callback URL)

If a callback is specified, when a user confirms the tib, the tibit window will be redirected to this URL with a proof-of-tib token.

The callback and token can be used for purposes such as:
* updating a counter on a tib button
* displaying a thank you message
* granting the user access to paid content

In simple implementations, the tibit window will be polled by the main window.  So no particular callback page needs to be created.  In this implementation it is essential that the callback address is at the same origin  (protocol and hostname) as the main window.  The CBK value should be URL-encoded.

More advanced implementations can implement a custom tib callback page for back-end processing of the tib-token.   In this case, if same-origin is not essential, the protocol can be left out and the value left un-encoded.

The CBK parameter must not include any querystring.

e.g.
```
CBK=https%3A%2F%2Fmydomain.example.com
CBK=mydomain.example.com/tibcbk.php
```


### tib.js

When using the tib.js library, the TIB parameter is defaulted to the current page URL.
