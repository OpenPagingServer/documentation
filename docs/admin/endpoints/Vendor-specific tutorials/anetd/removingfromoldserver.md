# Removing from the old server

If you are migrating to Open Paging Server from another platform, you may need to remove it from the clock before deprecating the old server. Failing to do so may cause it to fail to get it's time/date and may cause it to reboot every 5 minutes. This is usually when the device was manually configured. 

Disable auto-registration on your old server and remove the device. Refer to the old system's vendor support for help. Then go the web interface of the old device and go to `Device Settings` > `Servers`. Ensure each row is blank on both `Server URL` and `Server Type`. Click `Save`.

![](chrome_umJV0q3qZu.png)

Once saved, clocks will now always use NTP and default to UTC -0. Go to `Device Settings` > `General` and under Time Settings, set your time zone in parameter `Named Time Zone`. If the device does not have WAN access, you can use Open Paging Server as the NTP server (if enabled under `System Settings` > `Clock` > `NTP Server`). When done click `Save and Apply`.

![](chrome_X0b1RGOUET.png)