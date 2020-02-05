As any other network server, start FDNS as root:
<code><pre>
$ sudo fdns
</pre></code>
As explained in [DoH Service Providers](DoH-Service-Providers), FDNS will choose a server at random from your geographical area. By default the proxy runs on loopback address 127.1.1.1. The proxy needs to be configured in <font style="background-color:#dfdfdf;"><code>/etc/resolv.conf</code></font>:
<code><pre>
$ cat /etc/resolv.conf
nameserver 127.1.1.1
</pre></code>

You can also run FDNS in parallel with your existing DNS configuration, using <a href="https://firejail.wordpress.com">Firejail</a> security sandbox to redirect all the traffic to 127.1.1.1. Firejail decouples the DNS functionality, allowing each sandbox to have its own DNS setting. Your system DNS configuration in <font style="background-color:#dfdfdf;"><code>/etc/resolv.conf</code></font> is not touched, if things go wrong, you won't lose your Internet connectivity.
<pre><code>
$ firejail --dns=127.1.1.1 firefox
$ firejail --dns=127.1.1.1 transmission-qt
</code></pre>
For more information consult our <a href="">man page</a>, where you'll also find instructions for running FDNS as a network server.

<b>more:</b> [Speed Instead of Random](Speed-Instead-of-Random) - how to chose the fastest server in your area<br/>
<b>next</b>: [Monitoring the Proxy](Monitoring-the-Proxy)