## Initiator parameter: TIB
***specifies the url for the content or service being tibbed***

It controls the social snippet (image,title,description) shown to the user when tibbing, and should represent the item they are tibbing.  Normally, it will be the url of the page that the tib button is on.

The protocol part of the URL (http/https) should be left out.  The value must be URL-encoded if it contains a querystring, otherwise URL-encoding is optional.

#### Examples
* `mydomain.example.com/interesting/article/12` 
* `mydomain.example.com%2Finteresting%2Farticle%3Fid%3D12`

***

### See also

[[Initiator Parameters]]