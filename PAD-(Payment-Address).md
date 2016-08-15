## Initiator parameter: PAD
***specifies where the value tibs should be sent.***

Currently, only bitcoin addresses are supported.

If an initiator PAD is a testnet bitcoin address, rather than a real bitcoin address, then tib.me will open in [[demo mode|Demo mode]].

See [[demo mode|Demo mode]] to generate a bitcoin address for testing and experimentation.  See [getting a bitcoin address|bitcoin]] for suggestions on bitcoin wallet providers.

Generally, the PAD is required.  The only exceptions are
* If tibs are being assigned for [[payment to a third party|Assignees]],
* If site-wide tib settings have already been [[configured|.tibbable]] for your domain,
* If a [[custom tib.me URL|Custom initiator URLs]] is used.

e.g.
```
PAD=mytibs9YhLYtrVhQkmTdbDS51H54WyrxTx
```

### See Also
[[Initiator parameters]]