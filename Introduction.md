tib.js makes it easy to incorporate tibbing into your website.

It can handle:

* retrieval and display of dynamically injected tib buttons
* retrieval of counter values to show how many tibs an item has received
* dispatching of tib initiators in a popup tibit window when a user clicks a tib button

and then, after a user tibs:

* processing the proof-of-tib token sent to the callback url
* checking a cryptographic signature to prevent forged tibs
* updating button counters and setting a button to it's tibbed state

Not all of these are required for each implementation.  For example:

* protection against forged tibs is unnecessary or overkill in most cases
* tib counts don't matter if no counter is displayed to the user
* some sites will want to use a custom button, rather than the standard one



***

### See Also
