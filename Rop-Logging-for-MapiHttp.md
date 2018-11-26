
# MapiHttp Rop Logging

ROP logging is not enabled by default, mostly because it increases log size significantly and isn't needed to troubleshoot most issues. However, there are times when being able to log individual Rops being sent from the client and those returned from the server is very useful, and even necessary.

## Enable Rop logging for MapiHttp in Exchange 2013/2016:

The process to enable this with MapiHttp is very similar to [enabling ROP logging for RPC Client Access](https://blogs.technet.microsoft.com/mahuynh/2014/09/22/enable-rop-logging-in-exchange-2010-and-2013/). There are enough subtle differences between the two though, so I'll document the steps here to avoid confusion:

To enable ROP logging, you need to edit the web.config file located in the following path:<br>
*C:\Program Files\Microsoft\Exchange Server\V15\ClientAccess\mapi\emsmdb*

This is a per server setting, meaning you must edit the config file on every server you need to enable ROP logging on.

Open web.config in notepad, then find the **LoggingTag**. Add the 'Rops' tag in the value section, as shown here:

<p><img src="img/web.config_enable.png" /></p>

After saving the change, individual Rops will then be included under the 'RopIds' field in MapiHttp mailbox logs, located in the  *"..\V15\Logging\MapiHttp\Mailbox"* directory.

----

## Making use of the data:


For those that have used Rop logging with RPC Client Access logs before, you'll recall that Rops are logged using the Rop names, making it easy to decipher. With MapiHttp, RopIds are logged rather than the name, so you end up with something that looks like this (highlighting the ROPs in from client, indicated by the '>' character):

![Raw MapiHttp log](img/raw_mapihttpLog_rops-big.png)

So, now the obvious question… _how the heck do I make use of that?_

If you like math and extra steps in troubleshooting, the answer is that you take the documented [Table of RopIds](https://msdn.microsoft.com/en-us/library/ee201399(v=exchg.80).aspx), which lists each RopId in hex, convert the above decimal values to hex, then find the related Rop Name. Repeat for every RopId in the log.

Not only is this a painfully inefficient process, but it also leaves another important issue unaddressed. Since multiple RopIds are written in each request logged, it's really difficult to parse this data in ways we find most useful, such as number of each rop per log, or per user. Instead, you can only get as far as parsing for groups of RopIds, which looks something like this in LPS:

![LPS raw data](img/LPS-raw-log.png)

***

Now, this might be sufficient depending on what you're trying to do with the data, but what if you need to get more specific? Enter Mapi-RopBreakdownByUser.ps1!

The script will run against all logs in the specified directory, extracting  the ActAsUserEmail field along with individual RopIds in each line, converting them to their Rop names. Syntax to run is .\Mapi-RopBreakdownByUser.ps1 "_<Folder path>_" :

![script example](img/runScript.png)

For each log processed, the script will output a CSV file with the converted data.

So, the RopIds written in the MapiHttp log now look like this:



