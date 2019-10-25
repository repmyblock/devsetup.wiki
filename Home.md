Welcome to the RepMyBlock wiki!

1. Download the Virtual Box application: https://www.virtualbox.org/
2. You can download the Virtual Box OVA file from the Dropbox: https://www.dropbox.com/sh/sgqaf6eu6qap0aw/AADbvEx_7fSmvBwV5giwmW50a

<i>On the Mac you need to select the Bridge interface otherwise it doesn’t work.</I>

3. Once you start the Virtual Machine, the username and password to login are:<PRE>
The username is usracct
The password is usracct</PRE>

4. Once you logged into the Virtual Machine, run the command:<PRE>
$ ifconfig -a</PRE>
And look for a local IP which could look like:<PRE>
inet **192.168.XXX.XXX**  netmask 255.255.255.0  broadcast 192.168.199.255</PRE>

5. To get the instruction, open the favorite browser to http://192.168.XXX.XXX and a webpage with further instruction should open up.

6. Rename the directory RepMyBlock to something else.<PRE>cp RepMyBlock RepMyBlock.old</PRE>

7. Clone your GitReposatory
<I>git clone https://github.com/theochino/RepMyBlock.git</I>

8. Go to the SetupData directory and run ./Setup.sh<PRE>cd SetupData
./Setup.sh</PRE>

9. If you setup your Host as per the networking instructions, go to https://dev-repmyblock.repmyblock.nyc and you should see the link <B>Test site for Get Involved</B> and should get the page with two options, RUN FOR COUNTY COMMITTEE and NOMINATE.

10. Setup the database.

### Logs
The database error log is located at **/tmp/DBError_&lt;IPADDRESS&gt;.txt**<BR>
The webservers logs are located in the **/var/log/ngnix** directory