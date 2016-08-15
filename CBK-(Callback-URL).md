## Initiator parameter: CBK
***destination for browser redirect with tib token***

If a callback is specified, when a user confirms the tib, the tibit window will be redirected to this URL with a proof-of-tib token.

The callback and token can be used for purposes such as:
* updating a counter on a tib button
* displaying a thank you message
* granting the user access to paid content

In simple implementations, the tibit window will be polled by the main window.  So no particular callback page needs to be created.  In this implementation it is essential that the callback address is at the same origin  (protocol and hostname) as the main window.  The CBK value should be URL-encoded.

More advanced implementations can implement a custom tib callback page for back-end processing of the tib-token.   In this case, if same-origin is not essential, the protocol can be left out and the value left un-encoded.

The CBK parameter must not include any querystring.

#### Examples

* `https%3A%2F%2Fmydomain.example.com`
* `mydomain.example.com/tibcbk.php`

***

### See also

* [[Initiator parameters]]