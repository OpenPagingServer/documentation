# Setting Multicast Addresses for Sangoma and Digium Phones in FreePBX Endpoint Manager

If you are using FreePBX's endpoint manager to manage your phones, you can use it to set the multicast address for your phones. This is set per template. If you need different addresses (for example, one per building), you can use a per address template.

PCMU, PCMA, and G722 streams are supported on these phones. Your stream must be in one of these 3 codecs.

## S Series Phones

In your template, go to the `Options` tab and set `Multicast Enable` to `Enable`. And set `Multicast Address` to your Address:Port of your stream in Open Paging Server. When done, apply.

![[chrome_7gaJv1iGxC.png]]
## D & P Series Phones

In your template, go to the `Multicast` tab and click `Enable`.  Under listener, set a name, and the IP address and port of multicast stream in Open Paging Server. Keep the other settings the same. Do not add to Broadcast unless you'd like users to be able to directly broadcast on the address. When done, apply.

![[chrome_qqAfVYPBq9.png]]


