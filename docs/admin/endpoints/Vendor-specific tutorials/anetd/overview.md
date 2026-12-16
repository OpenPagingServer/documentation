# Using Advanced Network Devices on Open Paging Server

Advanced Network Devices IP speakers, clocks, and displays can be configured as endpoints in Open Paging Server using Multicast RTP and HTTP requests. There is no official module, functionality, or support. So each device must be configured manually.

<video width="100%" controls preload="metadata">
  <source src="../Demo.mp4" type="video/mp4">
  Your browser does not support HTML5 video.
</video>

??+ info "Removing from old server"
	If you are switching from another platform, you'll need to remove it from the clock before deprecating the old server. Failing to do so may cause it to fail to get it's time/date and may cause it to constantly reboot. See [removingfromoldserver](removingfromoldserver.md) for more info.

Learn how to....

[Setup Multicast Paging](multicast.md){ .md-button .md-button--primary }
[Setup Visual Message Scroll](visual.md){ .md-button }