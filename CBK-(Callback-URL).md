## Initiator parameter: CBK
***destination for browser redirect with tib token***

If a callback is specified, when a user confirms the tib, the tibit window will be redirected to this URL with a proof-of-tib token.

The callback can be used for purposes such as:
* updating a counter on a tib button
* displaying a thank you message
* granting the user access to paid content

In simple implementations, no particular callback page needs to be created.  

More advanced implementations can implement a custom tib callback page for back-end processing of the tib-token.   

The CBK parameter must not include any querystring.

#### Examples

* `https://mydomain.example.com`
* `mydomain.example.com/tibcbk.html`
* `mydomain.example.com/tibcbk.php`

***

### See also

* [[Initiator parameters]]
* [[Callback Strategies]]