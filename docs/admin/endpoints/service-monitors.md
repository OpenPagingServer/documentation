# Service monitors

Service monitors automatically trigger broadcasts when a service goes down or offline. Common uses include alerting IT staff and notifying staff that a service may not be working. 

## Monitor Types

### Ping

Ping the host. Marked as down when the remote host does not reply to pings after a certain threhold.

### TCP Port

Probe a TCP port. Marked as down when the remote host does not respond to TCP requests.

### HTTP(s)

Makes an outbound HTTP(s) request to the URL. Marked as down when either host is down and/or a selected HTTP code is returned by the server.

### SIP Options

Sends an outbound SIP OPTIONS message. Marked as down when the host does not reply to the request.

### Uptime Kuma

Integrates with the Uptime Kuma API. Marked as down when reported down by Uptime Kuma.