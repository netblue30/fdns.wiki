As any other network server, start FDNS as root:
<code><pre>
$ sudo fdns
</pre></code>
As explained in [DoH Service Providers](DoH-Service-Providers), FDNS will choose a server at random from your geographical area. By default the proxy runs on loopback address 127.1.1.1. Configure the proxy in <code>/etc/resolv.conf</code>:
<code><pre>
$ cat /etc/resolv.conf
nameserver 127.1.1.1
</pre></code>
You can also run FDNS in parallel with your existing DNS configuration, using <a href="https://firejail.wordpress.com">Firejail</a> security sandbox to redirect all the traffic to 127.1.1.1. Firejail decouples the DNS functionality, allowing each sandbox to have its own DNS setting. Your system DNS configuration in <code>/etc/resolv.conf</code> is not touched. If things go wrong, you won't lose your Internet connectivity.
<pre><code>
$ firejail --dns=127.1.1.1 firefox
$ firejail --dns=127.1.1.1 transmission-qt
</code></pre>
<div style="height:20px;">&nbsp;</div>

<h2>AppArmor</h2>

An AppArmor profile is installed in <code>/etc/apparmor.d/usr.bin.fdns</code>. The profile will kick in on Debian and Ubuntu next time you start the computer. Or you can start it manually:
<code><pre>
$ sudo /sbin/apparmor_parser -r /etc/apparmor.d/usr.bin.fdns
</pre></code>
<div style="height:20px;">&nbsp;</div>

<h2>Starting the Proxy at Boot Time</h2>

One solution that will work on any Linux computer is to start it from <code>/etc/rc.local</code>.
<code><pre>
$ cat /etc/rc.local
#!/bin/sh -e
/usr/bin/fdns --daemonize
exit 0
</pre></code>
For systemd users, we place a fdns.service file in <code>/etc/fdns</code> directory. Usage:
<code><pre>
cp /etc/fdns/fdns.service /etc/systemd/system/fdns.service
</pre></code>
Load the file. Or reboot your system
<code><pre>
systemctl daemon-reload
systemctl start fdns.service
</pre></code>
Start fdns when starting the system
<code><pre>
systemctl enable fdns.service
</pre></code>

<h2>Running FDNS as a Network Server</h2>


Set nameserver 127.0.0.1 in /etc/resolv.conf. Start fdns using --proxy-addr-any. The proxy will listen on all system interfaces, and 127.0.0.1. The default 127.1.1.1 is not used in this case.

$ sudo fdns --proxy-addr-any --daemonize

You can also run the server only on a specific network interface. Example assuming 192.168.1.44 is the IP address of eth0:

$ sudo fdns --proxy-addr=192.168.1.44 --daemonize

When using --daemonize, errors and warnings are posted to syslog (/var/log/syslog on most systems).




<div style="height:20px;">&nbsp;</div>

<b>more:</b> [Running FDNS as a Network Server](Running-FDNS-as-a-Network-Server) for a small network of workstations<br/>
<b>next</b>: [Monitoring the Proxy](Monitoring-the-Proxy)