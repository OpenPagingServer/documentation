# Connecting Avaya IP Office with Open Paging Server using a SIP Trunk

Using a SIP trunk, you can dial into Open Paging Server through IP Office and send broadcast audio from Open Paging Server to Avaya phones. This tutorial will use the "Avaya IP Office Select Server Edition Manager" Windows application to manage IP Office. 

## Creating Trunk in Open Paging Server

Go to `Manage Endpoints` > `+` > `SIP Trunks`.

If IP Office can reach Open Paging Server directly, use `Inbound-Authenticated SIP Trunk`. If IP Office cannot reach Open Paging Server directly (for example, Open Paging Server is on your local network while IP Office is on a remote network through NAT), use a `Outbound-Authentinacted SIP Trunk` and refer to the Outbound-Authenticated SIP Trunk section below. 

Set a username and password to be used in IP Office, and click `Add`.

![](chrome_3pbuUnL22P.png)

## Creating Trunk in IP Office

In Avaya IP Office Manager go `Line` under your server and right click and under `New` , select `SIP Line`.

![](chrome_pnhdAVPGE8.png)

Remove the Country Code, National Prefix, and Prefix values and for the `ITSP Domain Name`, set your Open Paging Server's hostname or IP address. Then go to `Transport`.

![](chrome_x8f1Lv6311.png)

Set the `Layer 4 Protocol` to TCP unless TLS is enabled on Open Paging Server, if so use that. Set your send port to your SIP Port in Open Paging Server if you changed it, then click `Call Details`.

![](chrome_tvLyIAXXpP.png)

In Call Details, add a new SIP URI, and set the `Incoming Group` and `Outgoing Group` to an unassigned number. Open Paging Server should be able to reach IP Office phones and page groups directly without Inbound Call Rules. But if you are having issues with this, you can try adding rules using this group number. This number will be used for outbound however. When done, click `OK` and go to `SIP Credentials`. There's no need to change other settings on this page.

![](chrome_UlHawr5IEt.png)

Click `Add`, then enter your credentials you set for the trunk in Open Paging Server here. Then click `OK`, then `OK`.

**![](Pasted%20image%2020261215164329.png)**

Now we will need to create the route for our trunk.  Go to `Short Code` under your server and create a new entry. 

For the code, enter what you will need to use to dial Open Paging Server. Keep the feature as `Dial` and set the `Line Group ID` to what you set earlier in the trunk for `Incoming Group`. When done click `OK`.

When done, click `Save Configuation File` in the top toolbar and save changes.

## Creating SIP Trunk Dialplan Extensions

Now that you've created your SIP trunk, you'll need to define where incoming calls to Open Paging Server go. In Open Paging Server, go to `Manage Endpoints` > `+` > `SIP Trunks` > `Dial plan Extension`.

You can set a dialed number for live paging, to send a message, go to a DISA, panic button, wake up calls, and more. [dialplanextensions](Learn more about SIP Trunk Dialplan Extensions). Configure each extension you would like to use for your trunk, saving each time.

![](chrome_L0YU7pJ3Ib%201.png)

## Broadcasting from Open Paging Server to Avaya IP Office

To send Open Paging Server audio broadcasts to Avaya phones on IP Office, you can either use IP offices' built-in paging feature, or call phones directly. Using the paging feature, calls will be auto-answered.

To create paging groups in IP office, first create a  group for all the phones to be paged.

Under your system, go to `Group`, right click and create a new entry. Give it a name, an extension number (ideally one that would be hard for users to guess), set ring mode to `Collective`, and enable `Exclude from Directory`. And under `User List`, select every user that should be in this group. Then click `OK`.

![](chrome_zSz1K66bVt.png)

Now under `Solution`, go to `Short Code`, right click, and create a new entry. Give it a code ((ideally one that would be hard for users to guess), set feature to `Dial Paging`, and set the number of the newly created group as `Telephone Number`. If you would like to restrict this group to only Open Paging Server, set it's trunk under `Line Group ID`. Then click OK, then click `Save Configuation File` in the top toolbar and save changes.

![](chrome_zFS3I7DUuI.png)

In Open Paging Server, go to `Manage Endpoints` > `+` > `SIP Trunks` > `Outbound Dial`. Set the trunk as your Open Paging Server trunk and set your destination number.