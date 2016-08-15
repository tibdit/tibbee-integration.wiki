## Initiator parameter: SUB
***identifies the item tibbed for counters and persistence***

This parameter is used with the PAD to provide a count of the tibs for a specific item or button.  It should contain a string composed of URL-Unreserved characters that uniquely identifies your content item.

The URL-Unreserved characters you can use are:
* uppercase and lowercase roman letters (A→Z, a→z)
* the decimal digits (0→9)
* hyphen (-), period (.), underscore (_), and tilde (~).

A SUB must always be specified if users may tib different items on your site. 

#### examples
* `BLOG-ARTICLE-12`
* `post-id-12345`
* `Homepage`
* `WP-WIDGET`

***

### See also
[[Initiator parameters]]