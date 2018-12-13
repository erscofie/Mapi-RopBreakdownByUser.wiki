For those that have used Rop logging with RPC Client Access logs before, you'll recall that Rops are logged using the Rop names, making it easy to decipher. With MapiHttp, RopIds are logged rather than the name, so you end up with something that looks like this (highlighting the ROPs in from client, indicated by the '>' character):

![Raw MapiHttp log](img/rawLogResized.png)

***

Now for the obvious question… How the heck do I make use of that?

If you like math and have lots of free time, you can reference the documented [Table of RopIds](https://msdn.microsoft.com/en-us/library/ee201399(v=exchg.80).aspx)

***

![Raw LPS parsed raw log](img/LPS-raw-log.png)
