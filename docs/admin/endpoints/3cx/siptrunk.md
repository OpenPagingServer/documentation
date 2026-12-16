# Connecting 3CX with Open Paging Server using SIP Trunk

You can use a SIP trunk to dial Open Paging Server from 3CX and send broadcasts from Open Paging Server to calls to phones. If you are using 3CX cloud, your SIP and RTP ports must be open to the internet for full functionally. If these ports cannot be opened, you can use your on-premise SBC via an outbound trunk in Open Paging Server and an extension 3CX configured for a DISA.

## Creating Trunk in Open Paging Server

Go to `Manage Endpoints` > `+` > `SIP Trunks`.

If 3CX can reach Open Paging Server directly, use `Inbound-Authenticated SIP Trunk`. Set a name and choose the username and password to be used in 3CX.

![](443.png)

If 3CX cannot reach Open Paging Server (such as OPS being on-premise while 3CX is in cloud), use a `Outbound-Authenticated SIP Trunk`.  You'll need to fill in information from 3CX here. Refer to the Creating Extension for Trunk in 3CX section.
## Creating Trunk in 3CX

In the 3CX web interface, go to `Admin`, `Voice & Chat`, `Add Trunk`. If available, select `Generic VoIP Provider (Registration)`. If not, use any provider template and change the information. 

Enter your username under `Authentication ID (SIP User ID)` and `Main Trunk Number`. And your password under `Authentication password`. Set the hostname or IP address of Open Paging Server under `Registrar/Server` and `Outbound Proxy`. Unless you are already using SRV DNS records, deselect `Auto discovery`, and enter your SIP port (default 5060).
Click `Save` when done. 

![](chrome_FngrqQM2q2.png)

Once you click save, you'll be prompted to create an outbound rule. If not go to `Outbound Rules` and click `Add`. Here you will set the prefix for calls to Open Paging Server as well the length. Please note that rules cannot contain * or #. You'll need to use a DISA to access these. If you have more than one server or a cluster, you can add more trunks and add them to the rule. When done click `Save`.

![](chrome_mPmicGAbaj.png)

## Creating SIP Trunk Dialplan Extensions

Now that you've created your SIP trunk, you'll need to define where incoming calls to Open Paging Server go. In Open Paging Server, go to `Manage Endpoints` > `+` > `SIP Trunks` > `Dial plan Extension`.

You can set a dialed number for live paging, to send a message, go to a DISA, panic button, wake up calls, and more. [dialplanextensions](Learn more about SIP Trunk Dialplan Extensions). Configure each extension you would like to use for your trunk, saving each time.

![](chrome_L0YU7pJ3Ib%201.png)

## Creating Extension for Trunk in 3CX (For Outbound-Authenticated SIP Trunk)

If 3CX cannot reach Open Paging Server directly, you can use an Outbound-Authenticated SIP Trunk. A downside is that calls can one show from one caller ID, and you must use a DISA to access more that one extension in Open Paging Server. 

In 3CX, go to `Admin`, `Users`, and create a new user. Name it something like Open Paging Server and assign an extension number. This extension will be what users dial to reach the DISA or other feature.

![](3443.png)

Click `Save` then go back to the user and select `IP Phone`. Select `I will configure the phone myself` and click `Next`.

![](20261214184729.png)

Select your on-premise hardware on the same LAN as Open Paging Server, and click `Add Phone`. 

![](chrome_ELrsN2F2Gd.png)

3CX will now provide you with the information you need to provide to Open Paging Server. Keep this open until you have configured and tested the trunk.

![](20261214185859.png)

Go back to Open Paging Server.

Under `Username`, enter your `Authentication ID`

Under `Password`, enter your `Authentication password`

Under `Caller ID Number`, enter your `Extension Number`

Under Server in `SIP Server 1`, enter your `Registrar Hostname or IP`. If your using 3CX cloud, the transport should set itself to DNS and use the DNS SRV record. However, if your using an SBC, you may want to set this to TCP and set the port.

Under Outbound Proxy, enter your `Outbound Proxy (SBC) Address` if applicable. 

![](chrome_oGa8zPuTao.png)

When done, click `Add`.  The trunk should come online.

To create a DISA, which provides a virtual dial tone when you call  Open Paging Server to be used to dial any dial plan extension, go to `Manage Endpoints` > `+` > `SIP Trunks` > `Dial plan Extension`.

Under `Extension`, set the extension assigned to Open Paging Server in 3CX, and set the trigger to DISA. And click save.

![](chrome_6rfgaOkgWZ.png)

## Broadcasting from Open Paging Server to 3CX

To send Open Paging Server broadcasts to 3CX phones, you can either use 3CX's built-in paging feature, or call phones directly. 3CX does not pass Alert-Info/Call-Info headers, so you must use the paging code for phones to auto-answer. 3CX can create either SIP/Unicast pages or Multicast Pages. You can also add your phone directly to Open Paging Server if it's supported. 

In 3CX, go to `Admin` > `Dial Codes` and use something like `*9` for paging. You can now either use `*9100` to page only extension 100 for instance, or create ring groups and specify those.

 Go to `Manage Endpoints` > `+` > `SIP Trunks` > `Outbound Dial`. Set the trunk as your 3CX trunk and set your destination. You can either add a Outbound Dial endpoint for each of your extensions then add them to OPS groups, or use 3CX ring groups.