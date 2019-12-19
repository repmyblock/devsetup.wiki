Welcome to the RepMyBlock wiki!

1. Download the Virtual Box application: https://www.virtualbox.org/
2. You can download the Virtual Box OVA file from the Dropbox: https://www.dropbox.com/sh/sgqaf6eu6qap0aw/AADbvEx_7fSmvBwV5giwmW50a

<i>On the Mac you need to select the Bridge interface otherwise it doesn’t work.</I>

3. Once you start the Virtual Machine, the username and password to login are:<PRE>
The username is usracct
The password is usracct</PRE>

4. To log into the Virtual Machine, run the command:<PRE>
$ ssh -p 2222 usracct@localhost</PRE>

5. To get the instruction, open the favorite browser to http://localhost and a webpage with further instruction should open up. <I>(If the network has been left as NAT and Port Forwarding left untouched.)</I><BR><BR>
The instruction call for configuring the /etc/host file of your local machine. If you are using the NAT network, then replace the IP listed by 127.0.0.1<PRE>
127.0.0.1 dev-repmyblock.repmyblock.nyc dev-repmyblock
127.0.0.1 dev-repmyblock-pdf.repmyblock.nyc dev-repmyblock-pdf
127.0.0.1 dev-repmyblock-static.repmyblock.nyc dev-repmyblock-static</PRE>
6. Go to the SetupData directory and run ./Setup.sh and it should go get the files from GitHub.<PRE>$ cd SetupData
$ ./Setup.sh</PRE>

7. If you setup your Host as per the networking instructions, go to https://dev-repmyblock.repmyblock.nyc and you should see the link <B>Test site for Get Involved</B> and should get the page with two options, RUN FOR COUNTY COMMITTEE and NOMINATE.

8. Setup the database.

### Logs
The database error log is located at **/tmp/DBError_&lt;IPADDRESS&gt;.txt**<BR>
The webservers logs are located in the **/var/log/ngnix** directory