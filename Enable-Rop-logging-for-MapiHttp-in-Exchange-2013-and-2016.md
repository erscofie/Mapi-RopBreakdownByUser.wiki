ROP logging is not enabled for MapiHttp by default, mostly because it increases log size significantly and isn't needed to troubleshoot most issues. However, there are times when being able to log individual Rops being sent from the client and those returned from the server is very useful, and even necessary.

Although the steps to enable Rop logging for MapiHttp are very similar to [enabling ROP logging for RPC Client Access](https://blogs.technet.microsoft.com/mahuynh/2014/09/22/enable-rop-logging-in-exchange-2010-and-2013/), they're not identical. Therefore, it's worth detailing the steps specific to MapiHttp to avoid confusion:

***

To enable ROP logging, you need to edit the web.config file located in the `%exchangeinstallpath%ClientAccess\mapi\emsmdb` directory.

Open web.config in notepad. Find the **LoggingTag** key and add the 'Rops' tag, as shown here:
<p><img src="img/web.config_enable.png" /></p>

After saving the change, individual Rops will then be included under the 'RopIds' field in MapiHttp mailbox logs, located in the following path: `%exchangeinstallpath%Logging\MapiHttp\Mailbox`
