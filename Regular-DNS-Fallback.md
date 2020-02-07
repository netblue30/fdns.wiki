We switch to regular DNS over UDP in case the DoH service becomes unavailable. We use Quad9 (9.9.9.9) for fallback. The status of the service (encrypted/not encrypted) and the number of queries sent over regular DNS is reflected in the monitor. This happens mostly due to an unstable Internet connection, or immediately after you get the computer out of sleep mode. In this later case it will take a few seconds for the SSL/TLS layer to detect the errors and re-initialize the connection.
<div style="height:20px;">&nbsp;</div>

<b>next:</b> [Conditional DNS Forwarding](Conditional-DNS-Forwarding)