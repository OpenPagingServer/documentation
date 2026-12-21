# Connecting FreePBX with Open Paging Server via SIP Trunk

!!! info
    This tutorial also applies to FreePBX forks. Including PBXact, RasPBX, IncrediblePBX, TangoPBX.


Using a SIP trunk, you can dial Open Paging Server from FreePBX and send Open Paging Server broadcasts to FreePBX registered phones, trunks, or page groups.

## Why use Open Paging Server with FreePBX

While FreePBX has built-in paging features, Open Paging Server as an advanced fully-featured system offers more features such as:

- Mass Notification (Sending on-demand visual and audible broadcasts)
- More features for bells
- Using other systems alongside FreePBX
- Using proprietary protocols and devices supported by Open Paging Server
- Web-based paging
- Using plugins in Open Paging Server
  
If you are only using basic SIP-based paging, more than likely the built-in paging module will be sufficient. If you want to use advanced features, compatibly alongside other systems, and a separate and simpler UI for paging, Open Paging Server could be a great fit.
## Creating Trunk in Open Paging Server

Go to `Manage Endpoints` > `+` > `SIP Trunks`.

If FreePBX can reach Open Paging Server directly, use `Inbound-Authenticated SIP Trunk`. If FreePBX cannot reach Open Paging Server directly (for example, Open Paging Server is on your local network while FreePBX is on a hosted server or VPS), use a `Outbound-Authentinacted SIP Trunk` and refer to the Outbound-Authenticated SIP Trunk section below. 

Set a username and password to be used in FreePBX, and click `Add`.

![](Pasted%20image%2020261215145325.png)

## Creating Trunk in FreePBX

In FreePBX Adminastron, go to `Connectivty` > `Trunks` > `Add Trunk` > `Add SIP (chan_pjsip) Trunk`. Set the trunk name to something like `Open_Paging_Server`. And then click `pjsip Settings`.

![](Pasted%20image%2020261215114326.png)

Fill in the SIP trunk authentication information you set in Open Paging Server and your server hostname or IP address, and set the context to `from-internal` so that Open Paging Server can reach your phones directly by their extension. 

If you have TLS configured in Open Paging Server and configured a TLS transport in FreePBX, you can set the SIP server as your hostname and transport as your TLS transport. (Your FreePBX TLS transport does not need certificates if you are only using outbound connections, like we are now.) 

When done, click `Submit`.

![](chrome_kziyMh4ONa.png)

Now go to `Connectivty` > `Outbound Routes` > `Add Outbound Route`.

Set the `Route Name` something like `Open Paging Server` and add the trunk we just made under `Trunk Sequence for Matched Routes`. If you have a cluster or more than one redundant server, you can add the trunk(s) for them below it. Then click `Dial Patterns`.

![](chrome_2DbAStKOIa.png)

Under dial patterns, you will set what you will use to access Open Paging Server SIP Trunk Dialplan Extensions as described below. For example, if all your extensions start with # and have 5 digits after it, use `#XXXXX` as the `match pattern`. Or if you want to use a prefix to always reach Open Paging Server, for example, `7`, set `7` as the prefix, then `.` under `match pattern`. 

When done, click `Submit`, then click `Apply Config`, in the top right corner.

![](chrome_h5fOyDWqoJ.png)

![](Pasted%20image%2020261215120356.png)

## Outbound-Authenticated SIP Trunk

If FreePBX cannot reach Open Paging Server directly, but Open Paging Server can reach FreePBX such as when FreePBX is on a VPS while Open Paging Server is on a local network behind NAT, Use an Outbound-Authenticated SIP Trunk. There are 2 ways to do this.
### Using an inbound SIP Trunk

Follow the same steps as above, but instead use the trunk in `Receive` Registration mode and `Inbound` Authentication mode. And do not fill in the SIP server and port. Please keep in mind when using this mode, that if a Caller ID is specified in the Outbound Dial endpoints, that calls may fail. The advantage to this compared to using an extension is that you can directly dial extensions on Open Paging Server without using a DISA.

For the trunk, you will use it's name as the your username and need to set a strong password. Set the context to `from-internal` so that Open Paging Server can reach your phones, intercom codes, and page groups directly. When done click `Submit` and `Apply Changes`

![](Pasted%20image%2020261215140914.png)

In Open Paging Server, create an `Outbound-Authenticated SIP Trunk`. 

Under `Username`, enter your `Trunk Name`

Under `Password`, enter your `Secret`

Under `Caller ID Number`, enter your `Trunk Name`

Under Server in `SIP Server 1`, enter your system's hostname or IP address.

Click `Add`

![](chrome_2bKT08zGlE.png)

### Using an Extension

You can also use an Extension in FreePBX. Downsides is that calls can one show from one caller ID, and you must use a DISA to access more that one extension in Open Paging Server. You can still send broadcasts from Open Paging Server to FreePBX phones. But unless you change some settings in FreePBX, users will see Open Paging Server's extension on their phones every time they receive a broadcast.

In FreePBX 17 or later, go to `Connectivity` > `Extensions`. In FreePBX 16 or older, go to `Applications` > `Extensions`. Click `Add Extension` > `Add New SIP [chan_pjsip] Extension`.

Set the `Display Name` and `User Extension` (this cannot be changed once set). Copy the secret for use in Open Paging Server. If you have the Class of Service commercial module, you'll need to go to that tab and select the rules Open Paging Server needs to access paging and intercom to your phones. Then click `Submit` and `Apply Changes`.

![](Pasted%20image%2020261215121532.png)

In Open Paging Server, create an `Outbound-Authenticated SIP Trunk`. 

Under `Username`, enter your `User Extension`

Under `Password`, enter your `Secret`

Under `Caller ID Number`, enter your `User Extension`

Under Server in `SIP Server 1`, enter your system's hostname or IP address.

If you enabled TCP or TLS in FreePBX (disabled by default), then use either as the transport.

![](Pasted%20image%2020261215121936.png)

When done, click `Add`.

To create a DISA, which provides a virtual dial tone when you call  Open Paging Server to be used to dial any dial plan extension, go to `Manage Endpoints` > `+` > `SIP Trunks` > `Dial plan Extension`.

Under `Extension`, set the extension assigned to Open Paging Server in FreePBX, and set the trigger to DISA. And click save.

## Creating SIP Trunk Dial plan Extensions to call from FreePBX to Open Paging Server

Now that you've created your SIP trunk, you'll need to define where incoming calls to Open Paging Server go. In Open Paging Server, go to `Manage Endpoints` > `+` > `SIP Trunks` > `Dial plan Extension`.

You can set a dialed number for live paging, to send a message, go to a DISA, panic button, wake up calls, and more. [dialplanextensions](Learn more about SIP Trunk Dialplan Extensions). Configure each extension you would like to use for your trunk, saving each time.

![](Pasted%20image%2020261215120520.png)

## Broadcasting from Open Paging Server to FreePBX

You can send your broadcasts through FreePBX rather than directly to your phones for SIP-based Unicast paging. Your phones do not need to be directly reachable from Open Paging Server. For example, if you have FreePBX and Open Paging Server inside your company network and have remote phones via WAN or a VPN, where Open Paging Server cannot directly reach your phones, you can still broadcast audio to remote phones. You can achieve this 3 ways.

1. You can use FreePBX's built-in and enabled by default intercom feature. The default prefix is `*80`. You'll need to add each extension individually, but this allows full addressability. You can add each phone directly in a Open Paging Server group. For PJSIP extensions with multiple contacts, each phone registered to the extension will answer at once and play audio, but phones on the same extension might be able to hear each other. This works based on Alert-Info/Call-Info headers. While many phones have this enabled by default, you may need to enable auto-answer based on SIP headers on some devices, which may be called something like `Intercom Enable` or `Auto Answer Pages`. And some phones may not support this. Refer to your hardware vendor for information.
2. You can use FreePBX page groups. While these do not allow for full addressability, it's a lot quicker to set these up. You can use one code to dial multiple extensions. Each phone on each extension will auto-answer. Go to `Applactions` > `Paging and Intercom` `Add Page Group` to set them up. This works based on Alert-Info/Call-Info headers. While many phones have this enabled by default, you may need to enable auto-answer based on SIP headers on some devices, which may be called something like `Intercom Enable` or `Auto Answer Pages`. And some phones may not support this. Refer to your hardware vendor for information. 
3. You can use Telephone mode and dial extensions directly. While phones will not auto-answer, this is more ideal for external calls.
   
 Go to `Manage Endpoints` > `+` > `SIP Trunks` > `Outbound Dial`. Set the trunk as your FreePBX trunk and set your destination. You can either add a Outbound Dial endpoint for each of your extensions then add them to OPS groups, or use page groups. For numbers that auto-answer, ensure you are using `Page` mode.
 
 If you are adding tons of extensions at once, use the bulk add feature.

## Troubleshooting

### Connection Timeouts

If your getting connection timeouts in Open Paging Server but other phones and trunks are working, it's likely been banned by Fail2Ban due to failed authentication   attempts. To remove and/or whitelist Open Paging Server, go to `Admin` > `System Admin` > `Instruction Detection`. 

If your system is not activated, you can use the CLI. If you cannot access via the CLI via SSH, then it's likely your public IP is banned, if your NATing out on the same network

Use `fail2ban-client status asterisk-iptables` to view banned IPs:

```
[root@freepbx ~]# fail2ban-client status asterisk-iptables
Status for the jail: asterisk-iptables
|- filter
|  |- File list:        /var/log/asterisk/fail2ban
|  |- Currently failed: 0
|  `- Total failed:     5
`- action
   |- Currently banned: 1
   |  `- IP list:       10.50.10.104
   `- Total banned:     1
```

To unban an IP, use `fail2ban-client set asterisk-iptables unbanip <IP_ADDRESS>` and rerun status to confirm:

```
[root@freepbx ~]# fail2ban-client set asterisk-iptables unbanip 10.50.10.104
[root@freepbx ~]# fail2ban-client status asterisk-iptables
Status for the jail: asterisk-iptables
|- filter
|  |- File list:        /var/log/asterisk/fail2ban
|  |- Currently failed: 0
|  `- Total failed:     5
`- action
   |- Currently banned: 0
   |  `- IP list:
   `- Total banned:     1
```

And then use `fwconsole firewall trust <IP_ADDRESS>` to whitelist an IP address or subnet:

```
[root@freepbx ~]# fwconsole firewall trust 10.50.10.104
Attempting to add '10.50.10.104/32' to Zone 'trusted' ... Success!
```

