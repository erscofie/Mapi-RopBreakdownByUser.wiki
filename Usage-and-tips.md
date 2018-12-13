For those that have used Rop logging with RPC Client Access logs before, you'll recall that Rops are logged using the Rop names, making it easy to decipher. With MapiHttp, RopIds are logged rather than the name, so you end up with something that looks like this (highlighting the ROPs in from client, indicated by the '>' character):

![Raw MapiHttp log](img/rawLogResized.png)

***

Now for the obvious question… How the heck do I make use of that?

If you like math and have lots of free time, you can reference the documented [Table of RopIds](https://msdn.microsoft.com/en-us/library/ee201399(v=exchg.80).aspx), which lists each Rop ID by it's hex value. Since the MapiHttp logs write decimal values to the RopIds field, you have to convert hex values to decimal, then reference the table for each decimal RopId in the log to determine what the associate Rop name is.

For example, the first RopId in the log above is '>[5]'. 
>5 decimal = 0x05 Hexidecimal, checking the [Table of RopIds](https://msdn.microsoft.com/en-us/library/ee201399(v=exchg.80).aspx), 0x05 = RopGetContentsTable

There, we've now converted **one RopId** to get the Rop name. Only 3 more to go until we know the full ROP input buffer for **one request**. Isn't this fun?

***

Not only is this a painully inefficient process, but it leaves another important issue unaddressed. Since multiple RopIds are written in each request logged, it's really difficult to parse this data in ways we find most useful, such as number of each rop per log, or per user. Instead, you can only get as far as parsing for groups of RopIds, which looks something like this in LPS:


![Raw LPS parsed raw log](img/LPS-raw-log.png)

This might be sufficient depending on what you're trying to do with the data, but what if you need to parse a large number of logs or get more granular? 

***

Enter Mapi-RopBreakdownByUser.ps1!

The script extracts *individual* RopIds for all MapiHttp\Mailbox logs in the specified directory, converts each RopId to the associated Rop name, then writes the Rop name along with user and client info for each rop to CSV.

![Example output](img/runScript.png)

***

The CSV data alone is useful and easier to read, but it also allows us to parse with individual Rops by user and client, rather than groups of Rops sent together in the request. 
Remember our ugly LPS output from running against the raw logs? If we add the CSV logs into LPS and run the same query, our results are both easier to read and much more useful:

![Raw LPS parsed CSV](img/LPS-csv-data.png)


You can also import the CSV data into powershell if you prefer to parse that way:

![PS csv parse](img/CsvPowershellData.png)

***

### Happy parsing!