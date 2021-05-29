Welcome to the RepMyBlock wiki!

1. Download the Virtual Box application: https://www.virtualbox.org/

2. Download the Virtual Box OVA file from the Dropbox: https://www.dropbox.com/sh/sgqaf6eu6qap0aw/AADbvEx_7fSmvBwV5giwmW50a

[[ The step by step instructions for the MAC ]]

3. Once you start the Virtual Machine, the username and password to login are:<PRE>
The username is usracct
The password is usracct</PRE>

4. To log into the Virtual Machine, run the command:<PRE>
$ ssh -p 2222 usracct@localhost</PRE>

5. To get the instruction, open the favorite browser to http://localhost and a webpage with further instruction should open up. <I>(If the network has been left as NAT and Port Forwarding left untouched.)</I><BR><BR>On your mac or PC, edit your /etc/host file.<BR><BR>
Configure the /etc/host file of your local host machine </I>(the Mac or PC)</I>. If you are using the NAT network, then replace the IP listed by 127.0.0.1<PRE>127.0.0.1 dev-repmyblock.repmyblock.nyc dev-repmyblock
127.0.0.1 dev-repmyblock-pdf.repmyblock.nyc dev-repmyblock-pdf
127.0.0.1 dev-repmyblock-static.repmyblock.nyc dev-repmyblock-static</PRE>

6. Go to the SetupData directory and run ./Setup.sh and it should go get the files from GitHub.<PRE>usracct@dev-repmyblock:~ $ cd SetupData
usracct@dev-repmyblock:~/SetupData$ ./Setup.sh 
Cloning into 'devsetup'...
remote: Enumerating objects: 21, done.
remote: Counting objects: 100% (21/21), done.
remote: Compressing objects: 100% (19/19), done.
remote: Total 21 (delta 1), reused 12 (delta 0), pack-reused 0
Unpacking objects: 100% (21/21), done.
Cloning into 'website'...
remote: Enumerating objects: 2124, done.
remote: Counting objects: 100% (2124/2124), done.
remote: Compressing objects: 100% (1908/1908), done.
remote: Total 2124 (delta 148), reused 2123 (delta 147), pack-reused 0
Receiving objects: 100% (2124/2124), 37.27 MiB | 1.61 MiB/s, done.
Resolving deltas: 100% (148/148), done.
statlibs/
statlibs/pdf/
statlibs/pdf/Config/
statlibs/pdf/Config/Vars.php
statlibs/pdf/Config/GoogleAnalytics.php
statlibs/pdf/SSLKeys/
statlibs/pdf/Data/
statlibs/pdf/Data/CityADEDPoly.txt
statlibs/pdf/DBsLogins/
statlibs/pdf/DBsLogins/DB_OutragedDems.php
statlibs/www/
statlibs/www/Config/
statlibs/www/Config/Vars.php
statlibs/www/Config/GoogleAnalytics.php
statlibs/www/.gitignore
statlibs/www/SSLKeys/
statlibs/www/Data/
statlibs/www/Data/CityADEDPoly.txt
statlibs/www/DBsLogins/
statlibs/www/DBsLogins/DB_OutragedDems.php
Generating RSA private key, 1024 bit long modulus (2 primes)
...............+++++
.............................+++++
e is 65537 (0x010001)
writing RSA key
Done
You can manually delete /home/usracct/RepMyBlock/website_old
rm -rf /home/usracct/RepMyBlock/website_old
</PRE>

7. If you setup your Host as per the networking instructions, go to https://dev-repmyblock.repmyblock.nyc and you should see the link <B>Test site for Get Involved</B> and should get the page with two options, RUN FOR COUNTY COMMITTEE and NOMINATE.

8. Setup the database.

### Logs
The database error log is located at **/tmp/DBError_&lt;IPADDRESS&gt;.txt**<BR>
The webservers logs are located in the **/var/log/ngnix** directory