# Connecting Grandstream UCM with Open Paging Server using SIP Trunk

You can use a SIP trunk to dial Open Paging Server from your Grandstream phone system and receive broadcasts on your phones. Allowing for advanced mass notification functionally. 

## Creating Trunk in Open Paging Server

Go to `Manage Endpoints` > `+` > `SIP Trunks`.

If UCM can reach Open Paging Server directly, use `Inbound-Authenticated SIP Trunk`. If UCM cannot reach Open Paging Server directly (for example, you are using CloudUCM), use a `Outbound-Authentinacted SIP Trunk` and refer to the Outbound-Authenticated SIP Trunk section below. 

Set a username and password to be used in UCM, and click `Add`.

![](Pasted%20image%2020261226234624.png)

## Creating Trunk in UCM

### Adding Trunk

In the UCM dashboard, go to `Extension/Trunk` > `VoIP Trunks` > `Add SIP Trunk`.

![](chrome_xgkYpOqkXo.png)

Under `Type`, select `Register SIP Trunk`. 

Under `Provider Name`, select any in the list, such as `FreePBX`. This setting does not affect functionality but is required.

Under `Host Name`, enter the IP address or hostname of your Open Paging Server. 

If TCP and/or TLS is enabled in both UCM and OPS, you can select either under `Transport`. If using TLS in an outbound trunk, only OPS needs a valid certfaitcie and you must specify a valid hostname of OPS that has a certificate.

Enable `NAT` if Open Paging Server is being accessed via WAN and UCM is behind NAT.

Enter the `Username` and `Password` from OPS.

When done, click `Save` then `Apply Changes`. The trunk may take a few seconds to register and will show `Registered` with a blue dot under status.

![](chrome_Br0u3RLvYO.png)


### Outbound Route

Now go to `Extension/Trunk` > `VoIP Trunks` > `Outbound Routes` and click `Add`.
 
Under `Outbound Rule Name`, enter something like `OpenPagingServer`.

Under `Outbound Number Matching Pattern`, you will set the route pattern for calls to OPS. For example, use `_#XXXXX` if your OPS extensions will be 6 digits and start with `#`.
If you are using a prefix (such as `_6.` to route all calls starting with a number to OPS), you must set `Strip` under `Main Trunk` to `1` or `2` depending on how long your prefix is. This is a universal setting for this route, so you will need multiple outbound routes if you are only using prefix's with certain codes.

Under `Main Trunk`, set `Trunk` to your Open Paging Server trunk. This will show as the provider you've set.

Under `Outbound Permission`, it's recommended to set `Privilege Level` to `Internal`. Unless you have a custom level created you would like to use.
Here, you can also set a password for all calls going out this route before it reaches. Adding a password in this manner does not allow different passwords per induvial extension like can be done directly in OPS.

When done, click `Save` then `Apply Changes`.

### Inbound Route

Now go to `Extension/Trunk` > `VoIP Trunks` > `Inbound Routes` and click `Add`.

Set `Trunk` to your Open Paging Server trunk. This will show as the provider you've set.

Set `Inbound Number Matching Pattern` to `_[*#0-9]!`. This will allow Open Paging Server to reach your extensions and/or paging groups.

Set `Default Destination` to `By DID`.

Under `Allowed DID Destination`, select `Extension`, `Paging/Intercom Groups`.

## Using an Outbound-Authenticated SIP Trunk

In the event UCM cannot reach Open Paging Server but Open Paging Server can reach UCM (such as when using Cloud UCM with OPS on-premise), you can create an extension in UCM and register OPS to it. In this setup, you will only get one extension to reach Open Paging Server. However, you can use a DISA (a virtual dial tone) in Open Paging Server to get around this restriction and be able to dial any extension. You will still be able to reach any paging group or extension, but please keep in mind OPS's extension will show on the phones.

Go to `Extension` > `Create New Extension` > `Add`. 

Select an extension number and create a strong password. Copy this information then click `Save`. Then `Apply Changes`.

In Open Paging Server, create an `Outbound-Authenticated SIP Trunk`. 

Under `Username`, enter your `User Extension`

Under `Password`, enter your `Secret`

Under `Caller ID Number`, enter your `User Extension`

Under Server in `SIP Server 1`, enter your system's hostname or IP address.

If you enabled TCP or TLS in UCM (disabled by default), then use either as the transport.

Click `Add`.

For an extension, there is no need to create inbound/outbound routes. Just ensure that the extension has all proper permissions in UCM, and the trunk in OPS is in the same partition(s) as the OPS extensions.

## Creating Extensions to call from UCM to Open Paging Server

Now that you've created your SIP trunk, you'll need to define where incoming calls to Open Paging Server go. In Open Paging Server, go to `Manage Endpoints` > `+` > `Dialplan` > `Extensions`.

You can set a dialed number for live paging, to send a message, go to a DISA, panic button, wake up calls, and more. [dialplanextensions](Learn more about SIP Trunk Dialplan Extensions). Configure each extension you would like to use for your trunk, saving each time.

![](Pasted%20image%2020261215120520.png)

## Broadcasting from Open Paging Server to UCM

You can send your broadcasts through UCM rather than directly to your phones for SIP-based Unicast paging. Your phones do not need to be directly reachable from Open Paging Server. For example, if you have UCM and Open Paging Server inside your company network and have remote phones via WAN or a VPN, where Open Paging Server cannot directly reach your phones, you can still broadcast audio to remote phones. You can achieve this 3 ways.

1. You can use UCM's built-in and enabled by default intercom feature. The default prefix is `*80`. You'll need to add each extension individually, but this allows full addressability. You can add each phone directly in a Open Paging Server group. For PJSIP extensions with multiple contacts, each phone registered to the extension will answer at once and play audio, but phones on the same extension might be able to hear each other. This works based on Alert-Info/Call-Info headers. While many phones have this enabled by default, you may need to enable auto-answer based on SIP headers on some devices, which may be called something like `Intercom Enable` or `Auto Answer Pages`. And some phones may not support this. Refer to your hardware vendor for information.
2. You can use page groups in UCM. While these do not allow for full addressability, it's a lot quicker to set these up. You can use one code to dial multiple extensions. Each phone on each extension will auto-answer. Go to `Applactions` > `Paging and Intercom` `Add Page Group` to set them up. This works based on Alert-Info/Call-Info headers. While many phones have this enabled by default, you may need to enable auto-answer based on SIP headers on some devices, which may be called something like `Intercom Enable` or `Auto Answer Pages`. And some phones may not support this. Refer to your hardware vendor for information. 
3. You can use Telephone mode and dial extensions directly. While phones will not auto-answer, this is more ideal for external calls.
   
 Go to `Manage Endpoints` > `+` > `SIP Trunks` > `Outbound Dial`. Set the trunk as your UCM trunk and set your destination. You can either add a Outbound Dial endpoint for each of your extensions then add them to OPS groups, or use page groups. For numbers that auto-answer, ensure you are using `Page` mode.
 
 If you are adding tons of extensions at once, use the bulk add feature.
 
## Sending Audio Using Multicast RTP

### Directly via Open Paging Server

If you would like to send audio directly from Open Paging Server to the phones, you can create multicast RTP stream(s) in Open Paging Server then configure the phones remotely to listen to those streams. 
### Via UCM


## Troubleshooting

### Phones ring but don't answer in paging groups

In some Grandstream phones, you may need to enable auto-answer on Intercom Call-Info header.